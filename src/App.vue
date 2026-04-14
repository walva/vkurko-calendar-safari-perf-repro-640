<script setup>
import { onMounted, reactive, watch, ref } from 'vue';
import './style.css';
import '@event-calendar/core/index.css';
import {
  Interaction,
  ResourceTimeGrid,
  createCalendar,
  destroyCalendar,
} from '@event-calendar/core';

function parseInteger(value, fallback, min, max) {
  const parsed = Number.parseInt(`${value ?? ''}`, 10);
  if (Number.isNaN(parsed)) {
    return fallback;
  }

  return Math.min(max, Math.max(min, parsed));
}

function parseBoolean(value, fallback = false) {
  if (value === undefined || value === null || value === '') {
    return fallback;
  }

  return ['1', 'true', 'yes', 'on'].includes(`${value}`.toLowerCase());
}

function parseDate(value) {
  if (!value) {
    const d = new Date();
    d.setHours(0, 0, 0, 0);
    return d;
  }

  const date = new Date(`${value}T00:00:00`);
  return Number.isNaN(date.getTime()) ? new Date() : date;
}

function addMinutes(date, minutes) {
  const next = new Date(date.getTime());
  next.setMinutes(next.getMinutes() + minutes);
  return next;
}

function addDays(date, days) {
  const next = new Date(date.getTime());
  next.setDate(next.getDate() + days);
  return next;
}

function atTime(baseDate, hour, minute) {
  const next = new Date(baseDate.getTime());
  next.setHours(hour, minute, 0, 0);
  return next;
}

function makeResources(count) {
  return Array.from({ length: count }, (_, index) => ({
    id: `resource-${index + 1}`,
    title: `Terrain ${index + 1}`,
  }));
}

function makeBookingEvents({
  resources,
  startDate,
  days,
  bookingsPerResourcePerDay,
}) {
  const events = [];

  for (let dayIndex = 0; dayIndex < days; dayIndex += 1) {
    const day = addDays(startDate, dayIndex);
    for (const resource of resources) {
      for (
        let bookingIndex = 0;
        bookingIndex < bookingsPerResourcePerDay;
        bookingIndex += 1
      ) {
        const hour = 7 + bookingIndex * 2;
        const start = atTime(day, hour, 0);
        const end = addMinutes(start, 90);

        events.push({
          id: `booking-${dayIndex}-${resource.id}-${bookingIndex}`,
          resourceId: resource.id,
          start,
          end,
          title: `Booking ${bookingIndex + 1}`,
          backgroundColor: '#2563eb',
          textColor: '#ffffff',
        });
      }
    }
  }

  return events;
}

function makeSlotBackgroundEvents({
  resources,
  startDate,
  days,
  slotStep,
  slotMinHour,
  slotMaxHour,
}) {
  const events = [];
  const slotMinutes = Math.max(1, (slotMaxHour - slotMinHour) * 60);
  const slotsPerDay = Math.floor(slotMinutes / slotStep);

  for (let dayIndex = 0; dayIndex < days; dayIndex += 1) {
    const day = addDays(startDate, dayIndex);
    for (const resource of resources) {
      for (let slotIndex = 0; slotIndex < slotsPerDay; slotIndex += 1) {
        const start = addMinutes(
          atTime(day, slotMinHour, 0),
          slotIndex * slotStep
        );
        const end = addMinutes(start, slotStep);

        events.push({
          id: `slot-${dayIndex}-${resource.id}-${slotIndex}`,
          resourceId: resource.id,
          start,
          end,
          display: 'background',
          classNames: ['sf-calendar-perf-slot'],
          backgroundColor: slotIndex % 2 === 0 ? '#f8fafc' : '#ffffff',
        });
      }
    }
  }

  return events;
}

function readParams() {
  const params = new URLSearchParams(window.location.search);

  return {
    resources: parseInteger(params.get('resources'), 5, 1, 400),
    bookings: parseInteger(params.get('bookings'), 4, 0, 48),
    days: parseInteger(params.get('days'), 7, 1, 31),
    slotStep: parseInteger(params.get('slotStep'), 30, 5, 120),
    slotBackground: parseBoolean(params.get('slotBackground'), true),
    slotMinHour: parseInteger(params.get('slotMinHour'), 7, 0, 23),
    slotMaxHour: parseInteger(params.get('slotMaxHour'), 23, 1, 24),
    startDate: parseDate(params.get('startDate')),
  };
}

const config = reactive(readParams());
const calendarRoot = ref(null);
const stats = ref('');
let calendar = null;

function updateCalendar() {
  if (!calendarRoot.value) return;

  if (calendar) {
    destroyCalendar(calendar);
  }

  const resources = makeResources(config.resources);
  const bookingEvents = makeBookingEvents({
    resources,
    startDate: config.startDate,
    days: config.days,
    bookingsPerResourcePerDay: config.bookings,
  });
  const slotEvents = config.slotBackground
    ? makeSlotBackgroundEvents({
        resources,
        startDate: config.startDate,
        days: config.days,
        slotStep: config.slotStep,
        slotMinHour: config.slotMinHour,
        slotMaxHour: config.slotMaxHour,
      })
    : [];
  const events = [...slotEvents, ...bookingEvents];

  calendar = createCalendar(calendarRoot.value, [ResourceTimeGrid, Interaction], {
    view: config.days === 1 ? 'resourceTimeGridDay' : 'resourceTimeGridWeek',
    date: config.startDate,
    duration: { days: config.days },
    datesAboveResources: true,
    columnWidth: '5em',
    resources,
    events,
    allDaySlot: false,
    headerToolbar: true,
    height: '100%',
    slotDuration: { minutes: config.slotStep },
    snapDuration: { minutes: config.slotStep },
    slotMinTime: `${`${config.slotMinHour}`.padStart(2, '0')}:00:00`,
    slotMaxTime: `${`${config.slotMaxHour}`.padStart(2, '0')}:00:00`,
    slotLabelFormat: { hour: '2-digit', minute: '2-digit', hour12: false },
    editable: false,
    selectable: false,
    nowIndicator: false,
  });

  const slotsText = config.slotBackground ? `on (${config.slotStep}m)` : 'off';
  stats.value = `Rendered: ${config.resources} resources x ${config.days} days | bookings/res/day=${config.bookings} | background slots=${slotsText} | total events=${events.length}`;
}

onMounted(() => {
  updateCalendar();
});

watch(config, () => {
  updateCalendar();
});

function setResources(val) {
  config.resources = val;
}

function addResources(val) {
  config.resources = Math.min(400, Math.max(1, config.resources + val));
}
</script>

<template>
  <div class="sf-calendar-perf-page">
    <div class="sf-calendar-perf-toolbar">
      <div class="sf-calendar-perf-controls">
        <div class="sf-control-group">
          <label>Resources</label>
          <button @click="addResources(-5)">-5</button>
          <button @click="addResources(-1)">-1</button>
          <button @click="addResources(1)">+1</button>
          <button @click="addResources(5)">+5</button>
          <input type="number" v-model.number="config.resources" min="1" max="400" style="width: 50px;" />
        </div>

        <div class="sf-control-group">
          <label>Days</label>
          <button @click="config.days = 1" :class="{ active: config.days === 1 }">1</button>
          <button @click="config.days = 7" :class="{ active: config.days === 7 }">7</button>
          <button @click="config.days = 14" :class="{ active: config.days === 14 }">14</button>
          <input type="number" v-model.number="config.days" min="1" max="31" style="width: 50px;" />
        </div>

        <div class="sf-control-group">
          <label>Bookings/Res/Day</label>
          <select v-model.number="config.bookings">
            <option v-for="i in [0, 1, 2, 4, 8, 12]" :key="i" :value="i">{{ i }}</option>
          </select>
        </div>

        <div class="sf-control-group">
          <label>Slots</label>
          <input type="checkbox" v-model="config.slotBackground" />
          <select v-model.number="config.slotStep" :disabled="!config.slotBackground">
            <option v-for="i in [5, 10, 15, 30, 60]" :key="i" :value="i">{{ i }}m</option>
          </select>
        </div>
      </div>
      <div class="sf-calendar-perf-stats">{{ stats }}</div>
    </div>
    <div ref="calendarRoot" id="sf-calendar-perf-root"></div>
  </div>
</template>
