<script setup>
import { computed, ref, watch, nextTick, onMounted } from "vue";
import { state, CT } from "../state.js";
import LeftRail from "../components/LeftRail.vue";
import ScreenStage from "../components/ScreenStage.vue";
import StageMessage from "../components/StageMessage.vue";
import CalendarEvent from "../components/CalendarEvent.vue";
import CalendarMonth from "../components/CalendarMonth.vue";
const rail = ref(null),
  list = ref(null);
const parts = computed(() => CT.parts(state.now));
const time = computed(() => CT.clockText(parts.value).time);
const days = computed(() => state.settings.calendarDays || 2);
const next = computed(() =>
  state.calendar.status === "ok"
    ? state.calendar.events.find(
        (e) =>
          !e.allDay &&
          e.start > state.now &&
          CT.dayNumber(e.start) === CT.dayNumber(state.now),
      )
    : null,
);
const sections = computed(() => {
  if (state.calendar.status !== "ok") return [];
  const today = CT.dayNumber(state.now);
  return Array.from({ length: days.value }, (_, i) => ({
    label:
      i === 0
        ? "Today"
        : i === 1
          ? "Tomorrow"
          : CT.DAYS[CT.parts(state.now + i * 86400000).day],
    events: state.calendar.events
      .filter((e) =>
        i === 0
          ? e.end > state.now && CT.dayNumber(e.start) <= today
          : CT.dayNumber(e.start) === today + i,
      )
      .sort((a, b) => b.allDay - a.allDay || a.start - b.start),
  })).filter((s) => s.events.length);
});
const message = computed(() => {
  const status = state.calendar.status;
  if (["denied", "restricted", "writeOnly"].includes(status))
    return {
      title: "Calendar access is off",
      detail:
        "Allow “Car Thing Helper” in System Settings → Privacy & Security → Calendars.",
    };
  if (["loading", "notDetermined"].includes(status))
    return { title: "Loading your calendar…" };
  if (status !== "ok")
    return { title: "Calendar unavailable", detail: "Trying again shortly." };
  if (!sections.value.length)
    return {
      title: "Nothing scheduled",
      detail:
        days.value > 1
          ? "The next " + days.value + " days are clear."
          : "The rest of the day is clear.",
    };
  return {};
});
// JS overrides the CSS display-size fallback only when the current time is too wide.
function fitClock() {
  const clock = rail.value && rail.value.titleElement;
  if (!clock) return;
  clock.style.fontSize = "";
  for (let size = 104; clock.scrollWidth > clock.clientWidth && size > 72; ) {
    size -= 8;
    clock.style.fontSize = size + "px";
  }
}
// The agenda lists every event of the days it covers. When that's taller than the stage, a finger
// scrolls it: the rows follow the drag as a transform written straight to the element (no
// reactive state per touchmove), and a flick carries on a little after the finger lifts.
const rows = ref(null),
  more = ref({ up: false, down: false });
const FLICK_MS = 220; // how far a flick's speed carries: px/ms × this
let offset = 0, // px the rows are scrolled up
  from = 0; // offset when the drag began
function limit() {
  return list.value && rows.value
    ? Math.max(0, rows.value.offsetHeight - list.value.clientHeight)
    : 0;
}
function scrollTo(px, animate) {
  const max = limit();
  offset = Math.max(0, Math.min(max, px));
  if (rows.value) {
    rows.value.style.transition = animate ? "" : "none";
    rows.value.style.transform = "translateY(" + -offset + "px)";
  }
  const up = offset > 0,
    down = offset < max;
  if (up !== more.value.up || down !== more.value.down) more.value = { up, down };
}
let dragging = false;
// New events, another day count or a minute gone by: keep the place, within the new length.
function refit() {
  nextTick(() => {
    if (!dragging) scrollTo(offset, false);
  });
}
// Separate sources, each compared on its own: one getter returning a fresh array would count
// as a change on every tick and rebuild the agenda each second rather than each minute.
watch(
  [
    () => state.calendar,
    () => state.settings,
    () => Math.floor(state.now / 60000),
    () => state.current,
  ],
  () => {
    nextTick(fitClock);
    refit();
  },
);
// The calendar button, pressed on the calendar, swaps the agenda for the month and back.
const view = ref("agenda");
const screen = CT.screen("calendar");
screen.show = () => {
  nextTick(fitClock);
  nextTick(() => scrollTo(0, false)); // each visit starts at today
};
screen.drag = (dx, dy, axis) => {
  if (view.value !== "agenda" || axis !== "y" || !limit()) return false;
  if (!dragging) {
    dragging = true;
    from = offset;
  }
  scrollTo(from - dy, false);
};
screen.dragEnd = (dx, vx, axis, dy, vy) => {
  dragging = false;
  scrollTo(from - dy - vy * FLICK_MS, true);
};
screen.views = () => ["agenda", "month"];
screen.view = () => view.value;
// When idle: the agenda or the month.
screen.showView = (v) => {
  if (v === "agenda" || v === "month") view.value = v;
};
screen.reselect = (steps = 1) => {
  if (steps % 2) view.value = view.value === "agenda" ? "month" : "agenda";
  refit();
};
onMounted(() => {
  fitClock();
  refit();
  if (document.fonts)
    document.fonts.ready.then(() => {
      fitClock();
      refit();
    });
});
</script>
<template>
  <section
    id="screen-calendar"
    class="screen fill flex"
    :class="{ active: state.current === 'calendar', leaving: state.leaving === 'calendar' }"
  >
    <LeftRail
      ref="rail"
      variant="time"
      :eyebrow="CT.DAYS[parts.day] + ' ' + (parts.month + 1) + '/' + parts.date"
      :title="time"
    >
      <template #lower>
        <Transition name="view"
          ><span v-if="view === 'month'"
            ><template v-if="next"
              >{{ CT.timeText(next.start) }}
              <b class="primary medium">{{ next.title }}</b></template
            ><template v-else-if="state.calendar.status === 'ok'"
              >No events today</template
            ></span
          ></Transition
        >
      </template>
    </LeftRail>
    <ScreenStage class="bg-panel">
      <Transition name="view"
        ><CalendarMonth v-if="view === 'month'" class="stage-safe" :now="state.now"
      /></Transition>
      <Transition name="view"><div v-show="view === 'agenda'" ref="list" class="k-list overflow-hidden stage-safe">
        <div ref="rows" class="k-rows">
          <template v-for="section in sections" :key="section.label">
            <div
              class="k-day font-small medium"
              :class="{ muted: section.label !== 'Today' }"
            >
              {{ section.label }}
            </div>
            <CalendarEvent
              v-for="(event, i) in section.events"
              :key="i"
              :event="event"
              :now="state.now"
            />
          </template>
        </div>
        <div class="k-more k-more-up" :class="{ on: more.up }" />
        <div class="k-more k-more-down" :class="{ on: more.down }" />
      </div></Transition>
      <Transition name="view"
        ><StageMessage
          v-if="view === 'agenda'"
          :title="message.title"
          :detail="message.detail"
      /></Transition>
    </ScreenStage>
  </section>
</template>
