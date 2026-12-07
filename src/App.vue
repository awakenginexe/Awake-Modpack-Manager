<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref, watch, type Component } from 'vue';
import { Boxes, Check, ChevronsUpDown, Download, FolderKanban, FolderOpen, History, LayoutGrid, ListChecks, Loader, PackageSearch, Search, Settings2, Upload } from '@lucide/vue';
import Avatar from './components/Avatar.vue';
import { isRunning } from './domain/operation';
import { formatNumber, t, type MessageKey } from './i18n';
import SettingsDialog from './components/SettingsDialog.vue';
import { reducedMotion, systemReducedMotion } from './state/prefs';
import { useSession } from './state/session';
import { openMenu, separator, type MenuItem } from './ui/desktop';
import { blockedText, instanceSubtitle } from './ui/labels';
import TitleBar from './components/TitleBar.vue';
import ContextMenu from './components/ContextMenu.vue';
import DialogHost from './components/DialogHost.vue';
import UpdateDialog from './components/UpdateDialog.vue';
import { appUpdate } from './state/appUpdate';
import LibraryView from './views/LibraryView.vue';
import ModsView from './views/ModsView.vue';
import PacksView from './views/PacksView.vue';
import BrowseView from './views/BrowseView.vue';
import ContentBrowseView from './views/ContentBrowseView.vue';
import { browseKind, leaveGuard } from './state/nav';
import ReviewView from './views/ReviewView.vue';
import FilesView from './views/FilesView.vue';
import HistoryView from './views/HistoryView.vue';
import ExportView from './views/ExportView.vue';
import ProjectsView from './views/ProjectsView.vue';
import { useProjects } from './state/projects';

export type ViewId = 'library' | 'packs' | 'projects' | 'mods' | 'browse' | 'review' | 'files' | 'history' | 'export';

const session = useSession();
/** Dev-only protocol fixture (?mock=core): label it like demo data. */
const devFixture = import.meta.env.DEV && location.search.includes('mock=core');
const { state } = session;
const accessMessage = { connecting: 'shareWorking', loading: 'shareLoading', releasing: 'shareReleasing' } as const;
// Start on the library; jump to Mods only once the remembered instance has actually loaded.
const view = ref<ViewId>('library');
let restored = false;
const settingsOpen = ref(false);
/** With reduced motion, page swaps skip Vue's transition entirely so they are instant. */
const motionOff = computed(() => reducedMotion.value || systemReducedMotion);
// If the selected instance disappears, instance screens have nothing to show.
watch(() => session.instance.value, (inst) => {
  if (inst && !restored) { restored = true; if (view.value === 'library') view.value = 'mods'; }
  if (!inst && view.value !== 'packs' && view.value !== 'projects') view.value = 'library';
}, { immediate: true });

interface NavItem { id: ViewId; label: MessageKey; icon: Component }
const libraryNav: NavItem[] = [
  { id: 'library', label: 'navLibrary', icon: LayoutGrid },
  { id: 'packs', label: 'navPacks', icon: Download },
  { id: 'projects', label: 'navProjects', icon: FolderKanban },
];
const instanceNav: NavItem[] = [
  { id: 'mods', label: 'navMods', icon: Boxes },
  { id: 'browse', label: 'navBrowse', icon: Search },
  { id: 'review', label: 'navReview', icon: ListChecks },
  { id: 'files', label: 'navFiles', icon: FolderOpen },
  { id: 'history', label: 'navHistory', icon: History },
  { id: 'export', label: 'navExport', icon: Upload },
];

const draftCount = computed(() => session.draft.value?.changes.length ?? 0);
const modCount = computed(() => session.inventory.value?.mods.length ?? 0);
const activeOps = computed(() => state.operations.filter(isRunning).length);
const connectionText = computed(() => {
  if (state.connectError?.code === 'unsupported') return t('connUnsupported');
  if (state.waitingForLauncher) return t('launcherNotRunning');
  if (state.reconnecting) return t('connReconnecting');
  if (state.connection === 'connecting') return t('connConnecting');
  if (state.connection === 'connected' && session.backend.kind === 'mock') return t('connMock');
  if (state.connection === 'connected' && session.source.value === 'helper') return state.handshake?.stub ? t('connHelperStub') : t('connHelper');
  if (state.connection === 'connected') return t('connConnected');
  return state.connectError ? t('connFailed') : t('connDisconnected');
});
const connectionTone = computed(() => {
  if (state.waitingForLauncher) return 'warn';
  if (state.connection === 'connected') return session.backend.kind === 'mock' || state.handshake?.stub ? 'warn' : 'ok';
  return state.connection === 'connecting' || state.reconnecting ? 'info' : 'error';
});

/* Back and forward through screens, by toolbar, Alt+arrows or the mouse's side buttons. */
const back = ref<ViewId[]>([]);
const forward = ref<ViewId[]>([]);
/** A screen with unsaved work gets to ask before it is replaced. */
const canLeave = async () => !leaveGuard.value || await leaveGuard.value();
function go(id: ViewId) {
  if (id === view.value) return;
  back.value = [...back.value.slice(-49), view.value];
  forward.value = [];
  view.value = id;
}
async function open(id: ViewId) {
  if (id === view.value || !await canLeave()) return;
  go(id);
}

/* The switcher at the top of the sidebar: jump to another instance without the library. */
async function switchTo(id: string) {
  if (!await canLeave()) return;
  void session.selectInstance(id); // Mods shows its own loading state
  go('mods');
}
function switchMenu(event: MouseEvent) {
  const items: MenuItem[] = state.instances.map((inst) => ({
    label: inst.name,
    icon: inst.id === state.instanceId ? Check : undefined,
    disabled: !inst.manageable,
    hint: inst.manageable ? instanceSubtitle(inst) : blockedText(inst),
    action: () => switchTo(inst.id),
  }));
  openMenu(event, [...items, separator, { label: t('goToLibrary'), icon: LayoutGrid, action: () => open('library') }]);
}
const usable = (id: ViewId) => ['library', 'packs', 'projects'].includes(id) || !!session.instance.value;
async function goBack() {
  if (!await canLeave()) return;
  const list = [...back.value];
  while (list.length) {
    const id = list.pop()!;
    if (usable(id)) { forward.value = [...forward.value, view.value]; back.value = list; view.value = id; return; }
  }
  back.value = [];
}
async function goForward() {
  if (!await canLeave()) return;
  const list = [...forward.value];
  while (list.length) {
    const id = list.pop()!;
    if (usable(id)) { back.value = [...back.value, view.value]; forward.value = list; view.value = id; return; }
  }
  forward.value = [];
}
function onMouseButton(e: MouseEvent) {
  if (e.button === 3) { e.preventDefault(); void goBack(); }
  if (e.button === 4) { e.preventDefault(); void goForward(); }
}

/* A desktop app has no page to reload, print or inspect, and no browser menu. */
const isField = (el: EventTarget | null) => el instanceof HTMLElement && (el.isContentEditable || ['INPUT', 'TEXTAREA', 'SELECT'].includes(el.tagName));
function refreshAll() {
  void session.refreshInstances();
  void session.loadInventory();
}
function onKey(e: KeyboardEvent) {
  const ctrl = e.ctrlKey || e.metaKey;
  const key = e.key.toLowerCase();
  if (e.key === 'F5' || (ctrl && key === 'r')) { e.preventDefault(); refreshAll(); return; }
  if (e.altKey && e.key === 'ArrowLeft') { e.preventDefault(); void goBack(); return; }
  if (e.altKey && e.key === 'ArrowRight') { e.preventDefault(); void goForward(); return; }
  if (ctrl && key === 'f') {
    const field = document.querySelector<HTMLInputElement>('.stage input[type=search]');
    if (field) { e.preventDefault(); field.focus(); field.select(); }
    return;
  }
  if (ctrl && e.key === ',') { e.preventDefault(); settingsOpen.value = true; return; }
  if (ctrl && (['p', 'u', 'g', 'j', 's', 'o', 'n', 't', 'w'].includes(key) && !(isField(e.target) && key === 'a'))) e.preventDefault();
  if (!import.meta.env.DEV && e.key === 'F12') e.preventDefault();
  if (!import.meta.env.DEV && ctrl && e.shiftKey && ['i', 'j', 'c'].includes(key)) e.preventDefault();
}
function onNativeMenu(e: MouseEvent) { if (!isField(e.target)) e.preventDefault(); }
function onDrop(e: DragEvent) { e.preventDefault(); }
/** Coming back from Awake Launcher: pick up instances it renamed, added or removed meanwhile. */
function onFocus() { if (!session.state.instancesLoading) void session.refreshInstances().catch(() => undefined); }
onMounted(() => addEventListener('focus', onFocus));
onBeforeUnmount(() => removeEventListener('focus', onFocus));
onMounted(() => { addEventListener('keydown', onKey); addEventListener('contextmenu', onNativeMenu); addEventListener('dragover', onDrop); addEventListener('drop', onDrop); });
onBeforeUnmount(() => { removeEventListener('keydown', onKey); removeEventListener('contextmenu', onNativeMenu); removeEventListener('dragover', onDrop); removeEventListener('drop', onDrop); });

const views: Record<ViewId, Component> = { library: LibraryView, packs: PacksView, projects: ProjectsView, mods: ModsView, browse: BrowseView, review: ReviewView, files: FilesView, history: HistoryView, export: ExportView };
const needsInstance = computed(() => !['library', 'packs', 'projects'].includes(view.value));
const projectCount = computed(() => useProjects().projects.value.length);
const contentKind = computed(() => (view.value === 'browse' && browseKind.value !== 'mod' ? browseKind.value : null));
const shownView = computed(() => (needsInstance.value && !session.instance.value ? null : contentKind.value ? ContentBrowseView : views[view.value]));
// Instance screens re-enter when the instance changes, so the switch reads as a new page.
const viewKey = computed(() => (needsInstance.value ? `${view.value}:${contentKind.value ?? ''}:${state.instanceId}` : view.value));
const libraryCount = (id: ViewId) => (id === 'library' ? state.instances.length : id === 'projects' ? projectCount.value : 0);
</script>

<template>
  <div class="frame" :class="{ 'reduced-motion': reducedMotion }" @mouseup="onMouseButton">
  <TitleBar :can-back="back.length > 0" :can-forward="forward.length > 0" :active-ops="activeOps" @back="goBack" @forward="goForward" @history="session.instance.value && open('history')" />
  <div class="shell">
    <nav class="sidebar" :aria-label="t('appName')">
      <button class="switcher" type="button" aria-haspopup="menu" :title="t('switchInstance')" @click="switchMenu">
        <template v-if="session.instance.value">
          <Avatar :name="session.instance.value.name" :src="session.instance.value.iconUrl" :size="34" />
          <span class="switcher-copy">
            <span class="switcher-name">{{ session.instance.value.name }}</span>
            <span class="switcher-meta">{{ instanceSubtitle(session.instance.value) }}</span>
          </span>
        </template>
        <template v-else>
          <span class="switcher-empty"><PackageSearch :size="18" aria-hidden="true" /></span>
          <span class="switcher-copy"><span class="switcher-name muted">{{ t('noInstance') }}</span></span>
        </template>
        <ChevronsUpDown :size="16" class="chev" aria-hidden="true" />
      </button>

      <!-- Instance screens exist only while an instance is open: no disabled items. -->
      <template v-if="session.instance.value">
        <button
          v-for="item in instanceNav" :key="item.id" type="button" class="nav-item" :data-nav="item.id"
          :class="{ active: view === item.id }" :aria-current="view === item.id ? 'page' : undefined" @click="open(item.id)"
        >
          <component :is="item.icon" :size="18" aria-hidden="true" />
          <span class="nav-text">{{ t(item.label) }}</span>
          <span v-if="item.id === 'mods' && modCount" class="nav-count">{{ formatNumber(modCount) }}</span>
          <span v-if="item.id === 'review' && draftCount" :key="draftCount" class="nav-badge pop">{{ draftCount }}</span>
          <span v-if="item.id === 'history' && activeOps" :key="activeOps" class="nav-badge pop">{{ activeOps }}</span>
        </button>
      </template>

      <span class="nav-label">{{ t('navSectionLibrary') }}</span>
      <button
        v-for="item in libraryNav" :key="item.id" type="button" class="nav-item" :data-nav="item.id"
        :class="{ active: view === item.id }" :aria-current="view === item.id ? 'page' : undefined" @click="open(item.id)"
      >
        <component :is="item.icon" :size="18" aria-hidden="true" />
        <span class="nav-text">{{ t(item.label) }}</span>
        <span v-if="libraryCount(item.id)" class="nav-count">{{ libraryCount(item.id) }}</span>
      </button>

      <span class="nav-space"></span>
      <footer class="sidebar-footer">
        <span class="conn" :class="connectionTone" role="status" :title="session.backend.kind === 'mock' ? t('connMockHint') : connectionText">
          <span class="dot"></span><span class="conn-text">{{ connectionText }}</span>
        </span>
        <button v-if="state.connectError && state.connectError.code !== 'unsupported' && !state.waitingForLauncher" class="btn btn-small" type="button" @click="session.connect()">{{ t('retry') }}</button>
        <button class="icon-btn settings" type="button" aria-haspopup="dialog" :aria-label="t('settings')" :title="t('settings')" @click="settingsOpen = true">
          <Settings2 :size="18" />
        </button>
      </footer>
    </nav>

    <Transition name="modal">
      <SettingsDialog v-if="settingsOpen" @close="settingsOpen = false" />
    </Transition>

    <main class="stage">
      <div v-if="(session.backend.kind === 'mock' || devFixture) && view !== 'projects'" class="mock-banner" role="note">
        <span class="dot"></span>{{ t('connMockHint') }}
      </div>
      <div v-if="state.instanceAccess" class="notice access-status" role="status">
        <Loader :size="18" class="access-spin" />
        <span class="grow">{{ t(accessMessage[state.instanceAccess.stage], { name: state.instanceAccess.name }) }}<span class="access-bar" aria-hidden="true"></span></span>
      </div>
      <Transition name="page" :mode="motionOff ? 'default' : 'out-in'" :css="!motionOff">
        <component
          :is="shownView" v-if="shownView" :key="viewKey" v-bind="contentKind ? { kind: contentKind } : {}"
          @manage="open('mods')" @get-pack="open('packs')" @navigate="open"
        />
        <div v-else key="empty" class="empty glass">
          <span class="empty-icon"><PackageSearch :size="28" /></span>
          <h2>{{ t('noInstance') }}</h2>
          <p>{{ t('chooseInstanceHint') }}</p>
          <button class="btn btn-primary" type="button" @click="open('library')">{{ t('goToLibrary') }}</button>
        </div>
      </Transition>
    </main>
  </div>
  <Transition name="modal"><UpdateDialog v-if="appUpdate.dialogOpen && appUpdate.info?.latest" /></Transition>
  <ContextMenu />
  <DialogHost />
  </div>
</template>

<style scoped>
.frame { display: flex; flex-direction: column; height: 100vh; }
.shell { flex: 1; min-height: 0; display: grid; grid-template-columns: clamp(232px, 17vw, 260px) minmax(0, 1fr); }
.sidebar {
  display: flex; flex-direction: column; gap: 2px; padding: 12px 10px; min-height: 0; overflow-y: auto;
  background: #09111f; border-right: 1px solid var(--border-subtle);
}
.switcher {
  display: flex; align-items: center; gap: 10px; padding: 8px; margin-bottom: 8px; border-radius: 10px;
  background: var(--surface-interactive); border: 1px solid #1c2b45; color: inherit; text-align: left; cursor: pointer;
}
.switcher:hover { background: var(--surface-hover); }
.switcher-copy { flex: 1; min-width: 0; display: flex; flex-direction: column; line-height: 1.3; }
.switcher-name { font-size: 13.5px; font-weight: 600; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.switcher-meta { font-size: 12px; color: #8fa1bb; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.switcher-empty { width: 34px; height: 34px; flex: none; display: grid; place-items: center; border-radius: var(--radius-control); border: 1px dashed var(--control-border); color: var(--text-muted); }
.chev { color: var(--text-muted); }
.nav-item {
  display: flex; align-items: center; gap: 10px; width: 100%; height: 34px; padding: 0 10px; border-radius: var(--radius-control);
  border: none; background: transparent; color: #b6c3d6; cursor: pointer; text-align: left; font-size: 13.5px;
  transition: background-color var(--duration-fast) var(--ease), color var(--duration-fast) var(--ease);
}
.nav-item:hover { background: var(--surface-hover); color: var(--text); }
.nav-item.active { background: var(--surface-selected); color: #fff; }
.nav-text { flex: 1; min-width: 0; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.nav-count { font-size: 12px; color: var(--text-muted); font-variant-numeric: tabular-nums; }
.nav-badge { font-size: 12px; line-height: 20px; padding: 0 7px; border-radius: var(--radius-pill); background: var(--accent); color: #fff; font-variant-numeric: tabular-nums; }
.nav-label { font-size: 12px; color: #6f819b; padding: 16px 10px 4px; }
.nav-space { flex: 1; min-height: 16px; }
.sidebar-footer { display: flex; align-items: center; gap: 8px; padding: 10px 2px 0 4px; border-top: 1px solid var(--border-subtle); }
.conn { min-width: 0; margin-right: auto; display: inline-flex; align-items: center; gap: 6px; font-size: 12px; padding: 2px 9px; border-radius: var(--radius-pill); }
.conn .dot { width: 6px; height: 6px; }
.conn.ok { color: #6ee7b7; background: rgba(52, 211, 153, 0.12); }
.conn.warn { color: #f2c36b; background: rgba(245, 158, 11, 0.12); }
.conn.info { color: #7dd3fc; background: rgba(56, 189, 248, 0.12); }
.conn.error { color: #fca5a5; background: rgba(248, 113, 113, 0.12); }
.conn-text { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.settings { width: 32px; height: 32px; }
/* --stage-x/--stage-y let edge-to-edge children (the draft tray) cancel the padding. */
.stage { --stage-x: 28px; --stage-y: 24px; min-width: 0; min-height: 0; display: flex; flex-direction: column; gap: var(--space-3); padding: var(--stage-y) var(--stage-x); }
.stage > :deep(.view), .stage > .empty { flex: 1; min-height: 0; }
.access-status { flex-shrink: 0; }
.access-spin { animation: access-spin 1.2s linear infinite; }
@keyframes access-spin { to { transform: rotate(360deg); } }
.access-bar { display: block; position: relative; height: 3px; margin-top: 7px; border-radius: var(--radius-pill); background: var(--surface-interactive); overflow: hidden; }
.access-bar::after { content: ''; position: absolute; inset: 0 auto 0 0; width: 34%; border-radius: inherit; background: var(--accent-gradient); animation: access-slide 1.4s var(--ease) infinite; }
@keyframes access-slide { from { transform: translateX(-100%); } to { transform: translateX(300%); } }
@media (prefers-reduced-motion: reduce) { .access-spin, .access-bar::after { animation: none; } .access-bar::after { width: 100%; opacity: 0.6; } }
.mock-banner { display: inline-flex; align-items: center; gap: 8px; font-size: 0.82rem; color: #fcd34d; padding: 4px 12px; border-radius: var(--radius-pill); background: rgba(245, 158, 11, 0.1); border: 1px solid rgba(245, 158, 11, 0.25); align-self: flex-start; }

@media (max-width: 900px) {
  .shell { grid-template-columns: 1fr; grid-template-rows: auto minmax(0, 1fr); }
  .sidebar { flex-direction: row; flex-wrap: wrap; align-items: center; gap: 4px; padding: 8px; border-right: none; border-bottom: 1px solid var(--border-subtle); }
  .switcher { margin-bottom: 0; max-width: 240px; }
  .nav-item { width: auto; }
  .nav-label, .nav-space { display: none; }
  .sidebar-footer { margin-left: auto; padding: 0; border-top: none; }
  .stage { --stage-x: 16px; --stage-y: 16px; }
}
</style>
