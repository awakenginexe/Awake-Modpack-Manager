<script setup lang="ts">
import { computed } from 'vue';
import { X } from '@lucide/vue';
import type { DraftChange } from '../backend/contract';
import { removeChange } from '../domain/draft';
import { formatNumber, t } from '../i18n';
import { useSession } from '../state/session';
import { confirmDialog } from '../ui/desktop';
import { planActionKey } from '../ui/labels';

const emit = defineEmits<{ navigate: ['review'] }>();
const session = useSession();
const { review, inventory } = session;

const changes = computed(() => session.draft.value?.changes ?? []);
const busy = computed(() => ['resolving', 'preparing', 'applying', 'unconfirmed'].includes(review.phase));
const modName = computed(() => new Map((inventory.value?.mods ?? []).map((m) => [m.key, m.name])));
const nameOf = (c: DraftChange) => (c.kind === 'install' ? c.name : modName.value.get(c.modKey) ?? c.modKey);
const keyOf = (c: DraftChange) => `${c.kind}:${c.kind === 'install' ? c.projectId : c.modKey}`;

function drop(c: DraftChange) {
  if (session.draft.value) session.setDraft(removeChange(session.draft.value, c));
}

async function discard() {
  const ok = await confirmDialog({ title: t('discardConfirm', { count: formatNumber(changes.value.length) }), confirm: t('discardDraft'), cancel: t('cancel'), danger: true });
  if (ok) session.discardDraft();
}
</script>

<template>
  <section class="tray" :aria-label="t('navReview')">
    <div class="tray-copy">
      <strong>{{ changes.length ? t('draftPending', { count: formatNumber(changes.length) }) : t('draftEmpty') }}</strong>
      <span>{{ t('draftTrayHint') }}</span>
    </div>
    <ul class="tray-chips">
      <li v-for="c in changes" :key="keyOf(c)" class="tray-chip">
        <span class="verb" :class="c.kind">{{ t(planActionKey[c.kind]) }}</span>
        <span class="name">{{ nameOf(c) }}</span>
        <button class="chip-x" type="button" :title="t('undoChange')" :aria-label="`${t('undoChange')}: ${t(planActionKey[c.kind])} ${nameOf(c)}`" :disabled="busy" @click="drop(c)">
          <X :size="12" :stroke-width="2.4" aria-hidden="true" />
        </button>
      </li>
    </ul>
    <div class="tray-actions">
      <button class="btn tray-discard" type="button" :disabled="!changes.length || busy" @click="discard">{{ t('discardDraft') }}</button>
      <button class="btn btn-primary tray-review" type="button" :disabled="!changes.length" @click="emit('navigate', 'review')">{{ t('navReview') }}</button>
    </div>
  </section>
</template>

<style scoped>
.tray {
  flex: none; display: flex; flex-wrap: wrap; align-items: center; gap: 10px 16px;
  margin: 0 calc(-1 * var(--stage-x, 28px)) calc(-1 * var(--stage-y, 24px));
  padding: 12px var(--stage-x, 28px); background: #0b1527; border-top: 1px solid #1c2b45;
}
.tray-copy { flex: none; display: flex; flex-direction: column; line-height: 1.3; }
.tray-copy span { font-size: 12.5px; color: #8fa1bb; }
/* Only the chips scroll (5 rows at most, fewer on short windows), so the title and both buttons stay in view
   however long the draft is. The 200px basis keeps the tray on one row down to the 980px minimum window width. */
.tray-chips {
  flex: 1 1 200px; min-width: 0; max-height: min(20vh, 164px); overflow-y: auto;
  display: flex; flex-wrap: wrap; gap: 6px; list-style: none; margin: 0; padding: 0;
}
.tray-chip {
  display: inline-flex; align-items: center; gap: 6px; max-width: 100%; height: 28px; padding: 0 2px 0 10px;
  border-radius: 6px; background: #13213a; font-size: 12.5px; color: #d5deea;
}
.tray-chip .name { min-width: 0; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.verb { font-weight: 600; white-space: nowrap; }
.verb.install, .verb.enable { color: #6ee7b7; }
.verb.update { color: #93c5fd; }
.verb.remove { color: #fca5a5; }
.verb.disable { color: #f2c36b; }
.verb.policy { color: #c4b5fd; }
.chip-x {
  flex: none; width: 24px; height: 24px; display: grid; place-items: center;
  background: transparent; border: 0; border-radius: 4px; color: #8fa1bb; cursor: pointer;
}
.chip-x:hover:not(:disabled) { background: #1c2b45; color: var(--text); }
.chip-x:disabled { cursor: default; opacity: .5; }
.tray-actions { flex: none; display: flex; gap: 10px; margin-left: auto; }
</style>
