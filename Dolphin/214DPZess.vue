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
        :visibleSaveLayout="false"
        ref="LAY_LOCAL_GRID_1"
      />

      <SplitterComponent :enabled="true" :vertical="true" @resizeHeight="resizeHeight" />

      <DolphinTab
        v-if="!loading && JSON.stringify(LAY_LOCAL_GRID_2_COL) !== '[]'"
        id="Dolphintab2"
        ref="Dolphintab2"
        defaultSelected="LAY_LOCAL_GRID_2"
        :headings="[
          {
            heading: catalogObj?.LAY_LOCAL_2?.SF_TAB_TITLE2?.DESCRIPTION,
            gridid: 'LAY_LOCAL_GRID_2',
          },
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
      <ZessGrid
        :style="{ display: Tab2Grid1 ? 'block' : 'none' }"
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
        :updateEditData="updateEditDataCustom"
        :updateInsertData="updateInsertDataCustom"
        :deletedData="deletedDataCustom"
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
        :visibleSaveLayout="false"
        ref="LAY_LOCAL_GRID_2"
        :depandentOn="$refs.LAY_LOCAL_GRID_1"
      >
        <template v-slot:[this.hyperlinkColumn]="{ column, row, queryCellInfo }">
          <a :href="row[column.field]" target="_blank">{{ row[column.field] }}</a>
        </template>
      </ZessGrid>

      <!-- <template v-if="Tab2Grid1"> -->
      <!-- :style="{ display: Tab2Grid1 ? 'block' : 'none' }" -->
      <ZessGrid
        GRIDID="LAY_LOCAL_GRID_3"
        :style="{ display: Tab2Grid2 ? 'block' : 'none' }"
        v-if="!loading && JSON.stringify(LAY_LOCAL_GRID_3_COL) !== '[]'"
        :columns="LAY_LOCAL_GRID_3_COL"
        :data="LAY_LOCAL_GRID_3_DATA"
        :settings="gridSettings"
        :queryCellInfo="queryCellInfo"
        height="350px"
        :recordDeselected="recordDeselected222DPM"
        :recordSelected="recordSelected222DPM"
        :templateIndex="templateIndex"
        :updateEditData="updateEditDataCustom"
        :updateInsertData="updateInsertDataCustom"
        :deletedData="deletedDataCustom"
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
        :visibleSaveLayout="false"
        ref="LAY_LOCAL_GRID_3"
        :depandentOn="$refs.LAY_LOCAL_GRID_2"
      >
        <template v-slot:[this.hyperlinkColumn]="{ column, row, queryCellInfo }">
          <a :href="row[column.field]" target="_blank">{{ row[column.field] }}</a>
        </template>
      </ZessGrid>
      <ZessGrid
        GRIDID="LAY_LOCAL_GRID_4"
        :style="{ display: Tab2Grid3 ? 'block' : 'none' }"
        v-if="!loading && JSON.stringify(LAY_LOCAL_GRID_4_COL) !== '[]'"
        :columns="LAY_LOCAL_GRID_4_COL"
        :data="LAY_LOCAL_GRID_4_DATA"
        :settings="gridSettings"
        :queryCellInfo="queryCellInfo"
        height="350px"
        :templateIndex="templateIndex"
        :updateEditData="updateEditDataCustom"
        :updateInsertData="updateInsertDataCustom"
        :deletedData="deletedDataCustom"
        :columnWidth="columnWidth"
        :toolbarItems="LAY_LOCAL_TOOLBAR_4_toolbarBtns"
        :callListlayout="callListlayout"
        :deleteLayoutList="deleteLayoutList"
        @column-field="handleColumnField"
        :GetRefreshData="GetRefreshData"
        :dropdownLayout="LAY_LOCAL_GRID_4_Layout_List"
        :currentLocale="currentLocale"
        :toolbarClicked="toolbarClicked"
        :recordDeselected="recordDeselected222DPM"
        :recordSelected="recordSelected222DPM"
        :isGridLoading="LAY_LOCAL_GRID_4_loading"
        :visibleSaveLayout="false"
        ref="LAY_LOCAL_GRID_4"
        :depandentOn="$refs.LAY_LOCAL_GRID_1"
      />
      <ZessGrid
        GRIDID="LAY_LOCAL_GRID_5"
        :style="{ display: Tab2Grid4 ? 'block' : 'none' }"
        v-if="!loading && JSON.stringify(LAY_LOCAL_GRID_5_COL) !== '[]'"
        :columns="LAY_LOCAL_GRID_5_COL"
        :data="LAY_LOCAL_GRID_5_DATA"
        :settings="gridSettings"
        :queryCellInfo="queryCellInfo"
        height="350px"
        :templateIndex="templateIndex"
        :updateEditData="updateEditDataCustom"
        :updateInsertData="updateInsertDataCustom"
        :deletedData="deletedDataCustom"
        :columnWidth="columnWidth"
        :toolbarItems="LAY_LOCAL_TOOLBAR_5_toolbarBtns"
        :callListlayout="callListlayout"
        :deleteLayoutList="deleteLayoutList"
        @column-field="handleColumnField"
        :GetRefreshData="GetRefreshData"
        :dropdownLayout="LAY_LOCAL_GRID_5_Layout_List"
        :currentLocale="currentLocale"
        :recordDeselected="recordDeselected222DPM"
        :recordSelected="recordSelected222DPM"
        :toolbarClicked="toolbarClicked"
        :isGridLoading="LAY_LOCAL_GRID_5_loading"
        :visibleSaveLayout="false"
        ref="LAY_LOCAL_GRID_5"
        :depandentOn="$refs.LAY_LOCAL_GRID_1"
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
    ref="addParentDialogue"
    width="30vw"
    :closeOnBackdropClick="false"
    :visible="showSaveLayoutModal"
    :title="catalogObj?.LAY_LOCAL_2?.BTN_ADD_PARENT_TITLE?.DESCRIPTION"
    :dragable="false"
    :buttons="addParentButtons"
    :showCloseButton="true"
  >
    <template #body>
      <div>
        <label>{{ catalogObj?.LAY_LOCAL_GRID_1?.COL_22?.DESCRIPTION }}</label>
        <ZessInputComponent
          :ref="catalogObj?.LAY_LOCAL_GRID_1?.COL_22?.A119ID"
          :id="catalogObj?.LAY_LOCAL_GRID_1?.COL_22?.A119ID"
          :required="true"
          :name="catalogObj?.LAY_LOCAL_GRID_1?.COL_22?.A119ID"
          @onChange="addParentInputFormChange"
          :requiredMsg="currentLocale?.mandatoryFieldMsg"
        />
      </div>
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
import ZessInputComponent from '../components/ZessInputComponent/index.vue'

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
    ZessInputComponent,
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
    extendedToolBar(id, obj, row, gridId) {
      if (id.id === 'BTN_ADD_PARENT') {
        // this.addParentCatalogue = this.LAY_LOCAL_GRID_1_COL.find(col=>col.field == "COL_22");
        this.addParentButtons[0].text = this.currentLocale?.saveBtn
        this.addParentButtons[1].text = this.currentLocale?.cancelBtn
        this.$refs.addParentDialogue.show()
      }
    },
    addParentInputFormChange(e) {
      if (e) {
        this.addParentFormData = { ...this.addParentFormData, [e.id]: e.data }
      }
    },
    addParentProject() {
      let stdRequestBody = getRequestBody(this.TRANCODE, this.PROGRAMID, 'ADD_PARENT')
      stdRequestBody.dataPayload.keyValueParameters = {
        ...stdRequestBody.dataPayload.keyValueParameters,
        ...this.addParentFormData,
        ACTION: 'C',
      }
      ApiService(COCKPIT_API_URL, {
        ...stdRequestBody,
      }).then((response) => {
        if (response.errorHeader.errorType === 'S') {
          this.$refs.addParentDialogue.hide()
          this.$refs.toast.show({
            title: '',
            message: response.errorHeader.errorMessage,
            type: 'success',
          })
          this.$refs.LAY_LOCAL_GRID_1.refreshGrid()
        } else {
          this.$refs.toast.show({
            title: 'Error',
            message: response.errorHeader.errorMessage,
            type: 'error',
          })
        }
      })
    },
    async recordSelected222DPM(args) {
      debugger
      if (args.id === 'LAY_LOCAL_GRID_1') {
        let gridData = await this.fetchGridData('LAY_LOCAL_GRID_2', args.row.COL_99)
        let gridData3 = await this.fetchGridData('LAY_LOCAL_GRID_4', args.row.COL_99)
        let gridData4 = await this.fetchGridData('LAY_LOCAL_GRID_5', args.row.COL_99)
        this.LAY_LOCAL_GRID_2_DATA = []
        this.LAY_LOCAL_GRID_4_DATA = []
        this.LAY_LOCAL_GRID_2_DATA = gridData
        this.LAY_LOCAL_GRID_4_DATA = gridData3
        this.LAY_LOCAL_GRID_5_DATA = gridData4
        setTimeout(() => {
          this.$refs.LAY_LOCAL_GRID_2.setSelectedRecord(0)
        }, 200)
      } else if (args.id === 'LAY_LOCAL_GRID_2') {
        let gridData = await this.fetchGridData('LAY_LOCAL_GRID_3', args.row.COL_99)
        this.LAY_LOCAL_GRID_3_DATA = []
        this.LAY_LOCAL_GRID_3_DATA = gridData
      }
    },
    async recordDeselected222DPM(args) {
      debugger
      if (args.id === 'LAY_LOCAL_GRID_1') {
        this.LAY_LOCAL_GRID_2_DATA = []
        this.LAY_LOCAL_GRID_4_DATA = []
        this.LAY_LOCAL_GRID_5_DATA = []
        this.$refs.LAY_LOCAL_GRID_2.selectedRecords = []
        this.$refs.LAY_LOCAL_GRID_4.selectedRecords = []
        this.$refs.LAY_LOCAL_GRID_5.selectedRecords = []
      } else if (args.id === 'LAY_LOCAL_GRID_2') {
        this.LAY_LOCAL_GRID_3_DATA = []
        this.$refs.LAY_LOCAL_GRID_3.selectedRecords = []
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
      }
    },
    Tab2Clicked(ActiveTab) {
      debugger
      if (ActiveTab.ACTIVETAB == 'LAY_LOCAL_GRID_2') {
        this.Tab2Grid1 = true
        this.Tab2Grid2 = false
        this.Tab2Grid3 = false
        this.Tab2Grid4 = false
      } else if (ActiveTab.ACTIVETAB == 'LAY_LOCAL_GRID_3') {
        this.Tab2Grid1 = false
        this.Tab2Grid2 = true
        this.Tab2Grid3 = false
        this.Tab2Grid4 = false
      } else if (ActiveTab.ACTIVETAB == 'LAY_LOCAL_GRID_4') {
        this.Tab2Grid1 = false
        this.Tab2Grid2 = false
        this.Tab2Grid4 = false
        this.Tab2Grid3 = true
      } else if (ActiveTab.ACTIVETAB == 'LAY_LOCAL_GRID_5') {
        this.Tab2Grid1 = false
        this.Tab2Grid2 = false
        this.Tab2Grid3 = false
        this.Tab2Grid4 = true
      }
    },
    async GetKeyAOO(Data, key) {
      var index = Data.findIndex((value) => {
        return value.key == key
      })
      return index
    },
    async updateInsertDataCustom(obj, args, depandentOn) {
      debugger
      let insert_request = getCUDPayload(obj.data, this.catalog, 'C', obj.id)
      insert_request.dataPayload.keyValueParameters.TRANCODE = this.TRANCODE
      insert_request.dataPayload.keyValueParameters.PROGRAMID = this.PROGRAMID
      ;(insert_request.dataPayload.keyValueParameters.PROJECTID =
        this.$refs.LAY_LOCAL_GRID_1.getSelectedRecords()[0].COL_1),
        args.addDialog.hide()

      await ApiService(COCKPIT_API_URL, {
        ...insert_request,
      }).then(async (response) => {
        if (response?.errorHeader?.errorType === 'S') {
          this.title = ''
          this.toastMessage = response.errorHeader.errorMessage

          this.$refs.toast.show({
            title: '',
            message: response.errorHeader.errorMessage,
            type: 'success',
          })
        } else {
          this.$refs?.toast?.show({
            title: 'Error',
            message: response.errorHeader.errorMessage,
            type: 'error',
          })
        }
      })
      await this.$refs[obj.id].refreshGrid()
      await this.$refs['LAY_LOCAL_GRID_1'].refreshGrid()
      this.$refs[obj.id].selectedRecords = []
      this[obj.id + '_DATA'] = []
      if (Array.isArray(this.LAY_LOCAL_GRID_2_DATA) && this.LAY_LOCAL_GRID_2_DATA.length > 0) {
        this.$refs.LAY_LOCAL_GRID_2.selectedRecords = []
        this.LAY_LOCAL_GRID_2_DATA = []
      }
      if (Array.isArray(this.LAY_LOCAL_GRID_4_DATA) && this.LAY_LOCAL_GRID_4_DATA.length > 0) {
        this.$refs.LAY_LOCAL_GRID_4.selectedRecords = []
        this.LAY_LOCAL_GRID_4_DATA = []
      }
      if (Array.isArray(this.LAY_LOCAL_GRID_5_DATA) && this.LAY_LOCAL_GRID_5_DATA.length > 0) {
        this.$refs.LAY_LOCAL_GRID_5.selectedRecords = []
        this.LAY_LOCAL_GRID_5_DATA = []
      }
    },
    //Custom update edit function For CUD
    async updateEditDataCustom(obj, args, depandentOn) {
      debugger
      let edit_request = getCUDPayload(obj.data, this.catalog, 'U', obj.id)
      edit_request.dataPayload.keyValueParameters.TRANCODE = this.TRANCODE
      edit_request.dataPayload.keyValueParameters.PROGRAMID = this.PROGRAMID
      ;(edit_request.dataPayload.keyValueParameters.PROJECTID =
        this.$refs.LAY_LOCAL_GRID_1.getSelectedRecords()[0].COL_1),
        args.editDialog.hide()

      await ApiService(COCKPIT_API_URL, {
        ...edit_request,
      }).then(async (response) => {
        if (response?.errorHeader?.errorType === 'S') {
          this.title = ''
          this.toastMessage = response.errorHeader.errorMessage

          this.$refs.toast.show({
            title: '',
            message: response.errorHeader.errorMessage,
            type: 'success',
          })
        } else {
          this.$refs?.toast?.show({
            title: 'Error',
            message: response.errorHeader.errorMessage,
            type: 'error',
          })
        }
      })
      await this.$refs[obj.id].refreshGrid()
      await this.$refs['LAY_LOCAL_GRID_1'].refreshGrid()
      this.$refs[obj.id].selectedRecords = []
      this[obj.id + '_DATA'] = []
      if (Array.isArray(this.LAY_LOCAL_GRID_2_DATA) && this.LAY_LOCAL_GRID_2_DATA.length > 0) {
        this.$refs.LAY_LOCAL_GRID_2.selectedRecords = []
        this.LAY_LOCAL_GRID_2_DATA = []
      }
      if (Array.isArray(this.LAY_LOCAL_GRID_4_DATA) && this.LAY_LOCAL_GRID_4_DATA.length > 0) {
        this.$refs.LAY_LOCAL_GRID_4.selectedRecords = []
        this.LAY_LOCAL_GRID_4_DATA = []
      }
      if (Array.isArray(this.LAY_LOCAL_GRID_5_DATA) && this.LAY_LOCAL_GRID_5_DATA.length > 0) {
        this.$refs.LAY_LOCAL_GRID_5.selectedRecords = []
        this.LAY_LOCAL_GRID_5_DATA = []
      }
    },
    //Custom update delete function For CUD
    async deletedDataCustom(obj, args, depandentOn) {
      debugger
      let edit_request = getCUDPayload(obj.data, this.catalog, 'D', obj.id)
      edit_request.dataPayload.keyValueParameters.TRANCODE = this.TRANCODE
      edit_request.dataPayload.keyValueParameters.PROGRAMID = this.PROGRAMID
      ;(edit_request.dataPayload.keyValueParameters.PROJECTID =
        this.$refs.LAY_LOCAL_GRID_1.getSelectedRecords()[0].COL_1),
        args.deleteDialog.hide()

      await ApiService(COCKPIT_API_URL, {
        ...edit_request,
      }).then(async (response) => {
        if (response?.errorHeader?.errorType === 'S') {
          this.title = ''
          this.toastMessage = response.errorHeader.errorMessage

          this.$refs.toast.show({
            title: '',
            message: response.errorHeader.errorMessage,
            type: 'success',
          })
        } else {
          this.$refs?.toast?.show({
            title: 'Error',
            message: response.errorHeader.errorMessage,
            type: 'error',
          })
        }
      })
      await this.$refs[obj.id].refreshGrid()
      await this.$refs['LAY_LOCAL_GRID_1'].refreshGrid()
    },
  },
  data() {
    return {
      hyperlinkColumn: '',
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

      // catalogue to add a perent project
      addParentButtons: [
        {
          text: this.currentLocale?.saveBtn,
          onclick: this.addParentProject,
          value: 'ok',
          isPrimary: true,
        },
        {
          text: this.currentLocale?.cancelBtn,
          onclick: (e) => {
            console.log(e)
            this.$refs.addParentDialogue.hide()
          },
          value: 'cancel',
        },
      ],
      addParentFormData: {},
    }
  },
  async mounted() {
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
      let APICOMPRESEDFLAG = this.getM100Values(
        'APICOMPRESEDFLAG',
        this.PROGRAMID,
        this.LAYOUTID,
        this.TRANCODE
      )
      let RECORDSPERPAGE = this.getM100Values(
        'RECORDSPERPAGE',
        this.PROGRAMID,
        this.LAYOUTID,
        this.TRANCODE
      )
      this.setCatalog({
        catalogObj: this.catalogObj,
        catalog,
      })
      let records = await this.fetchGridData('LAY_LOCAL_GRID_1', undefined, {
        PAGE: '0',
        PER_PAGE: '1',
        COMPRESSION: '',
      })
      let apiCallCount = Math.ceil(records / RECORDSPERPAGE.VALUE1)
      this.MaximumValue = apiCallCount
      let Local_data = []

      for (let i = 1; i <= apiCallCount; i++) {
        let records = await this.fetchGridData('LAY_LOCAL_GRID_1', undefined, {
          PAGE: i,
          PER_PAGE: RECORDSPERPAGE.VALUE1,
          COMPRESSION: APICOMPRESEDFLAG.VALUE1,
        })
        // this.LAY_LOCAL_GRID_1_DATA.push(...records);
        Local_data.push(...records)
        this.pageNo = i
        this.Percentage = i
        // this.LAY_LOCAL_GRID_1_DATA = [
        //   ...this.LAY_LOCAL_GRID_1_DATA,
        //   ...records,
        // ];
      }
      this.LAY_LOCAL_GRID_1_DATA = Local_data
      this.LAY_LOCAL_GRID_1_loading = false
      this.loading = false
    } else {
      this.$refs.toast.show({
        title: 'Error',
        message: 'Catalog Download Failed',
        type: 'error',
        autoHide: false,
      })
    }
    const hyperLinkCol = catalog.LAY_LOCAL_GRID_2.filter(
      (entry) => entry.CATALOGINPUTTYPE === 'HYPERLINK'
    ).map((entry) => entry.CATALOGID) // Extract the CATALOGID
    console.log(hyperLinkCol[0])
    this.hyperlinkColumn = hyperLinkCol[0]
    this.GetLayoutList()
    let m100Value = this.getM100Values(
      'MEDIA_FORMAT_ALLOWED',
      this.PROGRAMID,
      'LAY_LOCAL_GRID_1',
      this.TRANCODE
    )
    this.allowedFileTypes = m100Value.VALUE1.split(',')
    typeof this.mountedExtended === 'function' ? this.mountedExtended() : null
  },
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