<template>
  <div class="zess-nav-seperator"></div>
  <div class="zess-header-ribbon" id="template_toolbar">
    <div class="row">
      <div class="col-12 text-center">
        <h1 class="zess-page-heading" id="RibbonHeader">
          {{ catalogObj?.LAY_LOCAL_1?.LBL_3?.DESCRIPTION }}
          <!-- License Master -->
        </h1>
      </div>
      <div class="col-4">
        <div v-if="false" class="icon-bar text-right">
          <i hidden="" class="fa-solid fa-gear"></i>
          <i hidden="" class="fa-solid fa-arrows-rotate"></i>
        </div>
      </div>
    </div>
  </div>
  <div class="grid-page-wrapper gini-m-rl-grid">
    <div class="wrapper-div gini-m-rl-grid">
      <div class="gini-row-cal">
        <CalendarWeekSelector
          v-if="mountedCompleted"
          :initialWeek="1"
          :initialYear="2025"
          @week-selected="handleWeekSelected"
        />
      </div>
      <div class="gini-row" v-if="!loading && JSON.stringify(LAY_LOCAL_GRID_1_COL) !== '[]'">
        <ZessGrid
          width="100%"
          height="35vh"
          GRIDID="LAY_LOCAL_GRID_1"
          v-if="!loading && JSON.stringify(LAY_LOCAL_GRID_1_COL) !== '[]'"
          ref="LAY_LOCAL_GRID_1"
          :columns="LAY_LOCAL_GRID_1_COL"
          :data="LAY_LOCAL_GRID_1_DATA"
          :settings="gridSettings"
          :queryCellInfo="queryCellInfo"
          :toolbarItems="LAY_LOCAL_TOOLBAR_1_toolbarBtns"
          :recordDeselected="recordDeselected"
          :recordSelected="recordSelected211R"
          :GetRefreshData="GetRefreshData"
          :saveLayoutData="saveLayoutData"
          :dropdownLayout="LAY_LOCAL_GRID_1_Layout_List"
          :deleteLayoutList="deleteLayoutList"
          :currentLocale="currentLocale"
          :updateEditData="updateEditData"
          :updateInsertData="updateInsertData"
          :deletedData="deletedData"
          :toolbarClicked="toolbarClicked"
          :isGridLoading="LAY_LOCAL_GRID_1_loading"
        />
      </div>
      <div class="gini-row" v-if="!loading && JSON.stringify(LAY_LOCAL_GRID_2_COL) !== '[]'">
        <CustomZessGrid
          width="100%"
          height="35vh"
          GRIDID="LAY_LOCAL_GRID_2"
          v-if="!loading && JSON.stringify(LAY_LOCAL_GRID_2_COL) !== '[]'"
          ref="LAY_LOCAL_GRID_2"
          :columns="LAY_LOCAL_GRID_2_COL"
          :data="LAY_LOCAL_GRID_2_DATA"
          :settings="gridSettings"
          :queryCellInfoCustomGrid="queryCellInfo211R"
          :toolbarItems="LAY_LOCAL_TOOLBAR_2_toolbarBtns"
          :recordDeselected="recordDeselected"
          :recordSelected="recordSelected"
          :GetRefreshData="GetRefreshData"
          :saveLayoutData="saveLayoutData"
          :dropdownLayout="LAY_LOCAL_GRID_2_Layout_List"
          :deleteLayoutList="deleteLayoutList"
          :currentLocale="currentLocale"
          :updateEditData="updateEditData"
          :updateInsertData="updateInsertData"
          :deletedData="deletedData"
          :toolbarClicked="toolbarClicked"
          :isGridLoading="LAY_LOCAL_GRID_2_loading"
          :depandentOn="$refs.LAY_LOCAL_GRID_1"
        />
      </div>
    </div>
  </div>

  <ZessDialogComponent
    ref="reallocateDialogue"
    width="80vw"
    :closeOnBackdropClick="false"
    :dragable="false"
    :buttons="reallocateDialogueButtons"
    :title="catalogObj?.LAY_GLOBAL_2?.LBL_REALLOCATE?.DESCRIPTION"
    :showCloseButton="true"
  >
    <template #body>
      <ReallocateContainer
        ref="reallocateContainer"
        :gid1Column="LAY_LOCAL_GRID_3_COL"
        :gid1Data="LAY_LOCAL_GRID_3_DATA"
        :gird2Column="LAY_LOCAL_GRID_4_COL"
        :currentLocale="currentLocale"
        :catalogObj="catalogObj"
        :toast="this.$refs.toast"
        :DDL="DDLData"
        :queryCellInfo="queryCellInfo211R"
      />
    </template>
  </ZessDialogComponent>

  <ZessDialogComponent
    ref="approveAllocation"
    width="430px"
    :closeOnBackdropClick="false"
    :dragable="false"
    :buttons="approveReallocateButtons"
    :title="catalogObj?.LAY_GLOBAL_2?.LBL_APPROVE_TITLE?.DESCRIPTION"
    :showCloseButton="true"
  >
    <template #body>
      {{ catalogObj?.LAY_GLOBAL_2?.LBL_APPROVE_DESC?.DESCRIPTION }}
    </template>
  </ZessDialogComponent>

  <ZessDialogComponent
    ref="rejectAllocation"
    width="430px"
    :closeOnBackdropClick="false"
    :dragable="false"
    :buttons="rejectReallocateButtons"
    :title="catalogObj?.LAY_GLOBAL_2?.LBL_REJECT_TITLE?.DESCRIPTION"
    :showCloseButton="true"
  >
    <template #body>
      {{ catalogObj?.LAY_GLOBAL_2?.LBL_REJECT_DESC?.DESCRIPTION }}
    </template>
  </ZessDialogComponent>

  <ZessToastComponent
    ref="toast"
    :id="TRANCODE + '_toast'"
    :showCloseButton="true"
    :showProgressBar="true"
    :autoHide="true"
    :waitOnHover="true"
    :title="''"
    :message="''"
    :duration="4000"
  />
</template>

<script>
import {
  mounted,
  watcher,
  commonMethods,
  getRequestBody,
  getLoginData,
  getCatalog,
} from '../common/commonFunctions.js'

import { ApiService } from '../Service/functional.js'

import CalendarWeekSelector from '../components/CalendarWeekSelector.vue'
import ZessGrid from '../components/ZessGrid.vue'
import CustomZessGrid from '../components/CustomZessGrid.vue'
import ZessDialogComponent from '../components/ZessDialogComponent/index.vue'
import ReallocateContainer from './components/ReallocateContainer.vue'
import ZessToastComponent from '../components/ZessToastComponent/index.vue'

export default {
  name: '211RZess',
  components: {
    CalendarWeekSelector,
    ZessGrid,
    ReallocateContainer,
    ZessDialogComponent,
    CustomZessGrid,
    ZessToastComponent,
  },
  props: {
    propsData: {
      type: Object,
    },
    propsCatalog: {
      tyoe: Object,
    },
    propsCatalogObj: {
      type: Object,
    },
    propsCELL_THEME: {
      type: Object,
    },
    setCatalog: {
      type: Function,
    },
  },
  data() {
    return {
      LANGUAGE: '',
      DDLData: [],
      TRANCODE: this.$route.query.tcode,
      PROGRAMID: this.$route.query.programID,
      catalog: {},
      catalogObj: {},
      CELL_THEME: [],
      currentLocale: {},
      gridSettings: {
        currentPage: 1,
        pageSize: 50,
        pageSizes: [50, 100, 150, 200, 250, 300, 'All'],
        groupSize: 6,
      },

      LAY_LOCAL_GRID_1_Layout_List: [],
      LAY_LOCAL_GRID_2_Layout_List: [],
      LAY_LOCAL_GRID_3_Layout_List: [],
      LAY_LOCAL_GRID_4_Layout_List: [],
      LAY_LOCAL_GRID_1_COL: [],
      LAY_LOCAL_GRID_2_COL: [],
      LAY_LOCAL_GRID_3_COL: [],
      LAY_LOCAL_GRID_4_COL: [],
      LAY_LOCAL_GRID_1_DATA: [],
      LAY_LOCAL_GRID_2_DATA: [],
      LAY_LOCAL_GRID_3_DATA: [],
      LAY_LOCAL_GRID_4_DATA: [],
      LAY_LOCAL_TOOLBAR_1_toolbarBtns: [],
      LAY_LOCAL_TOOLBAR_2_toolbarBtns: [],
      LAY_LOCAL_TOOLBAR_3_toolbarBtns: [],
      LAY_LOCAL_TOOLBAR_4_toolbarBtns: [],
      LAY_LOCAL_GRID_1_SELECTED_ROW: {},
      LAY_LOCAL_GRID_2_SELECTED_ROW: {},
      LAY_LOCAL_GRID_1_loading: true,
      LAY_LOCAL_GRID_2_loading: false,
      LAY_LOCAL_GRID_3_loading: false,
      LAY_LOCAL_GRID_4_loading: false,

      cuurentLayout: '',

      reallocateDialogueButtons: [
        {
          text: '',
          onclick: this.reallocate,
          value: '',
          isPrimary: true,
        },
        {
          text: '',
          onclick: (e) => {
            this.$refs.reallocateDialogue.hide()
          },
          value: '',
        },
      ],

      approveReallocateButtons: [
        {
          text: '',
          onclick: this.approveReallocation,
          value: '',
          isPrimary: true,
        },
        {
          text: '',
          onclick: (e) => {
            this.$refs.approveAllocation.hide()
          },
          value: '',
        },
      ],

      rejectReallocateButtons: [
        {
          text: '',
          onclick: this.rejectReallocation,
          value: '',
          isPrimary: true,
        },
        {
          text: '',
          onclick: (e) => {
            this.$refs.rejectAllocation.hide()
          },
          value: '',
        },
      ],

      mountedCompleted: false,
      WEEKID: '',
      YEAR: '',
    }
  },
  async mounted() {
    debugger
    if (this.$route.name !== 'LOGIN') {
      this.TRANCODE = this.$route.query.Tcode || this.$route.query.tcode
      this.PROGRAMID = this.$route.query.programID
    }

    this.refreshStatus()

    this.LANGUAGE = localStorage.LANGUAGE || DEFAULT_LANGUAGE_TYPE

    const { catalog, layoutCatalog, CELL_THEME, DDLData } = await getCatalog(
      this.TRANCODE,
      this.PROGRAMID
    )
    if (catalog !== undefined && layoutCatalog !== undefined) {
      this.DDLData = DDLData

      this.catalog = catalog
      this.CELL_THEME = CELL_THEME
      this.catalogObj = layoutCatalog
      this.setCatalog({
        catalogObj: this.catalogObj,
        catalog,
      })

      // this.getCurrentWeekLocation();
      // this.LAY_LOCAL_GRID_1_DATA = await this.fetchGridData("LAY_LOCAL_GRID_1");
      // this.loading = false;

      // this.LAY_LOCAL_GRID_3_DATA = await this.fetchGridData("LAY_LOCAL_GRID_3");
    } else {
      this.$refs.toast.show({
        title: 'Error',
        message: 'Catalog Download Failed',
        type: 'error',
        autoHide: false,
      })
    }

    this.GetLayoutList()
    this.mountedCompleted = true
  },
  methods: {
    ...commonMethods,
    getISOWeekNumber(date = new Date()) {
      const tempDate = new Date(date.getTime())
      tempDate.setHours(0, 0, 0, 0)
      // Set to nearest Thursday (current date + 4 - current day number)
      tempDate.setDate(tempDate.getDate() + 4 - (tempDate.getDay() || 7))
      const yearStart = new Date(tempDate.getFullYear(), 0, 1)
      const weekNo = Math.ceil(((tempDate - yearStart) / 86400000 + 1) / 7)
      return weekNo
    },
    async reallocate() {
      debugger
      let data = Object.values(this.$refs.reallocateContainer.reallocateData).map((item) => {
        delete item.selected
        delete item.id
        return item
      })

      let colA119Id = this.LAY_LOCAL_GRID_4_COL.reduce((acc, item) => {
        acc[item.field] = item.A119ID
        return acc
      }, {})

      let jsonValue = data.map((item) => {
        let j = {}
        Object.keys(item).forEach((key) => {
          j[colA119Id[key]] = item[key]
        })
        return j
      })

      let stdRequestBody = getRequestBody(this.TRANCODE, this.PROGRAMID, 'REALLOCATE')

      stdRequestBody.dataPayload.keyValueParameters.JSONDATA = JSON.stringify(jsonValue)
      stdRequestBody.dataPayload.keyValueParameters.WEEKID = this.WEEKID.toString()
      stdRequestBody.dataPayload.keyValueParameters.YEAR = this.YEAR.toString()

      let response = await ApiService(COCKPIT_API_URL, stdRequestBody)

      if (response.errorHeader.errorType === 'S') {
        this.$refs.toast.show({
          title: 'Success',
          message: response.errorHeader.errorMessage,
          type: 'success',
        })
        this.$refs.reallocateDialogue.hide()
        this.LAY_LOCAL_GRID_2_DATA = []
        this.$refs[this.cuurentLayout].refreshGrid()
      }

      console.log(jsonValue)
    },

    async approveReallocation() {
      debugger
      this.approveReallocateButtons[0].isDisabled = true
      let stdRequestBody = getRequestBody(this.TRANCODE, this.PROGRAMID, 'APPROVE_REALLOCATION')

      let payload = this.getPayload(this.cuurentLayout)

      stdRequestBody.dataPayload.keyValueParameters = {
        ...stdRequestBody.dataPayload.keyValueParameters,
        ...payload,
        LAYOUTID: this.cuurentLayout,
        WEEKID: this.WEEKID.toString(),
        YEAR: this.YEAR.toString(),
      }

      let response = await ApiService(COCKPIT_API_URL, stdRequestBody)
      this.approveReallocateButtons[0].isDisabled = false

      if (response.errorHeader.errorType === 'S') {
        this.$refs.toast.show({
          title: 'Success',
          message: response.errorHeader.errorMessage,
          type: 'success',
        })
        this.$refs.approveAllocation.hide()
        this.LAY_LOCAL_GRID_2_DATA = []
        this.$refs[this.cuurentLayout].refreshGrid()
      } else {
        this.$refs.toast.show({
          title: 'Error',
          message: response.errorHeader.errorMessage,
          type: 'error',
        })
      }
    },

    async rejectReallocation() {
      this.rejectReallocateButtons[0].isDisabled = true
      debugger
      let stdRequestBody = getRequestBody(this.TRANCODE, this.PROGRAMID, 'REJECT_REALLOCATION')

      let payload = this.getPayload(this.cuurentLayout)

      stdRequestBody.dataPayload.keyValueParameters = {
        ...stdRequestBody.dataPayload.keyValueParameters,
        ...payload,
        LAYOUTID: this.cuurentLayout,
        WEEKID: this.WEEKID.toString(),
        YEAR: this.YEAR.toString(),
      }

      let response = await ApiService(COCKPIT_API_URL, stdRequestBody)
      this.rejectReallocateButtons[0].isDisabled = false

      if (response.errorHeader.errorType === 'S') {
        this.$refs.toast.show({
          title: 'Success',
          message: response.errorHeader.errorMessage,
          type: 'success',
        })
        this.$refs.rejectAllocation.hide()
        this.LAY_LOCAL_GRID_2_DATA = []
        this.$refs[this.cuurentLayout].refreshGrid()
      } else {
        this.$refs.toast.show({
          title: 'Error',
          message: response.errorHeader.errorMessage,
          type: 'error',
        })
      }
    },

    getPayload(layoutid) {
      debugger
      let selectedData = JSON.parse(JSON.stringify(this.$refs[layoutid].getSelectedRecords()[0]))
      delete selectedData.id
      delete selectedData.selected
      let payload = {}
      let jsonValue = [{}]
      this[layoutid + '_COL'].forEach((item) => {
        if (item.DATATRANSFERFLAG) {
          payload[item.A119ID] = selectedData[item.field]
        }

        if (item.JSONDATAFLAG) {
          jsonValue[0][item.A119ID] = selectedData[item.field]
        }
      })

      payload.JSONDATA = JSON.stringify(jsonValue)
      return payload
    },
    async GetRefreshData(layoutid, depandentOn, selectedRowData) {
      debugger
      if (depandentOn) {
        let IDENTIFIER = depandentOn?.getSelectedRecords()[0]?.COL_99
        if (IDENTIFIER) {
          this[layoutid + '_DATA'] = []
          this[layoutid + '_loading'] = true
          let data = await this.fetchGridData(layoutid, IDENTIFIER, undefined, {
            WEEKID: this.WEEKID.toString(),
            YEAR: this.YEAR.toString(),
          })
          this[layoutid + '_loading'] = false
          this[layoutid + '_DATA'] = data.results.Table
        }
      } else {
        this[layoutid + '_DATA'] = []
        // let IDENTIFIER = this.$refs[depandentOn]?.getSelectedRecords()[0]?.COL_99;
        this[layoutid + '_loading'] = true

        let data = await this.fetchGridData(layoutid, undefined, undefined, {
          WEEKID: this.WEEKID.toString(),
          YEAR: this.YEAR.toString(),
        })
        this[layoutid + '_loading'] = false
        this[layoutid + '_DATA'] = data.results.Table //GP-3211
      }
    },
    async extendedToolBar(id, obj, row, gridId) {
      this.rejectReallocateButtons[0].isDisabled = false
      this.approveReallocateButtons[0].isDisabled = false
      this.cuurentLayout = gridId
      if (id.id === 'BTN_REALLOCATE') {
        this.fetchGridData('LAY_LOCAL_GRID_3', undefined, undefined, {
          WEEKID: this.WEEKID.toString(),
          YEAR: this.YEAR.toString(),
        }).then((response) => {
          this.LAY_LOCAL_GRID_3_DATA = []
          this.LAY_LOCAL_GRID_3_DATA = [...response.results.Table]
          this.$refs.reallocateDialogue.show()
        })
        this.reallocateDialogueButtons[0].text = this.currentLocale?.okBtn
        this.reallocateDialogueButtons[0].value = this.currentLocale?.okBtn

        this.reallocateDialogueButtons[1].text = this.currentLocale?.cancelBtn
        this.reallocateDialogueButtons[1].value = this.currentLocale?.cancelBtn
      } else if (id.id === 'BTN_APPROVE') {
        if (obj.getSelectedRecords().length === 1) {
          this.approveReallocateButtons[0].text = this.currentLocale?.okBtn
          this.approveReallocateButtons[0].value = this.currentLocale?.okBtn

          this.approveReallocateButtons[1].text = this.currentLocale?.cancelBtn
          this.approveReallocateButtons[1].value = this.currentLocale?.cancelBtn
          this.$refs.approveAllocation.show()
        } else if (obj.getSelectedRecords().length > 1) {
          obj.$refs.selectOnlyOneRecord.show()
        } else {
          obj.$refs.SelectRecord.show()
        }
      } else if (id.id === 'BTN_REJECT') {
        if (obj.getSelectedRecords().length === 1) {
          this.rejectReallocateButtons[0].text = this.currentLocale?.okBtn
          this.rejectReallocateButtons[0].value = this.currentLocale?.okBtn

          this.rejectReallocateButtons[1].text = this.currentLocale?.cancelBtn
          this.rejectReallocateButtons[1].value = this.currentLocale?.cancelBtn
          this.$refs.rejectAllocation.show()
        } else if (obj.getSelectedRecords().length > 1) {
          obj.$refs.selectOnlyOneRecord.show()
        } else {
          obj.$refs.SelectRecord.show()
        }
      }
    },
    async handleWeekSelected(weekData) {
      debugger
      let currentWeek = this.getISOWeekNumber()
      let currentYear = new Date().getFullYear()
      this.WEEKID = weekData.weekNumber
      this.YEAR = weekData.year

      if (currentWeek != this.WEEKID || currentYear != this.YEAR) {
        this.LAY_LOCAL_TOOLBAR_1_toolbarBtns.forEach((item) => {
          if (item.id === 'BTN_REALLOCATE') {
            item.disable = true
          }
          if (item.id === 'BTN_APPROVE') {
            item.disable = true
          }
          if (item.id === 'BTN_REJECT') {
            item.disable = true
          }
        })
      } else {
        this.LAY_LOCAL_TOOLBAR_1_toolbarBtns.forEach((item) => {
          if (item.id === 'BTN_REALLOCATE') {
            item.disable = false
          }
          if (item.id === 'BTN_APPROVE') {
            item.disable = false
          }
          if (item.id === 'BTN_REJECT') {
            item.disable = false
          }
        })
      }

      this.LAY_LOCAL_GRID_1_DATA = []
      this.LAY_LOCAL_GRID_2_DATA = []
      let fetchData = await this.fetchGridData('LAY_LOCAL_GRID_1', undefined, undefined, {
        WEEKID: this.WEEKID.toString(),
        YEAR: this.YEAR.toString(),
      })
      this.LAY_LOCAL_GRID_1_DATA = fetchData.results.Table
    },
    async recordSelected211R(args) {
      if (args.id === 'LAY_LOCAL_GRID_1') {
        typeof this.LAY_LOCAL_GRID_1_SELECTED_ROW === 'object'
          ? (this.LAY_LOCAL_GRID_1_SELECTED_ROW = args)
          : null
        this.LAY_LOCAL_GRID_2_DATA = []
        let gridData = await this.fetchGridData('LAY_LOCAL_GRID_2', args.row.COL_99, undefined, {
          WEEKID: this.WEEKID.toString(),
          YEAR: this.YEAR.toString(),
        })
        this.LAY_LOCAL_GRID_2_DATA = gridData.results.Table
      }
    },

    queryCellInfo211R(row, column) {
      if (column.layoutid === 'LAY_LOCAL_GRID_4' || column.layoutid === 'LAY_LOCAL_GRID_2') {
        if (['COL_6', 'COL_7', 'COL_8', 'COL_9', 'COL_10'].includes(column.field)) {
          let style = {
            backgroundColor: 'rgb(255 255 175)',
            textAlign: 'center',
            whiteSpace: 'nowrap',
            overflow: 'hidden',
            textOverflow: 'ellipsis',
          }

          if (column.field == 'COL_6') {
            style.borderLeft = '3px solid rgb(0, 0, 0)'
          }

          return style
        }
      } else if (column.layoutid === 'LAY_LOCAL_GRID_3' && column.field === 'COL_5') {
        let gridRow = this.LAY_LOCAL_GRID_3_DATA.find((item) => {
          debugger
          if (
            item.COL_1 === row.COL_1 &&
            item.COL_2 === row.COL_2 &&
            item.COL_3 === row.COL_3 &&
            item.COL_4 === row.COL_4
          ) {
            return true
          } else {
            return false
          }
        })
        if (gridRow) {
          if (gridRow.COL_5.toString() === row.COL_5.toString()) {
            return {}
          } else {
            let style = {
              backgroundColor: 'rgb(255 255 175)',
              textAlign: 'left',
              whiteSpace: 'nowrap',
              overflow: 'hidden',
              textOverflow: 'ellipsis',
            }
            return style
          }
        }
      }
      debugger
    },
  },
  watch: {
    ...watcher,
  },
}
</script>

<style>
</style>