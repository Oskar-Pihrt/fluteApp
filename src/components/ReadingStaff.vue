<script setup lang="ts">
import { computed } from 'vue'
import { staffPosition } from '@/domain/staff'

/**
 * A few notes in a row on a treble staff, for reading practice: pitches only,
 * every note a quarter note, so nothing but the height of the head (and its
 * ♯ or ♭) says what to play. The current note is boxed in the accent; one just
 * read is filled with it.
 */
export type ReadingNoteState = 'pending' | 'current' | 'done' | 'wrong'

const props = defineProps<{ notes: { note: string; state: ReadingNoteState }[] }>()

const WIDTH = 358
const SPACING = 12
const HALF = SPACING / 2
const STEM = 7 // half-steps: three and a half spaces
const CLEF_WIDTH = 58
const BOX_HALF_WIDTH = 26

interface Placed {
  x: number
  relative: number
  ledgerBelow: number
  ledgerAbove: number
  accidental: string
  stemDown: boolean
  state: ReadingNoteState
  note: string
}

const placed = computed<Placed[]>(() => {
  const slot = (WIDTH - CLEF_WIDTH - 8) / Math.max(1, props.notes.length)
  return props.notes.flatMap(({ note, state }, i) => {
    const pos = staffPosition(note)
    if (!pos) return []
    return [
      {
        x: CLEF_WIDTH + slot * (i + 0.5),
        relative: pos.relative,
        ledgerBelow: pos.ledgerBelow,
        ledgerAbove: pos.ledgerAbove,
        accidental: pos.accidental === '#' ? '♯' : pos.accidental === 'b' ? '♭' : '',
        stemDown: pos.relative >= 4,
        state,
        note,
      },
    ]
  })
})

/** Half-steps above and below the staff that notes and stems reach, with a little air. */
const extent = computed(() => {
  let top = 8
  let bottom = 0
  for (const n of placed.value) {
    top = Math.max(top, n.stemDown ? n.relative + 1 : n.relative + STEM)
    bottom = Math.min(bottom, n.stemDown ? n.relative - STEM : n.relative - 1)
  }
  return { top: top + 2, bottom: bottom - 2 }
})

const height = computed(() => (extent.value.top - extent.value.bottom) * HALF)
const y = (relative: number) => (extent.value.top - relative) * HALF

const staffLines = [0, 2, 4, 6, 8]
const ledgers = (n: Placed) => [
  ...Array.from({ length: n.ledgerBelow }, (_, i) => -2 * (i + 1)),
  ...Array.from({ length: n.ledgerAbove }, (_, i) => 10 + 2 * i),
]

const HEAD = {
  pending: 'fill-ink-200 stroke-ink-200',
  current: 'fill-ink-50 stroke-ink-50',
  done: 'fill-accent-400 stroke-accent-400',
  wrong: 'fill-amber-300 stroke-amber-300',
} as const

// The treble clef, drawn as shapes: the Unicode glyph is missing from many mobile fonts.
// Authored against a staff whose bottom line is at y = 92; moved onto the real one.
const CLEF_PATH =
  'M30 76c-8 0-12-7-9-14 4-9 16-10 17-24 0-8-5-12-9-12-5 0-9 8-9 20l5 56c1 7-3 11-8 11-4 0-6-3-5-6'
const clefShift = computed(() => y(0) - 92)
</script>

<template>
  <svg :viewBox="`0 0 ${WIDTH} ${height}`" class="block w-full" :style="{ aspectRatio: `${WIDTH} / ${height}` }" role="img" :aria-label="`${notes.length} notes on a treble staff`">
    <line v-for="line in staffLines" :key="line" x1="6" :y1="y(line)" :x2="WIDTH - 6" :y2="y(line)" class="stroke-ink-400" stroke-width="1" />
    <g aria-hidden="true">
      <g :transform="`translate(0 ${clefShift})`">
        <path :d="CLEF_PATH" class="fill-none stroke-ink-400" stroke-width="2" stroke-linecap="round" />
        <circle cx="25" cy="104" r="3" class="fill-ink-400" />
      </g>
    </g>

    <g v-for="(n, i) in placed" :key="i">
      <rect
        v-if="n.state === 'current' || n.state === 'wrong'"
        :x="n.x - BOX_HALF_WIDTH"
        :y="1"
        :width="BOX_HALF_WIDTH * 2"
        :height="height - 2"
        fill="none"
        stroke-width="2"
        :class="n.state === 'wrong' ? 'stroke-amber-500' : 'stroke-accent-400'"
      />
      <line v-for="l in ledgers(n)" :key="l" :x1="n.x - 14" :y1="y(l)" :x2="n.x + 14" :y2="y(l)" class="stroke-ink-400" stroke-width="1" />
      <text v-if="n.accidental" :x="n.x - 22" :y="y(n.relative)" text-anchor="middle" dominant-baseline="central" font-size="22" :class="HEAD[n.state].split(' ')[0]" aria-hidden="true">
        {{ n.accidental }}
      </text>
      <ellipse :cx="n.x" :cy="y(n.relative)" rx="8" ry="5.6" :transform="`rotate(-20 ${n.x} ${y(n.relative)})`" :class="HEAD[n.state]" />
      <line
        :x1="n.stemDown ? n.x - 7 : n.x + 7"
        :y1="y(n.relative)"
        :x2="n.stemDown ? n.x - 7 : n.x + 7"
        :y2="y(n.stemDown ? n.relative - STEM : n.relative + STEM)"
        :class="HEAD[n.state]"
        stroke-width="1.6"
      />
    </g>
  </svg>
</template>
