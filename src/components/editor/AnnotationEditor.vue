<script setup>
  import Question from "./Question.vue";
  import _ from 'lodash';
</script>

<script>
// Exported JSON key for the typed per-edit comment
const HUMAN_COMMENT_KEY = 'Human comment'
// [CRITICALITY] Exported JSON key and scale for the per-edit impact rating
const CRITICALITY_KEY = 'Criticality'
const CRITICALITY_LEVELS = [1, 2, 3, 4, 5]

export default {
  props: [
    'panelId',
    'edits_dict',
    'hits_data',
    'current_hit',
    'selected_edits_html',
    'selected_edits',
    'selected_state',
    'set_span_text',
    'set_span_indices',
    'set_hits_data',
    'refresh_interface_edit',
    'editor_open',
    'set_editor_state',
    'annotating_edit_span_category_id',
    'set_annotating_edit_span_category_id',
    'annotating_edit_span',
    'set_annotating_edit_span',
    'set_hit_box_config',
    'config',
  ],
  data() {
    let edit_state = this.initalize_edit_state()

    return {
      force_update: false,
      edit_state: edit_state,
      empty_edit_state: this.initalize_edit_state(),

      // [HUMAN COMMENT] text typed while adding a new edit
      comment_text: '',
      // [HUMAN COMMENT] unsaved text typed while annotating an existing edit, keyed by "category-id"
      comment_drafts: {},
      // [HUMAN COMMENT] toggle state: is the comment box switched on?
      comment_toggle_add: false,
      comment_toggle_edit: {},

      // [CRITICALITY] rating picked while adding an edit (null = none)
      crit_value: null,
      crit_toggle_add: false,
      // [CRITICALITY] unsaved ratings / toggle states while editing, keyed by "category-id"
      crit_drafts: {},
      crit_toggle_edit: {}
    }
  },
  watch: {
    config() {
      this.edit_state = this.initalize_edit_state()
      this.empty_edit_state = this.initalize_edit_state()
    }
  },
  methods: {
    $p(selector) {
      const panel = this.$el?.closest('[data-panel]')
      return panel ? $(panel).find(selector) : $(selector)
    },
    parse_options(edit_config) {
      if (typeof edit_config !== "object") { return null }
      let edit_options = {}
      for (const option_idx in edit_config) {
        edit_options['val'] = null
        edit_options[edit_config[option_idx].name] = this.parse_options(edit_config[option_idx].options)
      }
      return edit_options
    },
    initalize_edit_state() {
      let edit_state = {}
      for (const edit of this.config.edits) {
        edit_state[edit.name] = this.parse_options(edit.annotation)
      }
      return edit_state
    },
    set_edit_state(edit_state) {
      console.info(edit_state)
      this.edit_state = edit_state
      this.force_update = !this.force_update
    },
    force_update_f() {
      this.force_update = !this.force_update
    },

    // ---------------- [HUMAN COMMENT] helpers ----------------
    comment_enabled(edit_config) {
      // Available for every category by default (behind a toggle).
      // A template can hide it for a category with `enable_comment: false`. Never shown in adjudication mode.
      return !!(edit_config && edit_config.enable_comment !== false && !this.config.adjudication)
    },
    comment_required(edit_config) {
      return this.comment_enabled(edit_config) && !!edit_config.comment_required
    },
    comment_dir() {
      // 'auto' lets the browser pick RTL/LTR from the typed text; a template can force 'rtl' or 'ltr'
      return this.config.comment_direction || 'auto'
    },
    comment_label() {
      return this.config.interface_text.annotation_editor.comment_label || 'Human comment'
    },
    comment_placeholder(edit_config) {
      const text = this.config.interface_text.annotation_editor
      if (this.comment_required(edit_config)) {
        return text.comment_placeholder_required || 'Type your comment (required)...'
      }
      return text.comment_placeholder || 'Type your comment (optional)...'
    },
    comment_key(category) {
      return `${category}-${this.annotating_edit_span_category_id}`
    },
    get_edit_comment(category) {
      const key = this.comment_key(category)
      if (Object.prototype.hasOwnProperty.call(this.comment_drafts, key)) {
        return this.comment_drafts[key]
      }
      if (!this.hits_data || !this.hits_data[this.current_hit - 1]) { return '' }
      const id = this.annotating_edit_span_category_id
      const edit = (this.hits_data[this.current_hit - 1].edits || []).find(
        (entry) => entry['category'] === category && entry['id'] === id
      )
      return (edit && edit[HUMAN_COMMENT_KEY]) || ''
    },
    set_edit_comment(category, val) {
      this.comment_drafts = { ...this.comment_drafts, [this.comment_key(category)]: val }
      this.force_update_f()
    },
    comment_toggle_label() {
      return this.config.interface_text.annotation_editor.comment_toggle_label || 'Add a comment'
    },
    // Add-edit panel: box is open if the user toggled it on (or the category requires a comment)
    is_add_comment_open(edit_config) {
      return this.comment_required(edit_config) || this.comment_toggle_add
    },
    toggle_add_comment() {
      this.comment_toggle_add = !this.comment_toggle_add
      if (!this.comment_toggle_add) { this.comment_text = '' }   // toggling off = no comment
    },
    // Edit panel: box starts open if this edit already has a saved comment
    is_edit_comment_open(category) {
      if (this.comment_required(this.getEditConfig(category))) { return true }
      const key = this.comment_key(category)
      if (Object.prototype.hasOwnProperty.call(this.comment_toggle_edit, key)) {
        return this.comment_toggle_edit[key]
      }
      return this.get_edit_comment(category).trim() !== ''
    },
    toggle_edit_comment(category) {
      const open = !this.is_edit_comment_open(category)
      this.comment_toggle_edit = { ...this.comment_toggle_edit, [this.comment_key(category)]: open }
      if (!open) { this.set_edit_comment(category, '') }   // toggling off removes the comment on Save
      this.force_update_f()
    },
    // ---------------- [CRITICALITY] helpers ----------------
    crit_levels() {
      return CRITICALITY_LEVELS
    },
    crit_enabled(edit_config) {
      // Available for every category behind a toggle; hide with `enable_criticality: false`. Never in adjudication.
      return !!(edit_config && edit_config.enable_criticality !== false && !this.config.adjudication)
    },
    crit_text(key, fallback) {
      const t = this.config.interface_text.annotation_editor
      return (t && t[key]) || fallback
    },
    crit_level_label(n) {
      if (n === 1) { return `1 – ${this.crit_text('criticality_min_label', 'Minor impact')}` }
      if (n === 5) { return `5 – ${this.crit_text('criticality_max_label', 'Critical (changes meaning)')}` }
      return String(n)
    },
    // Add panel
    toggle_add_crit() {
      this.crit_toggle_add = !this.crit_toggle_add
      if (!this.crit_toggle_add) { this.crit_value = null }
    },
    set_add_crit(n) {
      this.crit_value = n
    },
    // Edit panel
    get_edit_crit(category) {
      const key = this.comment_key(category)
      if (Object.prototype.hasOwnProperty.call(this.crit_drafts, key)) {
        return this.crit_drafts[key]
      }
      if (!this.hits_data || !this.hits_data[this.current_hit - 1]) { return null }
      const id = this.annotating_edit_span_category_id
      const edit = (this.hits_data[this.current_hit - 1].edits || []).find(
        (entry) => entry['category'] === category && entry['id'] === id
      )
      return (edit && Number.isInteger(edit[CRITICALITY_KEY])) ? edit[CRITICALITY_KEY] : null
    },
    set_edit_crit(category, n) {
      this.crit_drafts = { ...this.crit_drafts, [this.comment_key(category)]: n }
      this.force_update_f()
    },
    is_edit_crit_open(category) {
      const key = this.comment_key(category)
      if (Object.prototype.hasOwnProperty.call(this.crit_toggle_edit, key)) {
        return this.crit_toggle_edit[key]
      }
      return this.get_edit_crit(category) != null
    },
    toggle_edit_crit(category) {
      const open = !this.is_edit_crit_open(category)
      this.crit_toggle_edit = { ...this.crit_toggle_edit, [this.comment_key(category)]: open }
      if (!open) { this.set_edit_crit(category, null) }   // toggling off removes the rating on Save
      this.force_update_f()
    },
    apply_crit(edit, n) {
      if (Number.isInteger(n) && CRITICALITY_LEVELS.includes(n)) {
        edit[CRITICALITY_KEY] = n
      } else {
        delete edit[CRITICALITY_KEY]
      }
    },
    // ----------------------------------------------------------

    apply_comment(edit, text) {
      if (text != null && text.trim() !== '') {
        edit[HUMAN_COMMENT_KEY] = text
      } else {
        delete edit[HUMAN_COMMENT_KEY]
      }
    },
    // ----------------------------------------------------------

    cancel_click() {
      this.$p(".icon-default").removeClass("open")
      this.refresh_edit();
    },
    save_click() {
      let new_hits_data = _.cloneDeep(this.hits_data);

      this.$p(".icon-default").removeClass("open")
      this.set_editor_state(!this.editor_open)

      let selected_category = this.$p(`input[name=edit_cotegory_${this.panelId}]:checked`).val();
      const edits_data = new_hits_data[this.current_hit - 1].edits

      // Get highest key
      let max_key = 0;
      for (const edit of edits_data) {
        if (edit['category'] == selected_category && parseInt(edit['id']) > max_key) {
          max_key = parseInt(edit['id']);
        }
      }

      const config_category = this.config.edits.find((edit) => edit.name === selected_category)

      let new_span = {
        'category': selected_category,
        'id': max_key + 1,
        'annotation': null
      }

      if (config_category.type == undefined || config_category.type == 'single_span' || config_category.type == 'multi_span') {
        if (config_category['enable_input']) {
          let new_idx = this.selected_state.source_idx
          if (!(config_category['type'] == 'multi_span')) {
            new_idx = [new_idx]
          }
          new_span['input_idx'] = new_idx
        }
        if (config_category['enable_output']) {
          let new_idx = this.selected_state.target_idx
          if (!(config_category['type'] == 'multi_span')) {
            new_idx = [new_idx]
          }
          new_span['output_idx'] = new_idx
        }
      }

      if (config_category['type'] == 'composite') {
        // 1) Add the existing edits (only certian fields) to constituent_edis
        let constituent_edits = []
        for (let edit of this.selected_edits) {
          let composite_span = {
            id: edit.id,
            category: edit.category
          }
          if (edit.input_idx) { composite_span['input_idx'] = edit.input_idx }
          if (edit.output_idx) { composite_span['output_idx'] = edit.output_idx }
          constituent_edits.push(composite_span)
        }
        new_span['constituent_edits'] = constituent_edits

        // 2) Delete these edits
        for (let old_edit of constituent_edits) {
          new_hits_data[this.current_hit - 1].edits = new_hits_data[this.current_hit - 1].edits.filter(
            o => o.category !== old_edit.category || o.id !== old_edit.id
          );
        }
      }

      // [HUMAN COMMENT] attach typed comment (only if the category allows it and text was entered)
      if (this.comment_enabled(config_category)) {
        this.apply_comment(new_span, this.is_add_comment_open(config_category) ? this.comment_text : '')
      }

      // [CRITICALITY] attach rating (only if toggled on and a level was picked)
      if (this.crit_enabled(config_category)) {
        this.apply_crit(new_span, this.crit_toggle_add ? this.crit_value : null)
      }

      new_hits_data[this.current_hit - 1].edits.push(new_span)

      this.set_hits_data(new_hits_data)
      this.refresh_edit();
    },
    cancel_annotation_click(category, e) {
      const id = this.annotating_edit_span_category_id
      this.$p(".icon-default").removeClass("open")

      this.reset_annotation_colors(category, id)
      this.set_hits_data(_.cloneDeep(this.hits_data))
      this.refresh_edit();
    },
    save_annotation_click(category, e) {
      function removeNullElements(obj) {
        if (typeof obj !== 'object' || obj === null) {
          return obj;
        }

        if (Array.isArray(obj)) {
          return obj.map((item) => removeNullElements(item)).filter((item) => item !== null);
        }

        const newObj = {};
        let hasNonNullChild = false;

        for (const key in obj) {
          if (obj.hasOwnProperty(key)) {
            const value = removeNullElements(obj[key]);
            if (value !== null) {
              newObj[key] = value;
              hasNonNullChild = true;
            }
          }
        }
        return hasNonNullChild ? newObj : null;
      }

      let edit_id = this.annotating_edit_span_category_id

      // [HUMAN COMMENT] read the comment before the data is replaced
      const comment = this.is_edit_comment_open(category) ? this.get_edit_comment(category) : ''
      // [CRITICALITY] read the rating before the data is replaced
      const crit = this.is_edit_crit_open(category) ? this.get_edit_crit(category) : null

      let new_hits_data = _.cloneDeep(this.hits_data);
      let new_annotation = _.cloneDeep(this.edit_state[category])

      let annotating_span = new_hits_data[this.current_hit - 1]['edits'].find(function(entry) {
        return entry['category'] === category && entry['id'] === edit_id;
      });

      annotating_span.annotation = removeNullElements(new_annotation)

      // [HUMAN COMMENT] save, update, or delete (empty text removes the field)
      if (this.comment_enabled(this.getEditConfig(category))) {
        this.apply_comment(annotating_span, comment)
      }

      // [CRITICALITY] save, update, or delete the rating
      if (this.crit_enabled(this.getEditConfig(category))) {
        this.apply_crit(annotating_span, crit)
      }

      this.reset_annotation_colors(category, edit_id)

      this.set_hits_data(new_hits_data)
      this.refresh_edit();
    },
    reset_annotation_colors(category, id) {
      let annotating_span = this.hits_data[this.current_hit - 1]['edits'].find(function(entry) {
        return entry['category'] === category && entry['id'] === id;
      });

      let color_class, border_class;
      if (!annotating_span.annotation || annotating_span.annotation == null) {
        color_class = `txt-${category}-light`
        border_class = `border-${category}-light`
      } else {
        color_class = `txt-${category}`
        border_class = `border-${category}`
      }

      let spans = this.$p(`.${category}[data-id=${category}-${id}]`)
      let below_spans = this.$p(`.${category}_below[data-id=${category}-${id}]`)
      below_spans.addClass(color_class)
      spans.removeClass(`white bg-${category} bg-${category}-light`)
      spans.addClass(border_class)
      below_spans.removeClass(`white bg-${category} bg-${category}-light`)
    },
    getEditConfig(category) {
      return this.config['edits'].find(function(entry) {
        return entry['name'] === category;
      });
    },
    refresh_edit() {
      this.set_editor_state(false);

      let classList = this.config.edits.map(function(edit) {
        return `txt-${edit.name}`;
      }).join(' ');
      this.$p(".annotation-icon").removeClass(classList);

      for (let cat of classList) {
        this.$p('#source-sentence').removeClass(`select-color-${cat}`)
        this.$p('#target-sentence').removeClass(`select-color-${cat}`)
      }

      this.$p(`input[name=edit_cotegory_${this.panelId}]`).prop("checked", false);
      this.$p(".checkbox-tools").prop("checked", false);
      this.$p(".checkbox-tools-yes-no").prop("checked", false);
      this.$p('.question-textbox').val('');
      this.$p('.question-textarea').val('');
      this.$p('.quality-selection').slideUp(300);
      this.$p(".span-selection-div").hide(300);

      this.$p(".child-question").hide();

      // [HUMAN COMMENT] clear typed text
      this.comment_text = ''
      this.comment_drafts = {}
      this.comment_toggle_add = false
      this.comment_toggle_edit = {}

      // [CRITICALITY] clear rating state
      this.crit_value = null
      this.crit_toggle_add = false
      this.crit_drafts = {}
      this.crit_toggle_edit = {}

      this.edit_state = this.initalize_edit_state()
      this.refresh_interface_edit()
    },
    show_span_selection(e) {
      this.$p(`.span-selection-div`).hide();
      this.$p(`.span-selection-div[data-category=${e.target.value}]`).show();
      const edit_config = this.getEditConfig(e.target.value);

      this.refresh_interface_edit()

      let new_hit_box_config = {
        enable_select_source_sentence: false,
        enable_select_target_sentence: false,
        enable_multi_select_source_sentence: false,
        enable_multi_select_target_sentence: false,
      }

      if (edit_config['enable_input']) {
        new_hit_box_config.enable_select_source_sentence = true;
        if (edit_config['type'] == 'multi_span') {
          new_hit_box_config.enable_multi_select_source_sentence = true;
        }
      }
      if (edit_config['enable_output']) {
        new_hit_box_config.enable_select_target_sentence = true;
        if (edit_config['type'] == 'multi_span') {
          new_hit_box_config.enable_multi_select_target_sentence = true;
        }
      }

      this.set_hit_box_config(new_hit_box_config)

      this.set_span_text("", "source");
      this.set_span_text("", "target");
      this.set_span_indices("", "source");
      this.set_span_indices("", "target");
    },
    annotate_edit_disabled(item) {
      const force_update = this.force_update
      const category = item.name
      const edit_config = this.getEditConfig(category)

      if (!this.editor_open) { return true }
      if (!this.$p(`.quality-selection[data-category=${category}]`).is(':visible')) { return true }

      // [HUMAN COMMENT] block Save only when the template marks the comment as required
      if (this.comment_required(edit_config) && this.get_edit_comment(category).trim() === '') { return true }

      if (!edit_config || !edit_config.annotation) { return false }

      let filled_out = true

      for (let question of edit_config.annotation) {
        const q_object = this.$p(`#question_${category}_${question.name}`)
        if (q_object == undefined || q_object == {} || q_object.length == 0) { continue }
        const annotation = this.edit_state[category][question.name]

        // TODO: Improve annotation disabling. Currently it just checks if the root questions
        // are answered. I could implement this recursively by checking the "annotated" attribute
        // but this creates circular updating so we need a better solution.
        if (
          annotation != null &&
          (
            (annotation.val != null && annotation.val != '') ||
            (annotation.val == null && annotation != '' )
          )) {
          continue
        }

        if ($(q_object[0]).attr('annotated') != 'true' && (!question.hasOwnProperty('required') || question.required)) {
          filled_out = false
        }
      }
      return !filled_out
    }
  },
  computed: {
    add_edit_disabled() {
      if (!this.editor_open) { return true }
      const selected_state = this.selected_state;
      const selected_category = this.$p(`input[name=edit_cotegory_${this.panelId}]:checked`).val();
      const config_category = this.config.edits.find((edit) => edit.name === selected_category)
      if (selected_category == undefined || config_category == undefined) { return true }

      // [HUMAN COMMENT] block Save only when the template marks the comment as required
      if (this.comment_required(config_category) && this.comment_text.trim() === '') { return true }

      // TODO: Support multi-span edits

      let filled_out = false
      if (config_category.type == undefined || config_category.type == 'single_span' || config_category.type == 'multi_span') {
        const src = this.selected_state.source_span, tg = this.selected_state.target_span
        if (config_category['enable_input'] && config_category['enable_output']) {
          if (src != null && src != '' && tg != null && tg != '') {
            filled_out = true
          }
        } else if (config_category['enable_input']) {
          if (src != null && src != '') {
            filled_out = true
          }
        } else if (config_category['enable_output']) {
          if (tg != null && tg != '') {
            filled_out = true
          }
        } else {
          filled_out = true
        }
      }
      if (config_category['type'] == 'composite') {
        if (this.selected_edits.length > 0) {
          filled_out = true
        }
      }
      return !filled_out
    }
  }
}
</script>

<template>
  <div class="quality-selection-divs">
    <div class="quality-selection w-100" id="add_an_edit">
      <div id="dropdown-button-container">
        <div class="over-hide z-bigger mt2 editor-container">
          <p class="f3 annotation-label ttu mv1">{{ config.interface_text.annotation_editor.add_edit_header }} <i class="fa-solid fa-plus"></i></p>
          <div class="row">
            <p class="vipr-question-label">{{ config.interface_text.annotation_editor.select_edit_header }}</p>
            <div class="vipr-question-options vipr-edit-categories" role="radiogroup" :aria-label="config.interface_text.annotation_editor.select_edit_header">
              <div v-for="item in config.edits" :key="item.name" class="vipr-choice">
                <input @click="show_span_selection" class="checkbox-tools-edit-category checkbox-tools" type="radio" :name="'edit_cotegory_' + panelId"
                  :id="`edit_cotegory-${item.name}-${panelId}`" :value="item.name">
                <label :class="`txt-${item.name}`" :for="`edit_cotegory-${item.name}-${panelId}`">
                  <i :class="`fa-solid ${item.icon}`" aria-hidden="true"></i>
                  {{ item.label }}
                </label>
              </div>
            </div>

            <div v-for="item in config.edits" :key="item.id" class="span-selection-div" :data-category="item.name">
              <div v-if="item.enable_input">
                <p class="mt0 mb2 b tracked-light">{{ config.interface_text.annotation_editor.select_instructions }} <i>{{ config.interface_text.typology.source_label }}</i>.</p>
                <p class="tracked-light lh-paras-2">{{ config.interface_text.annotation_editor.selected_label }} {{ config.interface_text.typology.span_unit_name }}: <span v-html="selected_state.source_span"></span></p>
              </div>
              <div v-if="item.enable_output">
                <div class="span-selection-div" :data-category="item.name">
                  <p class="mt0 mb2 b tracked-light">{{ config.interface_text.annotation_editor.select_instructions }} <i>{{ config.interface_text.typology.target_label }}</i>.</p>
                  <p class="tracked-light lh-paras-2">{{ config.interface_text.annotation_editor.selected_label }} {{ config.interface_text.typology.span_unit_name }}: <span v-html="selected_state.target_span"></span></p>
                </div>
              </div>
              <div v-if="item.type == 'composite'">
                <div class="span-selection-div" :data-category="item.name">
                  <!-- <p class="mt0 mb2 b tracked-light">Click a split sign <i class="fa-solid fa-grip-lines-vertical fa-lg txt-split"></i> : <span class="txt-split">{{selected_state.split}}</span></p> -->
                  <p class="mt0 mb2 b tracked-light">{{ config.interface_text.annotation_editor.composite_seletion_instructions }} {{ item.name }}.</p>
                  <p class="tracked-light lh-paras-2">{{ config.interface_text.annotation_editor.selected_label }} {{ config.interface_text.typology.edits_unit_name }}: <span v-html="selected_edits_html"></span></p>
                </div>
              </div>

              <!-- [HUMAN COMMENT] typed comment while adding an edit -->
              <div v-if="comment_enabled(item)" class="vipr-human-comment-wrap">
                <button v-if="!comment_required(item)" type="button" class="vipr-comment-toggle"
                  role="switch" :aria-checked="is_add_comment_open(item) ? 'true' : 'false'"
                  :aria-controls="`human-comment-add-${item.name}-${panelId}`"
                  @click="toggle_add_comment()">
                  <span class="vipr-comment-toggle-track" aria-hidden="true"><span class="vipr-comment-toggle-thumb"></span></span>
                  {{ comment_toggle_label() }}
                </button>
                <template v-if="is_add_comment_open(item)">
                <label class="vipr-question-label" :for="`human-comment-add-${item.name}-${panelId}`">{{ comment_label() }}</label>
                <textarea class="vipr-human-comment" :id="`human-comment-add-${item.name}-${panelId}`"
                  :dir="comment_dir()" :placeholder="comment_placeholder(item)"
                  :aria-required="comment_required(item) ? 'true' : 'false'"
                  v-model="comment_text"></textarea>
                </template>
              </div>
              <!-- [CRITICALITY] 1–5 impact rating while adding an edit -->
              <div v-if="crit_enabled(item)" class="vipr-crit-wrap">
                <button type="button" class="vipr-comment-toggle"
                  role="switch" :aria-checked="crit_toggle_add ? 'true' : 'false'"
                  :aria-controls="`crit-add-${item.name}-${panelId}`"
                  @click="toggle_add_crit()">
                  <span class="vipr-comment-toggle-track" aria-hidden="true"><span class="vipr-comment-toggle-thumb"></span></span>
                  {{ crit_text('criticality_toggle_label', 'Rate how critical this change is') }}
                </button>
                <fieldset v-if="crit_toggle_add" class="vipr-crit-scale" :id="`crit-add-${item.name}-${panelId}`">
                  <legend class="vipr-question-label">{{ crit_text('criticality_label', 'Criticality') }}</legend>
                  <div class="vipr-crit-options">
                    <span v-for="n in crit_levels()" :key="n" class="vipr-crit-choice">
                      <input type="radio" class="vipr-crit-input" :name="`crit-add-${item.name}-${panelId}`"
                        :id="`crit-add-${item.name}-${n}-${panelId}`" :value="n"
                        :checked="crit_value === n" @change="set_add_crit(n)">
                      <label :class="`vipr-crit-label vipr-crit-${n}`" :for="`crit-add-${item.name}-${n}-${panelId}`">{{ crit_level_label(n) }}</label>
                    </span>
                  </div>
                </fieldset>
              </div>
            </div>
          </div>
        </div>
        <div class="buttons vipr-editor-actions">
          <button @click="cancel_click" class="cancel-button b quality_button bw0 ba mr2 br-pill-ns grow" type="button">{{ config.interface_text.buttons.cancel_label }} <i class="fa-solid fa-close"></i></button>
          <button @click="save_click" :class="{'o-40': add_edit_disabled, 'grow': !add_edit_disabled}" :disabled="add_edit_disabled"
            class="confirm-button b quality_button bw0 ba ml2 br-pill-ns" type="button">{{ config.interface_text.buttons.save_label }} <i class="fa-solid fa-check"></i></button>
        </div>
      </div>
    </div>

    <div v-for="item in config.edits" :key="item.id">
      <div class="quality-selection w-100" :id="`${item.name}_edit_annotation`" :data-category="item.name">
        <div id="dropdown-button-container">
          <div class="over-hide z-bigger editor-container">
            <p class="f3 annotation-label ttu mv1">{{ config.interface_text.annotation_editor.add_edit_header }} <i class="fa-solid fa-pencil"></i></p>
            <div class="vipr-edit-summary">
              <p class="vipr-edit-kind">{{ item.label }}</p>
              <div v-if="item.enable_input && annotating_edit_span.source" class="vipr-edit-excerpt">
                <span class="vipr-excerpt-label">{{ config.interface_text.typology.source_label }}</span>
                <span v-html="annotating_edit_span.source"></span>
              </div>
              <div v-if="item.enable_output && annotating_edit_span.target" class="vipr-edit-excerpt">
                <span class="vipr-excerpt-label">{{ config.interface_text.typology.target_label }}</span>
                <span v-html="annotating_edit_span.target"></span>
              </div>
              <div v-if="item.type == 'composite'" class="vipr-edit-excerpt" v-html="annotating_edit_span.composite"></div>
            </div>

            <div class="row">
              <div v-for="question in item.annotation" :key="question.id">
                <Question :edit_state="edit_state" :empty_question_state="empty_edit_state[item.name][question.name]" :question_state="edit_state[item.name][question.name]" :question="question" :edit_type="item" :set_edit_state="set_edit_state"
                  :config="config" :panelId="panelId" :parent_show_next_question="null" isRoot=true :ref="`${item.name}_${question.name}`" :force_update="force_update_f" />
              </div>

              <!-- [HUMAN COMMENT] typed comment while annotating / editing an existing edit (pre-filled) -->
              <div v-if="comment_enabled(item)" class="vipr-human-comment-wrap">
                <button v-if="!comment_required(item)" type="button" class="vipr-comment-toggle"
                  role="switch" :aria-checked="is_edit_comment_open(item.name) ? 'true' : 'false'"
                  :aria-controls="`human-comment-edit-${item.name}-${panelId}`"
                  @click="toggle_edit_comment(item.name)">
                  <span class="vipr-comment-toggle-track" aria-hidden="true"><span class="vipr-comment-toggle-thumb"></span></span>
                  {{ comment_toggle_label() }}
                </button>
                <template v-if="is_edit_comment_open(item.name)">
                <label class="vipr-question-label" :for="`human-comment-edit-${item.name}-${panelId}`">{{ comment_label() }}</label>
                <textarea class="vipr-human-comment" :id="`human-comment-edit-${item.name}-${panelId}`"
                  :dir="comment_dir()" :placeholder="comment_placeholder(item)"
                  :aria-required="comment_required(item) ? 'true' : 'false'"
                  :value="get_edit_comment(item.name)"
                  @input="set_edit_comment(item.name, $event.target.value)"></textarea>
                </template>
              </div>
              <!-- [CRITICALITY] 1–5 impact rating while editing (pre-selected) -->
              <div v-if="crit_enabled(item)" class="vipr-crit-wrap">
                <button type="button" class="vipr-comment-toggle"
                  role="switch" :aria-checked="is_edit_crit_open(item.name) ? 'true' : 'false'"
                  :aria-controls="`crit-edit-${item.name}-${panelId}`"
                  @click="toggle_edit_crit(item.name)">
                  <span class="vipr-comment-toggle-track" aria-hidden="true"><span class="vipr-comment-toggle-thumb"></span></span>
                  {{ crit_text('criticality_toggle_label', 'Rate how critical this change is') }}
                </button>
                <fieldset v-if="is_edit_crit_open(item.name)" class="vipr-crit-scale" :id="`crit-edit-${item.name}-${panelId}`">
                  <legend class="vipr-question-label">{{ crit_text('criticality_label', 'Criticality') }}</legend>
                  <div class="vipr-crit-options">
                    <span v-for="n in crit_levels()" :key="n" class="vipr-crit-choice">
                      <input type="radio" class="vipr-crit-input" :name="`crit-edit-${item.name}-${panelId}`"
                        :id="`crit-edit-${item.name}-${n}-${panelId}`" :value="n"
                        :checked="get_edit_crit(item.name) === n" @change="set_edit_crit(item.name, n)">
                      <label :class="`vipr-crit-label vipr-crit-${n}`" :for="`crit-edit-${item.name}-${n}-${panelId}`">{{ crit_level_label(n) }}</label>
                    </span>
                  </div>
                </fieldset>
              </div>
            </div>
          </div>
          <div class="buttons vipr-editor-actions">
            <button @click="cancel_annotation_click(item.name, $e)" class="cancel-button b quality_button bw0 ba mr2 br-pill-ns grow" type="button">{{ config.interface_text.buttons.cancel_label }} <i class="fa-solid fa-close"></i></button>
            <button @click="save_annotation_click(item.name, $e)" class="confirm-button b quality_button bw0 ba ml2 br-pill-ns"
              :class="{'o-40': annotate_edit_disabled(item), 'grow': !annotate_edit_disabled(item)}" :disabled="annotate_edit_disabled(item)">{{ config.interface_text.buttons.save_label }} <i class="fa-solid fa-check"></i></button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style>
  /* [HUMAN COMMENT] text box styling */
  .vipr-human-comment-wrap {
    margin-top: 0.75rem;
    width: 100%;
  }
  .vipr-human-comment {
    display: block;
    width: 100%;
    min-height: 5rem;
    box-sizing: border-box;
    padding: 0.6rem 0.75rem;
    border: 1px solid rgba(127, 127, 127, 0.45);
    border-radius: 8px;
    background: transparent;
    color: inherit;
    font: inherit;
    line-height: 1.5;
    resize: vertical;
    /* RTL support: each line takes its direction from its own text (Arabic, Hebrew, etc.) */
    unicode-bidi: plaintext;
    text-align: start;
  }
  /* [HUMAN COMMENT] toggle switch */
  .vipr-comment-toggle {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    margin-bottom: 0.5rem;
    padding: 0.25rem 0;
    border: 0;
    background: transparent;
    color: inherit;
    font: inherit;
    cursor: pointer;
  }
  .vipr-comment-toggle-track {
    position: relative;
    width: 2.25rem;
    height: 1.25rem;
    border-radius: 999px;
    background: rgba(127, 127, 127, 0.45);
    transition: background 0.2s;
    flex-shrink: 0;
  }
  .vipr-comment-toggle-thumb {
    position: absolute;
    top: 0.15rem;
    inset-inline-start: 0.15rem;
    width: 0.95rem;
    height: 0.95rem;
    border-radius: 50%;
    background: #fff;
    transition: inset-inline-start 0.2s;
  }
  .vipr-comment-toggle[aria-checked="true"] .vipr-comment-toggle-track { background: #5b5fc7; }
  .vipr-comment-toggle[aria-checked="true"] .vipr-comment-toggle-thumb { inset-inline-start: 1.15rem; }
  .vipr-comment-toggle:focus-visible {
    outline: 2px solid #5b5fc7;
    outline-offset: 2px;
    border-radius: 4px;
  }
  /* [CRITICALITY] 1–5 scale */
  .vipr-crit-wrap { margin-top: 0.75rem; width: 100%; }
  .vipr-crit-scale { border: 0; margin: 0; padding: 0; min-width: 0; }
  .vipr-crit-options { display: flex; flex-wrap: wrap; gap: 0.4rem; }
  .vipr-crit-choice { position: relative; }
  .vipr-crit-input {
    position: absolute; opacity: 0; width: 1px; height: 1px; /* visually hidden, still keyboard/screen-reader accessible */
  }
  .vipr-crit-label {
    display: inline-block;
    padding: 0.3rem 0.75rem;
    border: 2px solid rgba(127, 127, 127, 0.45);
    border-radius: 999px;
    cursor: pointer;
    user-select: none;
  }
  .vipr-crit-input:checked + .vipr-crit-label { color: #fff; border-color: transparent; }
  .vipr-crit-input:checked + .vipr-crit-1 { background: #f4a6a6; color: #222; }
  .vipr-crit-input:checked + .vipr-crit-2 { background: #ec7c7c; color: #222; }
  .vipr-crit-input:checked + .vipr-crit-3 { background: #dd4f4f; }
  .vipr-crit-input:checked + .vipr-crit-4 { background: #b92b2b; }
  .vipr-crit-input:checked + .vipr-crit-5 { background: #7f1414; }
  .vipr-crit-input:focus-visible + .vipr-crit-label { outline: 2px solid #5b5fc7; outline-offset: 2px; }
  .vipr-human-comment:focus {
    outline: 2px solid #5b5fc7;
    outline-offset: 1px;
  }
</style>
