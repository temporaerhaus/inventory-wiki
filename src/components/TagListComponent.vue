<template>
  <div class="invwiki-tag-list">
    <blockquote v-if="error">{{ error }}</blockquote>
    <label
      v-if="editable && loaded"
      v-for="tag in allTags"
      :for="`input-tag-${tag}-${nonce}`"
    >
      <span class="tag">
        <input
          type="checkbox"
          :id="`input-tag-${tag}-${nonce}`"
          :value="tag"
          v-model="selectedTags"
        />
        {{ tag }}
      </span>
    </label>
    <span v-else class="tag" v-for="tag in selectedTags">
      {{ tag }}
    </span>
  </div>
  <template v-if="editable && noncanonicalTags.length">
    <label>
      <mdi-icon icon="tag-hidden" left title="Unbekannte Schlagwörter" />
      Unbekannte Schlagwörter
    </label>
    <div class="invwiki-tag-list">
      <label v-for="tag in noncanonicalTags" :for="`input-tag-${tag}-${nonce}`">
        <span class="tag">
          <input
            type="checkbox"
            :id="`input-tag-${tag}-${nonce}`"
            :value="tag"
            v-model="selectedTags"
          />
          {{ tag }}
        </span>
      </label>
    </div>
    <blockquote>
      Wird bei einem unbekannten Schlagwort das Häkchen entfernt und der
      Gegenstand gespeichert, kann das Schlagwort nicht wieder hinzugefügt
      werden. Um ein Schlagwort bekannt zu machen, muss es zu dieser Liste
      hinzugefügt werden:
      <a :href="`/${PREFIX}/tags`" target="_blank">Liste der Schlagwörter</a>
      (öffnet in neuem Tab).
    </blockquote>
  </template>
</template>

<script>
import { fetchTags, generateNonceStr, PREFIX } from "@/utils/api";
import MdiIcon from "./MdiIcon.vue";

export default {
  props: {
    editable: Boolean,
    bulkEditable: Boolean,
    modelValue: String || Array,
  },

  components: {
    MdiIcon,
  },

  emits: ["update:modelValue"],

  data: () => ({
    PREFIX,
    loaded: false,
    error: "",
    allTags: [],
    nonce: generateNonceStr(),
  }),

  mounted() {
    this.load();
  },

  computed: {
    selectedTags: {
      get() {
        if (!this.modelValue) return this.bulkEditable ? {} : [];
        return this.modelValue
          .trim()
          .split(/,\x20?/)
          .filter(Boolean);
      },
      set(value) {
        const tagsString = value
          .map((tag) => tag.trim().replaceAll(",", ""))
          .join(", ");
        this.$emit("update:modelValue", tagsString);
      },
    },
    noncanonicalTags() {
      return this.selectedTags.filter(
        (tag) => !this.allTags.some((value) => value === tag),
      );
    },
  },

  methods: {
    async load() {
      this.loaded = false;

      if (!this.editable) return;
      try {
        this.allTags = await fetchTags();
        this.loaded = true;
      } catch (e) {
        this.error = `Fehler beim Laden. ${e.message}`;
      }
    },
  },
};
</script>
