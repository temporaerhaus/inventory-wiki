<template>
  <!-- opened from SelectionMenuComponent -->
  <x-dialog :title="`${selected.length} ${selected.length > 1 ? 'Gegenstände' : 'Gegenstand'} bearbeiten`" icon="square-edit-outline" ref="dialog" :loading="loading" :progress="progress">
    <div>
      <blockquote>
        Nur angehakte Felder werden geändert, alle anderen behalten bei jedem Gegenstand ihren bisherigen Wert.
        Ein angehaktes, leeres Feld wird bei allen Gegenständen geleert.
        Ausnahme: Für jedes Schlagwort kann einzeln ausgewählt werden, ob es bei allen Gegenständen hinzugefügt oder entfernt werden soll.
      </blockquote>

      <template v-for="field in fields" :key="field.key">
        <label :for="`${uid}-${field.key}-apply`" class="invwiki-bulk-apply">
          <input v-if="field.key !== 'category'" type="checkbox" :id="`${uid}-${field.key}-apply`" v-model="apply[field.key]" />
          <mdi-icon :icon="field.icon" left :title="field.label" />
          {{ field.label }}
        </label>
        <tag-bulk-edit-component v-if="field.key === 'category'" v-model="values[field.key]" @update:modelValue="(value) => apply[field.key] = value.add.length + value.remove.length > 0"/>
        <textarea v-else-if="field.type === 'textarea'" v-model="values[field.key]" @input="apply[field.key] = true" autocomplete="off"></textarea>
        <label v-else-if="field.type === 'checkbox'" :for="`${uid}-${field.key}`" class="invwiki-bulk-value">
          <input type="checkbox" :id="`${uid}-${field.key}`" v-model="values[field.key]" @change="apply[field.key] = true" />
          {{ field.hint }}
        </label>
        <input v-else :type="field.type" v-model="values[field.key]" @input="apply[field.key] = true" autocomplete="off" />
      </template>
    </div>

    <template #footer>
      <button @click="save()" :disabled="loading || !changedKeys.length">
        <mdi-icon icon="content-save-outline" left title="Speichern" />
        {{ changedKeys.length ? `${changedKeys.length} ${changedKeys.length > 1 ? 'Felder' : 'Feld'} bei ${selected.length} ${selected.length > 1 ? 'Gegenständen' : 'Gegenstand'} speichern` : 'Speichern' }}
      </button>
    </template>
  </x-dialog>
</template>

<script>
import { generateNonceStr, progressText, settleWithProgress, writeItem } from '@/utils/api.js';
import TagBulkEditComponent from './TagBulkEditComponent.vue';

const FIELDS = [
  { key: 'description', label: 'Kurzbeschreibung', icon: 'clipboard-text-outline', type: 'textarea', initialValue: '' },
  { key: 'category', label: 'Schlagwort', icon: 'tag-outline', initialValue: {add: [], remove: []} },
  { key: 'origin', label: 'Ursprung', icon: 'basket-unfill', type: 'text', initialValue: '' },
  { key: 'owner', label: 'Eigentümer*in', icon: 'account-question-outline', type: 'text', initialValue: '' },
  { key: 'date', label: 'Anschaffungsdatum', icon: 'calendar', type: 'date', initialValue: '' },
  { key: 'invoice', label: 'Rechnung', icon: 'file-document-outline', type: 'text', initialValue: '' },
  { key: 'small', label: 'Kleines Label', icon: 'image-size-select-small', type: 'checkbox', initialValue: false, hint: 'Kleines Label verwenden' },
  { key: 'container', label: 'Behälter', icon: 'package-variant', type: 'checkbox', initialValue: false, hint: 'Kann andere Gegenstände beherbergen' },
];

export default {
  props: {
    // paths of the selected item pages
    selected: Array
  },

  components: {
    TagBulkEditComponent,
  },

  data: () => ({
    uid: `invwiki-bulk-${generateNonceStr()}`,
    fields: FIELDS,
    loading: false,
    // how far saving is, below the loading indicator
    progress: '',
    apply: {},
    values: {}
  }),

  computed: {
    changedKeys() {
      return this.fields.map(e => e.key).filter(key => this.apply[key]);
    }
  },

  methods: {
    open() {
      this.apply = {};
      this.values = Object.fromEntries(this.fields.map(e => [e.key, e.initialValue]));
      this.$refs.dialog.show();
    },

    async save() {
      if (this.loading || !this.changedKeys.length) {
        return;
      }

      // writeItem keeps every field that is not part of the entry
      const entryKeys = this.changedKeys.filter((key) => key !== "category")
      const entry = Object.fromEntries(entryKeys.map(key => [key, this.values[key]]));
      const summary = `bulk edit (${this.changedKeys.join(', ')})`;
      // Bulk-editing tags (the "category" field) works different than the other fields, because individual list entries are added or removed
      const replacer = this.changedKeys.includes("category") ? (yaml) => {
        const oldTags = (yaml?.category ?? "")
          .trim()
          .split(/,\x20?/)
          .filter(Boolean);
        const tagsToAdd = this.values.category.add;
        const tagsToRemove = this.values.category.remove;
        const addedTags = tagsToAdd.filter((tag) => !oldTags.includes(tag));
        const editedTags = [...oldTags, ...addedTags]
          .filter((tag) => !tagsToRemove.includes(tag));
          
        yaml.category = editedTags.join(", ");
        return yaml;
      } : undefined;

      this.loading = true;
      try {
        const results = await settleWithProgress(
          this.selected.map(path => () => writeItem(path, entry, { summary, replacer })),
          (...counts) => this.progress = progressText(...counts)
        );
        const failed = results
          .map((result, i) => [this.selected[i], result])
          .filter(([, result]) => result.status === 'rejected');

        // refresh cache by loading all items
        this.progress = this.progress.replace(/ …$/, ', lade neu …');
        await Promise.all(this.selected.map(e => fetch(e)));

        if (failed.length) {
          alert(`Fehler bei ${failed.length} von ${this.selected.length}:\n${failed.map(([path, result]) => `${path.split('/').pop().toUpperCase()}: ${result.reason?.message}`).join('\n')}`);
        } else {
          alert(`${this.selected.length} ${this.selected.length > 1 ? 'Gegenstände' : 'Gegenstand'} aktualisiert`);
          this.$refs.dialog.close();
        }
      } finally {
        this.loading = false;
        this.progress = '';
      }
    }
  }
}
</script>
