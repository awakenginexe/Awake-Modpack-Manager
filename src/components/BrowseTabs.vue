<script setup lang="ts">
import { t, type MessageKey } from '../i18n';
import { browseKind, type BrowseKind } from '../state/nav';

/** Mods, resource packs and shaders are separate screens; App swaps them on browseKind. */
const tabs: { id: BrowseKind; label: MessageKey }[] = [
  { id: 'mod', label: 'navMods' }, { id: 'resourcepack', label: 'browseResourcepacks' }, { id: 'shader', label: 'browseShaders' },
];
const pick = (id: BrowseKind) => { browseKind.value = id; };
</script>

<template>
  <nav class="tabs" :aria-label="t('navBrowse')">
    <button
      v-for="tab in tabs" :key="tab.id" type="button" class="tab" :class="{ active: browseKind === tab.id }"
      :aria-current="browseKind === tab.id ? 'page' : undefined" @click="pick(tab.id)"
    >{{ t(tab.label) }}</button>
  </nav>
</template>
