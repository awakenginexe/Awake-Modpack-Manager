<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref } from 'vue';
import { ArrowLeft, ArrowRight, ArrowUpCircle, Copy, Loader, Minus, Square, X } from '@lucide/vue';
import { isDesktopHost } from '../backend/launcher/transport';
import { t } from '../i18n';
import { appUpdate, updateAvailable, updateNow } from '../state/appUpdate';
import { useSession } from '../state/session';
import awakeLogo from '../assets/brand/modpack-manager.png';
import pkg from '../../package.json';

defineProps<{ canBack: boolean; canForward: boolean; activeOps: number }>();
defineEmits<{ back: []; forward: []; history: [] }>();

const session = useSession();
const desktop = isDesktopHost();
const maximized = ref(false);
const win = computed(() => import('@tauri-apps/api/window').then((m) => m.getCurrentWindow()));
let stop: (() => void) | undefined;
onMounted(async () => {
  if (!desktop) return;
  const w = await win.value;
  const sync = async () => { maximized.value = await w.isMaximized(); };
  await sync();
  stop = await w.onResized(() => void sync());
});
onBeforeUnmount(() => stop?.());
const act = async (f: 'minimize' | 'toggleMaximize' | 'close') => { (await win.value)[f](); };
</script>

<template>
  <header class="titlebar" :class="{ desktop }" data-tauri-drag-region>
    <img :src="awakeLogo" alt="" class="logo" width="20" height="20" data-tauri-drag-region />
    <span class="brand" data-tauri-drag-region>Modpack Manager</span>
    <span class="version" data-tauri-drag-region>{{ pkg.version }}</span>
    <nav class="nav" :aria-label="t('titleNavigation')">
      <button class="tb-btn" type="button" :disabled="!canBack" :title="t('titleBack')" :aria-label="t('titleBack')" @click="$emit('back')"><ArrowLeft :size="16" /></button>
      <button class="tb-btn" type="button" :disabled="!canForward" :title="t('titleForward')" :aria-label="t('titleForward')" @click="$emit('forward')"><ArrowRight :size="16" /></button>
    </nav>
    <div class="spacer" data-tauri-drag-region></div>
    <button v-if="activeOps" class="pill" type="button" :title="t('titleWorking', { count: activeOps })" @click="$emit('history')"><Loader :size="13" class="spin" />{{ activeOps }}</button>
    <button v-if="updateAvailable" class="pill accent" type="button" :title="t('titleUpdate', { version: appUpdate.info!.latest!.version })" @click="updateNow(session)"><ArrowUpCircle :size="14" />{{ t('titleUpdateNow', { version: appUpdate.info!.latest!.version }) }}</button>
    <div v-if="desktop" class="window" role="group" :aria-label="t('titleWindow')">
      <button class="win" type="button" :title="t('titleMinimize')" :aria-label="t('titleMinimize')" @click="act('minimize')"><Minus :size="16" :stroke-width="1.6" /></button>
      <button class="win" type="button" :title="t(maximized ? 'titleRestore' : 'titleMaximize')" :aria-label="t(maximized ? 'titleRestore' : 'titleMaximize')" @click="act('toggleMaximize')">
        <Copy v-if="maximized" :size="13" :stroke-width="1.6" /><Square v-else :size="13" :stroke-width="1.6" />
      </button>
      <button class="win close" type="button" :title="t('titleClose')" :aria-label="t('titleClose')" @click="act('close')"><X :size="16" :stroke-width="1.6" /></button>
    </div>
  </header>
</template>

<style scoped>
.titlebar { height: 40px; flex-shrink: 0; display: flex; align-items: center; gap: 2px; padding: 0 12px; background: #050a13; border-bottom: 1px solid var(--border-subtle); }
.titlebar.desktop { padding-right: 0; }
.logo { margin-right: 8px; -webkit-user-drag: none; }
.brand { font-size: 13px; font-weight: 600; white-space: nowrap; }
.version { font-size: 12px; color: var(--text-muted); margin-left: 6px; }
.nav { display: flex; gap: 2px; margin-left: 12px; }
.tb-btn { width: 32px; height: 32px; display: grid; place-items: center; border: none; border-radius: var(--radius-small); background: transparent; color: var(--text-secondary); }
.tb-btn:hover:not(:disabled) { background: var(--surface-hover); color: var(--text); }
.tb-btn:disabled { color: #3a4a63; }
.spacer { flex: 1; align-self: stretch; }
.pill { display: inline-flex; align-items: center; gap: 6px; height: 26px; padding: 0 10px; margin-left: 6px; border-radius: var(--radius-pill); border: 1px solid var(--control-border); background: var(--surface-interactive); color: var(--text-secondary); font: inherit; font-size: 0.82rem; }
.pill:hover { color: var(--text); background: var(--surface-hover); }
.pill.accent { color: #fff; border-color: var(--accent-text); background: var(--accent-subtle); }
.pill.accent:hover { background: rgba(37, 99, 235, 0.3); }
.spin { animation: spin 1.2s linear infinite; }
@keyframes spin { to { transform: rotate(360deg); } }
.window { display: flex; align-self: stretch; margin-left: 8px; }
.win { width: 46px; display: grid; place-items: center; border: none; background: transparent; color: var(--text-secondary); }
.win:hover { background: var(--surface-hover); color: var(--text); }
.win.close:hover { background: #c42b1c; color: #fff; }
</style>
