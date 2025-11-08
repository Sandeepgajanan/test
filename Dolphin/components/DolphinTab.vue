<template>
  <div class="tab-wrap">
    <template v-for="tab in headings" :key="tab.gridid">
      <input
        type="radio"
        class="zessTab"
        :id="tab.gridid + id"
        :name="id"
        :value="tab.gridid"
        v-model="activeTab"
        @change="onChange(tab.gridid)"
      />
      <label :for="tab.gridid + id" :style="{ fontSize }">
        {{ tab.heading }}
      </label>
    </template>
  </div>
</template>

<script>
export default {
  name: 'DolphinTab',
  data() {
    return {
      activeTab: this.defaultSelected, // Initialize activeTab with defaultSelected
    }
  },
  mounted() {
    this.tabClicked({ ACTIVETAB: this.defaultSelected })
  },
  props: {
    id: String,
    defaultSelected: String,
    tabClicked: {
      type: Function,
      default: () => ({ ACTIVETAB: '' }),
    },
    headings: Array, // Assuming headings is an array of objects
    fontSize: {
      type: String,
      default: '12px',
    },
  },
  watch: {
    headings: {
      handler(newHeadings) {
        // Reset activeTab if the new headings do not include the defaultSelected value
        if (!newHeadings.some((tab) => tab.gridid === this.defaultSelected)) {
          this.activeTab = newHeadings.length > 0 ? newHeadings[0].gridid : ''
        }
      },
      immediate: true, // Run the watcher immediately with the initial value
    },
  },
  methods: {
    onChange(tabId) {
      this.tabClicked({ ACTIVETAB: tabId })
    },
    setTab(tab) {
      this.activeTab = tab.gridid
      this.tabClicked({ ACTIVETAB: tab.gridid })
    },
  },
}
</script>
