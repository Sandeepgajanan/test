<template>
  <!-- Page to view all license -->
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

  <div class="grid-page-wrapper gini-m-rl">
    <template v-if="!loading && JSON.stringify(LAY_LOCAL_GRID_1_COL) !== '[]'">
      <DolphinTab
        v-if="!loading && JSON.stringify(LAY_LOCAL_GRID_1_COL) !== '[]'"
        ref="Dolphintab1"
        id="Dolphintab1"
        defaultSelected="LAY_LOCAL_GRID_1"
        :headings="[
          {
            heading: catalogObj?.LAY_LOCAL_2?.SF_TAB_TITLE1?.DESCRIPTION,
            gridid: 'LAY_LOCAL_GRID_1',
          },
          {
            heading: catalogObj?.LAY_LOCAL_2?.SF_TAB_TITLE2?.DESCRIPTION,
            gridid: 'LAY_LOCAL_GRID_2',
          },
          // catalogObj?.LAY_LOCAL_2?.SF_TAB_TITLE1?.DESCRIPTION,
          // catalogObj?.LAY_LOCAL_2?.SF_TAB_TITLE2?.DESCRIPTION,
        ]"
        :tabClicked="Tab1Clicked"
      />
      <!-- :style="{ display: Tab1Grid1 ? 'block' : 'none' }" -->
      <ZessGrid
        :style="{ display: Tab1Grid1 ? 'block' : 'none' }"
        GRIDID="LAY_LOCAL_GRID_1"
        v-if="!loading && JSON.stringify(LAY_LOCAL_GRID_1_COL) !== '[]'"
        :columns="LAY_LOCAL_GRID_1_COL"
        :data="LAY_LOCAL_GRID_1_DATA"
        :settings="gridSettings"
        :queryCellInfo="queryCellInfo"
        :height="tableHeight + 'px'"
        :recordDeselected="recordDeselected222DPM"
        :recordSelected="recordSelected222DPM"
        :templateIndex="templateIndex"
        :updateEditData="updateEditData"
        :updateInsertData="updateInsertData"
        :deletedData="deletedData"
        :columnWidth="columnWidth"
        :toolbarItems="LAY_LOCAL_TOOLBAR_1_toolbarBtns"
        :callListlayout="callListlayout"
        :deleteLayoutList="deleteLayoutList"
        @column-field="handleColumnField"
        :GetRefreshData="GetRefreshPaginationData"
        :dropdownLayout="LAY_LOCAL_GRID_1_Layout_List"
        :currentLocale="currentLocale"
        :toolbarClicked="toolbarClicked"
        :pageNo="pageNo"
        :MaximumValue="MaximumValue"
        :Percentage="Percentage"
        :isGridLoading="LAY_LOCAL_GRID_1_loading"
        ref="LAY_LOCAL_GRID_1"
      />
      <!-- :style="{ display: Tab1Grid2 ? 'block' : 'none' }" -->
      <ZessGrid
        :style="{ display: Tab1Grid2 ? 'block' : 'none' }"
        GRIDID="LAY_LOCAL_GRID_2"
        v-if="!loading && JSON.stringify(LAY_LOCAL_GRID_2_COL) !== '[]'"
        :columns="LAY_LOCAL_GRID_2_COL"
        :data="LAY_LOCAL_GRID_2_DATA"
        :settings="gridSettings"
        :queryCellInfo="queryCellInfo"
        :height="tableHeight + 'px'"
        :recordDeselected="recordDeselected222DPM"
        :recordSelected="recordSelected222DPM"
        :templateIndex="templateIndex"
        :updateEditData="updateEditData"
        :updateInsertData="updateInsertData"
        :deletedData="deletedData"
        :columnWidth="columnWidth"
        :toolbarItems="LAY_LOCAL_TOOLBAR_2_toolbarBtns"
        :callListlayout="callListlayout"
        :deleteLayoutList="deleteLayoutList"
        @column-field="handleColumnField"
        :GetRefreshData="GetRefreshDataGrid2"
        :dropdownLayout="LAY_LOCAL_GRID_2_Layout_List"
        :currentLocale="currentLocale"
        :toolbarClicked="toolbarClicked"
        :isGridLoading="LAY_LOCAL_GRID_2_loading"
        ref="LAY_LOCAL_GRID_2"
        :depandentOn="$refs.LAY_LOCAL_GRID_1"
      />

      <SplitterComponent :enabled="true" :vertical="true" @resizeHeight="resizeHeight" />

      <DolphinTab
        v-if="!loading && JSON.stringify(LAY_LOCAL_GRID_3_COL) !== '[]'"
        id="Dolphintab2"
        ref="Dolphintab2"
        defaultSelected="LAY_LOCAL_GRID_3"
        :headings="[
          {
            heading: catalogObj?.LAY_LOCAL_2?.SF_TAB_TITLE3?.DESCRIPTION,
            gridid: 'LAY_LOCAL_GRID_3',
          },
          {
            heading: catalogObj?.LAY_LOCAL_2?.SF_TAB_TITLE4?.DESCRIPTION,
            gridid: 'LAY_LOCAL_GRID_4',
          },
          {
            heading: catalogObj?.LAY_LOCAL_2?.SF_TAB_TITLE5?.DESCRIPTION,
            gridid: 'LAY_LOCAL_GRID_5',
          },
          // catalogObj?.LAY_LOCAL_2?.SF_TAB_TITLE1?.DESCRIPTION,
          // catalogObj?.LAY_LOCAL_2?.SF_TAB_TITLE2?.DESCRIPTION,
        ]"
        :tabClicked="Tab2Clicked"
      />

      <!-- <template v-if="Tab2Grid1"> -->
      <!-- :style="{ display: Tab2Grid1 ? 'block' : 'none' }" -->
      <ZessGrid
        GRIDID="LAY_LOCAL_GRID_3"
        :style="{ display: Tab2Grid1 ? 'block' : 'none' }"
        v-if="!loading && JSON.stringify(LAY_LOCAL_GRID_3_COL) !== '[]'"
        :columns="LAY_LOCAL_GRID_3_COL"
        :data="LAY_LOCAL_GRID_3_DATA"
        :settings="gridSettings"
        :queryCellInfo="queryCellInfo"
        height="350px"
        :recordDeselected="recordDeselected222DPM"
        :recordSelected="recordSelected222DPM"
        :templateIndex="templateIndex"
        :updateEditData="updateEditData"
        :updateInsertData="updateInsertData"
        :deletedData="deletedData"
        :columnWidth="columnWidth"
        :toolbarItems="LAY_LOCAL_TOOLBAR_3_toolbarBtns"
        :callListlayout="callListlayout"
        :deleteLayoutList="deleteLayoutList"
        @column-field="handleColumnField"
        :GetRefreshData="GetRefreshData"
        :dropdownLayout="LAY_LOCAL_GRID_3_Layout_List"
        :currentLocale="currentLocale"
        :toolbarClicked="toolbarClicked"
        :isGridLoading="LAY_LOCAL_GRID_3_loading"
        ref="LAY_LOCAL_GRID_3"
        :depandentOn="$refs.LAY_LOCAL_GRID_1"
      />
      <ZessGrid
        GRIDID="LAY_LOCAL_GRID_4"
        :style="{ display: Tab2Grid2 ? 'block' : 'none' }"
        v-if="!loading && JSON.stringify(LAY_LOCAL_GRID_4_COL) !== '[]'"
        :columns="LAY_LOCAL_GRID_4_COL"
        :data="LAY_LOCAL_GRID_4_DATA"
        :settings="gridSettings"
        :queryCellInfo="queryCellInfo"
        height="350px"
        :templateIndex="templateIndex"
        :updateEditData="updateEditData"
        :updateInsertData="updateInsertData"
        :deletedData="deletedData"
        :columnWidth="columnWidth"
        :toolbarItems="LAY_LOCAL_TOOLBAR_4_toolbarBtns"
        :callListlayout="callListlayout"
        :deleteLayoutList="deleteLayoutList"
        @column-field="handleColumnField"
        :GetRefreshData="GetRefreshData"
        :dropdownLayout="LAY_LOCAL_GRID_4_Layout_List"
        :currentLocale="currentLocale"
        :toolbarClicked="toolbarClicked"
        :isGridLoading="LAY_LOCAL_GRID_4_loading"
        ref="LAY_LOCAL_GRID_4"
        :depandentOn="$refs.LAY_LOCAL_GRID_2"
      />
      <ZessGrid
        GRIDID="LAY_LOCAL_GRID_5"
        :style="{ display: Tab2Grid3 ? 'block' : 'none' }"
        v-if="!loading && JSON.stringify(LAY_LOCAL_GRID_5_COL) !== '[]'"
        :columns="LAY_LOCAL_GRID_5_COL"
        :data="LAY_LOCAL_GRID_5_DATA"
        :settings="gridSettings"
        :queryCellInfo="queryCellInfo"
        height="350px"
        :templateIndex="templateIndex"
        :updateEditData="updateEditData"
        :updateInsertData="updateInsertData"
        :deletedData="deletedData"
        :columnWidth="columnWidth"
        :toolbarItems="LAY_LOCAL_TOOLBAR_5_toolbarBtns"
        :callListlayout="callListlayout"
        :deleteLayoutList="deleteLayoutList"
        @column-field="handleColumnField"
        :GetRefreshData="GetRefreshData"
        :dropdownLayout="LAY_LOCAL_GRID_5_Layout_List"
        :currentLocale="currentLocale"
        :toolbarClicked="toolbarClicked"
        :isGridLoading="LAY_LOCAL_GRID_5_loading"
        ref="LAY_LOCAL_GRID_5"
        :depandentOn="$refs.LAY_LOCAL_GRID_2"
      />
      <!-- </template> -->
    </template>
    <center v-else>
      <ZessSkeletonComponent class="mt-5" />
    </center>
  </div>

  <ZessToastComponent
    ref="toast"
    :id="TRANCODE + '_toast'"
    :showCloseButton="true"
    :showProgressBar="true"
    :autoHide="true"
    :waitOnHover="true"
    :title="title"
    :message="toastMessage"
    :duration="4000"
  />

  <CustomPopup
    ref="SelectRecordCustom"
    :visible="showSelectRecordMsgModal"
    :header="currentLocale?.selectARecord"
    @close="closeSelectRecordModal"
    :currentLocale="currentLocale"
    :buttons="SelectRecordCustom"
  >
  </CustomPopup>

  <ZessDialogComponent
    ref="saveLayout"
    width="330px"
    :closeOnBackdropClick="false"
    :visible="showSaveLayoutModal"
    :title="currentLocale?.saveLayout"
    :dragable="false"
    :buttons="layoutButtons"
    :showCloseButton="true"
  >
    <template #body>
      <div>
        <label>{{ currentLocale?.layoutName }}</label>
        <input
          type="text"
          class="gini-form-input"
          maxlength="15"
          v-model="saveLayoutName"
          :name="'saveLayoutName'"
        />
        <br />
        <div class="gini-custom-checkbox" for="defualtlayoutcheckbox">
          <input
            type="checkbox"
            id="defualtlayoutcheckbox"
            v-model="isDefaultLayoutSelected"
            @change="setDefaultLayout"
          />
          <label for="defualtlayoutcheckbox">{{ currentLocale?.defaultLayout }}</label>
        </div>
      </div>
    </template>
  </ZessDialogComponent>

  <ZessDialogComponent
    ref="uploadFile"
    width="330px"
    :closeOnBackdropClick="false"
    :title="catalogObj?.LAY_GLOBAL_2?.SF_HDR_UPLOAD_MULTIMEDIA?.DESCRIPTION"
    :dragable="false"
    :buttons="uploadDialogButtons"
    :showCloseButton="true"
    :isAForm="true"
  >
    <template #body>
      <ZessFileComponent
        id="file"
        :allowMultiple="true"
        :currentLocale="currentLocale"
        :max="maxFile"
        :min="minFile"
        :change="onFileChange"
        :allowedFileTypes="allowedFileTypes"
      ></ZessFileComponent>
    </template>
  </ZessDialogComponent>
  <!-- </div> -->
</template>
  <script>
import {
  watcher,
  getCatalog,
  commonMethods,
  getRequestBody,
  getCUDPayload,
  service,
  getLoginData,
  mountedPagination,
} from '../common/commonFunctions.js'
import ZessGrid from '../components/ZessGrid.vue'
import SplitterComponent from '../components/SplitterComponent.vue'
import ZessSkeletonComponent from '../components/ZessSkeletonComponent.vue'
import ZessHeaderComponent from '../components/ZessHeaderComponent.vue'
import ZessToastComponent from '../components/ZessToastComponent/index.vue'
import ZessDialogComponent from '../components/ZessDialogComponent/index.vue'
import { getStdRequestBody } from '../common/commonObjects.js'
import { ApiService } from '../Service/functional.js'
import ZessImageViewerComponent from '../components/ZessImageViewerComponent.vue'
import DolphinTab from './components/DolphinTab.vue'

export default {
  name: 'App',
  components: {
    ZessGrid,
    ZessHeaderComponent,
    ZessSkeletonComponent,
    ZessToastComponent,
    ZessDialogComponent,
    SplitterComponent,
    ZessImageViewerComponent,
    DolphinTab,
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

  computed: {
    DefaultCheckBox() {
      let layout
      this.$refs[this.saveGridId].dropdownLayout.forEach((drpl) => {
        if (drpl.GLOBALLAYOUTIND === 'X') {
          layout = drpl.LAYOUTNAME
        }
      })
      if (this.saveLayoutName === layout) {
        return true
      } else {
        return false
      }
    },
  },
  watch: {
    DefaultCheckBox(newValue, oldValue) {
      if (newValue) {
        this.isDefaultLayoutSelected = true
      } else {
        this.isDefaultLayoutSelected = false
      }
    },
  },
  methods: {
    ...commonMethods,
    async recordSelected222DPM(args) {
      debugger
      if (args.id === 'LAY_LOCAL_GRID_1') {
        let gridData = await this.fetchGridData('LAY_LOCAL_GRID_2', args.row.COL_99)
        let gridData2 = await this.fetchGridData('LAY_LOCAL_GRID_3', args.row.COL_99)
        let gridData3 = await this.fetchGridData('LAY_LOCAL_GRID_4', args.row.COL_99)
        this.LAY_LOCAL_GRID_2_DATA = []
        this.LAY_LOCAL_GRID_3_DATA = []
        this.LAY_LOCAL_GRID_4_DATA = []
        this.LAY_LOCAL_GRID_2_DATA = gridData
        this.LAY_LOCAL_GRID_3_DATA = gridData2
        this.LAY_LOCAL_GRID_4_DATA = gridData3
        setTimeout(() => {
          this.$refs.LAY_LOCAL_GRID_2.setSelectedRecord(0)
        }, 200)
      } else if (args.id === 'LAY_LOCAL_GRID_2') {
        let gridData = await this.fetchGridData('LAY_LOCAL_GRID_5', args.row.COL_99)
        this.LAY_LOCAL_GRID_5_DATA = gridData
      }
    },
    async recordDeselected222DPM(args) {
      if (args.id === 'LAY_LOCAL_GRID_1') {
        this.LAY_LOCAL_GRID_2_DATA = []
        this.LAY_LOCAL_GRID_3_DATA = []
        this.LAY_LOCAL_GRID_4_DATA = []
        this.$refs.LAY_LOCAL_GRID_2.selectedRecords = []
        this.$refs.LAY_LOCAL_GRID_3.selectedRecords = []
        this.$refs.LAY_LOCAL_GRID_4.selectedRecords = []
      } else if (args.id === 'LAY_LOCAL_GRID_2') {
        this.LAY_LOCAL_GRID_5_DATA = []
        this.$refs.LAY_LOCAL_GRID_5.selectedRecords = []
      }
    },
    async GetRefreshDataGrid2(layoutid, depandentOn, selectedRowData) {
      if (depandentOn) {
        let IDENTIFIER = depandentOn?.getSelectedRecords()[0]?.COL_1
        if (IDENTIFIER) {
          this[layoutid + '_DATA'] = []
          this[layoutid + '_loading'] = true
          let data = await this.fetchGridData(layoutid, IDENTIFIER)
          this[layoutid + '_loading'] = false
          this[layoutid + '_DATA'] = data
        }
      } else {
        this[layoutid + '_DATA'] = []
        // let IDENTIFIER = this.$refs[depandentOn]?.getSelectedRecords()[0]?.COL_99;
        this[layoutid + '_loading'] = true

        let data = await this.fetchGridData(layoutid)
        this[layoutid + '_loading'] = false
        this[layoutid + '_DATA'] = data //GP-3211
      }
    },
    Tab1Clicked(ActiveTab) {
      debugger
      if (ActiveTab.ACTIVETAB == 'LAY_LOCAL_GRID_1') {
        this.Tab1Grid1 = true
        this.Tab1Grid2 = false
        this.$refs.Dolphintab2.setTab({
          heading: this.catalogObj?.LAY_LOCAL_2?.SF_TAB_TITLE3?.DESCRIPTION,
          gridid: 'LAY_LOCAL_GRID_3',
        })
      } else if (ActiveTab.ACTIVETAB == 'LAY_LOCAL_GRID_2') {
        this.Tab1Grid1 = false
        this.Tab1Grid2 = true
        this.$refs.Dolphintab2.setTab({
          heading: this.catalogObj?.LAY_LOCAL_2?.SF_TAB_TITLE5?.DESCRIPTION,
          gridid: 'LAY_LOCAL_GRID_5',
        })
      }
    },
    Tab2Clicked(ActiveTab) {
      debugger
      if (ActiveTab.ACTIVETAB == 'LAY_LOCAL_GRID_3') {
        this.Tab2Grid1 = true
        this.Tab2Grid2 = false
        this.Tab2Grid3 = false
      } else if (ActiveTab.ACTIVETAB == 'LAY_LOCAL_GRID_4') {
        this.Tab2Grid1 = false
        this.Tab2Grid2 = true
        this.Tab2Grid3 = false
      } else if (ActiveTab.ACTIVETAB == 'LAY_LOCAL_GRID_5') {
        this.Tab2Grid1 = false
        this.Tab2Grid2 = false
        this.Tab2Grid3 = true
      }
    },
    async GetKeyAOO(Data, key) {
      var index = Data.findIndex((value) => {
        return value.key == key
      })
      return index
    },

    clearLayout() {
      this.saveLayoutName = ''
      this.$refs.saveLayout.hide()
    },
    saveModalClicked() {
      console.log('save', this.saveLayoutName)
      let enteredLayoutName = this.saveLayoutName
      console.log('save', this.$refs[this.saveGridId])
      this.$refs[this.saveGridId].visibleColumns.forEach((column) => {
        if (column.field == this.$refs[this.saveGridId].sortedColumn) {
          column.filter = this.$refs[this.saveGridId].sortDirection
        } else {
          column.filter = ' '
        }
      })
      this.$refs.saveLayout.hide()

      this.saveLayout(
        enteredLayoutName,
        JSON.stringify({
          columns: this.$refs[this.saveGridId].visibleColumns,
          filterProperty: {
            selectedData_in_column: this.$refs[this.saveGridId].columnSelectedData,
            customSortOrder: this.$refs[this.saveGridId].customFilterOrderArray,
          },
          // data: this.$refs[this.saveGridId].filteredData,
        }),
        this.saveGridId,
        this.isDefaultLayoutSelected
      )
      this.saveLayoutName = ''
      this.isDefaultLayoutSelected = false
    },

    async saveLayout(Layoutname, gridvalue, gridId) {
      let isExistingLayout
      let stdRequestBody = getRequestBody()

      if (gridId === 'LAY_LOCAL_GRID_1') {
        console.log(this.LAY_LOCAL_GRID_1_Layout_List)
        if (this.LAY_LOCAL_GRID_1_Layout_List) {
          const existingLayout = this.LAY_LOCAL_GRID_1_Layout_List.find(
            (item) => item.LAYOUTNAME === Layoutname
          )
          isExistingLayout = existingLayout !== undefined
        } else {
          isExistingLayout = ''
        }
      }

      if (gridId === 'LAY_LOCAL_GRID_2') {
        if (this.LAY_LOCAL_GRID_2_Layout_List) {
          const existingLayout = this.LAY_LOCAL_GRID_2_Layout_List.find(
            (item) => item.LAYOUTNAME === Layoutname
          )
          isExistingLayout = existingLayout !== undefined
        } else {
          isExistingLayout = ''
        }
      }

      if (gridId === 'LAY_LOCAL_GRID_3') {
        console.log(this.LAY_LOCAL_GRID_3_Layout_List)
        if (this.LAY_LOCAL_GRID_3_Layout_List) {
          const existingLayout = this.LAY_LOCAL_GRID_3_Layout_List.find(
            (item) => item.LAYOUTNAME === Layoutname
          )
          isExistingLayout = existingLayout !== undefined
        } else {
          isExistingLayout = ''
        }
      }

      stdRequestBody.dataHeader = {
        ...stdRequestBody.dataHeader,
        lang: this.LANGUAGE,
        showToast: 'true',
      }
      stdRequestBody.dataPayload.keyValueParameters = {
        ...stdRequestBody.dataPayload.keyValueParameters,
        LAYOUTNAME: Layoutname,
        OBJECTVALUE: gridvalue,
        LAYOUTID: gridId,
        TABLENAME: '',
        GLOBALLAYOUTIND: '',
        ACTION: isExistingLayout ? 'U' : 'C',
        STATUS: 'X',
        OBJECTNAME: 'Layout_CUD',
        TRANCODE: this.TRANCODE,
        PROGRAMID: this.PROGRAMID,
      }

      await ApiService(COCKPIT_API_URL, {
        ...stdRequestBody,
      }).then((response) => {
        if (response.errorHeader.errorType === 'S') {
          this.LAY_LOCAL_GRID_1_Layout_List = []
          this.LAY_LOCAL_GRID_2_Layout_List = []
          this.LAY_LOCAL_GRID_3_Layout_List = []
          this.GetLayoutList()
          this.$refs.toast.show({
            title: 'Success',
            message: response.errorHeader.errorMessage,
            type: 'success',
          })
        } else if (response.errorHeader.errorType === 'E') {
          this.$refs.toast.show({
            title: 'Error',
            message: response.errorHeader.errorMessage,
            type: 'error',
          })
        }
      })
    },

    // mountedExtended() {

    //   this.zeroQuantityButtons[0].text =
    //     this.catalogObj?.LAY_GLOBAL_2?.SF_BTN_OK?.DESCRIPTION || "Ok";
    //   this.zeroQuantityButtons[1].text =
    //     this.catalogObj?.LAY_GLOBAL_2?.SF_BTN_CANCEL?.DESCRIPTION || "Cancel";
    //   this.updateButtons[0].text =
    //     this.catalogObj?.LAY_GLOBAL_2?.SF_BTN_OK?.DESCRIPTION || "Ok";
    //   this.updateButtons[1].text =
    //     this.catalogObj?.LAY_GLOBAL_2?.SF_BTN_CANCEL?.DESCRIPTION || "Cancel";
    // },
  },
  data() {
    return {
      Tab1Grid1: false,
      Tab1Grid2: false,
      Tab2Grid1: false,
      Tab2Grid2: false,
      Tab2Grid3: false,
      showUpdateModal: false,
      updateButtons: [
        {
          text: '',
          onclick: this.showUpdate,
          value: 'OK',
          isPrimary: true,
        },
        {
          text: '',
          onclick: (e) => {
            console.log(e)
            this.$refs.updateDialog.hide()
          },
          value: 'cancel',
        },
      ],
      rejectAsgnmntButtons: [
        {
          text: '',
          onclick: this.rejectAssignmentForm,
          value: '',
          isPrimary: true,
        },
        {
          text: '',
          onclick: (e) => {
            console.log(e)
            this.$refs.rejectAsgnmnt.hide()
          },
          value: '',
        },
      ],
      saveLayoutData: this.saveLayoutData,
      toastMessage: '',
      LAY_LOCAL_GRID_1_Layout_List: [],
      LAY_LOCAL_GRID_2_Layout_List: [],
      LAY_LOCAL_GRID_3_Layout_List: [],
      LAY_LOCAL_GRID_4_Layout_List: [],
      LAY_LOCAL_GRID_5_Layout_List: [],
      LAY_LOCAL_GRID_1_COL: [],
      LAY_LOCAL_GRID_2_COL: [],
      LAY_LOCAL_GRID_3_COL: [],
      LAY_LOCAL_GRID_4_COL: [],
      LAY_LOCAL_GRID_5_COL: [],
      LAY_LOCAL_GRID_1_DATA: [],
      LAY_LOCAL_GRID_2_DATA: [],
      LAY_LOCAL_GRID_3_DATA: [],
      LAY_LOCAL_GRID_4_DATA: [],
      LAY_LOCAL_GRID_5_DATA: [],
      LAY_LOCAL_TOOLBAR_1_toolbarBtns: [],
      LAY_LOCAL_TOOLBAR_2_toolbarBtns: [],
      LAY_LOCAL_TOOLBAR_3_toolbarBtns: [],
      LAY_LOCAL_TOOLBAR_4_toolbarBtns: [],
      LAY_LOCAL_GRID_1_SELECTED_ROW: {},
      LAY_LOCAL_GRID_2_SELECTED_ROW: {},
      LAY_LOCAL_GRID_3_SELECTED_ROW: {},
      LAY_LOCAL_GRID_4_SELECTED_ROW: {},
      LAY_LOCAL_GRID_5_SELECTED_ROW: {},
      LAY_LOCAL_GRID_1_loading: true,
      LAY_LOCAL_GRID_2_loading: false,
      LAY_LOCAL_GRID_3_loading: false,
      LAY_LOCAL_GRID_4_loading: false,
      LAY_LOCAL_GRID_5_loading: false,
      heading: '',

      columnWidth: {
        width: '10px',
      },

      disabled: true,
      gridSettings: {
        currentPage: 1,
        pageSize: 50,
        pageSizes: [50, 100, 150, 200, 250, 300, 'All'],
        groupSize: 3,
      },
      loading: true,
      TRANCODE: this.$route.query.Tcode,
      PROGRAMID: this.$route.query.programID,
      LANGUAGE: '',
      Percentage: 0,
      zeroQuantityButtons: [
        {
          text: '',
          onclick: this.updateZeroQuantityData,
          value: 'ok',
          isPrimary: true,
        },
        {
          text: '',
          onclick: (e) => {
            console.log(e)
            this.$refs.zeroqiantityDialog.hide()
          },
          value: 'cancel',
        },
      ],
      dropdownLayout: [],
      templateIndex: [4],
      catalog: {},
      DDLData: [],

      catalogObj: {},
      currentLocale: {},
      cudValidation: [],
      filteredDropdwonData: [],
      groupedData: [],
      releaseOperatorButtons: [
        {
          text: '',
          onclick: this.releaseOperatorForm,
          value: '',
          isPrimary: true,
        },
        {
          text: '',
          onclick: (e) => {
            console.log(e)
            this.$refs.releaseOperator.hide()
          },
          value: '',
        },
      ],
      updateStatusButtons: [
        {
          text: '',
          onclick: this.updateStatus,
          value: '',
          isPrimary: true,
        },
      ],
      layoutButtons: [
        {
          text: '',
          onclick: this.saveModalClicked,
          value: 'ok',
          isPrimary: true,
        },
        { text: '', onclick: this.clearLayout, value: 'cancel' },
      ],
      saveLayoutName: '',
      saveGridId: '',
      isDefaultLayoutSelected: false,
      fileName: '',
      file: '',
      uploadDialogButtons: [
        {
          text: '',
          onclick: (e) => {
            this.uploadFile(this.fileName, this.file)
          },
          value: 'Upload',
          isPrimary: true,
        },
        {
          text: '',
          onclick: (e) => {
            console.log(e)
            this.$refs.uploadFile.hide()
            this.fileName = false
            this.file = ''
          },
          value: 'cancel',
        },
      ],
      imageUrls: [],
      imageNotes: [],
      currentImageTitle: '',
      currentNotes: '',
      footerTitle: '',
      fileList: {},
      allowedFileTypes: '',
      currentLayoutID: '',
      maxFile: 100,
      minFile: 1,
    }
  },
  ...mountedPagination,
  watch: watcher,
}
</script>
  
  <style scoped>
.dollphin-tab-grid {
  /* padding: 0px;
    background-color: transparent;
    position: absolute;
    width: 100%; */
  z-index: -1;
  /* display: none; */
  visibility: hidden;
  opacity: 0;
  left: 0;
  transform: translateY(-3px);
  /* border-radius: 6px; */
  /* max-height: 0; Collapses height */
  overflow: hidden; /* Prevents content from showing */
  /* transition: 0.5s opacity ease-in, 0.8s transform ease !important; */
}

.show-dolphin-tab {
  opacity: 1 !important;
  transition: 0.5s opacity ease-in, 0.8s transform ease !important;
  position: relative !important;
  top: 0 !important;
  z-index: 5 !important;
  transform: translateY(0px) !important;
  text-shadow: 0 0 0 !important;
  /* display: block; */
  visibility: visible;
  /* max-height: fit-content !important; */
}
</style>