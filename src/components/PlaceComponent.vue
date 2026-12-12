<template>
  <div class="invwiki invwiki-main">
    <div>
      <b>📦 Beinhaltete Gegenstände:</b>
      <button
        v-if="Object.values(containedItems || {}).some((e) => e.container)"
        :class="`invwiki-expand-all ${loading ? 'loading' : ''}`"
        title="Alle ausklappen"
        @click="expand(null, null, true)"
        :disabled="loading"
      ></button>
      <button v-else-if="loading && Object.values(containedItems || {}).length == 0" :class="`invwiki-expand-all loading`" disabled></button>
      <small v-if="selectedPaths.length > 0">&emsp;(Auswahl: {{ selectedPaths.length }} von {{ visibleIds.length }})</small>
      <label v-if="visibleIds.length > 0" class="invwiki-select-all">
        <input type="checkbox" :checked="allSelected" :indeterminate.prop="!allSelected && selectedPaths.length > 0" @change="toggleAll($event.target.checked)" />
        Alle angezeigten auswählen
      </label>
      <ContainedItemsList :containedItems="containedItems" v-model="selected" @expand="expand($event.id, $event.item, false)" :loading="loading" />
      <div v-if="selectedPaths.length > 0" class="invwiki-selection-actions">
        <selection-menu-component :selected="selectedPaths" @print="printSelected()" />
      </div>
      <!-- scans items into this container, one after another -->
      <div class="invwiki-add-contained">
        <scan-component direct :container="slug" :container-title="slug" />
      </div>
    </div>

    <div class="invwiki item-card">
      <span title="Kann andere Gegenstände beherbergen" style="float: right; margin-right: 1em">🗺️</span>
      <contents-list-component :inventory-id="slug" :title="slug" />
    </div>
  </div>
  <hr />
</template>

// Stripped down copy of ItemComponent.
// TODO: Refactor location resolution and ContainedItemsList to include select, expand features
// -> would reduce code duplication of ItemComponent
<script>
import { fetchInventoryItem, PREFIX, searchItems } from "@/utils/api";
import ContentsListComponent from "./ContentsListComponent.vue";
import LabelComponent from "./LabelComponent.vue";
import ScanComponent from "./ScanComponent.vue";
import ContainedItemsList from "./ContainedItemsList.vue";
import SelectionMenuComponent from "./SelectionMenuComponent.vue";

const samePlace = (a, b) =>
  String(a || "")
    .trim()
    .toUpperCase() ===
  String(b || "")
    .trim()
    .toUpperCase();

export default {
  components: {
    ContainedItemsList,
    ContentsListComponent,
    LabelComponent,
    ScanComponent,
    SelectionMenuComponent,
  },

  props: {
    slug: String,
  },

  data: () => ({
    selected: {},
    loading: false,
    containedItems: [],
  }),

  async mounted() {
    document.querySelectorAll("h2#howto_inventarisierung, div.level2").forEach((elem) => (elem.hidden = true));
    document.querySelector("h1#haus_inventar").textContent = `Raum: ${this.slug}`;
    this.loading = true;
    this.containedItems = [];

    Promise.all(
      (await searchItems(`"location: ${this.slug}"`)).map(async (id) => [
        id,
        {
          ...(await fetchInventoryItem(id)),
          expanded: false,
          depth: 0,
        },
      ]),
    ).then((res) => {
      this.containedItems = Object.fromEntries(res);
      this.loading = false;
    });
  },

  methods: {
    // the item a location refers to, and where that item is in turn
    async resolveLocation(key) {
      const location = this[key]?.location;
      if (!location) {
        return;
      }

      const item = await fetchInventoryItem(String(location)).catch(() => null);
      this[`${key}Location`] = item;
      if (item) {
        this[`${key}Chain`] = await this.locationChain(item, [this.inventoryId, location]);
      }
    },

    // where a location item is right now, and where that place is, and so on
    async locationChain(item, seen) {
      const chain = [];
      let current = item;
      while (current && chain.length < MAX_CHAIN) {
        const next = String(current.temporary?.location || current.nominal?.location || "").trim();
        if (!next || seen.some((e) => samePlace(e, next))) {
          break;
        }
        seen.push(next);

        current = await fetchInventoryItem(next).catch(() => null);
        chain.push({ id: next, title: current?.title || "" });
      }

      return chain;
    },

    samePlace,

    toggleAll(value) {
      for (const id of this.visibleIds) {
        this.selected[id] = value;
      }
    },

    async expand(parentId = null, parent = null, recursive = true) {
      if (!recursive) {
        this.loading = true;
      }

      if (parentId === null || parent === null) {
        this.loading = true;
        try {
          await Promise.all(Object.entries(this.containedItems || {}).map(([id, e]) => this.expand(id, e, recursive)));
        } catch (e) {
          console.log(e);
        } finally {
          this.loading = false;
        }
      }

      // do not go deeper than 10 layers, to deal with potential circular links
      if (parent?.container && !parent?.children && (parent?.depth || 0) < 10) {
        parent.expanded = true;
        parent.children = Object.fromEntries(
          await Promise.all(
            (await searchItems(`location: ${parentId}`)).map(async (id) => [
              id,
              {
                ...(await fetchInventoryItem(id)),
                expanded: true,
                depth: (parent.depth || 0) + 1,
              },
            ]),
          ),
        );

        if (this.recursive) {
          await Promise.all(Object.entries(parent.children || {}).map(([id, e]) => this.expand(id, e, recursive)));
        }
      } else if (parent?.container && parent?.children && !parent?.expanded) {
        parent.expanded = true;
      }

      if (!recursive) {
        this.loading = false;
      }
    },
  },

  computed: {
    // ids of contained items as shown in the list, including expanded sub items
    visibleIds() {
      const collect = (items) => Object.entries(items || {}).flatMap(([id, item]) => [id, ...(item.container && item.expanded ? collect(item.children) : [])]);
      return collect(this.containedItems);
    },

    allSelected() {
      return this.visibleIds.length > 0 && this.visibleIds.every((id) => this.selected[id]);
    },

    selectedPaths() {
      return Object.entries(this.selected)
        .filter(([, value]) => value)
        .map(([id]) => `/${PREFIX}/${id}`);
    },
  },
};
</script>
