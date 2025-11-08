<template>
  <div class="pxm-calendar">
    <!-- Fixed Header -->
    <div class="pxm-header">
      <button @click="prevMonth" class="pxm-nav-btn">◀</button>
      <h2>{{ currentMonth.format('MMMM YYYY') }}</h2>
      <button @click="nextMonth" class="pxm-nav-btn">▶</button>
    </div>

    <!-- Scrollable Calendar Table -->
    <div class="pxm-body">
      <!-- Left (fixed associates) -->
      <div class="pxm-left">
        <div class="pxm-left-header">Associates</div>
        <div class="pxm-left-list">
          <div
            v-for="(associate, index) in associates"
            :key="index"
            class="pxm-associate"
          >
            {{ associate.name }}
          </div>
        </div>
      </div>

      <!-- Right (scrollable date cells) -->
      <div class="pxm-right">
        <!-- Dates header -->
        <div class="pxm-dates-header">
          <div
            v-for="day in daysInMonth"
            :key="day.date"
            class="pxm-date-cell"
          >
            <div class="pxm-date-num">{{ day.day }}</div>
            <div class="pxm-date-week">{{ day.weekday }}</div>
          </div>
        </div>

        <!-- Associates rows -->
        <div class="pxm-rows">
          <div
            v-for="(associate, index) in associates"
            :key="'row-' + index"
            class="pxm-row"
          >
            <div
              v-for="day in daysInMonth"
              :key="associate.name + '-' + day.date"
              class="pxm-day-cell"
            >
              <div
                v-if="getLeaveType(associate.name, day.date)"
                :class="['pxm-leave', getLeaveType(associate.name, day.date)]"
              >
                {{ getLeaveType(associate.name, day.date) }}
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import moment from 'moment'

export default {
  name: 'CalendarMonth',
  data() {
    return {
      currentMonth: moment(),
      associates: [
        { name: 'Pooja Naik' },
        { name: 'Shriram Naik' },
        { name: 'Sandy Bandy' },
        { name: 'Melissa Goat' },
        { name: 'Manisha Kulal' },
        { name: 'Vikas Moodabidri' },
        { name: 'Gaurav Kale' },
        { name: 'Bharathesh Gowda' },
        { name: 'John Doe' },
        { name: 'Jane Doe' },
      ],
      leaves: [
        { name: 'Melissa Goat', date: '2025-03-02', type: 'PL' },
        { name: 'Vikas Moodabidri', date: '2025-03-04', type: 'PL' },
        { name: 'Bharathesh Gowda', date: '2025-03-04', type: 'LOP' },
        { name: 'Shriram Naik', date: '2025-03-10', type: 'LOP' },
        { name: 'Gaurav Kale', date: '2025-03-14', type: 'LOP' },
      ],
    }
  },
  computed: {
    daysInMonth() {
      const start = this.currentMonth.clone().startOf('month')
      const end = this.currentMonth.clone().endOf('month')
      const days = []
      let day = start.clone()
      while (day.isBefore(end) || day.isSame(end)) {
        const weekday = day.format('ddd')
        if (weekday !== 'Sat' && weekday !== 'Sun') {
          days.push({
            date: day.format('YYYY-MM-DD'),
            day: day.format('D'),
            weekday,
          })
        }
        day.add(1, 'day')
      }
      return days
    },
  },
  methods: {
    nextMonth() {
      this.currentMonth = this.currentMonth.clone().add(1, 'month')
    },
    prevMonth() {
      this.currentMonth = this.currentMonth.clone().subtract(1, 'month')
    },
    getLeaveType(name, date) {
      const leave = this.leaves.find((l) => l.name === name && l.date === date)
      return leave ? leave.type : null
    },
  },
}
</script>

<style scoped>
.pxm-calendar {
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  overflow: hidden;
  display: flex;
  flex-direction: column;
  height: 480px; /* Fixed height */
}

/* Header */
.pxm-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: #007bff;
  color: #fff;
  padding: 8px 16px;
  font-weight: 600;
  font-size: 14px;
}

.pxm-nav-btn {
  background: #fff;
  color: #007bff;
  border: none;
  border-radius: 4px;
  padding: 4px 8px;
  cursor: pointer;
  font-weight: bold;
}

/* Body Layout */
.pxm-body {
  display: flex;
  flex: 1;
  overflow: hidden;
}

/* Left (Fixed Associates Column) */
.pxm-left {
  flex-shrink: 0;
  width: 180px;
  background: #f9f9f9;
  border-right: 1px solid #ddd;
  display: flex;
  flex-direction: column;
}

.pxm-left-header {
  background: #f1f1f1;
  font-weight: 600;
  text-align: center;
  padding: 8px;
  border-bottom: 1px solid #ddd;
  position: sticky;
  top: 0;
  z-index: 2;
}

.pxm-left-list {
  overflow-y: auto;
  flex: 1;
}

.pxm-associate {
  padding: 6px 8px;
  border-bottom: 1px solid #eee;
  font-size: 13px;
  background: #fff;
  white-space: nowrap;
}

/* Right (Scrollable Date Section) */
.pxm-right {
  flex: 1;
  overflow-x: auto;
  overflow-y: hidden;
  position: relative;
}

.pxm-dates-header {
  display: flex;
  position: sticky;
  top: 0;
  z-index: 1;
  background: #fafafa;
  border-bottom: 1px solid #ddd;
}

.pxm-date-cell {
  flex: 0 0 60px;
  text-align: center;
  border-right: 1px solid #eee;
  padding: 6px 0;
}

.pxm-date-num {
  font-weight: 600;
  font-size: 12px;
}

.pxm-date-week {
  font-size: 10px;
  color: #777;
}

.pxm-rows {
  overflow-y: auto;
  height: calc(100% - 40px);
}

.pxm-row {
  display: flex;
}

.pxm-day-cell {
  flex: 0 0 60px;
  height: 34px;
  border-right: 1px solid #eee;
  border-bottom: 1px solid #eee;
  position: relative;
}

/* Leave Cells */
.pxm-leave {
  width: 100%;
  height: 100%;
  text-align: center;
  font-size: 12px;
  font-weight: 600;
  line-height: 34px;
  border-radius: 4px;
}

.pxm-leave.PL {
  background: #e0c7ff;
  color: #333;
}

.pxm-leave.LOP {
  background: #b3e5fc;
  color: #333;
}

/* Scrollbars */
.pxm-left-list::-webkit-scrollbar,
.pxm-right::-webkit-scrollbar,
.pxm-rows::-webkit-scrollbar {
  height: 8px;
  width: 8px;
}

.pxm-left-list::-webkit-scrollbar-thumb,
.pxm-right::-webkit-scrollbar-thumb,
.pxm-rows::-webkit-scrollbar-thumb {
  background: #ccc;
  border-radius: 4px;
}
</style>
