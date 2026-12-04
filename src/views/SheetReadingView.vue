<script setup lang="ts">
import { computed, onBeforeUnmount, ref, shallowRef } from 'vue'
import { RouterLink, useRoute } from 'vue-router'
import { Note } from 'tonal'
import KeyChart from '@/components/KeyChart.vue'
import NoteBadge from '@/components/NoteBadge.vue'
import PianoKeyboard from '@/components/PianoKeyboard.vue'
import ScoreView from '@/components/ScoreView.vue'
import { fingeringsForNote, noteLabel, noteRange } from '@/domain/lookup'
import { dayNumber, type ReadingStep, seededRandom, SHEET_READING_TITLE, sheetReading, TRAINING, type ExerciseId } from '@/domain/practice'
import { DEFAULT_TIME, type Score } from '@/score/model'
import { fromRhythmList, notesOf } from '@/score/ops'
import { usePracticeStore } from '@/stores/practice'
import { useSettingsStore } from '@/stores/settings'

/**
 * Sheet reading — one short piece of music at a time: a handful of notes with
 * their written rhythm on a treble staff, answered on a piano keyboard, one
 * note after another. A wrong key is told what it was and the note stays;
 * "Show note" names the current note and its fingering and counts it as
 * missed. The microphone isn't used: this trains reading, not playing.
 *
 * Opened with `?training=1` it is a part of today's training: finishing it
 * ticks the part off, same as the other exercises. On its own, from "Free
 * practice", it adds to the records but not the streak.
 */

const EXERCISE: ExerciseId = 'sheetReading'

const route = useRoute()
const practice = usePracticeStore()
const settings = useSettingsStore()

const inTraining = computed(() => route.query.training === '1')
const instrument = computed(() => settings.instrument)
const context = computed(() => settings.context)
const range = computed(() => noteRange(context.value).map((entry) => entry.midi))

const sessionStarted = performance.now()

const steps = ref<ReadingStep[]>([])
/** The piece, drawn by the same engraver as a saved sheet. */
const score = shallowRef<Score>(fromRhythmList([]))
const noteIds = ref<string[]>([])
const fifths = ref(0)
const index = ref(0)
/** Per note: not read on the first try (a wrong key, or shown). */
const missed = ref<boolean[]>([])
const shown = ref(0)
const revealed = ref(false)
const wrong = ref<string | null>(null)
const finished = ref(false)
const dayComplete = ref(false)

const step = computed(() => steps.value[index.value] ?? null)

function build() {
  // Training draws the day's piece, so leaving and coming back keeps it; free practice a fresh one each time.
  const rng = inTraining.value ? seededRandom(dayNumber(practice.today)) : Math.random
  const set = sheetReading(range.value, practice.recordsFor(settings.instrumentId).reading, rng)
  steps.value = set.steps
  fifths.value = set.fifths
  score.value = fromRhythmList(
    set.steps.map((s) => ({ note: s.note, duration: s.duration, source: 'manual' as const })),
    DEFAULT_TIME,
    set.fifths,
  )
  noteIds.value = notesOf(score.value).map((n) => n.id)
  index.value = 0
  missed.value = steps.value.map(() => false)
  shown.value = 0
  revealed.value = false
  wrong.value = null
  finished.value = false
  dayComplete.value = false
}
build()

const subtitle = computed(() => {
  const part = inTraining.value ? `Part ${TRAINING.indexOf(EXERCISE) + 1} of ${TRAINING.length} · ` : ''
  return `${part}note ${Math.min(index.value + 1, steps.value.length)} of ${steps.value.length}`
})

/** The note being asked is green, as a selected note is on a sheet; a wrong key turns it amber. */
const selectedId = computed(() => (finished.value || wrong.value ? null : (noteIds.value[index.value] ?? null)))
const flagged = computed(() => (wrong.value && !finished.value && noteIds.value[index.value] ? [noteIds.value[index.value]] : []))

/** The black keys are labelled the way the sheet is written: flats in a flat key. */
const flats = computed(() => fifths.value < 0 || (fifths.value === 0 && !!step.value && /^[A-G]b/.test(step.value.note)))
const fingering = computed(() => (step.value ? (fingeringsForNote(step.value.note, context.value)[0] ?? null) : null))
const chartHeight = computed(() => Math.round(Math.min(150, Math.max(90, (typeof window === 'undefined' ? 800 : window.innerHeight) * 0.17))))

function tap(note: string) {
  const current = step.value
  if (!current || finished.value) return
  // Only the name counts: the keyboard has one octave and the register isn't asked.
  if ((Note.midi(note) ?? -1) % 12 === current.midi % 12) {
    practice.recordReading(settings.instrumentId, current.midi, missed.value[index.value])
    wrong.value = null
    revealed.value = false
    index.value++
    if (index.value >= steps.value.length) complete()
  } else {
    missed.value[index.value] = true
    wrong.value = note
  }
}

function complete() {
  finished.value = true
  if (inTraining.value) {
    const wasDone = practice.doneToday
    practice.finishPart(EXERCISE)
    dayComplete.value = !wasDone && practice.doneToday
  }
}

function show() {
  if (!step.value || revealed.value) return
  missed.value[index.value] = true
  shown.value++
  wrong.value = null
  revealed.value = true
}

const firstTry = computed(() => missed.value.filter((m) => !m).length)
const overall = computed(() => {
  const all = Object.values(practice.recordsFor(settings.instrumentId).reading)
  const attempts = all.reduce((sum, s) => sum + s.attempts, 0)
  const misses = all.reduce((sum, s) => sum + s.misses, 0)
  return attempts ? Math.round(((attempts - misses) / attempts) * 100) : null
})

onBeforeUnmount(() => practice.addTime((performance.now() - sessionStarted) / 1000))
</script>

<template>
  <div class="mx-auto flex h-svh max-w-xl flex-col gap-3 overflow-hidden px-4 pt-3 pb-[calc(0.75rem+var(--safe-bottom))] short:gap-2">
    <header class="flex shrink-0 items-center gap-3">
      <RouterLink
        :to="{ name: 'practice' }"
        class="flex h-11 w-11 shrink-0 items-center justify-center border border-ink-700 text-ink-200 transition-colors hover:border-ink-400"
        aria-label="Stop practice"
      >
        <svg viewBox="0 0 24 24" class="h-5 w-5" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" aria-hidden="true">
          <path d="M6 6l12 12M18 6L6 18" />
        </svg>
      </RouterLink>
      <div class="min-w-0 flex-1">
        <h1 class="truncate text-base">{{ SHEET_READING_TITLE }}</h1>
        <p class="text-xs text-ink-400">{{ finished ? 'Finished' : subtitle }}</p>
      </div>
    </header>

    <div class="h-1.5 shrink-0 bg-ink-800">
      <div class="h-full bg-accent-400 transition-[width]" :style="{ width: `${(index / Math.max(1, steps.length)) * 100}%` }" />
    </div>

    <p v-if="!steps.length" class="flex flex-1 items-center justify-center text-center text-sm text-ink-400">
      The {{ instrument.noun }} has no notes in range to read.
    </p>

    <template v-else>
      <ScoreView class="shrink-0" :score="score" :selected-id="selectedId" :flagged="flagged" />

      <!-- ── Finished ──────────────────────────────────────────────── -->
      <template v-if="finished && dayComplete">
        <section class="flex min-h-0 flex-1 flex-col items-center justify-center gap-4 text-center">
          <svg viewBox="0 0 24 24" class="h-16 w-16 text-accent-400" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="M12 3c1 3.5 5 5.5 5 10a5 5 0 0 1-10 0c0-2.5 1.5-4 2.5-5 .3 1.6 1.2 2.5 2.5 3-.6-3 .2-5.6 0-8z" />
          </svg>
          <h2 class="text-2xl">Day complete</h2>
          <p class="text-sm text-ink-200">
            {{ practice.streak }}-day streak<template v-if="practice.streak >= practice.bestStreak && practice.streak > 1"> — your best yet</template>
          </p>
        </section>
        <RouterLink
          :to="{ name: 'practice' }"
          class="flex h-12 shrink-0 items-center justify-center bg-accent-400 text-base font-semibold text-ink-950 transition-colors hover:bg-accent-300"
        >
          Back to Practice
        </RouterLink>
      </template>
      <template v-else-if="finished">
        <section class="flex min-h-0 flex-1 flex-col justify-center gap-2.5 border border-ink-700 bg-ink-900 p-4">
          <h2 class="text-base">Sheet finished</h2>
          <p class="flex justify-between text-sm"><span>First try</span><span class="font-semibold text-ink-50">{{ firstTry }} of {{ steps.length }}</span></p>
          <p class="flex justify-between text-sm"><span>Notes shown</span><span class="font-semibold text-ink-50">{{ shown }}</span></p>
          <div class="h-1.5 bg-ink-800"><div class="h-full bg-accent-400" :style="{ width: `${(firstTry / steps.length) * 100}%` }" /></div>
          <p v-if="overall != null" class="text-xs text-ink-400">All your sheets: {{ overall }} % first try</p>
        </section>
        <div class="flex shrink-0 flex-col gap-2">
          <button
            v-if="!inTraining"
            type="button"
            class="h-12 bg-accent-400 text-base font-semibold text-ink-950 transition-colors hover:bg-accent-300 active:bg-accent-500"
            @click="build"
          >
            Next sheet
          </button>
          <RouterLink :to="{ name: 'practice' }" class="flex h-12 items-center justify-center border border-ink-600 text-sm font-medium text-ink-200 transition-colors hover:border-accent-400">
            {{ inTraining ? 'Back to Practice' : 'Done' }}
          </RouterLink>
        </div>
      </template>

      <!-- ── Reading ───────────────────────────────────────────────── -->
      <template v-else-if="step">
        <p
          v-if="wrong && !revealed"
          class="flex min-h-0 flex-1 items-center justify-center border border-amber-500/40 bg-amber-500/10 px-4 text-center text-sm text-amber-100"
          aria-live="polite"
        >
          That was {{ noteLabel(wrong).replace(/\d+$/, '') }} — not this one. Try again.
        </p>
        <section v-else-if="revealed" class="flex min-h-0 flex-1 flex-col gap-2" aria-live="polite">
          <p class="shrink-0 border border-amber-500/40 bg-amber-500/10 px-3 py-2 text-xs text-amber-100">
            Shown — counts as missed. Tap it on the keys to go on.
          </p>
          <div class="flex min-h-0 flex-1 items-center justify-center gap-6 border border-ink-700 bg-ink-900 px-4">
            <NoteBadge :note="step.note" size="lg" />
            <KeyChart v-if="fingering" :keys="fingering.keys" :partial="fingering.partial" :instrument="instrument" :height="chartHeight" />
          </div>
        </section>
        <p v-else class="flex min-h-0 flex-1 flex-col items-center justify-center gap-1 border border-ink-700 bg-ink-900 px-4 text-center">
          <span class="text-sm text-ink-200">Which note is the green one?</span>
          <span class="text-xs text-ink-400">Tap its name on the keys — the key signature counts.</span>
        </p>

        <PianoKeyboard class="shrink-0" :context="context" :flats="flats" :highlight="revealed ? step.note : null" any-octave @add="tap" />

        <button
          type="button"
          class="flex h-11 shrink-0 items-center justify-center gap-2 border border-ink-600 text-sm font-medium text-ink-200 transition-colors hover:border-accent-400 disabled:opacity-40"
          :disabled="revealed"
          @click="show"
        >
          <svg viewBox="0 0 24 24" class="h-[18px] w-[18px]" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="M2 12s4-7 10-7 10 7 10 7-4 7-10 7S2 12 2 12ZM12 15a3 3 0 1 0 0-6 3 3 0 0 0 0 6Z" />
          </svg>
          Show note
        </button>
      </template>
    </template>
  </div>
</template>
