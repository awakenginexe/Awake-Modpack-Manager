<script setup lang="ts">
import { computed, ref, watch, type Component } from 'vue';
import type { DraftChange, OptionalSuggestion, PlanAction, PlanItem } from '../backend/contract';
import { addChange, isStale, removeChange } from '../domain/draft';
import { formatNumber, t, type MessageKey } from '../i18n';
import { asError, useSession } from '../state/session';
import { toast } from '../ui/desktop';
import { opStateKey, opStateTone, planActionKey, sourceLabel } from '../ui/labels';
import {
  ArrowRight, ArrowUpCircle, Check, CircleAlert, CircleCheck, Download, FileCog, FileArchive, Info, ListChecks, Loader, Pin, Power, PowerOff,
  RefreshCw, Sparkles, Trash2, TriangleAlert, Undo2,
} from '@lucide/vue';
import Avatar from '../components/Avatar.vue';
import DependencyConflicts from '../components/DependencyConflicts.vue';
import ManualDownloads from '../components/ManualDownloads.vue';
import { mergeResolutions } from '../domain/conflicts';
import type { DependencyResolution } from '../backend/contract';
import VirtualList from '../components/VirtualList.vue';
import type { ViewId } from '../App.vue';

const emit = defineEmits<{ navigate: [ViewId] }>();
const session = useSession();
const { review, inventory } = session;
const acknowledged = ref(false);
const confirmDiscard = ref(false);
/** Restricted CurseForge files still waited for; their panel replaces the bare "not applied" error. */
const manualPending = ref(0);

const draft = computed(() => session.draft.value);
const changes = computed(() => draft.value?.changes ?? []);
const modName = computed(() => new Map((inventory.value?.mods ?? []).map((m) => [m.key, m.name])));
const stale = computed(() => review.phase === 'stale' || (!!draft.value && !!inventory.value && changes.value.length > 0 && isStale(draft.value, inventory.value.revision)));
const plan = computed(() => review.plan);
const groups = computed(() => {
  const order: PlanAction[] = ['install', 'update', 'remove', 'enable', 'disable', 'policy', 'override'];
  return order.map((action) => ({ action, items: (plan.value?.items ?? []).filter((i) => i.action === action) })).filter((g) => g.items.length);
});
const destructive = computed(() => (plan.value?.items ?? []).filter((i) => i.destructive || i.action === 'remove'));
const busy = computed(() => ['resolving', 'preparing', 'applying', 'unconfirmed'].includes(review.phase));
const canApply = computed(() =>
  review.phase === 'reviewed' && !!plan.value && !plan.value.blocked && !session.planOutdated.value
  && plan.value.items.length > 0 && (!destructive.value.length || acknowledged.value)
  && session.can('plan.apply'));

// A different plan needs a fresh acknowledgement.
watch(() => plan.value?.planHash, () => { acknowledged.value = false; });

const changeLabel: Record<DraftChange['kind'], MessageKey> = { install: 'pendingInstall', update: 'pendingUpdate', remove: 'pendingRemove', enable: 'pendingEnable', disable: 'pendingDisable', policy: 'pendingPolicy' };
/** An import plan has no draft behind it; it is reviewed as it is. */
const fromImport = computed(() => !!review.origin && !!plan.value);
/** Dependency decisions for the current draft, kept across retries until the draft changes. */
const decisions = ref<DependencyResolution[]>([]);
watch(changes, () => { decisions.value = []; });
const canResolve = computed(() => review.source === 'draft' && !!session.backend.canResolveDependencies?.());
function retryWithDecisions(resolutions: DependencyResolution[]) {
  decisions.value = mergeResolutions(decisions.value, resolutions);
  void session.validate(decisions.value);
}
/** Big groups (imports, bulk plans) are windowed so 10,000 files stay responsive. */
const BIG = 80;
const nameOf = (c: DraftChange) => (c.kind === 'install' ? c.name : modName.value.get(c.modKey) ?? c.modKey);
const severityKey = { error: 'issueError', warning: 'issueWarning', info: 'issueInfo' } as const;
const severityTone = { error: 'error', warning: 'warn', info: 'info' } as const;
const severityIcon = { error: CircleAlert, warning: TriangleAlert, info: Info } as const;
const actionIcon: Record<PlanAction, Component> = { install: Download, update: ArrowUpCircle, remove: Trash2, enable: Power, disable: PowerOff, keep: Check, policy: Pin, override: FileCog };
const changeIcon: Record<DraftChange['kind'], Component> = { install: Download, update: ArrowUpCircle, remove: Trash2, enable: Power, disable: PowerOff, policy: Pin };
/** 0 = draft, 1 = plan checked, 2 = applying/applied. */
const step = computed(() => (['applying', 'unconfirmed', 'done'].includes(review.phase) ? 2 : plan.value && !session.planOutdated.value ? 1 : 0));
/** No draft, no imported plan and nothing running: show the empty state instead of the columns. */
const empty = computed(() => !changes.value.length && !fromImport.value && review.phase !== 'done' && review.phase !== 'applying');
const modifiedShown = computed(() => session.modifiedMods.value.length > 0 && !busy.value);
/** A current plan leads; the draft list moves below it and keeps its undo buttons. */
const settled = computed(() => !!plan.value && !session.planOutdated.value);
/** Apply card counts: install, update and remove always; other actions when the plan has them. */
const counts = computed(() => {
  const always: PlanAction[] = ['install', 'update', 'remove'];
  const size = (a: PlanAction) => groups.value.find((g) => g.action === a)?.items.length ?? 0;
  return [...always.map((action) => ({ action, count: size(action) })), ...groups.value.filter((g) => !always.includes(g.action)).map((g) => ({ action: g.action, count: g.items.length }))];
});
/** One line under Apply saying what it waits for. */
const applyHint = computed((): { text: string; error?: boolean } => {
  if (!plan.value) return { text: t('planPlaceholder') };
  if (!session.can('plan.apply')) return { text: t('capabilityMissing') };
  if (plan.value.blocked) return { text: t('blockedPlan'), error: true };
  if (session.planOutdated.value) return { text: t('planNeedsCheck') };
  if (destructive.value.length && !acknowledged.value) return { text: t('applyNeedsAck') };
  return { text: t('applyHint') };
});

function undo(c: DraftChange) { if (draft.value) session.setDraft(removeChange(draft.value, c)); }
function addOptional(o: OptionalSuggestion) {
  if (draft.value) session.setDraft(addChange(draft.value, { kind: 'install', provider: o.provider, projectId: o.projectId, name: o.name }));
}
const refreshDraft = () => void session.rebaseDraft();
async function cleanMissing() {
  const gone = await session.forgetMissingMods();
  if (gone.length) toast(t('cleanMissingDone', { names: gone.join(', ') }), 'ok');
}
const fixing = ref(false);
async function fixModified(restore: boolean) {
  fixing.value = true;
  try {
    const fixed = await session.fixModifiedMods(restore);
    if (fixed.length) toast(t(restore ? 'modifiedModsRestored' : 'modifiedModsKept', { names: fixed.join(', ') }), 'ok');
  } catch (e) {
    toast(asError(e).message, 'error');
  } finally {
    fixing.value = false;
  }
}
function discard() { session.discardDraft(); confirmDiscard.value = false; }
function reasonText(i: PlanItem) {
  if (i.reason === 'required-dependency') return t('reasonRequired', { names: (i.requiredBy ?? []).join(', ') });
  if (i.reason === 'optional-dependency') return t('reasonOptional', { names: (i.requiredBy ?? []).join(', ') });
  return '';
}
</script>

<template>
  <section class="view">
    <header class="view-header">
      <div>
        <h1>{{ t('reviewTitle') }}</h1>
        <p>{{ session.instanceSource.value === 'helper' ? t('reviewSubtitleHelper') : t('reviewSubtitle') }}</p>
      </div>
      <div v-if="changes.length" class="toolbar">
        <template v-if="confirmDiscard">
          <span class="small">{{ t('discardConfirm', { count: changes.length }) }}</span>
          <button class="btn btn-small btn-danger" type="button" @click="discard"><Trash2 :size="15" />{{ t('discardDraft') }}</button>
          <button class="btn btn-small" type="button" @click="confirmDiscard = false">{{ t('cancel') }}</button>
        </template>
        <button v-else class="btn btn-ghost" type="button" :disabled="busy" @click="confirmDiscard = true"><Trash2 :size="16" />{{ t('discardDraft') }}</button>
      </div>
    </header>

    <ol class="steps" :aria-label="t('reviewTitle')">
      <li :class="{ done: step > 0, current: step === 0 }" :aria-current="step === 0 ? 'step' : undefined"><span class="step-num"><Check v-if="step > 0" :size="14" /><template v-else>1</template></span>{{ t('stepDraft') }}</li>
      <li :class="{ done: step > 1, current: step === 1 }" :aria-current="step === 1 ? 'step' : undefined"><span class="step-num"><Check v-if="step > 1" :size="14" /><template v-else>2</template></span>{{ t('stepCheck') }}</li>
      <li :class="{ done: review.phase === 'done', current: step === 2 && review.phase !== 'done' }" :aria-current="step === 2 && review.phase !== 'done' ? 'step' : undefined"><span class="step-num"><Check v-if="review.phase === 'done'" :size="14" /><template v-else>3</template></span>{{ t('stepApply') }}</li>
    </ol>

    <div v-if="review.phase === 'done'" class="notice success" role="status">
      <CircleCheck :size="20" /><strong class="grow">{{ t('applyDone') }}</strong>
      <button class="btn btn-small btn-primary" type="button" @click="session.resetReview(); emit('navigate', 'mods')">{{ t('navMods') }}<ArrowRight :size="15" /></button>
    </div>

    <div v-if="fromImport && review.phase !== 'done'" class="notice" role="status">
      <FileArchive :size="18" /><span class="grow">{{ t('importReviewNotice', { name: review.origin! }) }}</span>
    </div>

    <template v-if="empty">
      <div v-if="modifiedShown" class="notice warn" role="alert">
        <TriangleAlert :size="18" />
        <div class="grow">
          <strong>{{ t('modifiedModsTitle', { count: session.modifiedMods.value.length }) }}</strong>
          <p class="small">{{ t('modifiedModsHint', { names: session.modifiedMods.value.map((m) => m.name).join(', ') }) }}</p>
        </div>
        <button class="btn btn-small btn-primary" type="button" :disabled="fixing" @click="fixModified(true)"><Loader v-if="fixing" :size="15" class="spin" />{{ t('modifiedModsRestore') }}</button>
        <button class="btn btn-small" type="button" :disabled="fixing" :title="t('modifiedModsKeepHint')" @click="fixModified(false)">{{ t('modifiedModsKeep') }}</button>
      </div>
      <div class="empty card">
        <span class="empty-icon"><ListChecks :size="28" /></span>
        <h2>{{ t('reviewEmpty') }}</h2>
        <p>{{ t('reviewEmptyHint') }}</p>
        <div class="toolbar">
          <button class="btn" type="button" @click="emit('navigate', 'mods')">{{ t('navMods') }}</button>
          <button class="btn btn-primary" type="button" @click="emit('navigate', 'browse')">{{ t('navBrowse') }}</button>
        </div>
      </div>
    </template>

    <div v-else class="columns">
      <div class="review-main">
        <div v-if="review.phase === 'changed'" class="notice warn" role="alert">
          <TriangleAlert :size="18" /><span class="grow">{{ t('planChanged') }}</span>
          <button class="btn btn-small" type="button" @click="session.acceptChangedPlan()">{{ t('reviewChanges') }}</button>
        </div>

        <section v-if="!fromImport" class="card panel draft-panel" :class="{ settled }" :aria-label="t('draftList')">
          <h2>{{ t('draftList') }} <span class="soft">· {{ formatNumber(changes.length) }}</span></h2>
          <div v-if="stale" class="notice warn small" role="alert">
            <TriangleAlert :size="18" />
            <span class="grow">{{ review.phase === 'stale' ? t('planStale') : t('staleDraft') }}</span>
            <button class="btn btn-small" type="button" @click="refreshDraft">{{ t('staleDraftAction') }}</button>
          </div>
          <ul class="list">
            <li v-for="(c, i) in changes" :key="i" class="item">
              <Avatar :name="nameOf(c)" :size="28" />
              <span class="grow">
                <span class="item-name">{{ nameOf(c) }}</span>
                <span class="item-kind" :class="c.kind"><component :is="changeIcon[c.kind]" :size="12" />{{ t(changeLabel[c.kind]) }}<template v-if="c.kind === 'install'"> · {{ sourceLabel(c.provider) }}</template></span>
              </span>
              <button class="icon-btn" type="button" :disabled="busy" :aria-label="t('undoChange')" :title="t('undoChange')" @click="undo(c)"><Undo2 :size="15" /></button>
            </li>
          </ul>
          <template v-if="!settled">
            <button class="btn btn-primary btn-block" type="button" :disabled="busy || stale || !changes.length || !session.can('plan.validate')" @click="session.validate(decisions)">
              <Loader v-if="review.phase === 'resolving'" :size="16" class="spin" /><Sparkles v-else :size="16" />
              {{ review.phase === 'resolving' ? t('resolving') : t('resolve') }}
            </button>
            <p v-if="!session.can('plan.validate')" class="muted small">{{ t('capabilityMissing') }}</p>
          </template>
        </section>

        <section v-if="plan" class="card panel plan-panel" :aria-label="t('planTitle')" aria-live="polite">
          <div class="panel-head">
            <h2>{{ t('planTitle') }} <span class="soft">· {{ t('planCount', { count: formatNumber(plan.items.length) }) }}</span></h2>
            <button v-if="!fromImport" class="btn btn-small" type="button" :disabled="busy || stale || !changes.length || !session.can('plan.validate')" @click="session.validate(decisions)">
              <RefreshCw :size="14" :class="{ spin: review.phase === 'resolving' }" />{{ t('resolveAgain') }}
            </button>
          </div>
          <div v-if="session.planOutdated.value && review.phase !== 'done'" class="notice warn small" role="alert"><TriangleAlert :size="18" />{{ t('planNeedsCheck') }}</div>
          <p v-if="!plan.items.length" class="muted">{{ t('nothingToApply') }}</p>
          <div v-for="g in groups" :key="g.action" class="group">
            <h3 :class="g.action"><component :is="actionIcon[g.action]" :size="14" />{{ t(planActionKey[g.action]) }} · {{ formatNumber(g.items.length) }}</h3>
            <VirtualList v-if="g.items.length > BIG" class="big-list" :items="g.items" :row-height="46" :item-key="(x) => x.modKey" :label="t(planActionKey[g.action])">
              <template #default="{ item }">
                <div class="item">
                  <span class="grow"><span class="item-name" :title="item.name">{{ item.name }}</span></span>
                  <span class="versions"><span :class="item.action === 'install' ? 'to' : 'from'">{{ item.action === 'override' ? t(item.destructive ? 'overrideReplace' : 'overrideAdd') : item.to?.name ?? item.from?.name ?? '' }}</span></span>
                  <span v-if="item.destructive" class="badge warn" :title="t('destructiveTitle')"><TriangleAlert :size="12" /></span>
                </div>
              </template>
            </VirtualList>
            <ul v-else class="list">
              <li v-for="item in g.items" :key="item.modKey" class="item">
                <Avatar v-if="item.action !== 'override'" :name="item.name" :size="32" />
                <span class="grow">
                  <span class="item-name">{{ item.name }}</span>
                  <span v-if="item.reason !== 'requested'" class="muted small">{{ reasonText(item) }}</span>
                </span>
                <span class="versions">
                  <template v-if="item.action === 'update'"><span class="from">{{ item.from?.name ?? t('noVersion') }}</span><ArrowRight :size="12" /><span class="to">{{ item.to?.name }}</span></template>
                  <span v-else-if="item.action === 'install' || item.action === 'policy'" class="to">{{ item.to?.name }}</span>
                  <span v-else-if="item.action === 'override'" :class="item.destructive ? 'from' : 'to'">{{ t(item.destructive ? 'overrideReplace' : 'overrideAdd') }}</span>
                  <span v-else class="from">{{ item.from?.name ?? t('noVersion') }}</span>
                </span>
                <span v-if="item.destructive" class="badge warn" :title="t('destructiveTitle')"><TriangleAlert :size="12" /></span>
              </li>
            </ul>
          </div>
        </section>

        <section v-if="plan?.optional.length" class="card panel" :aria-label="t('optionalTitle')">
          <div>
            <h2>{{ t('optionalTitle') }}</h2>
            <p class="muted small">{{ t('optionalHint') }}</p>
          </div>
          <ul class="list">
            <li v-for="o in plan.optional" :key="o.projectId" class="item">
              <Avatar :name="o.name" :size="32" />
              <span class="grow"><span class="item-name">{{ o.name }}</span><span class="muted small">{{ t('reasonOptional', { names: o.suggestedBy.join(', ') }) }}</span></span>
              <button class="btn btn-small" type="button" :disabled="busy" @click="addOptional(o)">{{ t('addOptional') }}</button>
            </li>
          </ul>
        </section>

        <div v-if="review.operation" class="card operation">
          <div class="op-row">
            <span class="badge" :class="opStateTone[review.operation.state]">{{ t(opStateKey[review.operation.state]) }}</span>
            <span class="muted small">{{ Math.round((review.operation.state === 'completed' ? 1 : review.operation.progress ?? 0) * 100) }}%</span>
          </div>
          <div class="progress"><span :style="{ width: `${Math.round((review.operation.state === 'completed' ? 1 : review.operation.progress ?? 0) * 100)}%` }"></span></div>
          <p v-if="review.operation.error" class="small">{{ review.operation.error.message }}</p>
          <p v-if="review.operation.recovery" class="small">{{ review.operation.recovery.message }}</p>
        </div>

        <p v-if="review.phase === 'applying' && !review.operation" class="notice small" role="status"><Loader :size="16" class="spin" />{{ t('applyAccepted') }}</p>
        <p v-if="review.phase === 'unconfirmed'" class="notice warn small" role="status"><Loader :size="16" class="spin" />{{ t('applyLostReply') }}</p>
        <DependencyConflicts v-if="review.phase === 'failed' && review.error?.code === 'dependency-conflict'" :error="review.error" :can-resolve="canResolve" :busy="busy" @retry="retryWithDecisions" />
        <ManualDownloads v-if="!fromImport" v-model:pending="manualPending" />
        <div v-if="review.phase === 'failed' && review.error?.code !== 'dependency-conflict' && !manualPending" class="notice error" role="alert">
          <CircleAlert :size="18" />
          <div class="grow">
            <strong>{{ t('applyFailed') }}</strong>
            <p v-if="session.missingTracked.value" class="small">{{ t('cleanMissingHint') }}</p>
            <details v-if="review.error"><summary class="small">{{ t('technicalDetails') }}</summary><code class="small">{{ review.error.code }}: {{ review.error.message }}</code></details>
          </div>
          <button v-if="session.missingTracked.value" class="btn btn-small" type="button" @click="cleanMissing">{{ t('cleanMissing') }}</button>
        </div>
      </div>

      <div class="review-side">
        <section v-if="modifiedShown || plan" class="card panel check-card" :class="{ alert: modifiedShown || plan?.blocked }" :aria-label="t('issues')">
          <h2>{{ t('issues') }}</h2>
          <div v-if="modifiedShown" class="modified" role="alert">
            <strong>{{ t('modifiedModsTitle', { count: session.modifiedMods.value.length }) }}</strong>
            <p class="small">{{ t('modifiedModsHint', { names: session.modifiedMods.value.map((m) => m.name).join(', ') }) }}</p>
            <div class="row-actions">
              <button class="btn btn-small btn-primary" type="button" :disabled="fixing" @click="fixModified(true)"><Loader v-if="fixing" :size="15" class="spin" />{{ t('modifiedModsRestore') }}</button>
              <button class="btn btn-small" type="button" :disabled="fixing" :title="t('modifiedModsKeepHint')" @click="fixModified(false)">{{ t('modifiedModsKeep') }}</button>
            </div>
          </div>
          <ul v-if="plan?.issues.length" class="issues">
            <li v-for="(issue, i) in plan.issues" :key="i" :class="severityTone[issue.severity]">
              <component :is="severityIcon[issue.severity]" :size="16" />
              <span class="grow"><strong class="sev">{{ t(severityKey[issue.severity]) }}</strong> {{ issue.message }}</span>
            </li>
          </ul>
          <p v-else-if="plan && !modifiedShown && !plan.blocked" class="clear"><CircleCheck :size="16" />{{ t('planClear') }}</p>
        </section>

        <section class="card panel apply-card" :aria-label="t('stepApply')">
          <h2>{{ t('stepApply') }}</h2>
          <dl v-if="plan" class="counts">
            <template v-for="c in counts" :key="c.action"><dt>{{ t(planActionKey[c.action]) }}</dt><dd>{{ formatNumber(c.count) }}</dd></template>
          </dl>
          <div v-if="plan && destructive.length && !plan.blocked" class="ack">
            <strong>{{ t('destructiveTitle') }}</strong>
            <label class="check"><input v-model="acknowledged" type="checkbox" /><span>{{ t('destructiveConfirm') }}</span></label>
          </div>
          <button class="btn btn-primary btn-block apply-btn" type="button" :disabled="!canApply" @click="session.apply()">
            <Loader v-if="review.phase === 'preparing'" :size="18" class="spin" /><Check v-else :size="18" />
            {{ review.phase === 'preparing' ? t('preparing') : plan ? t('apply', { count: formatNumber(plan.items.length) }) : t('stepApply') }}
          </button>
          <p class="hint" :class="{ error: applyHint.error }">{{ applyHint.text }}</p>
        </section>
      </div>
    </div>
  </section>
</template>

<style scoped>
.view { overflow-y: auto; padding-right: 4px; }
.steps { list-style: none; margin: 0; padding: 0; display: flex; gap: 8px 12px; align-items: center; flex-wrap: wrap; }
.steps li { display: inline-flex; align-items: center; gap: 8px; color: var(--text-muted); font-size: 13.5px; font-weight: 500; }
.steps li + li::before { content: ''; width: 40px; height: 1px; background: var(--control-border); margin-right: 4px; }
.step-num { display: inline-grid; place-items: center; width: 24px; height: 24px; border-radius: 50%; border: 1px solid var(--control-border); font-size: 12px; font-weight: 700; }
.steps li.current { color: var(--text); }
.steps li.current .step-num { background: var(--accent); border-color: var(--accent); color: #fff; }
.steps li.done { color: var(--text-secondary); }
.steps li.done .step-num { background: var(--accent-subtle); border-color: var(--accent-text); color: #fff; }
.columns { display: flex; flex-wrap: wrap; align-items: flex-start; gap: 20px; }
.review-main { flex: 999 1 460px; min-width: 0; display: flex; flex-direction: column; gap: 16px; }
/* The side column follows the scroll, so Apply stays in reach beside a long plan. */
.review-side { flex: 1 1 320px; min-width: 0; display: flex; flex-direction: column; gap: 16px; position: sticky; top: 0; }
.panel { display: flex; flex-direction: column; gap: 12px; padding: 16px; background: var(--glass); }
.panel h2 { font-size: 15px; font-weight: 600; }
.draft-panel.settled { order: 1; }
.soft { font-weight: 400; color: #8fa1bb; }
.panel-head { display: flex; align-items: center; gap: 12px; }
.panel-head h2 { flex: 1; min-width: 0; }
.group h3 { display: flex; align-items: center; gap: 6px; font-size: 12.5px; font-weight: 600; margin-bottom: 4px; }
.install, .enable { color: #6ee7b7; }
.update { color: #93c5fd; }
.remove { color: #fca5a5; }
.disable { color: #f2c36b; }
.policy { color: #c4b5fd; }
.override { color: #fcd34d; }
.big-list { height: 360px; flex: none; }
.big-list .item { height: 42px; }
.list { list-style: none; margin: 0; padding: 0; display: flex; flex-direction: column; max-height: 360px; overflow-y: auto; }
.item { display: flex; align-items: center; gap: 12px; padding: 8px 0; border-bottom: 1px solid #111c30; }
.item:last-child { border-bottom: none; }
.item .grow { display: flex; flex-direction: column; min-width: 0; line-height: 1.3; }
.item-name { font-weight: 600; font-size: 13.5px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.item-kind { display: inline-flex; align-items: center; gap: 4px; font-size: 12.5px; }
.grow { flex: 1; min-width: 0; }
.versions { display: inline-flex; align-items: center; gap: 6px; font-variant-numeric: tabular-nums; font-size: 13px; white-space: nowrap; color: #b6c3d6; }
.versions svg { color: #7f91ab; }
.versions .to { color: var(--text); font-weight: 600; }
.check-card.alert { border-color: rgba(248, 113, 113, 0.35); }
.modified { display: flex; flex-direction: column; gap: 6px; }
.modified p { color: #b6c3d6; }
.row-actions { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 4px; }
.issues { list-style: none; margin: 0; padding: 0; display: flex; flex-direction: column; gap: 6px; max-height: 320px; overflow-y: auto; }
.issues li { display: flex; gap: 8px; align-items: flex-start; padding: 8px 10px; border-radius: var(--radius-control); font-size: 13px; background: var(--surface-interactive); }
.issues li.error { background: rgba(248, 113, 113, 0.1); color: #fecaca; }
.issues li.error svg { color: #fca5a5; }
.issues li.warn svg { color: #f2c36b; }
.issues li.info svg { color: #93c5fd; }
.sev { margin-right: 4px; }
.clear { display: flex; align-items: center; gap: 8px; font-size: 13px; color: #6ee7b7; }
.counts { margin: 0; display: grid; grid-template-columns: minmax(0, 1fr) auto; gap: 6px 12px; font-size: 13.5px; }
.counts dt { color: #8fa1bb; }
.counts dd { margin: 0; font-weight: 600; font-variant-numeric: tabular-nums; }
.ack { display: flex; flex-direction: column; gap: 8px; padding: 12px; border-radius: 10px; background: rgba(245, 158, 11, 0.07); border: 1px solid rgba(245, 158, 11, 0.28); font-size: 13px; }
.ack strong { font-weight: 600; color: #f2c36b; }
.ack .check { align-items: flex-start; color: #d5deea; }
.ack .check input { flex: none; margin-top: 2px; }
.apply-btn { min-height: 40px; }
.hint { font-size: 12.5px; color: #8fa1bb; }
.hint.error { color: #fca5a5; }
.operation { display: flex; flex-direction: column; gap: var(--space-2); padding: 16px; background: var(--glass); }
.op-row { display: flex; justify-content: space-between; align-items: center; }
.spin { animation: spin 1s linear infinite; }
@keyframes spin { to { transform: rotate(360deg); } }
</style>
