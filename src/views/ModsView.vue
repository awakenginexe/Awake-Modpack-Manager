<script setup lang="ts">
import { computed, ref } from 'vue';
import {
  ArrowDown, ArrowRight, ArrowUp, ArrowUpCircle, Ban, Boxes, CircleAlert, CircleCheck, CircleHelp, FileQuestion, Info,
  BellOff, BellRing, Copy, ExternalLink, History, Lock, Pin, PinOff, Power, PowerOff, RefreshCw, RotateCw, Search, Trash2, TriangleAlert, Undo2, X,
} from '@lucide/vue';
import { copyText, openMenu, separator, toast, type MenuItem } from '../ui/desktop';
import { openExternal } from '../state/appUpdate';
import type { DraftChange, InstalledMod, ProjectVersion } from '../backend/contract';
import Avatar from '../components/Avatar.vue';
import DraftTray from '../components/DraftTray.vue';
import ProviderLogo from '../components/ProviderLogo.vue';
import VirtualList from '../components/VirtualList.vue';
import VersionPicker from '../components/VersionPicker.vue';
import { addChanges, isStale, rebase, removeChange } from '../domain/draft';
import { depState, emptyFilter, filterMods, hasUpdate, sortMods, type SortKey, type StatusFilter } from '../domain/modList';
import { emptySelection, selectAll, selectRange, toggle } from '../domain/selection';
import { formatDate, formatNumber, t, type MessageKey } from '../i18n';
import { compactRows } from '../state/prefs';
import { asError, useSession } from '../state/session';
import { confirmShare, confirmStopShare } from '../ui/shareInstance';
import { formatBytes } from '../ui/labels';
import type { ViewId } from '../App.vue';

const emit = defineEmits<{ navigate: [ViewId] }>();
const session = useSession();
const { state, inventory, selection, pinned } = session;

async function turnOnEditing() {
  const inst = session.instance.value;
  if (!inst || !await confirmShare(inst.name)) return;
  try { await session.shareInstance(inst.id); toast(t('shareDone', { name: inst.name }), 'ok'); }
  catch (e) { toast(asError(e).message, 'error'); }
}
async function stopManaging() {
  const inst = session.instance.value;
  if (!inst || !await confirmStopShare(inst.name)) return;
  try { await session.stopSharingInstance(inst.id); toast(t('shareStopped', { name: inst.name }), 'ok'); }
  catch (e) { toast(asError(e).message, 'error'); }
}

const filter = ref(emptyFilter());
const sortKey = ref<SortKey>('name');
const descending = ref(false);
const focusedKey = ref<string | null>(null);
const droppedNotice = ref(0);

const mods = computed(() => inventory.value?.mods ?? []);
/** Launcher dropped while we still show its last answer: say so instead of implying it's live. */
const snapshot = computed(() => !!inventory.value && state.connection !== 'connected' && state.inventoryObservedAt !== null);
const shown = computed(() => sortMods(filterMods(mods.value, filter.value, pinned.value), sortKey.value, descending.value));
const shownKeys = computed(() => shown.value.map((m) => m.key));
const focused = computed(() => mods.value.find((m) => m.key === focusedKey.value) ?? null);
const selectedMods = computed(() => mods.value.filter((m) => selection.value.keys.has(m.key)));
const allShownSelected = computed(() => shown.value.length > 0 && shown.value.every((m) => selection.value.keys.has(m.key)));

const stored = computed(() => (state.instanceId ? session.drafts.value[state.instanceId] : undefined));
const stale = computed(() => !!stored.value && !!inventory.value && isStale(stored.value, inventory.value.revision));
/** One pass over the draft, so each row lookup is O(1). */
const pendingByKey = computed(() => {
  const map = new Map<string, DraftChange[]>();
  for (const c of session.draft.value?.changes ?? []) {
    const key = c.kind === 'install' ? c.projectId : c.modKey;
    map.set(key, [...(map.get(key) ?? []), c]);
  }
  return map;
});
const pendingLabel: Record<DraftChange['kind'], MessageKey> = { install: 'pendingInstall', update: 'pendingUpdate', remove: 'pendingRemove', enable: 'pendingEnable', disable: 'pendingDisable', policy: 'pendingPolicy' };
/** Pins and exclusions stored by the helper (reviewed like other changes) instead of Manager-side notes. */
const policies = session.policies;
const excluded = (m: InstalledMod) => session.policyOf(m.key).excluded;
const pinnedNow = (m: InstalledMod) => (policies.value ? session.policyOf(m.key).pinned : pinned.value.has(m.key));

const statusFilters: { id: StatusFilter; label: MessageKey }[] = [
  { id: 'all', label: 'filterAll' }, { id: 'updates', label: 'filterUpdates' }, { id: 'disabled', label: 'filterDisabled' },
  { id: 'pinned', label: 'filterPinned' }, { id: 'manual', label: 'filterManual' }, { id: 'issues', label: 'filterIssues' },
];
const counts = computed(() => {
  const c: Record<StatusFilter, number> = { all: 0, updates: 0, disabled: 0, pinned: 0, manual: 0, issues: 0 };
  for (const id of Object.keys(c) as StatusFilter[]) c[id] = filterMods(mods.value, { ...filter.value, text: '', status: id }, pinned.value).length;
  return c;
});

/* Source and dependency state live in the details panel; the Source select and the Issues tab filter on them. */
const columns: { label: MessageKey; sort?: SortKey; cls?: string }[] = [
  { label: 'colName', sort: 'name' }, { label: 'colVersion', sort: 'installed' }, { label: 'colState', cls: 'c-state' },
];
function sortBy(key: SortKey) {
  if (sortKey.value === key) descending.value = !descending.value;
  else { sortKey.value = key; descending.value = false; }
}

function onCheck(mod: InstalledMod, event: MouseEvent) {
  selection.value = event.shiftKey ? selectRange(selection.value, mod.key, shownKeys.value) : toggle(selection.value, mod.key);
}
function toggleAllShown() {
  selection.value = allShownSelected.value ? emptySelection() : selectAll(selection.value, shownKeys.value);
}
function onListKey(event: KeyboardEvent) {
  if ((event.ctrlKey || event.metaKey) && event.key.toLowerCase() === 'a') {
    event.preventDefault();
    selection.value = selectAll(selection.value, shownKeys.value);
  } else if (event.key === 'Escape') selection.value = emptySelection();
  else if (event.key === 'Delete' && selection.value.keys.size) { event.preventDefault(); bulk('remove'); }
}

/* Right-click: acts on the whole selection when the row is part of it, otherwise on that row. */
const providerPage = (m: InstalledMod) => (!m.projectId ? null : m.source === 'modrinth' ? `https://modrinth.com/mod/${m.projectId}` : m.source === 'curseforge' ? `https://www.curseforge.com/projects/${m.projectId}` : null);
function rowMenu(event: MouseEvent, m: InstalledMod) {
  const inSelection = selection.value.keys.has(m.key) && selection.value.keys.size > 1;
  let items: MenuItem[];
  if (inSelection) {
    const n = selection.value.keys.size;
    items = [
      { label: t('bulkUpdate'), icon: ArrowUpCircle, action: () => bulk('update') },
      { label: t('bulkEnable'), icon: Power, action: () => bulk('enable') },
      { label: t('bulkDisable'), icon: PowerOff, action: () => bulk('disable') },
      separator,
      { label: t('bulkPin'), icon: Pin, action: () => session.setPinned(selection.value.keys, true) },
      { label: t('bulkUnpin'), icon: PinOff, action: () => session.setPinned(selection.value.keys, false) },
      separator,
      { label: `${t('bulkRemove')} (${n})`, icon: Trash2, danger: true, hint: 'Del', action: () => bulk('remove') },
    ];
  } else {
    const page = providerPage(m);
    items = [
      ...(hasUpdate(m) && !pinned.value.has(m.key) ? [{ label: t('bulkUpdate'), icon: ArrowUpCircle, action: () => draftWith([{ kind: 'update', modKey: m.key, targetVersionId: m.available!.id }]) }] : []),
      ...(canChoose.value && m.projectId ? [{ label: t('changeVersion'), icon: History, action: () => { choosingFor.value = m; } }] : []),
      { label: m.enabled ? t('bulkDisable') : t('bulkEnable'), icon: m.enabled ? PowerOff : Power, disabled: session.toggling.value.has(m.key), action: () => switchMod(m, !m.enabled) },
      { label: pinnedNow(m) ? t('bulkUnpin') : t('bulkPin'), icon: pinnedNow(m) ? PinOff : Pin, disabled: policies.value && (!m.installed || m.source === 'manual'), action: () => session.setPinned([m.key], !pinnedNow(m)) },
      separator,
      ...(page ? [{ label: t('openProviderPage'), icon: ExternalLink, action: () => openExternal(page) }] : []),
      { label: t('copyFileName'), icon: Copy, action: () => copyText(m.fileName) },
      separator,
      { label: t('bulkRemove'), icon: Trash2, danger: true, hint: 'Del', action: () => draftWith([{ kind: 'remove', modKey: m.key }]) },
    ];
  }
  openMenu(event, items);
}
async function checkNow() {
  await session.checkUpdates(true);
  if (state.updatesError) toast(state.updatesError, 'error');
  else toast(counts.value.updates ? t('statUpdates', { count: counts.value.updates }) : t('updatesNone'), counts.value.updates ? 'info' : 'ok');
}
function updateAll() {
  draftWith(mods.value.flatMap((m): DraftChange[] => (hasUpdate(m) && !pinned.value.has(m.key) && !m.updateExcluded && m.available ? [{ kind: 'update', modKey: m.key, targetVersionId: m.available.id }] : [])));
}

/** Pick an exact version (where the serving side can list them). Choosing one pins it. */
const canChoose = computed(() => !!session.backend.projectVersions && session.instanceSource.value === 'helper' && session.can('plan.validate'));
const choosingFor = ref<InstalledMod | null>(null);
function chooseVersion(m: InstalledMod, v: ProjectVersion) {
  draftWith([{ kind: 'update', modKey: m.key, targetVersionId: v.id }]);
  // A helper policy pins the installed version, so it is set after the update is applied, not with it.
  if (!policies.value) session.setPinned([m.key], true);
  choosingFor.value = null;
}
/** The switch: applied at once. While it runs, the row shows where it is going. */
const switching = ref(new Map<string, boolean>());
const isOn = (m: InstalledMod) => switching.value.get(m.key) ?? m.enabled;
async function switchMod(m: InstalledMod, on: boolean) {
  switching.value = new Map(switching.value).set(m.key, on);
  try {
    if (await session.quickToggle(m.key, on) === 'review') toast(t('toggleNeedsReview', { name: m.name }), 'info');
  } catch (e) {
    toast(asError(e).message, 'error');
  } finally {
    const next = new Map(switching.value); next.delete(m.key); switching.value = next;
  }
}
function draftWith(changes: DraftChange[]) {
  const d = session.draft.value;
  if (d && changes.length) session.setDraft(addChanges(d, changes));
}
function bulk(kind: 'update' | 'enable' | 'disable' | 'remove') {
  const changes: DraftChange[] = [];
  for (const m of selectedMods.value) {
    if (kind === 'update') {
      if (hasUpdate(m) && !pinned.value.has(m.key) && !m.updateExcluded && m.available) changes.push({ kind: 'update', modKey: m.key, targetVersionId: m.available.id });
    } else if (kind === 'enable' ? !m.enabled : kind === 'disable' ? m.enabled : true) {
      changes.push({ kind, modKey: m.key });
    }
  }
  draftWith(changes);
}
function undo(change: DraftChange) {
  const d = session.draft.value;
  if (d) session.setDraft(removeChange(d, change));
}
function refreshDraft() {
  if (!stored.value || !inventory.value) return;
  const { draft, dropped } = rebase(stored.value, inventory.value.revision, inventory.value.mods);
  session.setDraft(draft);
  session.resetReview();
  droppedNotice.value = dropped.length;
}
function clearSelection() { selection.value = emptySelection(); }
function clearFilters() { filter.value = emptyFilter(); }
const depLabel: Record<ReturnType<typeof depState>, MessageKey> = { ok: 'depsOk', missing: 'depsMissing', conflict: 'depsConflict', unknown: 'depsUnknown' };
const depTone: Record<ReturnType<typeof depState>, string> = { ok: 'ok', missing: 'error', conflict: 'error', unknown: '' };
const depProblem = (m: InstalledMod) => depTone[depState(m)] === 'error';
const depKindLabel: Record<string, MessageKey> = { required: 'depRequired', optional: 'depOptional', incompatible: 'depIncompatible', embedded: 'depEmbedded' };
</script>

<template>
  <section class="view">
    <header class="view-header">
      <div>
        <h1>{{ t('modsTitle') }}</h1>
        <p v-if="session.instance.value">{{ t('modsSubtitle', { count: formatNumber(mods.length), name: session.instance.value.name }) }}</p>
      </div>
      <div class="toolbar">
        <button v-if="session.can('mods.inventory')" class="btn square" type="button" :disabled="state.inventoryLoading" :title="t('refreshModsHint')" :aria-label="t('refresh')" @click="session.loadInventory()"><RotateCw :size="16" :class="{ spin: state.inventoryLoading }" /></button>
        <button v-if="session.can('mods.updates')" class="btn" type="button" :disabled="state.updatesChecking" :title="state.updatesCheckedAt ? t('updatesCheckedAt', { time: formatDate(new Date(state.updatesCheckedAt).toISOString()) }) : undefined" @click="checkNow"><RefreshCw :size="16" :class="{ spin: state.updatesChecking }" />{{ state.updatesChecking ? t('updatesChecking') : t('updatesCheck') }}</button>
        <button v-if="counts.updates" class="btn btn-tint" type="button" @click="updateAll"><ArrowUpCircle :size="16" />{{ t('updateAll', { count: counts.updates }) }}</button>
      </div>
    </header>

    <div v-if="session.instanceSource.value === 'launcher' && snapshot" class="notice warn" role="status">
      <History :size="18" /><span class="grow">{{ t('snapshotNotice', { time: formatDate(new Date(state.inventoryObservedAt!).toISOString()) }) }}</span>
    </div>
    <div v-else-if="session.instanceSource.value === 'launcher' && !session.can('plan.apply')" class="notice" role="note">
      <Lock :size="18" /><span class="grow">{{ session.canShare.value ? t('shareNotice') : t('readOnlyNotice') }}</span>
      <button v-if="session.canShare.value && session.instance.value" class="btn btn-small" type="button" :disabled="!!state.instanceAccess" @click="turnOnEditing">{{ state.instanceAccess ? t('shareBusyShort') : t('shareAction') }}</button>
    </div>
    <div v-else-if="session.instance.value?.shared" class="notice" role="note">
      <Info :size="18" /><span class="grow">{{ t('shareManagedNotice') }}</span>
      <button class="btn btn-small" type="button" :disabled="!!state.instanceAccess" @click="stopManaging">{{ state.instanceAccess ? t('shareBusyShort') : t('shareStopAction') }}</button>
    </div>
    <div v-else-if="session.instanceSource.value === 'helper' && !session.can('plan.apply')" class="notice" role="note">
      <Lock :size="18" /><span class="grow">{{ t('helperPendingNotice') }}</span>
    </div>
    <div v-if="state.inventoryError" class="notice error" role="alert">
      <CircleAlert :size="18" /><span class="grow">{{ t('inventoryFailed') }} <code class="small">{{ state.inventoryError.message }}</code></span>
      <button class="btn btn-small" type="button" @click="session.loadInventory()">{{ t('retry') }}</button>
    </div>

    <div v-if="stale" class="notice warn" role="alert">
      <TriangleAlert :size="18" /><span class="grow">{{ t('staleDraft') }}</span>
      <button class="btn btn-small" type="button" @click="refreshDraft">{{ t('staleDraftAction') }}</button>
    </div>
    <div v-if="droppedNotice" class="notice" role="status">
      <Info :size="18" /><span class="grow">{{ t('staleDropped', { count: droppedNotice }) }}</span>
      <button class="icon-btn" type="button" :aria-label="t('dismiss')" @click="droppedNotice = 0"><X :size="16" /></button>
    </div>

    <div class="tab-row">
      <div class="tabs" role="tablist" :aria-label="t('filterAll')">
        <button
          v-for="f in statusFilters" :key="f.id" type="button" role="tab" class="tab" :class="{ active: filter.status === f.id }"
          :aria-selected="filter.status === f.id" aria-controls="mods-table" @click="filter.status = f.id"
        >{{ t(f.label) }} <span class="count">{{ counts[f.id] }}</span></button>
      </div>
      <label class="search-field narrow">
        <Search :size="15" />
        <input v-model="filter.text" class="input" type="search" :placeholder="t('modsSearch')" :aria-label="t('modsSearch')" />
      </label>
      <select v-model="filter.source" class="select" :aria-label="t('colSource')">
        <option value="all">{{ t('sourceAll') }}</option>
        <option value="modrinth">Modrinth</option>
        <option value="curseforge">CurseForge</option>
        <option value="manual">{{ t('sourceManual') }}</option>
      </select>
    </div>

    <div class="workspace" :class="{ open: !!focused }">
      <div class="table-wrap">
        <div id="mods-table" class="table" role="table" :aria-label="t('modsTitle')" :aria-rowcount="shown.length" tabindex="0" @keydown="onListKey">
          <div class="row head" role="row">
            <span role="columnheader" class="c-check"><input type="checkbox" :checked="allShownSelected" :aria-label="t('selectAllShown')" @change="toggleAllShown" /></span>
            <span v-for="c in columns" :key="c.label" role="columnheader" :class="c.cls" :aria-sort="c.sort && sortKey === c.sort ? (descending ? 'descending' : 'ascending') : undefined">
              <button v-if="c.sort" class="sort" type="button" :class="{ active: sortKey === c.sort }" @click="sortBy(c.sort)">
                {{ t(c.label) }}
                <ArrowDown v-if="sortKey === c.sort && descending" :size="13" />
                <ArrowUp v-else-if="sortKey === c.sort" :size="13" />
              </button>
              <template v-else>{{ t(c.label) }}</template>
            </span>
          </div>
          <p v-if="state.inventoryLoading && state.inventoryProgress && state.inventoryProgress.total > 0" class="load-progress small muted" role="status">
            {{ t('loadingProgress', { loaded: formatNumber(state.inventoryProgress.loaded), total: formatNumber(state.inventoryProgress.total) }) }}
          </p>
          <div v-if="state.inventoryLoading && !mods.length" class="skeleton-rows" aria-busy="true">
            <div v-for="n in 8" :key="n" class="row"><span></span><span class="skeleton" style="height: 14px; width: 70%"></span><span class="skeleton" style="height: 12px; width: 60%"></span></div>
          </div>
          <div v-else-if="!mods.length" class="empty">
            <span class="empty-icon"><Boxes :size="28" /></span>
            <p>{{ t('noMods') }}</p>
            <button class="btn btn-primary" type="button" @click="emit('navigate', 'browse')"><Search :size="16" />{{ t('browseMods') }}</button>
          </div>
          <div v-else-if="!shown.length" class="empty">
            <span class="empty-icon"><Search :size="28" /></span>
            <p>{{ t('noMatches') }}</p>
            <button class="btn" type="button" @click="clearFilters">{{ t('clearFilters') }}</button>
          </div>
          <VirtualList v-else :items="shown" :row-height="compactRows ? 42 : 56" :item-key="(m) => m.key" :label="t('modsTitle')">
            <template #default="{ item: m }">
              <div
                class="row" role="row"
                :style="compactRows ? { height: '42px' } : undefined"
                :class="{ compact: compactRows, selected: selection.keys.has(m.key), focused: focusedKey === m.key, off: !m.enabled, removing: pendingByKey.get(m.key)?.some((c) => c.kind === 'remove') }"
                @click="focusedKey = focusedKey === m.key ? null : m.key"
                @contextmenu="rowMenu($event, m)"
              >
                <span role="cell" class="c-check" @click.stop>
                  <input type="checkbox" :checked="selection.keys.has(m.key)" :aria-label="t('selectRow', { name: m.name })" @click="onCheck(m, $event)" />
                </span>
                <span role="cell" class="name">
                  <Avatar :name="m.name" :src="m.iconUrl" :size="30" />
                  <span class="name-copy">
                    <span class="title-line">
                      <span class="title">{{ m.name }}</span>
                      <Pin v-if="pinned.has(m.key)" :size="13" class="pin" :aria-label="t('pinned')" />
                      <CircleAlert v-if="depProblem(m)" :size="14" class="danger flag" :aria-label="t(depLabel[depState(m)])" />
                      <span v-if="m.locallyModified" class="badge warn tiny">{{ t('locallyModified') }}</span>
                      <span v-if="m.metadataState === 'conflict'" class="badge warn tiny" :title="t('metadataConflictHint')">{{ t('metadataConflict') }}</span>
                      <span v-if="m.kind === 'directory'" class="badge tiny">{{ t('kindFolder') }}</span>
                      <span v-if="m.linked" class="badge tiny" :title="t('linkedHint')">{{ t('linkedFile') }}</span>
                      <span v-if="m.loaderBridge" class="badge info tiny">{{ t('connectorBadge') }}</span>
                      <Lock v-if="policies ? m.nativeLock : m.updateLocked" :size="13" class="pin" :aria-label="t(policies ? 'lockedByPack' : 'lockedInLauncher')" />
                      <BellOff v-if="m.updateExcluded" :size="13" class="pin" :aria-label="t('excludedFromUpdates')" />
                    </span>
                    <span class="file">{{ m.fileName }}</span>
                  </span>
                </span>
                <span role="cell" class="version">
                  <span class="v-now" :class="{ muted: !m.installed }">{{ m.installed?.name ?? t('noVersion') }}</span>
                  <template v-if="hasUpdate(m)"><ArrowRight :size="12" class="v-arrow" aria-hidden="true" /><span class="v-next">{{ m.available?.name }}</span></template>
                  <span v-if="pendingByKey.get(m.key)?.length" class="draft-tag" :title="pendingByKey.get(m.key)!.map((c) => t(pendingLabel[c.kind])).join(', ')">{{ t('inDraft') }}</span>
                </span>
                <span role="cell" class="c-state">
                  <input
                    type="checkbox" role="switch" class="switch" :checked="isOn(m)" :disabled="session.toggling.value.has(m.key)"
                    :aria-label="t(m.enabled ? 'toggleDisable' : 'toggleEnable', { name: m.name })" :title="isOn(m) ? t('enabled') : t('disabled')"
                    @click.stop @change="switchMod(m, ($event.target as HTMLInputElement).checked)"
                  />
                </span>
              </div>
            </template>
          </VirtualList>
        </div>

        <Transition name="bar">
          <div v-if="selection.keys.size" class="floating-bar bulkbar" role="toolbar" :aria-label="t('selectedCount', { count: selection.keys.size })">
            <strong class="sel-count">{{ t('selectedCount', { count: formatNumber(selection.keys.size) }) }}</strong>
            <span class="divider"></span>
            <button class="btn btn-small btn-ghost" type="button" @click="bulk('update')"><ArrowUpCircle :size="15" />{{ t('bulkUpdate') }}</button>
            <button class="btn btn-small btn-ghost" type="button" @click="bulk('enable')"><Power :size="15" />{{ t('bulkEnable') }}</button>
            <button class="btn btn-small btn-ghost" type="button" @click="bulk('disable')"><PowerOff :size="15" />{{ t('bulkDisable') }}</button>
            <button class="btn btn-small btn-ghost" type="button" @click="session.setPinned(selection.keys, true)"><Pin :size="15" />{{ t('bulkPin') }}</button>
            <button class="btn btn-small btn-ghost" type="button" @click="session.setPinned(selection.keys, false)"><PinOff :size="15" />{{ t('bulkUnpin') }}</button>
            <template v-if="policies">
              <button class="btn btn-small btn-ghost" type="button" @click="session.setExcluded(selection.keys, true)"><BellOff :size="15" />{{ t('bulkExclude') }}</button>
              <button class="btn btn-small btn-ghost" type="button" @click="session.setExcluded(selection.keys, false)"><BellRing :size="15" />{{ t('bulkInclude') }}</button>
            </template>
            <button class="btn btn-small btn-ghost btn-danger" type="button" @click="bulk('remove')"><Trash2 :size="15" />{{ t('bulkRemove') }}</button>
            <button class="icon-btn end" type="button" :aria-label="t('clearSelection')" :title="t('clearSelection')" @click="clearSelection"><X :size="16" /></button>
          </div>
        </Transition>
      </div>

      <Transition name="slide">
        <aside v-if="focused" class="details" :aria-label="t('modDetails')">
          <button class="icon-btn close" type="button" :aria-label="t('close')" @click="focusedKey = null"><X :size="18" /></button>
          <div class="details-head">
            <Avatar :name="focused.name" :src="focused.iconUrl" :size="48" />
            <div>
              <h2>{{ focused.name }}</h2>
              <span class="details-file">{{ focused.fileName }}<template v-if="focused.sizeBytes"> · {{ formatBytes(focused.sizeBytes) }}</template></span>
            </div>
          </div>

          <div v-if="pendingByKey.get(focused.key)?.length" class="status-box draft">
            <strong>{{ t('inDraft') }}</strong>
            <span v-for="c in pendingByKey.get(focused.key)" :key="c.kind" class="pending-item">
              <span class="grow">{{ t(pendingLabel[c.kind]) }}</span>
              <button class="btn btn-small" type="button" @click="undo(c)"><Undo2 :size="14" />{{ t('undoChange') }}</button>
            </span>
          </div>
          <div v-else-if="hasUpdate(focused)" class="status-box">
            <span><strong>{{ t('updateAvailable') }}</strong>{{ focused.installed?.name ?? t('noVersion') }} → {{ focused.available?.name }}</span>
            <button v-if="!pinned.has(focused.key)" class="btn btn-primary btn-small" type="button" @click="draftWith([{ kind: 'update', modKey: focused.key, targetVersionId: focused.available!.id }])"><ArrowUpCircle :size="15" />{{ t('addToDraft') }}</button>
          </div>
          <p v-else-if="focused.source === 'manual'" class="status-line warn"><FileQuestion :size="16" />{{ t('manualFileHint') }}</p>
          <p v-else-if="focused.available" class="status-line ok"><CircleCheck :size="16" />{{ t('upToDate') }}</p>
          <p v-else class="status-line muted" :title="t('updateUnknownHint')"><CircleHelp :size="16" />{{ t('updateUnknown') }}</p>

          <p v-if="focused.metadataState === 'conflict'" class="notice warn small"><TriangleAlert :size="18" />{{ t('metadataConflictHint') }}</p>
          <p v-if="policies ? focused.nativeLock : focused.updateLocked" class="muted small hint"><Lock :size="13" />{{ t(policies ? 'lockedByPackHint' : 'lockedInLauncherHint') }}</p>
          <p v-if="focused.updateExcluded" class="muted small hint"><BellOff :size="13" />{{ t('excludedFromUpdatesHint') }}</p>

          <dl class="facts">
            <dt>{{ t('colInstalled') }}</dt>
            <dd>{{ focused.installed?.name ?? t('noVersion') }} <span v-if="focused.installed?.releaseType" class="badge">{{ t(focused.installed.releaseType) }}</span></dd>
            <template v-if="hasUpdate(focused)"><dt>{{ t('colAvailable') }}</dt><dd class="update">{{ focused.available?.name }}</dd></template>
            <dt>{{ t('colSource') }}</dt><dd><ProviderLogo :provider="focused.source" :size="15" label /></dd>
            <template v-if="focused.modifiedMs !== undefined"><dt>{{ t('detailModified') }}</dt><dd>{{ formatDate(new Date(focused.modifiedMs).toISOString()) }}</dd></template>
            <template v-if="focused.projectId"><dt>{{ t('detailProject') }}</dt><dd class="mono-text">{{ focused.projectId }}</dd></template>
          </dl>

          <div class="detail-actions">
            <button v-if="canChoose && focused.projectId" class="btn btn-small" type="button" @click="choosingFor = focused"><History :size="15" />{{ t('changeVersion') }}</button>
            <button class="btn btn-small" type="button" :disabled="session.toggling.value.has(focused.key)" @click="switchMod(focused, !focused.enabled)">
              <PowerOff v-if="focused.enabled" :size="15" /><Power v-else :size="15" />{{ focused.enabled ? t('bulkDisable') : t('bulkEnable') }}
            </button>
            <button class="btn btn-small" type="button" :disabled="policies && (!focused.installed || focused.source === 'manual')" @click="session.setPinned([focused.key], !pinnedNow(focused))">
              <PinOff v-if="pinnedNow(focused)" :size="15" /><Pin v-else :size="15" />{{ pinnedNow(focused) ? t('bulkUnpin') : t('bulkPin') }}
            </button>
            <button v-if="policies" class="btn btn-small" type="button" :disabled="!focused.installed || focused.source === 'manual'" @click="session.setExcluded([focused.key], !excluded(focused))">
              <BellRing v-if="excluded(focused)" :size="15" /><BellOff v-else :size="15" />{{ excluded(focused) ? t('bulkInclude') : t('bulkExclude') }}
            </button>
            <button class="btn btn-small btn-danger" type="button" @click="draftWith([{ kind: 'remove', modKey: focused.key }])"><Trash2 :size="15" />{{ t('bulkRemove') }}</button>
          </div>
          <p v-if="pinned.has(focused.key)" class="muted small hint"><Pin :size="13" />{{ policies ? t('pinHintHelper') : t('pinHint') }}</p>

          <div class="deps-head">
            <h3>{{ t('detailDeps') }}</h3>
            <span v-if="focused.dependencies?.length" class="badge" :class="depTone[depState(focused)]">{{ t(depLabel[depState(focused)]) }}</span>
          </div>
          <p v-if="!focused.dependencies" class="muted small">{{ t('depsNotReported') }}</p>
          <ul v-else-if="focused.dependencies.length" class="deps">
            <li v-for="(d, i) in focused.dependencies" :key="i">
              <CircleCheck v-if="d.state === 'satisfied'" :size="16" class="ok" />
              <Ban v-else-if="d.kind === 'incompatible'" :size="16" class="danger" />
              <CircleHelp v-else-if="d.state === 'unknown'" :size="16" />
              <CircleAlert v-else :size="16" class="danger" />
              <span class="grow">{{ d.name }}</span>
              <span class="badge">{{ t(depKindLabel[d.kind]!) }}</span>
            </li>
          </ul>
          <p v-else class="muted small">{{ t('detailNoDeps') }}</p>
        </aside>
      </Transition>
    </div>

    <DraftTray @navigate="emit('navigate', $event)" />

    <Transition name="modal">
      <VersionPicker v-if="choosingFor" :instance-id="session.state.instanceId!" provider="modrinth" :project-id="choosingFor.projectId!" :name="choosingFor.name" :current="choosingFor.installed?.id" @pick="(v) => chooseVersion(choosingFor!, v)" @close="choosingFor = null" />
    </Transition>
  </section>
</template>

<style scoped>
.spin { animation: spin 1.2s linear infinite; }
@keyframes spin { to { transform: rotate(360deg); } }
.square { width: 36px; padding: 0; }
.danger { color: #fca5a5; }
.ok { color: #6ee7b7; }
/* Tabs keep their natural width; the search gives way first. */
.tab-row .tabs { flex: 1 0 auto; max-width: 100%; }
.search-field.narrow { flex: 1 1 140px; min-width: 140px; max-width: 220px; }
.tab-row .input, .tab-row .select { min-height: 32px; height: 32px; padding-block: 0; font-size: 13.5px; }
.workspace {
  display: grid; grid-template-columns: minmax(0, 1fr); flex: 1; min-height: 0;
  background: var(--glass); border: 1px solid var(--border); border-radius: var(--radius-panel); overflow: hidden;
}
.workspace.open { grid-template-columns: minmax(0, 1fr) 340px; }
.table-wrap { container-type: inline-size; display: flex; flex-direction: column; min-height: 0; position: relative; }
.table { display: flex; flex-direction: column; min-height: 0; flex: 1; overflow: hidden; outline: none; }
.row {
  display: grid; grid-template-columns: 40px minmax(0, 1fr) 200px 56px;
  align-items: center; gap: var(--space-3); height: 56px; padding-right: 12px; border-bottom: 1px solid #111c30; font-size: 13.5px;
}
@container (max-width: 560px) {
  .row { grid-template-columns: 40px minmax(0, 1fr) 128px 52px; }
}
.c-check { display: grid; place-items: center; }
.c-state { display: flex; justify-content: flex-end; }
.row.head { height: 38px; font-size: 12.5px; font-weight: 500; color: #8fa1bb; border-bottom-color: var(--border); }
.sort { display: inline-flex; align-items: center; gap: 4px; border: none; background: none; color: inherit; font: inherit; padding: 0; cursor: pointer; }
.sort:hover, .sort.active { color: var(--text); }
.row:not(.head) { cursor: pointer; transition: background-color var(--duration-fast) var(--ease); }
.row:not(.head):hover { background: var(--surface-hover); }
.row.selected { background: rgba(37, 99, 235, 0.12); }
.row.focused { background: #13213a; }
.row.off .title, .row.off .version { color: var(--text-muted); }
.row.removing .title { text-decoration: line-through; color: #fca5a5; }
.name { display: flex; align-items: center; gap: 10px; min-width: 0; }
.name-copy { display: flex; flex-direction: column; min-width: 0; line-height: 1.3; }
.title-line { display: flex; align-items: center; gap: 6px; min-width: 0; }
.title { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; font-weight: 600; }
.row.compact .file { display: none; }
.row.compact :deep(.avatar) { width: 26px !important; height: 26px !important; font-size: 10px !important; }
.file { font-size: 12px; color: #7f91ab; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.pin { color: #93c5fd; flex-shrink: 0; }
.flag { flex-shrink: 0; }
.tiny { font-size: 0.7rem; padding: 0 7px; }
.version { display: flex; align-items: center; gap: 6px; min-width: 0; font-size: 13px; font-variant-numeric: tabular-nums; color: #b6c3d6; }
.v-now, .v-next { min-width: 0; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.v-next { color: #93c5fd; font-weight: 600; }
.v-arrow { flex: none; color: #7f91ab; }
.draft-tag { flex: none; font-size: 11.5px; line-height: 18px; padding: 0 6px; border-radius: var(--radius-pill); border: 1px solid var(--accent-text); color: var(--accent-text); white-space: nowrap; }
.update { color: #93c5fd; font-weight: 600; }
.skeleton-rows .row { cursor: default; }
.load-progress { padding: 8px var(--space-4) 0; }
.bulkbar { margin: 8px auto; gap: 4px; }
.bulkbar .btn-small { padding-inline: 8px; }
.sel-count { padding: 0 var(--space-2); }
.divider { width: 1px; height: 20px; background: var(--border-subtle); }
.end { margin-left: var(--space-1); }
.details { position: relative; padding: 20px; border-left: 1px solid var(--border); overflow-y: auto; display: flex; flex-direction: column; gap: var(--space-4); }
.close { position: absolute; top: 10px; right: 10px; }
.details-head { display: flex; align-items: center; gap: 12px; padding-right: 28px; }
.details-head > div { display: flex; flex-direction: column; gap: 2px; min-width: 0; line-height: 1.3; }
.details-head h2 { font-size: 17px; font-weight: 600; word-break: break-word; }
.details-file { font-size: 12.5px; color: #8fa1bb; overflow-wrap: anywhere; }
.status-box { display: flex; flex-direction: column; gap: 10px; padding: 12px; border-radius: 10px; background: var(--surface-interactive); border: 1px solid #1c2b45; font-size: 13px; line-height: 1.4; }
.status-box strong { display: block; font-weight: 600; }
.status-box.draft { border-color: var(--accent-text); background: var(--accent-subtle); }
.pending-item { display: flex; align-items: center; gap: 10px; }
.status-line { display: flex; align-items: flex-start; gap: 8px; margin: 0; font-size: 13px; line-height: 1.4; }
.status-line > svg { flex: none; margin-top: 1px; }
.status-line.ok { color: #6ee7b7; }
.status-line.warn { color: #f2c36b; }
.facts { margin: 0; display: grid; grid-template-columns: 92px minmax(0, 1fr); gap: 8px 12px; font-size: 13px; }
.facts dt { color: #8fa1bb; }
.facts dd { margin: 0; word-break: break-all; display: flex; align-items: center; gap: 6px; flex-wrap: wrap; }
.mono-text { font-family: ui-monospace, Consolas, monospace; font-size: 0.82rem; }
.deps-head { display: flex; align-items: center; gap: 8px; }
.deps-head h3 { font-size: 13px; font-weight: 600; color: var(--text-secondary); }
.deps { list-style: none; margin: 0; padding: 0; display: flex; flex-direction: column; gap: 8px; font-size: 13px; }
.deps li { display: flex; gap: 8px; align-items: center; }
.grow { flex: 1; min-width: 0; }
.detail-actions { display: flex; flex-wrap: wrap; gap: var(--space-2); }
.hint { display: flex; align-items: center; gap: 6px; }
/* Narrower windows: the details panel slides over the table instead of squeezing it. */
@media (max-width: 1100px) {
  .workspace { position: relative; }
  .workspace.open { grid-template-columns: minmax(0, 1fr); }
  .details { position: absolute; top: 0; right: 0; bottom: 0; width: min(360px, 92%); z-index: 6; background: var(--glass-menu); box-shadow: var(--shadow-large); }
}
</style>
