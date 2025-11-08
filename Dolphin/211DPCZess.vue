<template>
  <div class="zess-nav-seperator"></div>
  <div class="zess-header-ribbon" id="template_toolbar">
    <div class="row">
      <div class="col-12 text-center">
        <h1 class="zess-page-heading" id="RibbonHeader">
          {{ catalogObj?.LAY_LOCAL_1?.LBL_3?.DESCRIPTION }}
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
    <ZessGrid
      GRIDID="LAY_LOCAL_GRID_1"
      v-if="!loading && JSON.stringify(LAY_LOCAL_GRID_1_COL) !== '[]'"
      :columns="LAY_LOCAL_GRID_1_COL"
      :data="LAY_LOCAL_GRID_1_DATA"
      :settings="gridSettings"
      :queryCellInfo="queryCellInfo"
      height="300px"
      :recordDeselected="recordDeselected"
      :recordSelected="recordSelected211DP"
      :templateIndex="templateIndex"
      :updateEditData="updateEditData"
      :updateInsertData="updateInsertData"
      :deletedData="deletedData"
      :columnWidth="columnWidth"
      :toolbarItems="LAY_LOCAL_TOOLBAR_1_toolbarBtns"
      :callListlayout="callListlayout"
      :deleteLayoutList="deleteLayoutList"
      @column-field="handleColumnField"
      :GetRefreshData="fetchWeekBasedAllocation"
      :dropdownLayout="LAY_LOCAL_GRID_1_Layout_List"
      :currentLocale="currentLocale"
      :toolbarClicked="toolbarClicked211DP"
      :isGridLoading="LAY_LOCAL_GRID_1_loading"
      ref="LAY_LOCAL_GRID_1"
    />
    <SplitterComponent :enabled="true" :vertical="true" @resizeHeight="resizeHeight" />
    <ZessGrid
      GRIDID="LAY_LOCAL_GRID_2"
      v-if="!loading && JSON.stringify(LAY_LOCAL_GRID_2_COL) !== '[]'"
      :columns="LAY_LOCAL_GRID_2_COL"
      :data="LAY_LOCAL_GRID_2_DATA"
      :settings="gridSettings"
      :queryCellInfo="queryCellInfo"
      height="300px"
      :recordDeselected="recordDeselected"
      :recordSelected="recordSelected"
      :templateIndex="templateIndex"
      :updateEditData="updateEditData"
      :updateInsertData="updateInsertData"
      :deletedData="deletedData"
      :columnWidth="columnWidth"
      :toolbarItems="LAY_LOCAL_TOOLBAR_2_toolbarBtns"
      :callListlayout="callListlayout"
      :deleteLayoutList="deleteLayoutList"
      @column-field="handleColumnField"
      :GetRefreshData="GetBottomGridData"
      :dropdownLayout="LAY_LOCAL_GRID_2_Layout_List"
      :currentLocale="currentLocale"
      :toolbarClicked="toolbarClicked211DP"
      :isGridLoading="LAY_LOCAL_GRID_2_loading"
      :depandentOn="$refs.LAY_LOCAL_GRID_1"
      :inlineEditingAllowed="true"
      :doubleClickInline="doubleClickInline"
      ref="LAY_LOCAL_GRID_2"
    />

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

    <!-- <CustomPopup
      ref="SelectRecordCustom"
      :visible="showSelectRecordMsgModal"
      :header="currentLocale?.selectARecord"
      @close="closeSelectRecordModal"
      :currentLocale="currentLocale"
    >
    </CustomPopup> -->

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

    <!-- week selection dialog -->
    <ZessDialogComponent
      ref="WeekDialog"
      width="330px"
      :closeOnBackdropClick="false"
      :title="'Select week'"
      :dragable="false"
      :buttons="weekSelectionDialogBox"
      :showCloseButton="true"
      :isAForm="true"
    >
      <template #body>
        <label for="">Year</label>

        <ZessDropdownComponent
          :ref="setReference"
          :dataSource="yearsArray"
          :id="'dolphinweekdropdown'"
          @onChange="
            (newValue) => {
              this.selectedYear = newValue.data.value
            }
          "
          :required="true"
          :defaultSelected="{
            text: this.selectedYear,
            value: this.selectedYear,
          }"
        />

        <label for="">Week</label>

        <ZessDropdownComponent
          :ref="setReference"
          :dataSource="weeksArray"
          :id="'dolphinyeardropdown'"
          @onChange="
            (newValue) => {
              this.selectedWeek = newValue.data.value
            }
          "
          :required="true"
          :defaultSelected="{
            text: this.selectedWeek,
            value: this.selectedWeek,
          }"
        />
      </template>
    </ZessDialogComponent>
  </div>
</template>

<script>
// import {
//   mountedPagination,
//   watcher,
//   commonMethods,
//   getCUDPayload,
//   getRequestBody,
//   service,
// } from "../common/commonFunctions.js";
import {
  watcher,
  getCatalog,
  commonMethods,
  getRequestBody,
  getCUDPayload,
  service,
  getLoginData,
} from '../common/commonFunctions.js'
import ZessGrid from '../components/ZessGrid.vue'
import SplitterComponent from '../components/SplitterComponent.vue'
import ZessSkeletonComponent from '../components/ZessSkeletonComponent.vue'
import ZessHeaderComponent from '../components/ZessHeaderComponent.vue'
// import ZessTabPanelComponent from "../components/ZessTabPanelComponent/index.vue";
import ZessToastComponent from '../components/ZessToastComponent/index.vue'
import ZessDialogComponent from '../components/ZessDialogComponent/index.vue'
import { getStdRequestBody } from '../common/commonObjects.js'
import { ApiService } from '../Service/functional.js'
import ZessImageViewerComponent from '../components/ZessImageViewerComponent.vue'
import ZessDropdownComponent from '../components/ZessDropdownComponent/index.vue'

export default {
  name: 'App',
  components: {
    ZessGrid,
    ZessHeaderComponent,
    ZessSkeletonComponent,
    ZessToastComponent,
    // ZessTabPanelComponent,
    ZessDialogComponent,
    SplitterComponent,
    ZessImageViewerComponent,
    ZessDropdownComponent,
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
    weeksArray() {
      const startOfYear = new Date(this.selectedYear, 0, 1) // January 1st of the dynamic year
      const endOfYear = new Date(this.selectedYear, 11, 31) // December 31st of the dynamic year
      const oneWeek = 1000 * 60 * 60 * 24 * 7 // Number of milliseconds in one week

      const weeks = []
      let weekStart = startOfYear
      let weekNumber = 1

      // Loop through the year in increments of one week
      while (weekStart <= endOfYear) {
        weeks.push(weekNumber)
        weekNumber++

        // Move to the next week
        weekStart = new Date(weekStart.getTime() + oneWeek)
      }

      // return weeks;
      let weekdropdownvalue = []
      weeks.forEach((w) => {
        weekdropdownvalue.push({ text: w, value: w })
      })
      return weekdropdownvalue
    },
    yearsArray() {
      const currentYear = new Date().getFullYear()
      const startYear = currentYear - 5
      const endYear = currentYear + 150

      const years = []
      for (let year = startYear; year <= endYear; year++) {
        years.push(year)
      }

      // return years;
      let yeardropdownvalue = []
      years.forEach((y) => {
        yeardropdownvalue.push({ text: y, value: y })
      })
      return yeardropdownvalue
    },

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
    //     async mountedExtended() {
    //   debugger;
    //   await this.fetchWeekBasedAllocation();
    // },
    weekButtonClicked(obj, row) {
      debugger
      console.log(obj)
      this.$refs.WeekDialog.show()
    },
    async fetchWeekBasedAllocation() {
      debugger
      this.LAY_LOCAL_GRID_1_DATA = []
      let gridData = await this.fetchGridData('LAY_LOCAL_GRID_1', undefined, undefined, {
        WEEKID: this.selectedWeek?.toString(),
        YEAR: this.selectedYear?.toString(),
      })
      this.LAY_LOCAL_GRID_1_DATA = gridData?.results?.Table ? gridData?.results?.Table : []
    },
    async recordSelected211DP(args) {
      if (args.id === 'LAY_LOCAL_GRID_1') {
        this.FirstGridIdentifier = args.row.COL_99
        this.LAY_LOCAL_GRID_2_DATA = []
        let gridData = await this.fetchGridData('LAY_LOCAL_GRID_2', args.row.COL_99, undefined, {
          WEEKID: this.selectedWeek?.toString(),
          YEAR: this.selectedYear?.toString(),
        })
        this.LAY_LOCAL_GRID_2_DATA = gridData?.results?.Table ? gridData?.results?.Table : []
      } else if (args.id === 'LAY_LOCAL_GRID_2') {
        this.LAY_LOCAL_GRID_2_SELECTED_ROW = args
      }
    },
    //fetch the bottom grid all formats of license
    async GetBottomGridData() {
      this.LAY_LOCAL_GRID_2_DATA = []
      let gridData = await this.fetchGridData(
        'LAY_LOCAL_GRID_2',
        this.FirstGridIdentifier,
        undefined,
        {
          WEEKID: this.selectedWeek?.toString(),
          YEAR: this.selectedYear?.toString(),
        }
      )
      this.LAY_LOCAL_GRID_2_DATA = gridData?.results?.Table ? gridData?.results?.Table : []
    },
    async toolbarClicked211DP(id, row, obj, gridId) {
      this.groupedData = []
      // GP-3411
      if (id.id === 'SF_HDR_ICONADD' || id.id === 'SF_HDR_ICONEDIT' || id.id === 'BTN_1') {
        let stdRequestBody = getRequestBody()
        stdRequestBody.dataHeader = {
          ...stdRequestBody.dataHeader,
          lang: this.LANGUAGE,
        }
        stdRequestBody.dataPayload.keyValueParameters = {
          ...stdRequestBody.dataPayload.keyValueParameters,
          OBJECTNAME: this.TRANCODE + '_' + gridId + '_FETCHDDL',
          TRANCODE: this.TRANCODE,
          PROGRAMID: this.PROGRAMID,
          FILENAMES: '',
        }

        await service
          .ApiService(COCKPIT_API_URL, {
            ...stdRequestBody,
          })

          .then((response) => {
            if (response.errorHeader.errorType === 'S') {
              // Filter response based on TRANCODE
              //GP-3354
              const filteredData = response?.results?.Table?.filter(
                (item) =>
                  item.TRANCODE === this.TRANCODE &&
                  item.LAYOUTID === gridId &&
                  item.PROGRAMID === this.PROGRAMID
              )

              // Group filtered data by CATALOGID
              // const groupedData = {};
              //GP-3354
              filteredData?.forEach((item) => {
                if (!this.groupedData[item.CATALOGID]) {
                  this.groupedData[item.CATALOGID] = []
                }
                this.groupedData[item.CATALOGID].push({
                  text: item.DESCRIPTION,
                  value: item.DDLID,
                })
              })

              // Update status Log type
              this.logTypeDropdown = this.groupedData.DDL_4
              //
              // Update assign user dropdown
              this.userDropdown = this.groupedData.DDL_3

              // Update this.LAY_LOCAL_GRID_1_COL.data based on field (CatalogID)
              // GP-3210 BUG FIXES

              this[gridId + '_COL'].forEach((item) => {
                for (const catalogKey in this.groupedData) {
                  if (catalogKey === item.field.toUpperCase()) {
                    item.data = []
                    item.data = this.groupedData[catalogKey]
                    break // Exit the loop once the match is found
                  }
                }
                console.log('item.data', item.data)
              })
            } else {
            }
          })
      }
      if (id.id === 'SF_HDR_ICONEXCELEXPORT') {
        obj.exportToExcel()
      }
      if (id.id === 'SF_HDR_ICONPRINT') {
        obj.print()
      }
      if (id.id === 'SF_HDR_ICONREFRESH') {
        obj.refreshGrid()
      }
      if (id.id === 'SF_HDR_ICONSAVE') {
        obj.saveLayout()
      }
      if (id.id === 'SF_HDR_ICONCLEARFILTER') {
        obj.clearFilters()
      }

      console.log(obj)
      if (id.id === 'SF_HDR_ICONADD') {
        if (obj.depandentOn === undefined) {
          obj.$refs.addDialog.show()
        } else {
          if (obj.depandentOn.getSelectedRecords().length > 0) {
            obj.$refs.addDialog.show()
          } else {
            this.$refs.toast.show({
              title: '',
              message: this.currentLocale?.pleaseSelect,
              type: 'warning',
            })
          }
        }
      } else if (id.id === 'SF_HDR_ICONEDIT') {
        if (obj.getSelectedRecords().length === 1) {
          obj.$refs.editDialog.show()
        } else if (obj.getSelectedRecords().length > 1) {
          obj.$refs.selectOnlyOneRecord.show()
        } else {
          obj.$refs.editMsg.show()
        }
      } else if (id.id === 'SF_HDR_ICONDELETE') {
        if (obj.getSelectedRecords().length === 1) {
          obj.$refs.deleteDialog.show()
        } else if (obj.getSelectedRecords().length > 1) {
          obj.$refs.selectOnlyOneRecord.show()
        } else {
          obj.$refs.deleteMsg.show()
        }
      } else if (id.id === 'SF_HDR_MULTIMEDIAUPLOADER') {
        if (obj.getSelectedRecords().length === 1) {
          this.uploadDialogButtons[0].text = this.currentLocale?.upload
          this.uploadDialogButtons[0].value = this.currentLocale?.upload

          this.uploadDialogButtons[1].text = this.currentLocale?.cancelBtn
          this.uploadDialogButtons[1].value = this.currentLocale?.cancelBtn
          this.currentLayoutID = obj.GRIDID
          this.$refs.uploadFile.show()
        } else if (obj.getSelectedRecords().length > 1) {
          obj.$refs.selectOnlyOneRecord.show()
        } else {
          obj.$refs.SelectRecord.show()
        }
      } else if (id.id === 'LIC_RENEW') {
        this.renewLicense(obj, row[0])
        console.log('k')
      } else if (id.id === 'BTN_WEEK') {
        this.weekButtonClicked(obj, row[0])
        console.log('k')
      }

      //extennded toolbar:
      typeof this.extendedToolBar === 'function' ? this.extendedToolBar(id, obj, row) : null
    },
    async GetKeyAOO(Data, key) {
      var index = Data.findIndex((value) => {
        return value.key == key
      })
      return index
    },
    renewLicense(obj, row) {
      // Define your query parameters as an object
      debugger
      const queryParams = {
        clientid: row.COL_1,
        licnumber: row.COL_27,
        whgroup: row.COL_3,
        system: row.COL_4,
        application: row.COL_11,
        numberoflicense: row.COL_18,
        licformat: row.COL_28,
        Tcode: 'LICGEN',
        programID: 'LICGEN.VUE',
        renew: 's',
      }

      // Convert the object to query parameters
      // Convert the object to a query string manually
      const queryString = Object.entries(queryParams)
        .map(([key, value]) => `${encodeURIComponent(key)}=${encodeURIComponent(value)}`)
        .join('&')

      // Use Vue Router to push to the URL with the new query string
      this.$router.push(`/LICENSEGENERATIONZESS?${queryString}`)
    },
    doubleClickInline(isClicked) {
      this.isDoubleClicked = isClicked
      console.log(isClicked)
    },
    extendedToolBar(id, obj, row) {
      //if the ID is of download license button
      if (id.id === 'LIC_DOWNLOAD') {
        if (obj.getSelectedRecords().length === 1) {
          //license download function call
          this.downloadFile(obj.getSelectedRecords()[0])
        }
      }
    },
    //license download , downloads .GLIC file
    downloadFile(row) {
      //The license key is in the COL_5
      const textData = row.COL_5
      const blob = new Blob([textData], {
        type: 'text/plain;charset=utf-8',
      })

      const link = document.createElement('a')

      link.href = URL.createObjectURL(blob)
      //file name is same as the license number , SKGLIC for Server based license and GLIC for Application and Site
      if (row.COL_28 === 'SERVER') {
        link.download = row?.COL_27 + '.SKGLIC' || 'LICNUMBERNOTPRESENT.SKGLIC'
      } else {
        link.download = row?.COL_27 + '.GLIC' || 'LICNUMBERNOTPRESENT.GLIC'
      }

      link.style.display = 'none'

      // Append the link to the document body and simulate a click to trigger download
      document.body.appendChild(link)
      link.click()

      // Remove the temporary link element
      document.body.removeChild(link)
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
    //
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
      selectedYear: new Date().getFullYear(),
      selectedWeek: moment().isoWeek(),
      showUpdateModal: false,
      weekSelectionDialogBox: [
        {
          text: 'Apply',
          onclick: () => {
            this.fetchWeekBasedAllocation()
            this.$refs.WeekDialog.hide()
          },
          value: 'Apply',
          isPrimary: true,
        },
        {
          text: 'cancel',
          onclick: (e) => {
            console.log(e)
            this.$refs.WeekDialog.hide()
          },
          value: 'cancel',
        },
      ],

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
      LAY_LOCAL_GRID_3_SELECTED_ROW: {},
      LAY_LOCAL_GRID_4_SELECTED_ROW: {},
      LAY_LOCAL_GRID_1_loading: true,
      LAY_LOCAL_GRID_2_loading: false,
      LAY_LOCAL_GRID_3_loading: false,
      LAY_LOCAL_GRID_4_loading: false,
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

      FirstGridIdentifier: '',
    }
  },

  // ...mounted,
  async mounted() {
    // typeof this.mountedExtended === "function" ? this.mountedExtended() : null;
    if (this.$route.name !== 'LOGIN') {
      this.TRANCODE = this.$route.query.Tcode
      this.PROGRAMID = this.$route.query.programID
    }
    this.refreshStatus()
    this.LANGUAGE = localStorage.LANGUAGE || 'EN_US'

    const { catalog, layoutCatalog, CELL_THEME, DDLData } = await getCatalog(
      this.TRANCODE,
      this.PROGRAMID
    )

    if (catalog !== undefined && layoutCatalog !== undefined) {
      this.DDLData = DDLData

      this.catalog = catalog
      this.CELL_THEME = CELL_THEME
      this.catalogObj = layoutCatalog

      this.LAY_LOCAL_GRID_1_loading = true
      this.setCatalog({
        catalogObj: this.catalogObj,
        catalog,
      })
      // this.LAY_LOCAL_GRID_1_DATA = await this.fetchGridData("LAY_LOCAL_GRID_1");
      await this.fetchWeekBasedAllocation()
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

    this.GetLayoutList()
    // this.fetchClientIds();
  },

  watch: watcher,
}
</script>

