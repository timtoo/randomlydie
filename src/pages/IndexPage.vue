<script lang="ts">
import {
  computed,
  defineComponent,
  ref,
  onMounted,
  onUnmounted,
  watch,
} from 'vue';
import { useRouter, useRoute } from 'vue-router';
import { Platform } from 'quasar';
import { App } from '@capacitor/app';
import type { BackButtonListenerEvent } from '@capacitor/app';
import type { PluginListenerHandle } from '@capacitor/core';
import { rollHistoryType, consoleSubmitType } from 'src/lib/models';
import { MODE_ID, MODE, mode_by_name } from 'src/lib/modes';
import { Die } from 'src/lib/die';
import GeneratorSettingsDialog from 'components/GeneratorSettingsDialog.vue';
import ModePickerDialog from 'components/ModePickerDialog.vue';
import HistoryList from 'src/components/HistoryList.vue';
import PreviousRolls from 'components/PreviousRolls.vue';
import QuickButtons from 'components/QuickButtons.vue';
import RollDisplay from 'components/RollDisplay.vue';
import DieConsole from 'components/DieConsole.vue';
import DebugDie from 'components/DebugDie.vue';
import TimerBar from 'components/TimerBar.vue';
import { onKeyStroke, useStorage } from '@vueuse/core';
import { useLastRoll } from 'src/composables/useLastRoll';
import { useClearHistory } from 'src/composables/useClearHistory';
import { useResetApp } from 'src/composables/useResetApp';
import { computeEffectiveScale } from 'src/lib/display-scale';
import { version } from '../../package.json';

const DEFAULT_QUANTITY = 2;
const DEFAULT_MIN = 1;
const DEFAULT_MAX = 6;
const MAX_QUANTITY = 100;
const MAX_DICE = 12;
const MAX_HISTORY = MAX_QUANTITY * 5;
const { lastRollDisplay } = useLastRoll();
const { clearHistoryTrigger } = useClearHistory();
const { resetAppTrigger } = useResetApp();

function letsroll(
  die: Die,
  mode: MODE_ID,
  rolls: rollHistoryType[],
  quantity?: number,
  min?: number,
  max?: number,
): Die {
  const title_divider = ' | ';
  if (quantity !== undefined && quantity !== die.dice) die.dice = quantity;

  die.roll();
  const newDie = die.clone();

  rolls.unshift({
    label: die.toString(),
    chipLabel: MODE[mode].chipLabel(die),
    display: MODE[mode].displayMulti(die),
    dice: [{ die: die, mode: mode }],
    die: die,
    mode: mode,
    isMulti: false,
    time: new Date(),
  });

  if (rolls.length > MAX_HISTORY) rolls.pop();

  const title_divider_index = document.title.lastIndexOf(title_divider);
  if (title_divider_index >= 0) {
    document.title = document.title.slice(
      title_divider_index + title_divider.length,
    );
  }
  document.title = `${rolls[0].display}${title_divider}${rolls[0].label}${title_divider}${document.title}`;
  lastRollDisplay.value = rolls[0].display;

  return newDie;
}

function formatMultiRollChipLabel(
  entries: { die: Die; mode: MODE_ID }[],
): string {
  return entries
    .map((e, i) => {
      if (i === 0) return e.die.toString();
      const op = e.die.operator || '+';
      return ` ${op} ${e.die.toString()}`;
    })
    .join('');
}

function formatMultiRollDisplay(
  entries: { die: Die; mode: MODE_ID }[],
): string {
  const numericEntries = entries.filter(
    ({ mode }) => MODE[mode].number_base !== 0,
  );
  if (numericEntries.length > 0) {
    let grandTotal = numericEntries[0].die.getResult();
    for (let i = 1; i < numericEntries.length; i++) {
      const val = numericEntries[i].die.getResult();
      const op = numericEntries[i].die.operator || '+';
      switch (op) {
        case '+':
          grandTotal += val;
          break;
        case '-':
          grandTotal -= val;
          break;
        case '×':
          grandTotal *= val;
          break;
        case '/':
          grandTotal /= val;
          break;
      }
    }
    const subtotals = numericEntries.map(({ die, mode }) =>
      MODE[mode].historyValue(die.getResult(), die.max, die.mod),
    );
    const subtotalStr = subtotals
      .map((v, i) => {
        if (i === 0) return v;
        const op = numericEntries[i].die.operator || '+';
        return `${op} ${v}`;
      })
      .join(' ');
    return `${grandTotal.toLocaleString()} (${subtotalStr})`;
  }

  const values: string[] = [];
  for (const { die, mode } of entries) {
    const modeObj = MODE[mode];
    const repeatCount = die.repeat || 1;
    for (let r = 1; r <= repeatCount; r++) {
      const throwValues = die.getThrow(r);
      for (const v of throwValues) {
        values.push(modeObj.historyValue(v, die.max, die.mod));
      }
    }
  }
  return values.join(' · ');
}

function letsrollMulti(
  entries: { die: Die; mode: MODE_ID }[],
  rolls: rollHistoryType[],
): void {
  const title_divider = ' | ';
  const rolledEntries = entries.map((e) => {
    const die = e.die.clone();
    die.roll();
    return { die: die, mode: e.mode };
  });

  const label = formatMultiRollChipLabel(rolledEntries);
  const display = formatMultiRollDisplay(rolledEntries);

  rolls.unshift({
    label: label,
    chipLabel: label,
    display: display,
    dice: rolledEntries,
    die: rolledEntries[0].die,
    mode: rolledEntries[0].mode,
    isMulti: true,
    time: new Date(),
  });

  if (rolls.length > MAX_HISTORY) rolls.pop();

  const title_divider_index = document.title.lastIndexOf(title_divider);
  if (title_divider_index >= 0) {
    document.title = document.title.slice(
      title_divider_index + title_divider.length,
    );
  }
  document.title = `${rolls[0].display}${title_divider}${rolls[0].label}${title_divider}${document.title}`;
  lastRollDisplay.value = rolls[0].display;
}

export default defineComponent({
  name: 'IndexPage',
  props: {
    options: Object,
  },

  components: {
    QuickButtons,
    RollDisplay,
    PreviousRolls,
    HistoryList,
    GeneratorSettingsDialog,
    ModePickerDialog,
    DieConsole,
    TimerBar,
    DebugDie,
  },
  setup(props) {
    const _rolls: rollHistoryType[] = [];
    const die = ref(new Die(DEFAULT_MIN, DEFAULT_MAX, DEFAULT_QUANTITY));
    const rolls = ref(_rolls);
    const lastUpdate = ref(new Date());
    const console_active = ref(false);
    const consoleRef = ref<{
      submitForModeChange: (mode: number) => boolean;
      submitValue: (value: string) => void;
    } | null>(null);
    const console_error = ref('');
    const preConsoleMode = ref(MODE_ID.default);
    const aboutDialogOpen = ref(false);
    const afrender = ref(0);
    const slideshow = ref(false);
    const router = useRouter();
    const route = useRoute();
    const reset_confirm_dialog = ref(false);
    const settingsDialogOpen = ref(false);
    const modeDialogOpen = ref(false);
    const showPrevious = useStorage('rd-show-previous', false);
    const showHistory = useStorage('rd-show-history', false);
    const lastMode = useStorage<number>('rd-last-mode', MODE_ID.dice);
    const lastNotationPerMode = useStorage<Record<string, string>>(
      'rd-last-notation',
      {},
    );
    const mode = ref(lastMode.value);
    const multiDice = ref<{ die: Die; mode: MODE_ID }[] | null>(null);
    // UI lock state: displayed die position -> locked value. The dice notation
    // only keeps the locked values (die.lockedValues, applied from the front),
    // so positions are re-synced to the front after every roll.
    const lockedDice = ref<Map<number, number>>(new Map());

    function isMultiRollActive(): boolean {
      return multiDice.value !== null && multiDice.value.length > 1;
    }

    function setMultiDice(entries: { die: Die; mode: MODE_ID }[] | null) {
      multiDice.value = entries;
    }

    function clearMultiDice() {
      multiDice.value = null;
    }

    function saveModeNotation(m = mode.value) {
      if (die.value) {
        lastNotationPerMode.value[m] = die.value.toString();
      }
      lastMode.value = m;
    }

    watch(clearHistoryTrigger, () => {
      rolls.value = [];
      lastNotationPerMode.value = {};
      lastMode.value = MODE_ID.dice;
    });

    const slideshow_delay = computed(() => {
      return (props.options?.slideshow_delay || 5) * 1000;
    });

    const fabStyle = computed(() => {
      const pos = props.options?.fab_position || 'bottom-right';
      if (pos === 'none') {
        return { display: 'none' };
      }
      const base = {
        position: 'fixed' as const,
        zIndex: 1000,
        display: 'flex',
        alignItems: 'center',
        gap: '12px',
      };
      const maxW = 720;
      const pad = 16;
      const margin =
        'max(' +
        pad +
        'px, calc((100vw - ' +
        maxW +
        'px) / 2 + ' +
        pad +
        'px))';
      switch (pos) {
        case 'bottom-left':
          return { ...base, bottom: '20px', left: margin };
        case 'top-right':
          return { ...base, top: '60px', right: margin };
        case 'top-left':
          return { ...base, top: '60px', left: margin };
        default:
          return { ...base, bottom: '20px', right: margin };
      }
    });

    watch(
      () => route.params,
      () => handleURLChange(),
    );

    const lastRoll = computed(() => {
      return rolls.value.length > 0 ? rolls.value[0] : null;
    });

    const dice_count = computed(() => {
      return rolls.value.length > 0 ? rolls.value[0].die.dice : 0;
    });

    const displayItems = computed(() => {
      if (!lastRoll.value) return [];
      const items: {
        value: number;
        index: number;
        repeatIndex: number;
        entryIndex: number;
        combinedMod?: number;
        die: Die;
        mode: MODE_ID;
      }[] = [];
      let entryIndex = 0;
      for (const entry of lastRoll.value.dice) {
        const die = entry.die;
        const mode = entry.mode;
        const repeatCount = die.repeat || 1;
        for (let r = 0; r < repeatCount; r++) {
          const throwValues = die.getThrow(r + 1);
          throwValues.forEach((value, index) => {
            items.push({ value, index, repeatIndex: r, entryIndex, die, mode });
          });
          if (MODE[mode].number_base !== 0) {
            if (die.mult !== 1 && die.mod !== 0) {
              items.push({
                value: die.mult,
                index: throwValues.length,
                repeatIndex: r,
                entryIndex,
                die,
                mode,
                combinedMod: die.mod,
              });
            } else {
              if (die.mult !== 1) {
                items.push({
                  value: die.mult,
                  index: throwValues.length,
                  repeatIndex: r,
                  entryIndex,
                  die,
                  mode,
                });
              }
              if (die.mod !== 0) {
                items.push({
                  value: die.mod,
                  index: throwValues.length + (die.mult !== 1 ? 1 : 0),
                  repeatIndex: r,
                  entryIndex,
                  die,
                  mode,
                });
              }
            }
          }
        }
        entryIndex++;
      }
      return items;
    });

    const displayItemCount = computed(() => {
      if (!lastRoll.value) return 1;
      return displayItems.value.length;
    });

    const displayScale = computed(() =>
      computeEffectiveScale(
        displayItemCount.value,
        props.options?.resultScale ?? 100,
      ),
    );
    const displayGap = computed(() => `${0.5 * displayScale.value}rem`);

    const showRollTotal = computed(() => {
      if (!lastRoll.value) return false;
      if (lastRoll.value.isMulti) {
        return lastRoll.value.dice.some(
          ({ mode }) => MODE[mode].number_base !== 0,
        );
      }
      const m = MODE[lastRoll.value.mode];
      // Show total for numeric modes when there are multiple dice,
      // or when modifiers/multipliers/repeats make the result differ from raw sum
      if (!m.number_base) return false;
      const d = lastRoll.value.die;
      const throws = d.getThrow();
      const rawSum = throws.reduce((a, b) => a + b, 0);
      // there is more than one throw, or a mod, or a mult (dividing rounds up).
      return throws.length > 1 || d.getResult() !== rawSum || d.mult !== 1;
    });

    const rollTotal = computed(() => {
      if (!lastRoll.value) return '';
      if (lastRoll.value.isMulti) {
        return formatMultiRollDisplay(lastRoll.value.dice);
      }
      const m = MODE[lastRoll.value.mode];
      return m.formatValue(lastRoll.value.die.getResult());
    });

    function handleURLChange() {
      const modeParam = Array.isArray(route.params.mode)
        ? route.params.mode[0]
        : route.params.mode;
      const dieParam = Array.isArray(route.params.die)
        ? route.params.die[0]
        : route.params.die;

      if (!modeParam || !dieParam) return;

      const modeParts = modeParam.split(',').filter((s) => s.trim());
      const dieParts = dieParam.split(',').filter((s) => s.trim());
      if (modeParts.length !== dieParts.length) return;

      const entries: { die: Die; mode: MODE_ID }[] = [];
      for (let i = 0; i < modeParts.length; i++) {
        const modeObj = mode_by_name(modeParts[i]);
        if (!modeObj) return;
        const notation = dieParts[i].trim();
        if (!notation) return;
        try {
          const new_die = new Die(notation);
          entries.push({ die: new_die, mode: modeObj.id });
        } catch {
          console.log('Could not parse die: ', notation);
          return;
        }
      }

      if (entries.length === 0) return;

      if (entries.length === 1) {
        die.value = entries[0].die;
        mode.value = entries[0].mode;
        clearMultiDice();
      } else {
        setMultiDice(entries);
        die.value = entries[0].die.clone();
        mode.value = entries[0].mode;
      }
    }

    let backButtonHandle: PluginListenerHandle | null = null;
    let backButtonReady: Promise<PluginListenerHandle> | null = null;

    onMounted(() => {
      handleURLChange();
      const storedNotation = lastNotationPerMode.value[mode.value];
      if (storedNotation) {
        try {
          die.value = new Die(storedNotation);
        } catch {
          // fall through to default
        }
      }
      if (props.options?.rollOnStart) {
        bigButtonClick();
      }

      if (Platform.is.capacitor) {
        backButtonReady = App.addListener(
          'backButton',
          (e: BackButtonListenerEvent) => {
            if (console_active.value) {
              closeConsole();
            } else if (e.canGoBack) {
              window.history.back();
            } else {
              void App.exitApp();
            }
          },
        );
        backButtonReady.then((handle) => {
          backButtonHandle = handle;
        });
      }
    });

    onUnmounted(() => {
      backButtonReady?.then((handle) => {
        void handle.remove();
      });
    });

    function updateURL(replace = true) {
      const r = lastRoll.value;
      if (!r) return;
      if (r.isMulti && r.dice.length > 1) {
        const modeStr = r.dice.map((e) => MODE[e.mode].name_stripped).join(',');
        const dieStr = r.dice.map((e) => e.die.toString()).join(',');
        router.push({ path: `/roll/${modeStr}/${dieStr}`, replace });
      } else {
        router.push({
          path: `/roll/${MODE[r.mode].name_stripped}/${r.label}`,
          replace,
        });
      }
    }

    function toggleSlideshow() {
      slideshow.value = !slideshow.value;
      if (slideshow.value) {
        bigButtonClick();
        window.scrollTo({ top: 0, behavior: 'smooth' });
      }
      console.log('Slideshow now ', slideshow.value);
    }

    // long press toggles only the pressed die; lockedValues is rebuilt from
    // the locked positions in left-to-right order
    function handleLockToggle(item: { index: number; repeatIndex: number }) {
      if (!lastRoll.value || lastRoll.value.isMulti) return;
      const locks = new Map(lockedDice.value);
      if (locks.has(item.index)) {
        locks.delete(item.index);
      } else {
        const throwValues = lastRoll.value.die.getThrow(item.repeatIndex + 1);
        locks.set(item.index, throwValues[item.index]);
      }
      lockedDice.value = locks;
      die.value.lockedValues = [...locks.values()].sort((a, b) => a - b);
      saveModeNotation();
    }

    function isItemLocked(item: { index: number; entryIndex: number }) {
      return (
        !!lastRoll.value &&
        !lastRoll.value.isMulti &&
        item.entryIndex === 0 &&
        lockedDice.value.has(item.index)
      );
    }

    function allDiceLocked() {
      return (
        !!lastRoll.value &&
        !isMultiRollActive() &&
        die.value.dice > 0 &&
        die.value.lockedValues.length >= die.value.dice
      );
    }

    const hasLocks = computed(
      () => !isMultiRollActive() && die.value.lockedValues.length > 0,
    );

    function unlockAll() {
      lockedDice.value = new Map();
      die.value.lockedValues = [];
      saveModeNotation();
    }

    // drop locks that exceed the dice count (right-most first) or fall
    // outside the rollable range, keeping lockedValues in sync
    function sanitizeLocks() {
      const d = die.value;
      const upper = d.exclusive ? d.max - 1 : d.max;
      const entries = [...lockedDice.value.entries()]
        .filter(([i, v]) => i < d.dice && v >= d.min && v <= upper)
        .sort((a, b) => a[0] - b[0])
        .slice(0, d.dice);
      lockedDice.value = new Map(entries);
      d.lockedValues = entries.map(([, v]) => v).sort((a, b) => a - b);
    }

    function bigButtonClick() {
      if (allDiceLocked()) return;
      if (isMultiRollActive() && multiDice.value) {
        const entries = multiDice.value.map((e) => ({
          die: e.die.clone(),
          mode: e.mode,
        }));
        letsrollMulti(entries, rolls.value);
        lockedDice.value = new Map();
      } else {
        die.value = letsroll(die.value, mode.value, rolls.value);
        // the engine moved locked values to the front of the results
        lockedDice.value = new Map(
          die.value.lockedValues.map((v, i) => [i, v]),
        );
      }
      lastUpdate.value = rolls.value[0].time;
      saveModeNotation();
      if (
        rolls.value.length == 1 ||
        (rolls.value.length > 1 &&
          (rolls.value[0].mode != rolls.value[1].mode ||
            rolls.value[0].label != rolls.value[1].label))
      ) {
        updateURL(false);
      }
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function fabClick() {
      if (slideshow.value) {
        toggleSlideshow();
      } else {
        bigButtonClick();
      }
    }

    function handleQuickButton(v: number) {
      if (console_active.value) {
        const tmp = die.value.clone();
        MODE[mode.value].configureDie(tmp, v);
        consoleRef.value?.submitValue(tmp.toString());
        return;
      }
      MODE[mode.value].configureDie(die.value, v);
      sanitizeLocks();
      clearMultiDice();
      saveModeNotation();
      bigButtonClick();
    }

    function isSetBasedMode() {
      return (
        mode.value === MODE_ID.emoji ||
        mode.value === MODE_ID.games ||
        mode.value === MODE_ID.note
      );
    }

    function advancedUpdate(v: number[]) {
      if (die.value.min == 0 && v[0] > 0) {
        die.value.zerobase = false;
      }
      if (die.value.min > 0 && v[0] == 0) {
        die.value.zerobase = true;
      }
      // For set-based modes (Emoji, Games, Note), min/max are determined by the set/scale
      // and should not be changed via the settings dialog
      if (!isSetBasedMode()) {
        die.value.min = v[0];
        die.value.max = v[1];
      }
      die.value.dice = v[2];
      if (v.length > 3) die.value.repeat = v[3];
      if (v.length > 4) die.value.mult = v[4];
      sanitizeLocks();
      clearMultiDice();
      saveModeNotation();
    }

    function handleModUpdate(newMod: number) {
      const currentMode = MODE[mode.value];
      if (
        mode.value === MODE_ID.emoji ||
        mode.value === MODE_ID.games ||
        mode.value === MODE_ID.note
      ) {
        // For set/key-based modes, use configureDie to properly set min/max/mod
        currentMode.configureDie(die.value, newMod);
      } else {
        // For other modes, just set the raw mod value
        die.value.mod = newMod;
      }
      clearMultiDice();
      saveModeNotation();
    }

    function incrementDice() {
      if (die.value.dice < MAX_DICE) {
        die.value.dice++;
        clearMultiDice();
        advancedUpdate([die.value.min, die.value.max, die.value.dice]);
        bigButtonClick();
      }
    }

    function decrementDice() {
      if (die.value.dice > 1) {
        die.value.dice--;
        clearMultiDice();
        advancedUpdate([die.value.min, die.value.max, die.value.dice]);
        bigButtonClick();
      }
    }

    function handleChipClick(v: rollHistoryType) {
      if (console_active.value) {
        consoleRef.value?.submitValue(v.label);
        return;
      }
      if (v.isMulti && v.dice.length > 1) {
        setMultiDice(v.dice.map((e) => ({ die: e.die.clone(), mode: e.mode })));
      } else {
        clearMultiDice();
      }
      die.value = v.die.clone();
      mode.value = v.mode;
      saveModeNotation();
      bigButtonClick();
    }

    function handleModeChange(m: number, reroll = true, clearMulti = true) {
      if (m != mode.value) {
        const new_mode = MODE[m];
        if (new_mode) {
          if (console_active.value) {
            if (MODE[m].number_base === 0) {
              console_active.value = false;
            } else {
              if (consoleRef.value?.submitForModeChange(m)) return;
            }
          }
          const storedNotation = lastNotationPerMode.value[m];
          let restored = false;
          if (storedNotation) {
            try {
              die.value = new Die(storedNotation);
              restored = true;
            } catch {
              // fall through to default initialization
            }
          }
          if (!restored) {
            die.value = die.value.clone();
            if (new_mode.override) {
              Object.assign(die.value, new_mode.override);
            } else {
              die.value.zerobase = false;
              die.value.exclusive = false;
            }
            // Reset modifier to default when switching modes
            die.value.mod = 0;
            // For set-based modes, always reconfigure since previous mode's
            // min/max values are not meaningful in the new mode's context.
            const quickToUse = new_mode.default_max;
            if (
              m === MODE_ID.emoji ||
              m === MODE_ID.games ||
              m === MODE_ID.note
            ) {
              new_mode.configureDie(die.value, quickToUse);
            } else if (
              !new_mode.quick.includes(new_mode.getQuickValue(die.value))
            ) {
              new_mode.configureDie(die.value, quickToUse);
            }
          }
          mode.value = m;
          die.value.lockedValues = [];
          lockedDice.value = new Map();
          if (clearMulti) clearMultiDice();
          saveModeNotation();
          if (reroll) bigButtonClick();
        }
      }
    }

    function handleZeroBaseToggle() {
      if (isSetBasedMode()) return;
      die.value = die.value.clone();
      die.value.zerobase = !die.value.zerobase;
      die.value.min = die.value.zerobase ? 0 : 1;
      if (die.value.max <= die.value.min) die.value.max = die.value.min + 1;
      sanitizeLocks();
      clearMultiDice();
      saveModeNotation();
    }

    function handleExclusiveToggle() {
      if (mode.value === MODE_ID.emoji || mode.value === MODE_ID.games) return;
      die.value.exclusive = !die.value.exclusive;
      sanitizeLocks();
      clearMultiDice();
      saveModeNotation();
    }

    function handleResetRole() {
      if (slideshow.value == true) {
        toggleSlideshow();
      }
      console_active.value = false;
      rolls.value = [];
      lastNotationPerMode.value = {};
      clearMultiDice();
      reset_confirm_dialog.value = false;
      const targetMode = MODE_ID.dice;
      lastMode.value = targetMode;
      // Force reset by temporarily switching away and back, or directly reset die
      const targetModeObj = MODE[targetMode];
      die.value = new Die(DEFAULT_MIN, DEFAULT_MAX, DEFAULT_QUANTITY);
      if (targetModeObj.override) {
        Object.assign(die.value, targetModeObj.override);
      }
      const quickToUse = targetModeObj.default_max;
      targetModeObj.configureDie(die.value, quickToUse);
      mode.value = targetMode;
      if (props.options?.rollOnStart) {
        bigButtonClick();
      }
      router.push({ path: '/' });
    }

    function handleClearHistory() {
      clearHistoryTrigger.value++;
    }

    function handleResetApp() {
      showPrevious.value = false;
      showHistory.value = false;
      handleResetRole();
    }

    watch(resetAppTrigger, handleResetApp);

    function handleConsoleSubmit(data: consoleSubmitType) {
      if (data.dice && data.dice.length > 0) {
        if (data.dice.length > 1) {
          setMultiDice(
            data.dice.map((e) => ({ die: e.die.clone(), mode: e.mode })),
          );
        } else {
          clearMultiDice();
        }
        die.value = data.dice[0].die;
        mode.value = data.dice[0].mode;
      }
      saveModeNotation();
      bigButtonClick();
    }

    onKeyStroke([' ', 'r', 'R'], (e) => {
      if (e.ctrlKey || e.metaKey) return;
      if (console_active.value) {
        console.log('console open: no enter');
      } else if (!shouldIgnoreHotkey()) {
        e.preventDefault();
        bigButtonClick();
      }
    });

    onKeyStroke('`', () => {
      if (!console_active.value) openConsole();
    });
    onKeyStroke('Escape', () => {
      if (console_active.value) closeConsole();
    });

    function openConsole() {
      preConsoleMode.value = mode.value;
      if (MODE[mode.value].number_base === 0) {
        handleModeChange(MODE_ID.default, false);
      }
      console_active.value = true;
    }

    function closeConsole() {
      console_active.value = false;
      handleModeChange(preConsoleMode.value, false, false);
    }

    function shouldIgnoreHotkey() {
      if (console_active.value || settingsDialogOpen.value) return true;
      const active = document.activeElement;
      if (!active || active === document.body) return false;
      const tag = active.tagName.toLowerCase();
      const role = active.getAttribute('role');
      return (
        tag === 'input' ||
        tag === 'textarea' ||
        tag === 'button' ||
        tag === 'a' ||
        role === 'button' ||
        role === 'link' ||
        (active as HTMLElement).isContentEditable
      );
    }

    onKeyStroke('n', () => {
      if (shouldIgnoreHotkey()) return;
      if (isSetBasedMode()) return;
      die.value.min = Math.max(0, die.value.min - 1);
      advancedUpdate([die.value.min, die.value.max, die.value.dice]);
    });
    onKeyStroke('N', () => {
      if (shouldIgnoreHotkey()) return;
      if (isSetBasedMode()) return;
      if (die.value.min < die.value.max - 1) die.value.min++;
      advancedUpdate([die.value.min, die.value.max, die.value.dice]);
    });
    onKeyStroke('x', () => {
      if (shouldIgnoreHotkey()) return;
      if (isSetBasedMode()) return;
      if (die.value.max > die.value.min + 1) die.value.max--;
      advancedUpdate([die.value.min, die.value.max, die.value.dice]);
    });
    onKeyStroke('X', () => {
      if (shouldIgnoreHotkey()) return;
      if (isSetBasedMode()) return;
      die.value.max++;
      advancedUpdate([die.value.min, die.value.max, die.value.dice]);
    });
    onKeyStroke('d', () => {
      if (shouldIgnoreHotkey()) return;
      decrementDice();
    });
    onKeyStroke('D', () => {
      if (shouldIgnoreHotkey()) return;
      incrementDice();
    });

    return {
      MODE,
      MODE_ID,
      lastRoll,
      dice_count,
      displayScale,
      displayGap,
      displayItems,
      showRollTotal,
      rollTotal,
      lastUpdate,
      mode,
      die,
      rolls,
      multiDice,
      isMultiRollActive,
      formatMultiRollChipLabel,
      afrender,
      aboutDialogOpen,
      consoleRef,
      console_active,
      console_error,
      preConsoleMode,
      slideshow,
      slideshow_delay,
      version,
      reset_confirm_dialog,
      settingsDialogOpen,
      modeDialogOpen,
      showPrevious,
      showHistory,
      bigButtonClick,
      handleLockToggle,
      isItemLocked,
      hasLocks,
      unlockAll,
      handleQuickButton,
      matrixRainActive: true,
      handleChipClick,
      handleZeroBaseToggle,
      handleExclusiveToggle,
      handleModeChange,
      handleResetRole,
      handleClearHistory,
      advancedUpdate,
      handleModUpdate,
      handleConsoleSubmit,
      openConsole,
      closeConsole,
      toggleSlideshow,
      incrementDice,
      decrementDice,
      fabClick,
      fabStyle,
      clearHistory: () => {
        rolls.value = [];
      },
    };
  },
});
</script>

<template>
  <q-page class="rr-page-container q-pb-xl">
    <main role="main">
      <!-- Hero Result Display -->
      <div
        id="result-display"
        class="rr-hero-display"
        role="region"
        aria-label="Roll result"
        :style="{ gap: displayGap }"
      >
        <template v-if="lastRoll">
          <div
            v-for="(item, i) in displayItems"
            :key="
              lastRoll.time.getTime() +
              '-' +
              item.entryIndex +
              '-' +
              item.repeatIndex +
              '-' +
              item.index +
              '-' +
              item.mode
            "
            :style="
              i > 0 && item.entryIndex !== displayItems[i - 1].entryIndex
                ? { marginLeft: `${displayScale}rem` }
                : {}
            "
          >
            <roll-display
              :value="item.value"
              :index="item.index"
              :roll="lastRoll"
              :die="item.die"
              :mode="item.mode"
              :combined-mod="item.combinedMod"
              :sparkle="options?.sparkleMode"
              :scale="displayScale"
              :locked="isItemLocked(item)"
              @on-roll-display-click="bigButtonClick"
              @on-roll-display-long-press="handleLockToggle(item)"
            ></roll-display>
          </div>
        </template>
        <template v-else>
          <roll-display
            :value="0"
            :roll="null"
            display="Tap to Roll"
            :scale="displayScale"
            @on-roll-display-click="bigButtonClick"
          ></roll-display>
        </template>
      </div>

      <!-- Roll Total -->
      <div
        v-if="showRollTotal"
        class="text-center q-mt-sm text-h5"
        style="color: var(--rr-text)"
        aria-live="polite"
      >
        <span class="text-body1" style="color: var(--rr-text-muted)"
          >Total:</span
        >
        {{ rollTotal }}
      </div>

      <!-- Settings Summary Bar -->
      <div
        class="text-center q-mt-sm rr-settings-bar row justify-center items-center q-gutter-x-sm"
      >
        <template v-if="!console_active">
          <span
            class="rr-settings-item cursor-pointer"
            tabindex="0"
            role="button"
            aria-label="Open generator settings"
            @click="settingsDialogOpen = true"
            @keydown.enter="settingsDialogOpen = true"
            @keydown.space.prevent="settingsDialogOpen = true"
          >
            <q-icon
              name="expand_more"
              size="xs"
              class="q-mr-xs"
              style="opacity: 0.6"
            />
            {{ die.getRangeString(true, ' to ') }}
          </span>
          <span style="color: var(--rr-text-muted)">·</span>
        </template>
        <span
          class="rr-settings-item cursor-pointer"
          tabindex="0"
          role="button"
          aria-label="Open mode picker"
          @click="modeDialogOpen = true"
          @keydown.enter="modeDialogOpen = true"
          @keydown.space.prevent="modeDialogOpen = true"
        >
          <q-icon :name="MODE[mode].material_icon" size="sm" />
          <span class="q-ml-xs">{{ MODE[mode].name }}</span>
          <q-icon
            name="expand_more"
            size="xs"
            class="q-ml-xs"
            style="opacity: 0.6"
          />
        </span>
      </div>

      <!-- Timestamp -->
      <div
        class="text-center q-mt-xs text-body2 text-italic"
        style="color: var(--rr-text-muted)"
      >
        {{ lastRoll ? lastRoll.time.toLocaleString() : '&nbsp;' }}
      </div>

      <!-- Dice Quantity Stepper -->
      <div v-if="!console_active">
        <div class="row justify-center q-mt-xs rr-quantity-stepper">
          <q-btn
            flat
            dense
            color="primary"
            icon="remove"
            class="text-h6"
            aria-label="Decrease number of items"
            @click="decrementDice"
          />
          <div class="rr-quantity-value text-h5 self-center">
            {{ die.dice }}
          </div>
          <q-btn
            flat
            dense
            color="primary"
            icon="add"
            class="text-h6"
            aria-label="Increase number of items"
            @click="incrementDice"
          />
        </div>
        <div class="text-center text-body2" style="color: var(--rr-text-muted)">
          Number of items
        </div>
      </div>

      <!-- Quick Buttons -->
      <div id="quick-roll" class="q-mt-md" v-if="!options?.hideQuick">
        <quick-buttons
          :mode="mode"
          :current="MODE[mode].getQuickValue(die)"
          @on-quick-button="(v: number) => handleQuickButton(v)"
        ></quick-buttons>
      </div>

      <!-- History Toggles -->
      <div
        class="row justify-center q-gutter-sm q-mt-md"
        v-if="
          rolls.length > 0 && (!options?.hidePrevious || !options?.hideHistory)
        "
      >
        <q-btn
          v-if="!options?.hidePrevious"
          :unelevated="showPrevious"
          :outline="!showPrevious"
          color="primary"
          no-caps
          size="md"
          class="text-body1"
          :label="
            'Previous rolls (' + (rolls.length > 1 ? rolls.length - 1 : 0) + ')'
          "
          @click="showPrevious = !showPrevious"
        />
        <q-btn
          v-if="!options?.hideHistory"
          :unelevated="showHistory"
          :outline="!showHistory"
          color="primary"
          no-caps
          size="md"
          class="text-body1"
          :label="
            'Roll history (' +
            new Set(
              rolls.map((r: rollHistoryType) => r.chipLabel + ':' + r.mode),
            ).size +
            ')'
          "
          @click="showHistory = !showHistory"
        />
      </div>

      <!-- Previous Rolls Panel -->
      <div
        v-if="showPrevious && !options?.hidePrevious && rolls.length > 1"
        class="rr-history-panel q-mt-sm q-pa-md"
      >
        <previous-rolls :rolls="rolls"></previous-rolls>
      </div>

      <!-- Roll History Panel -->
      <div
        v-if="showHistory && !options?.hideHistory && rolls.length > 0"
        class="rr-history-panel q-mt-sm q-pa-md"
      >
        <history-list
          :rolls="rolls"
          @on-die-chip="(v: rollHistoryType) => handleChipClick(v)"
        ></history-list>
      </div>

      <!-- Action Icons -->
      <div class="row justify-center q-mt-xl rr-action-row">
        <q-btn
          flat
          round
          color="primary"
          icon="help_outline"
          aria-label="About"
          @click="aboutDialogOpen = true"
        />
        <q-dialog v-model="aboutDialogOpen" aria-label="About RandomlyDie">
          <q-card style="min-width: 280px; max-width: 90vw">
            <q-card-section class="row items-center q-pb-none">
              <div class="text-h6">Randomly/Die</div>
              <q-space />
              <q-btn
                icon="close"
                flat
                round
                dense
                v-close-popup
                aria-label="Close about dialog"
              />
            </q-card-section>
            <q-card-section>
              <div
                class="text-body2 q-mb-md"
                style="color: var(--rr-text-muted)"
              >
                Version {{ version }}
              </div>
              <div class="text-body1 q-mb-md">
                <b>Tips and tricks!</b>
              </div>
              <ul class="text-body2 q-pl-md" style="margin-top: 0">
                <li class="q-mb-xs">
                  Click/tap the top box, or the bottom right button, for
                  <b>new number(s)</b>.
                </li>
                <li class="q-mb-xs">
                  Long press a random result to <b>lock</b> its value. Locked
                  dice keep their value on re-rolls.
                </li>
                <li class="q-mb-xs desktop-only">
                  Hot keys: N/n (min), X/x (max), D/d (dice), Space/Enter
                  (roll).
                </li>
                <li class="q-mb-xs">
                  Use hex mode <code>x1000000</code> for random HTML colour
                  codes.
                </li>
                <li class="q-mb-xs">Use five dice to play Yahtzee?</li>
                <li class="desktop-only">
                  Backtick <code>`</code> opens the console.
                </li>
              </ul>
            </q-card-section>
            <q-separator />
            <q-card-section
              class="text-caption"
              style="color: var(--rr-text-muted)"
            >
              <div>
                <a href="https://github.com/timtoo/randomlydie"
                  >This randomness</a
                >
                is "free as in freedom" (<a
                  href="https://en.wikipedia.org/wiki/GNU_General_Public_License"
                  target="_blank"
                  style="color: inherit; text-decoration: underline"
                  >GPL 3.0-or-later</a
                >).
              </div>
              <div class="q-mt-xs"><i>Use your randomness for good.</i></div>
            </q-card-section>
          </q-card>
        </q-dialog>
        <q-btn
          flat
          round
          color="primary"
          icon="computer"
          aria-label="Toggle console"
          @click="console_active ? closeConsole() : openConsole()"
        />
        <q-btn
          flat
          round
          color="primary"
          icon="refresh"
          aria-label="Reset to defaults"
          @click="reset_confirm_dialog = true"
        >
          <q-tooltip :delay="1000">Reset to defaults</q-tooltip>
        </q-btn>
        <q-btn
          flat
          round
          color="primary"
          :icon="slideshow ? 'pause' : 'play_arrow'"
          :aria-label="slideshow ? 'Stop slideshow' : 'Start slideshow'"
          @click="toggleSlideshow"
        >
          <q-tooltip :delay="1000"
            >Toggle automatic random numbers every few seconds</q-tooltip
          >
        </q-btn>
      </div>

      <!-- Settings Dialog -->
      <GeneratorSettingsDialog
        v-model="settingsDialogOpen"
        :die="die"
        :mode="mode"
        @advanced-update="(v: number[]) => advancedUpdate(v)"
        @base-toggle="handleZeroBaseToggle"
        @exclusive-toggle="handleExclusiveToggle"
        @mode-change="(m: number) => handleModeChange(m, false)"
        @mod-update="(v: number) => handleModUpdate(v)"
        @close="bigButtonClick"
        @clear-history="handleClearHistory"
      ></GeneratorSettingsDialog>

      <!-- Mode Picker Dialog -->
      <ModePickerDialog
        v-model="modeDialogOpen"
        :mode="mode"
        @mode-change="(m: number) => handleModeChange(m)"
      ></ModePickerDialog>

      <!-- Console -->
      <DieConsole
        ref="consoleRef"
        :active="console_active"
        :history="rolls"
        :die="die"
        :mode="mode"
        :sparkle="options?.sparkleMode"
        @console-close="closeConsole()"
        @submit="handleConsoleSubmit"
      ></DieConsole>

      <!-- FAB -->
      <div v-if="!console_active" :style="fabStyle">
        <q-btn
          v-if="hasLocks"
          fab
          icon="lock_open"
          color="secondary"
          text-color="black"
          aria-label="Remove all locks"
          @click="unlockAll"
        >
          <q-tooltip :delay="1000">Remove all locks</q-tooltip>
        </q-btn>
        <q-btn
          fab
          :icon="
            slideshow
              ? 'stop'
              : isMultiRollActive()
                ? 'layers'
                : MODE[mode].material_icon
          "
          :color="slideshow ? 'positive' : 'secondary'"
          text-color="black"
          @click="fabClick"
        >
          &nbsp;
          <span style="text-transform: none">{{
            slideshow
              ? 'Stop'
              : isMultiRollActive() && multiDice
                ? formatMultiRollChipLabel(multiDice)
                : die.toString()
          }}</span>
        </q-btn>
      </div>

      <!-- Reset Dialog -->
      <q-dialog
        v-model="reset_confirm_dialog"
        role="alertdialog"
        aria-label="Confirm reset"
      >
        <q-card class="reset-card outlined">
          <q-card-section class="row items-center">
            <q-avatar icon="warning" color="primary" text-color="white" />
            <span class="q-ml-sm">Clear history and reset mode?</span>
          </q-card-section>
          <q-card-actions align="center">
            <q-btn
              outline
              label="Do it"
              color="primary"
              @click="handleResetRole"
            />
            <q-btn outline label="Cancel" color="primary" v-close-popup />
          </q-card-actions>
        </q-card>
      </q-dialog>

      <TimerBar
        :duration="slideshow_delay"
        :active="slideshow"
        @timeout="bigButtonClick"
      ></TimerBar>

      <DebugDie
        :die="die"
        :active="options?.enableDebug"
        bg-color="#d5c396"
      ></DebugDie>
    </main>
  </q-page>
</template>

<style lang="scss">
.reset-card {
  background-color: var(--rr-paper);
}
</style>
