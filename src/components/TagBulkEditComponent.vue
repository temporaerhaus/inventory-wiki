<template>
  <blockquote v-if="error">{{ error }}</blockquote>
  <div class="invwiki-tags-bulk-edit" v-if="loaded">
    <button
      type="button"
      class="invwiki-tags-bulk-button"
      @click="isOpen = !isOpen"
      :aria-expanded="isOpen"
    >
      <div v-if="actionsList.length" class="invwiki-tag-list">
        <span
          v-for="tag in actionsList"
          class="tag"
          :class="`invwiki-selected-${tag.action}`"
        >
          <mdi-icon
            :icon="
              tag.action === 'add' ? 'tag-plus-outline' : 'tag-minus-outline'
            "
            left
            :title="`Schlagwort wird ${tag.action === 'add' ? 'hinzugefügt' : 'entfernt'}`"
          />
          {{ tag.value }}
        </span>
      </div>
      <em v-else>Keine Schlagwörter bearbeitet</em>
      <mdi-icon :icon="isOpen ? 'menu-up' : 'menu-down'" right />
    </button>
    <div class="invwiki-tags-bulk-menu" v-if="isOpen">
      <span v-for="tag in allTags" class="tag">
        <label
          :for="`input-unset-${tag}-${nonce}`"
          class="invwiki-tags-bulk-unset"
          :class="{
            resettable: actions[tag] && actions[tag] !== 'unset',
          }"
        >
          <mdi-icon
            :icon="
              actions[tag] && actions[tag] !== 'unset'
                ? 'undo-variant'
                : 'equal'
            "
            :title="
              actions[tag] && actions[tag] !== 'unset'
                ? 'Zurücksetzen'
                : 'Bleibt unverändert'
            "
            left
          />
          {{ tag }}
          <input
            type="radio"
            :name="`${tag}-${nonce}`"
            :id="`input-unset-${tag}-${nonce}`"
            value="unset"
            v-model="actions[tag]"
            @change="() => (actions = { ...actions })"
          />
        </label>
        <label
          :for="`input-remove-${tag}-${nonce}`"
          :class="{
            'invwiki-selected-remove': actions[tag] === 'remove',
          }"
        >
          <mdi-icon icon="minus" title="Schlagwort entfernen" />
          <input
            type="radio"
            :name="`${tag}-${nonce}`"
            :id="`input-remove-${tag}-${nonce}`"
            value="remove"
            v-model="actions[tag]"
            @change="() => (actions = { ...actions })"
          />
        </label>
        <label
          :for="`input-add-${tag}-${nonce}`"
          :class="{ 'invwiki-selected-add': actions[tag] === 'add' }"
        >
          <mdi-icon icon="plus" title="Schlagwort hinzufügen" />
          <input
            type="radio"
            :name="`${tag}-${nonce}`"
            :id="`input-add-${tag}-${nonce}`"
            value="add"
            v-model="actions[tag]"
            @change="() => (actions = { ...actions })"
          />
        </label>
      </span>
    </div>
  </div>
</template>

<script>
import { fetchTags, generateNonceStr } from "@/utils/api";
import MdiIcon from "./MdiIcon.vue";

export default {
  props: {
    modelValue: Object,
  },

  components: { MdiIcon },

  emits: ["update:modelValue"],

  data: () => ({
    loaded: false,
    error: "",
    allTags: [],
    isOpen: false,
    nonce: generateNonceStr(),
  }),

  mounted() {
    document.addEventListener("click", this.handleClickOutside);
    this.load();
  },

  unmounted() {
    document.removeEventListener("click", this.handleClickOutside);
  },

  computed: {
    actions: {
      get() {
        if (!this.modelValue) return {};
        return Object.fromEntries(
          this.modelValue.add
            .map((tag) => [tag, "add"])
            .concat(this.modelValue.remove.map((tag) => [tag, "remove"])),
        );
      },
      set(values) {
        const tagsToAdd = this.allTags.filter((tag) => values[tag] === "add");
        const tagsToRemove = this.allTags.filter(
          (tag) => values[tag] === "remove",
        );
        const actions = { add: tagsToAdd, remove: tagsToRemove };
        this.$emit("update:modelValue", actions);
      },
    },

    actionsList() {
      return this.allTags
        .filter((tag) => this.actions[tag] && this.actions[tag] !== "unset")
        .map((tag) => ({ value: tag, action: this.actions[tag] }));
    },
  },

  methods: {
    async load() {
      this.loaded = false;
      this.isOpen = false;

      try {
        this.allTags = await fetchTags();
        this.loaded = true;
      } catch (e) {
        this.error = `Fehler beim Laden. ${e.message}`;
      }
    },

    handleClickOutside(event) {
      if (!this.$el.contains(event.target)) {
        this.isOpen = false;
      }
    },
  },
};
</script>
