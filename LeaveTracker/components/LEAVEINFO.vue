<template>
  <DIALOGCOMP
    ref="leaveinfoDialog"
    :closeOnBackdropClick="false"
    :visible="true"
    :title="'Leaveinfo'"
    :dragable="false"
    :showCloseButton="true"
    :onClose="removeComponent"
  >
    <div class="leave-info-wrapper">
      <div class="leave-info-container">
        <table class="leave-info-table">
          <thead>
            <tr>
              <th>Abbreviation</th>
              <th>Full Form</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="(item, index) in leaveAbbreviations" :key="index">
              <td>{{ item.abbreviation }}</td>
              <td>{{ item.fullForm }}</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </DIALOGCOMP>
</template>

<script>
import DIALOGCOMP from '../../../2508COMP/DIALOGCOMP.vue'
export default {
  name: 'LeaveInfo',
  components: {
    DIALOGCOMP,
  },
  data() {
    return {
      leaveAbbreviations: [
        { abbreviation: 'WE', fullForm: 'WE' },
        { abbreviation: 'PL/PF', fullForm: 'PL/PF' },
        { abbreviation: 'PA', fullForm: 'PA' },
        { abbreviation: 'SL/SF', fullForm: 'SL/SF' },
        { abbreviation: 'SM', fullForm: 'SM' },
        { abbreviation: 'SA', fullForm: 'SA' },
        { abbreviation: 'OH/OHF', fullForm: 'OH/OHF' },
      ],
    }
  },
  mounted() {
    this.$refs.leaveinfoDialog.show()
  },
  methods: {
    removeComponent() {
      this.$emit('removeComponent')
    },
  }
}
</script>

<style scoped>
/* ✅ Wrapper ensures table is always centered */
.leave-info-wrapper {
  width: 93%;
  display: flex;
  justify-content: center;
}

/* ✅ Fixed width, balanced layout */
.leave-info-container {
  width: 420px; /* fixed width */
  margin: 20px 0;
  background-color: var(--hf-bg);
  border-radius: 12px;
  box-shadow: var(--hover-shadow);
  overflow: hidden;
  text-align: center;
}



/* ✅ Full table width */
.leave-info-table {
  width: 100%;
  border-collapse: collapse;
}

/* ✅ Equal row heights & clean text visuals */
.leave-info-table th,
.leave-info-table td {
  height: 42px; /* fixed height for uniform rows */
  padding: 8px;
  border-bottom: 1px solid var(--border-color);
  font-size: 14px;
  color: var(--text-color);
}

/* ✅ Light header row */
.leave-info-table th {
  background-color: #1976d2;
  color: #ffffff;
}

/* ✅ Remove last extra borderline */
.leave-info-table tr:last-child td {
  border-bottom: none;
}

/* ✅ Zebra striping for visual clarity */
.leave-info-table tbody tr:nth-child(even) {
  background-color: var(--sidebar-bg);
}
</style>
