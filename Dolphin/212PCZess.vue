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

  <div class="grid-page-wrapper gini-m-rl-grid">
    <div class="wrapper-div">
      <div class="gini-row-cal" v-if="!loading && JSON.stringify(LAY_LOCAL_GRID_1_COL) !== '[]'">
        <CalendarWeekSelector
          :initialWeek="1"
          :initialYear="2025"
          @week-selected="handleWeekSelected"
        />
      </div>
      <div class="">
        <div class="">
          <template v-if="!loading && JSON.stringify(LAY_LOCAL_GRID_1_COL) !== '[]'">
            <CustomZessGrid
              GRIDID="LAY_LOCAL_GRID_1"
              ref="LAY_LOCAL_GRID_1"
              v-if="!loading && JSON.stringify(LAY_LOCAL_GRID_1_COL) !== '[]'"
              :columns="LAY_LOCAL_GRID_1_COL"
              :data="LAY_LOCAL_GRID_1_DATA"
              height="320px"
              :settings="gridSettings"
              :queryCellInfoCustomGrid="queryCellInfoCustomGrid"
              :recordDeselected="recordDeselected"
              :recordSelected="recordSelectedAP"
              :templateIndex="templateIndex"
              :updateEditData="updateEditData"
              :updateInsertData="updateInsertData"
              :deletedData="deletedData"
              :saveLayoutData="saveLayoutData"
              :columnWidth="columnWidth"
              :toolbarItems="LAY_LOCAL_TOOLBAR_1_toolbarBtns"
              :callListlayout="callListlayout"
              :deleteLayoutList="deleteLayoutList"
              @column-field="handleColumnField"
              :GetRefreshData="GetRefreshData"
              :dropdownLayout="LAY_LOCAL_GRID_1_Layout_List"
              :currentLocale="currentLocale"
              :toolbarClicked="toolbarClickedAP"
              :releaseOperatorData="releaseOperatorData"
              :isGridLoading="LAY_LOCAL_GRID_1_loading"
              :rejectAssignmentData="rejectAssignmentData"
              :updateStatusData="updateStatusData"
              :showSaveLayoutList="false"
              :visibleSaveLayout="false"
            >
              <template #COL_8="{ column, row }">
                <a
                  href="#"
                  @click="hasTable1 ? handleDescription($event, row) : $event.preventDefault()"
                >
                  <center>
                    <!-- Image Based on Cell Value -->
                    <img
                      v-if="row['COL_8'] > 41"
                      :src="redFlagValue"
                      alt="Red Flag"
                      width="20"
                      height="20"
                      style="margin-right: 5px"
                    />
                    <img
                      v-else-if="row['COL_8'] >= 35 && row['COL_8'] <= 41"
                      :src="greenFlagValue"
                      alt="Green Check"
                      width="20"
                      height="20"
                      style="margin-right: 5px"
                    />
                    <img
                      v-else-if="row['COL_8'] >= 20 && row['COL_8'] < 35"
                      :src="purpleFlagValue"
                      alt="Purple Circle"
                      width="20"
                      height="20"
                      style="margin-right: 5px"
                    />
                    <img
                      v-else-if="row['COL_8'] >= 10 && row['COL_8'] < 20"
                      :src="orangeFlagValue"
                      alt="Orange Exclamation"
                      width="20"
                      height="20"
                      style="
                        margin-right: 5px;
                        text-decoration: none !important;
                        border-bottom: none !important;
                      "
                    />
                    <img
                      v-else
                      :src="redValue"
                      alt="Red Cancel"
                      width="20"
                      height="20"
                      style="margin-right: 5px"
                    />

                    <!-- Display Cell Value -->
                    <span style="font-weight: bold; color: #36454f">{{ row['COL_8'] }}</span>
                  </center>
                </a>
              </template>
            </CustomZessGrid>
          </template>
        </div>
      </div>
      <div class="gini-row" v-if="!loading && JSON.stringify(LAY_LOCAL_GRID_1_COL) !== '[]'">
        <!-- :style="{ width: tableWidth + 'px', position: 'relative' }" -->
        <div class="gini-col-sm-8">
          <h5 class="gini-heading-5">
            {{ catalogObj?.LAY_LOCAL_2?.SF_TAB_TITLE1?.DESCRIPTION }}
          </h5>
          <!-- :width="tableWidth + 'px'" -->
          <DolphinTab
            v-if="!loading && JSON.stringify(LAY_LOCAL_GRID_2_COL) !== '[]'"
            ref="Dolphintab2"
            id="Dolphintab2"
            defaultSelected="LAY_LOCAL_GRID_2"
            :headings="[
              {
                heading: catalogObj?.LAY_GLOBAL_2?.LBL_ALLOCATION?.DESCRIPTION,
                gridid: 'LAY_LOCAL_GRID_2',
              },
            ]"
            :tabClicked="Tab1Clicked"
          />
          <CustomZessGrid
            GRIDID="LAY_LOCAL_GRID_2"
            ref="LAY_LOCAL_GRID_2"
            v-if="!loading && JSON.stringify(LAY_LOCAL_GRID_2_COL) !== '[]'"
            :columns="LAY_LOCAL_GRID_2_COL"
            :data="LAY_LOCAL_GRID_2_DATA"
            height="450px"
            width="100%"
            :settings="gridSettings"
            :queryCellInfoCustomGrid="queryCellInfoCustomGrid"
            :recordDeselected="recordDeselected"
            :recordSelected="recordSelectedAP"
            :templateIndex="templateIndex"
            :updateEditData="updateEditDataCustomGrid2"
            :updateInsertData="updateInsertData"
            :deletedData="deletedData"
            :saveLayoutData="saveLayoutData"
            :columnWidth="columnWidth"
            :toolbarItems="LAY_LOCAL_TOOLBAR_2_toolbarBtns"
            :callListlayout="callListlayout"
            :deleteLayoutList="deleteLayoutList"
            @column-field="handleColumnField"
            :GetRefreshData="GetRefreshData"
            :dropdownLayout="LAY_LOCAL_GRID_2_Layout_List"
            :currentLocale="currentLocale"
            :toolbarClicked="toolbarClickedAP"
            :releaseOperatorData="releaseOperatorData"
            :rejectAssignmentData="rejectAssignmentData"
            :updateStatusData="updateStatusData"
            :isGridLoading="LAY_LOCAL_GRID_2_loading"
            :depandentOn="$refs.LAY_LOCAL_GRID_1"
            :showSaveLayoutList="false"
            :inlineEditingAllowed="true"
            :onInlineEditingEnd="onInlineEditingEnd"
            :doubleClickInline="doubleClickInline"
            :visibleSaveLayout="false"
            :customOnchange="customOnchange"
          >
            <template #COL_10="{ column, row, queryCellInfo }">
              <a
                href="#"
                @click="
                  (event) => {
                    event.preventDefault()
                    handleDescription(event, row.COL_10)
                  }
                "
                style="color: black; text-decoration: none"
              >
                <center>
                  {{ row[column.field]?.toString().slice(0, 9) }}...<i
                    :class="['fas', 'fa-solid fa-eye']"
                  ></i>
                </center>
              </a>
            </template>
          </CustomZessGrid>
          <!-- <SplitterComponent
          :enabled="true"
          :horizontal="true"
          @resizeWidth="resizeWidth"
        /> -->
        </div>
        <div class="gini-col-sm-4">
          <DolphinTab
            v-if="!loading && JSON.stringify(LAY_LOCAL_GRID_3_COL) !== '[]'"
            ref="Dolphintab1"
            id="Dolphintab1"
            defaultSelected="LAY_LOCAL_GRID_3"
            :headings="[
              {
                heading: catalogObj?.LAY_GLOBAL_2?.LBL_UNALLOCATEDHOURS?.DESCRIPTION,
                gridid: 'LAY_LOCAL_GRID_3',
              },
              // catalogObj?.LAY_LOCAL_2?.SF_TAB_TITLE1?.DESCRIPTION,
              // catalogObj?.LAY_LOCAL_2?.SF_TAB_TITLE2?.DESCRIPTION,
            ]"
            :tabClicked="Tab1Clicked"
          />
          <CustomZessGrid
            GRIDID="LAY_LOCAL_GRID_3"
            ref="LAY_LOCAL_GRID_3"
            :depandentOn="$refs.LAY_LOCAL_GRID_1"
            v-if="!loading && JSON.stringify(LAY_LOCAL_GRID_3_COL) !== '[]'"
            :columns="LAY_LOCAL_GRID_3_COL"
            :data="LAY_LOCAL_GRID_3_DATA"
            height="450px"
            :settings="gridSettings"
            :queryCellInfoCustomGrid="queryCellInfoCustomGrid"
            :recordDeselected="recordDeselected"
            :recordSelected="recordSelectedAP"
            :templateIndex="templateIndex"
            :updateEditData="updateEditData"
            :updateInsertData="updateInsertData"
            :deletedData="deletedData"
            :saveLayoutData="saveLayoutData"
            :columnWidth="columnWidth"
            :toolbarItems="LAY_LOCAL_TOOLBAR_3_toolbarBtns"
            :callListlayout="callListlayout"
            :deleteLayoutList="deleteLayoutList"
            @column-field="handleColumnField"
            :GetRefreshData="GetRefreshData"
            :dropdownLayout="LAY_LOCAL_GRID_3_Layout_List"
            :currentLocale="currentLocale"
            :toolbarClicked="toolbarClickedAP"
            :releaseOperatorData="releaseOperatorData"
            :isGridLoading="LAY_LOCAL_GRID_3_loading"
            :showSaveLayoutList="false"
            :visibleSaveLayout="false"
            style="margin-top: 0px"
          />
        </div>
        <!-- :style="{
              width: `calc(100% - ${tableWidth + 2}px)`,
              position: 'relative',
            }" -->
      </div>
      <center v-else>
        <ZessSkeletonComponent class="mt-5" />
      </center>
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
    </div>
  </div>
  <ZessDialogComponent
    ref="saveLayout"
    width="400px"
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

        <label class="gini-form-checkbox" for="defualtlayoutcheckbox" style="margin-top: 25px">
          <input
            type="checkbox"
            id="defualtlayoutcheckbox"
            v-model="isDefaultLayoutSelected"
            @change="setDefaultLayout"
          />
          <!-- {{ currentLocale?.matchCase }} -->
          <!-- Default Layout -->
          <span class="layoutText">{{ currentLocale?.defaultLayout }}</span>
          <span class="gini-checkmark"></span>
        </label>
      </div>
    </template>
  </ZessDialogComponent>

  <ZessDialogComponent
    ref="addNotes"
    width="35vw"
    :closeOnBackdropClick="false"
    :dragable="false"
    :title="catalogObj?.LAY_GLOBAL_2?.LBL_REMARK?.DESCRIPTION"
    :buttons="addNotesButtons"
    :showCloseButton="true"
  >
    <template #body>
      <textarea
        rows="4"
        class="gini-form-textarea"
        v-model="addNoteData"
        readonly
        style="resize: none; width: 100%"
      ></textarea>
    </template>
  </ZessDialogComponent>
</template>
    <script>
import {
  mounted,
  watcher,
  commonMethods,
  getRequestBody,
  service,
  getLoginData,
  getCatalog,
  getCUDPayload,
} from '../common/commonFunctions.js'
import ZessGrid from '../components/ZessGrid.vue'
import SplitterComponent from '../components/SplitterComponent.vue'
import ZessSkeletonComponent from '../components/ZessSkeletonComponent.vue'
import ZessHeaderComponent from '../components/ZessHeaderComponent.vue'
import ZessTabPanelComponent from '../components/ZessTabPanelComponent/index.vue'
import ZessToastComponent from '../components/ZessToastComponent/index.vue'
import ZessDialogComponent from '../components/ZessDialogComponent/index.vue'
import { getStdRequestBody } from '../common/commonObjects.js'
import { ApiService } from '../Service/functional.js'
import ZessImageViewerComponent from '../components/ZessImageViewerComponent.vue'
import ZessFileComponent from '../components/ZessFileComponent/index.vue'
import CustomZessGrid from '../components/CustomZessGrid.vue'
import CalendarWeekSelector from '../components/CalendarWeekSelector.vue'
import ZessButtonComponent from '../components/ZessButtonComponent/index.vue'
import DolphinTab from './components/DolphinTab.vue'
export default {
  name: 'App',
  components: {
    ZessGrid,
    ZessHeaderComponent,
    ZessSkeletonComponent,
    ZessToastComponent,
    ZessTabPanelComponent,
    ZessDialogComponent,
    SplitterComponent,
    ZessImageViewerComponent,
    ZessFileComponent,
    CustomZessGrid,
    CalendarWeekSelector,
    ZessButtonComponent,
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
    dialogTitle() {
      return this.currentNotes
    },
    dialogFooter() {
      return this.currentNotes
    },
    visibleSaveLayoutTool() {
      if (this.visibleSaveLayoutToolbar.includes('X')) {
        return false
      } else {
        return true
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
    async handleDescription(e, row) {
      debugger
      e.preventDefault() // Prevent default action
      this.addNoteData = ''
      const selectedRecord = row
      if (selectedRecord) {
        this.addNoteData = selectedRecord
      } else {
      }

      this.$refs.addNotes.show() // Show the modal
    },

    //when the user clicks on Prev or next button this method is called
    //Handles the selections of week and year
    //Disables the add , edit button if the this.weekNumber < CurrentweekNumber || this.weekNumber > CurrentweekNumber || this.yearNumber < CurrentyearNumber
    //Makes fetch grid data call based on the date selected updates the grid 1 data accordingly
    async handleWeekSelected(weekData) {
      debugger
      this.weekNumber = weekData.weekNumber
      this.yearNumber = weekData.year
      const CurrentweekNumber = moment().week()
      const CurrentyearNumber = moment().year()
      if (this.weekNumber <= CurrentweekNumber || this.yearNumber <= CurrentyearNumber) {
        const addButtonIndex = this.LAY_LOCAL_TOOLBAR_2_toolbarBtns.findIndex(
          (button) => button.id === 'SF_HDR_ICONEDIT'
        )
        this.LAY_LOCAL_TOOLBAR_2_toolbarBtns[addButtonIndex].disable = true
        const reAssignButtonIndex = this.LAY_LOCAL_TOOLBAR_2_toolbarBtns.findIndex(
          (button) => button.id === 'BTN_REASSIGN'
        )
        this.LAY_LOCAL_TOOLBAR_2_toolbarBtns[reAssignButtonIndex].disable = true
      }
      if (this.weekNumber == CurrentweekNumber && this.yearNumber == CurrentyearNumber) {
        const reAssignButtonIndex = this.LAY_LOCAL_TOOLBAR_2_toolbarBtns.findIndex(
          (button) => button.id === 'BTN_REASSIGN'
        )
        this.LAY_LOCAL_TOOLBAR_2_toolbarBtns[reAssignButtonIndex].disable = true
        const addButtonIndex = this.LAY_LOCAL_TOOLBAR_2_toolbarBtns.findIndex(
          (button) => button.id === 'SF_HDR_ICONEDIT'
        )
        this.LAY_LOCAL_TOOLBAR_2_toolbarBtns[addButtonIndex].disable = false
      }
      if (this.weekNumber > CurrentweekNumber) {
        const addButtonIndex = this.LAY_LOCAL_TOOLBAR_2_toolbarBtns.findIndex(
          (button) => button.id === 'SF_HDR_ICONEDIT'
        )
        this.LAY_LOCAL_TOOLBAR_2_toolbarBtns[addButtonIndex].disable = true
        const reAssignButtonIndex = this.LAY_LOCAL_TOOLBAR_2_toolbarBtns.findIndex(
          (button) => button.id === 'BTN_REASSIGN'
        )
        this.LAY_LOCAL_TOOLBAR_2_toolbarBtns[reAssignButtonIndex].disable = false
      }
      this.LAY_LOCAL_GRID_1_DATA = []
      let stdRequestBody = getRequestBody(this.TRANCODE, this.PROGRAMID, 'Fetch_LAY_LOCAL_GRID_1')
      stdRequestBody.dataPayload.keyValueParameters.DEPARTMENTID = this.teamValue || '[]' //team selected in the multi select dropdown
      stdRequestBody.dataPayload.keyValueParameters.WEEKID = String(
        this.weekNumber //week number
      )
      stdRequestBody.dataPayload.keyValueParameters.YEAR = String(
        this.yearNumber //year
      )
      stdRequestBody.dataPayload.keyValueParameters.TABLENAME = this.TRANCODE
      stdRequestBody.dataPayload.keyValueParameters.LAYOUTID = 'LAY_LOCAL_GRID_1'

      await ApiService(COCKPIT_API_URL, {
        ...stdRequestBody,
      }).then((response) => {
        if (response.errorHeader.errorType === 'S') {
          this.LAY_LOCAL_GRID_1_DATA = response.results.Table
          setTimeout(() => {
            this.$refs.LAY_LOCAL_GRID_1.setSelectedRecord(0)
          }, 200)
        } else {
          this.$refs.toast.show({
            title: 'Error',
            message: response.errorHeader.errorMessage,
            type: 'error',
          })
        }
      })
    },
    async GetKeyAOO(Data, key) {
      var index = Data.findIndex((value) => {
        return value.key == key
      })
      return index
    },
    //Toolbar Clicked functionality
    async toolbarClickedAP(id, row, obj, gridId) {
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
              debugger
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

              console.log('this.groupedData', this.groupedData.DDL_4)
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
        //obj.refreshGrid();
        if (obj.GRIDID === 'LAY_LOCAL_GRID_1') {
          let gridData = await this.fetchGridBottomData(obj.GRIDID, '')
          this.LAY_LOCAL_GRID_1_DATA = []
          this.LAY_LOCAL_GRID_1_DATA = gridData
          setTimeout(() => {
            this.$refs.LAY_LOCAL_GRID_1.setSelectedRecord(0)
          }, 200)
        }
        if (obj.GRIDID === 'LAY_LOCAL_GRID_2') {
          let gridData1 = await this.fetchGridBottomData(
            obj.GRIDID,
            this.$refs.LAY_LOCAL_GRID_1.selectedRecords[0].COL_99
          )
          this.LAY_LOCAL_GRID_2_DATA = []
          this.LAY_LOCAL_GRID_2_DATA = gridData1
        }
        if (obj.GRIDID === 'LAY_LOCAL_GRID_3') {
          this.LAY_LOCAL_GRID_3_loading = true
          let gridData1 = await this.fetchGridBottomData(
            obj.GRIDID,
            this.$refs.LAY_LOCAL_GRID_1.selectedRecords[0].COL_99
          )
          this.LAY_LOCAL_GRID_3_loading = false
          this.LAY_LOCAL_GRID_3_DATA = []
          this.LAY_LOCAL_GRID_3_DATA = gridData1
        }
      }
      if (id.id === 'SF_HDR_ICONSAVE') {
        this.layoutButtons[0].text = this.currentLocale?.okBtn
        this.layoutButtons[1].text = this.currentLocale?.cancelBtn
        this.saveGridId = gridId
        this.$refs.saveLayout.show()
      }
      if (id.id === 'SF_HDR_ICONCLEARFILTER') {
        obj.clearFilters()
      }

      if (id.id === 'SF_HDR_ICONADD') {
        obj.$refs.addDialog.show()
      } else if (id.id === 'SF_HDR_ICONEDIT') {
        if (obj.getSelectedRecords().length === 1) {
          // obj.$refs.editDialog.show();
          obj.$refs.editDialogCustom.show()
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
      }

      //extennded toolbar:
      typeof this.extendedToolBar === 'function' ? this.extendedToolBar(id, obj, row) : null
    },
    extendedToolBar(id, obj, row) {
      if (id.id === 'BTN_2') {
        // continue

        if (obj.getSelectedRecords().length === 1) {
          this.$refs.zeroqiantityDialog.show()
        } else if (obj.getSelectedRecords().length > 1) {
          obj.$refs.selectOnlyOneRecord.show()
        } else {
          obj.$refs.SelectRecord.show()
        }
      }

      if (id.id === 'BTN_4') {
        if (obj.getSelectedRecords().length === 1) {
          this.$refs.rejectAsgnmnt.show()
          this.rejectAsgnmntButtons[0].text = this.currentLocale?.yesBtn
          this.rejectAsgnmntButtons[0].value = this.currentLocale?.yesBtn

          this.rejectAsgnmntButtons[1].text = this.currentLocale?.noBtn
          this.rejectAsgnmntButtons[1].value = this.currentLocale?.noBtn
        } else if (obj.getSelectedRecords().length > 1) {
          obj.$refs.selectOnlyOneRecord.show()
        } else {
          obj.$refs.SelectRecord.show()
        }
      }

      if (id.id === 'BTN_5') {
        if (obj.getSelectedRecords().length === 1) {
          this.$refs.releaseOperator.show()
          this.releaseOperatorButtons[0].text = this.currentLocale?.yesBtn
          this.releaseOperatorButtons[0].value = this.currentLocale?.yesBtn

          this.releaseOperatorButtons[1].text = this.currentLocale?.noBtn
          this.releaseOperatorButtons[1].value = this.currentLocale?.noBtn
        } else if (obj.getSelectedRecords().length > 1) {
          obj.$refs.selectOnlyOneRecord.show()
        } else {
          obj.$refs.SelectRecord.show()
        }
      }

      if (id.id === 'BTN_3') {
        if (obj.getSelectedRecords().length === 1) {
          this.$refs.releaseOperator.show()
          this.releaseOperatorButtons[0].text = this.currentLocale?.yesBtn
          this.releaseOperatorButtons[0].value = this.currentLocale?.yesBtn

          this.releaseOperatorButtons[1].text = this.currentLocale?.noBtn
          this.releaseOperatorButtons[1].value = this.currentLocale?.noBtn
        } else if (obj.getSelectedRecords().length > 1) {
          obj.$refs.selectOnlyOneRecord.show()
        } else {
          obj.$refs.SelectRecord.show()
        }
      }

      if (id.id === 'BTN_9') {
        if (obj.getSelectedRecords().length === 1) {
          this.$refs.updateStatus.show()
          this.updateStatusButtons[0].text = this.currentLocale?.okBtn
          this.updateStatusButtons[0].value = this.currentLocale?.okBtn
        } else if (obj.getSelectedRecords().length > 1) {
          obj.$refs.selectOnlyOneRecord.show()
        } else {
          obj.$refs.SelectRecord.show()
        }
      }
      if (id.id === 'BTN_6') {
        if (obj.getSelectedRecords().length === 1) {
          this.$refs.rejectInspectionDialog.show()
          this.rejectInspectionButton[0].text = this.currentLocale?.okBtn
          this.rejectInspectionButton[0].value = this.currentLocale?.okBtn
          this.rejectInspectionButton[1].text = this.currentLocale?.cancelBtn
          this.rejectInspectionButton[1].value = this.currentLocale?.cancelBtn
        } else if (obj.getSelectedRecords().length > 1) {
          obj.$refs.selectOnlyOneRecord.show()
        } else {
          obj.$refs.SelectRecord.show()
        }
      }
      if (id.id === 'BTN_REASSIGN') {
        this.handleReassign()
      }
      if (id.id === 'BTN_CLEAR') {
        this.handleCancel()
      }
    },

    clearLayout() {
      this.saveLayoutName = ''
      this.$refs.saveLayout.hide()
    },
    saveModalClicked() {
      let enteredLayoutName = this.saveLayoutName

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
    //Record Selected Functionality
    async recordSelectedAP(args) {
      if (args.id === 'LAY_LOCAL_GRID_1') {
        let gridData = await this.fetchGridBottomData('LAY_LOCAL_GRID_2', args.row.COL_99)
        this.LAY_LOCAL_GRID_2_DATA = []
        this.LAY_LOCAL_GRID_3_DATA = []
        this.LAY_LOCAL_GRID_2_DATA = gridData
        setTimeout(() => {
          this.$refs.LAY_LOCAL_GRID_2.setSelectedRecord(0)
        }, 200)
        let gridData1 = await this.fetchGridBottomData('LAY_LOCAL_GRID_3', args.row.COL_99)
        this.LAY_LOCAL_GRID_3_DATA = []
        this.LAY_LOCAL_GRID_3_DATA = gridData1
        setTimeout(() => {
          this.$refs.LAY_LOCAL_GRID_3.setSelectedRecord(0)
        }, 200)
      } else if (args.id === 'LAY_LOCAL_GRID_2') {
      }
    },
    async recordDeselectedAP(args) {
      if (args.id === 'LAY_LOCAL_GRID_1') {
        this.LAY_LOCAL_GRID_2_DATA = []
        this.$refs.LAY_LOCAL_GRID_2.selectedRecords = []
        this.LAY_LOCAL_GRID_3_DATA = []
        this.$refs.LAY_LOCAL_GRID_3.selectedRecords = []
      }
    },
    //Fetch grid data for grid 1 , grid 2 , grid 3
    //WEEKID: String(this.weekNumber),YEAR: String(this.yearNumber),DEPARTMENTID: this.teamValue || "[]",
    async fetchGridBottomData(layoutID, IDENTIFIER, paginationParameters, extraPayload = {}) {
      // this[layoutID + "_DATA"] = [];
      let loginData = getLoginData()

      let objectName = 'Fetch_' + layoutID
      let stdRequestBody = getRequestBody()

      stdRequestBody.dataHeader = {
        ...stdRequestBody.dataHeader,
        clientID: loginData.CLIENTID,
        channelID: loginData.CHANNELID,
        whid: loginData.WHID,
        version: loginData.VERSION,
        lang: loginData.LANGUAGE,
      }
      stdRequestBody.securityHeader = {
        ...stdRequestBody.securityHeader,
        username: loginData.RESOURCENAME,
      }
      stdRequestBody.dataPayload.keyValueParameters = {
        ...stdRequestBody.dataPayload.keyValueParameters,
        TRANCODE: this.TRANCODE,
        PROGRAMID: this.PROGRAMID,
        TABLENAME: this.TRANCODE,
        OBJECTNAME: objectName,
        LAYOUTID: layoutID,
        WEEKID: String(this.weekNumber), //weeknumber
        YEAR: String(this.yearNumber), //year
        DEPARTMENTID: this.teamValue || '[]', //all the team value that is selcted in multi select
        ...extraPayload,
      }
      if (paginationParameters) {
        stdRequestBody.dataPayload.keyValueParameters = {
          ...stdRequestBody.dataPayload.keyValueParameters,
          ...paginationParameters,
          PAGE: paginationParameters.PAGE.toString(),
        }
      }
      stdRequestBody.dataPayload.keyValueParameters = {
        ...stdRequestBody.dataPayload.keyValueParameters,
        IDENTIFIER: IDENTIFIER || '',
      }

      this[layoutID + '_loading'] = true

      let res = await service
        .ApiService(COCKPIT_API_URL, {
          ...stdRequestBody,
        })
        .then((response) => {
          if (paginationParameters) {
          } else {
            if (JSON.stringify(extraPayload) === '{}')
              return response?.results?.Table ? response?.results?.Table : []
            else return response
          }
        })
        .catch((e) => {
          this[layoutID + '_loading'] = false

          return []
        })
      this[layoutID + '_loading'] = false
      return res
    },
    async fetchGridAllocationData(layoutID, IDENTIFIER, paginationParameters, extraPayload = {}) {
      // this[layoutID + "_DATA"] = [];
      let loginData = getLoginData()

      let objectName = 'Fetch_' + layoutID
      let stdRequestBody = getRequestBody()

      stdRequestBody.dataHeader = {
        ...stdRequestBody.dataHeader,
        clientID: loginData.CLIENTID,
        channelID: loginData.CHANNELID,
        whid: loginData.WHID,
        version: loginData.VERSION,
        lang: loginData.LANGUAGE,
      }
      stdRequestBody.securityHeader = {
        ...stdRequestBody.securityHeader,
        username: loginData.RESOURCENAME,
      }
      stdRequestBody.dataPayload.keyValueParameters = {
        ...stdRequestBody.dataPayload.keyValueParameters,
        TRANCODE: this.TRANCODE,
        PROGRAMID: this.PROGRAMID,
        TABLENAME: this.TRANCODE,
        OBJECTNAME: objectName,
        LAYOUTID: layoutID,
        WEEKID: String(this.weekNumber),
        YEAR: String(this.yearNumber),
        DEPARTMENTID: '',
        ...extraPayload,
      }
      if (paginationParameters) {
        stdRequestBody.dataPayload.keyValueParameters = {
          ...stdRequestBody.dataPayload.keyValueParameters,
          ...paginationParameters,
          PAGE: paginationParameters.PAGE.toString(),
        }
      }
      stdRequestBody.dataPayload.keyValueParameters = {
        ...stdRequestBody.dataPayload.keyValueParameters,
        IDENTIFIER: IDENTIFIER || '',
      }

      this[layoutID + '_loading'] = true

      let res = await service
        .ApiService(COCKPIT_API_URL, {
          ...stdRequestBody,
        })
        .then((response) => {
          if (paginationParameters) {
          } else {
            if (JSON.stringify(extraPayload) === '{}')
              return response?.results?.Table ? response?.results?.Table : []
            else return response
          }
        })
        .catch((e) => {
          this[layoutID + '_loading'] = false

          return []
        })
      this[layoutID + '_loading'] = false
      return res
    },
    //Custom edit function to call the fetchGridBottomData function
    //fetchGridBottomData has some additional parameters which is not included in the fetch grid method of the commonfunctions
    async updateEditDataCustomGrid2(obj, args, depandentOn) {
      debugger
      let insert_request = getCUDPayload(obj.data, this.catalog, 'U', obj.id)
      insert_request.dataPayload.keyValueParameters.TRANCODE = this.TRANCODE
      insert_request.dataPayload.keyValueParameters.PROGRAMID = this.PROGRAMID
      insert_request.dataPayload.keyValueParameters.IDENTIFIER = obj.data.COL_99
      args.editDialogCustom.hide() //custom popup created based on the requirement , Changes are not made to the common edit feature
      //args.editDialogCopy.hide();

      await ApiService(COCKPIT_API_URL, {
        ...insert_request,
      }).then(async (response) => {
        if (response?.errorHeader?.errorType === 'S') {
          //alert("deleted")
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
        let gridData2 = await this.fetchGridBottomData(
          'LAY_LOCAL_GRID_3',
          JSON.parse(localStorage.LAY_LOCAL_GRID_1selected_record).row['COL_99']
        )
        this.LAY_LOCAL_GRID_3_DATA = []
        this.LAY_LOCAL_GRID_3_DATA = gridData2
        let gridData1 = await this.fetchGridBottomData(
          'LAY_LOCAL_GRID_2',
          this.$refs.LAY_LOCAL_GRID_1.selectedRecords[0].COL_99
        )
        this.LAY_LOCAL_GRID_2_DATA = []
        this.LAY_LOCAL_GRID_2_DATA = gridData1
      })
    },
    // ddlChange --> when multi slected dropdown is changed this method is called
    // which will fetch the grid 1 data based on the week number
    async ddlChange(args) {
      this.LAY_LOCAL_GRID_1_DATA = []
      this.selectedIdentifier = args.data
      const values = Array.from(this.selectedIdentifier)
      this.teamValue = JSON.stringify(values.map((dept) => ({ DEPARTMENTID: dept })))
      let stdRequestBody = getRequestBody(this.TRANCODE, this.PROGRAMID, 'Fetch_LAY_LOCAL_GRID_1')
      stdRequestBody.dataPayload.keyValueParameters.DEPARTMENTID = this.teamValue || '[]' //department ID'S
      stdRequestBody.dataPayload.keyValueParameters.WEEKID = String(
        this.weekNumber //Week Number
      )
      stdRequestBody.dataPayload.keyValueParameters.YEAR = String(this.yearNumber)
      stdRequestBody.dataPayload.keyValueParameters.TABLENAME = this.TRANCODE
      stdRequestBody.dataPayload.keyValueParameters.LAYOUTID = 'LAY_LOCAL_GRID_1'

      await ApiService(COCKPIT_API_URL, {
        ...stdRequestBody,
      }).then((response) => {
        if (response.errorHeader.errorType === 'S') {
          this.LAY_LOCAL_GRID_1_DATA = response.results.Table
          setTimeout(() => {
            this.$refs.LAY_LOCAL_GRID_1.setSelectedRecord(0)
          }, 200)
        } else {
          this.$refs.toast.show({
            title: 'Error',
            message: response.errorHeader.errorMessage,
            type: 'error',
          })
        }
      })
    },
    doubleClickInline(isClicked) {
      this.isDoubleClicked = isClicked
      console.log(isClicked)
    },
    async handleReassign() {
      this.$refs.LAY_LOCAL_GRID_2.endInlineEdit()
    },
    handleCancel(e) {
      this.$refs.LAY_LOCAL_GRID_2.cancelInlineEditing()
    },
    //Saving the inline edited records
    //Replaces the key with the A119ID instead of sending the catalog id as a key
    async onInlineEditingEnd(args) {
      let stdRequestBody = getRequestBody()

      stdRequestBody.dataHeader = {
        ...stdRequestBody.dataHeader,
        lang: this.LANGUAGE,
      }
      const catalogMap = {}
      this.catalog.LAY_LOCAL_GRID_2.forEach((item) => {
        if (item.CATALOGID && item.A119ID) {
          catalogMap[item.CATALOGID] = item.A119ID
        }
      })

      // Transform this.LAY_LOCAL_GRID_3_DATA to replace keys with A119ID values
      const transformedData = args.data.map((item) => {
        let transformedItem = {}
        for (let key in item) {
          let newKey = catalogMap[key] || key // Replace with A119ID if found, else keep original
          transformedItem[newKey] = item[key]
        }
        return transformedItem
      })
      let jsonString = JSON.stringify(transformedData)

      stdRequestBody.dataPayload.keyValueParameters = {
        ...stdRequestBody.dataPayload.keyValueParameters,
        TRANCODE: this.TRANCODE,
        PROGRAMID: this.PROGRAMID,
        OBJECTNAME: 'Reassign',
        SUBOBJECTNAME: '',
        LAYOUTID: 'LAY_LOCAL_GRID_2',
        UNIQUEID: '',
        ASSOCIATE: this.$refs.LAY_LOCAL_GRID_1.getSelectedRecords()[0].COL_1,
        JSONDATA: jsonString,
        WEEKID: String(this.weekNumber),
        YEAR: String(this.yearNumber),
      }

      await ApiService(COCKPIT_API_URL, stdRequestBody).then((response) => {
        if (response.errorHeader.errorType === 'S') {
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
      let gridData = await this.fetchGridBottomData(
        'LAY_LOCAL_GRID_2',
        this.$refs.LAY_LOCAL_GRID_1.getSelectedRecords()[0].COL_99
      )
      this.LAY_LOCAL_GRID_2_DATA = []
      this.LAY_LOCAL_GRID_2_DATA = gridData
      setTimeout(() => {
        this.$refs.LAY_LOCAL_GRID_2.setSelectedRecord(0)
      }, 200)
      let gridData1 = await this.fetchGridBottomData(
        'LAY_LOCAL_GRID_3',
        this.$refs.LAY_LOCAL_GRID_1.getSelectedRecords()[0].COL_99
      )
      this.LAY_LOCAL_GRID_3_DATA = []
      this.LAY_LOCAL_GRID_3_DATA = gridData1
    },
    async customOnchange(args) {
      debugger
      if (args.id === 'COL_16') {
        // $("#COL_4").hide();
        // this.$refs.LAY_LOCAL_GRID_2.visibleColumns[3].showInAdd = false
        let stdRequestBody = getRequestBody(this.TRANCODE, this.PROGRAMID, 'FETCH_TASK')
        stdRequestBody.dataPayload.keyValueParameters.ACTIVITYID = args.data.COL_16.value
        stdRequestBody.dataPayload.keyValueParameters.LAYOUTID = 'LAY_LOCAL_GRID_2'
        await ApiService(COCKPIT_API_URL, stdRequestBody).then(async (response) => {
          if (response.errorHeader.errorType === 'S') {
            refs.COL_18.searchText = ''
            this.LAY_LOCAL_GRID_2_COL.forEach((item) => {
              if (item.field === 'COL_18') {
                item.data = response.results?.Table.map((item) => {
                  return { value: item.TASKID, text: item.DESCRIPTION }
                })
              }
            })
          }
        })
      }
    },
    mountedExtended() {
      this.zeroQuantityButtons[0].text =
        this.catalogObj?.LAY_GLOBAL_2?.SF_BTN_OK?.DESCRIPTION || 'Ok'
      this.zeroQuantityButtons[1].text =
        this.catalogObj?.LAY_GLOBAL_2?.SF_BTN_CANCEL?.DESCRIPTION || 'Cancel'
      this.updateButtons[0].text = this.catalogObj?.LAY_GLOBAL_2?.SF_BTN_OK?.DESCRIPTION || 'Ok'
      this.updateButtons[1].text =
        this.catalogObj?.LAY_GLOBAL_2?.SF_BTN_CANCEL?.DESCRIPTION || 'Cancel'
    },
  },
  data() {
    return {
      teamValue: '',
      redFlagValue: '',
      greenFlagValue: '',
      redValue: '',
      alertIconValue: '',
      orangeFlagValue: '',
      purpleFlagValue: '',
      isDoubleClicked: false,
      selectedIdentifier: '',
      visibleSaveLayoutToolbar: '',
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
      LAY_LOCAL_GRID_1_COL: [],
      LAY_LOCAL_GRID_2_COL: [],
      LAY_LOCAL_GRID_3_COL: [],
      LAY_LOCAL_GRID_1_DATA: [],
      LAY_LOCAL_GRID_2_DATA: [],
      LAY_LOCAL_GRID_3_DATA: [],
      LAY_LOCAL_TOOLBAR_1_toolbarBtns: [],
      LAY_LOCAL_TOOLBAR_2_toolbarBtns: [],
      LAY_LOCAL_TOOLBAR_3_toolbarBtns: [],
      LAY_LOCAL_GRID_1_SELECTED_ROW: {},
      LAY_LOCAL_GRID_2_SELECTED_ROW: {},
      LAY_LOCAL_GRID_1_loading: true,
      LAY_LOCAL_GRID_2_loading: false,
      LAY_LOCAL_GRID_3_loading: false,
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
      isTable1Blank: false,
      LANGUAGE: '',
      rejectInspectionButton: [
        {
          text: '',
          onclick: this.rejectInspection,
          value: '',
          isPrimary: true,
        },
        {
          text: '',
          onclick: (e) => {
            console.log(e)
            this.$refs.rejectInspectionDialog.hide()
          },
          value: '',
        },
      ],
      weekNumber: '',
      yearNumber: '',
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
      this.setCatalog({
        catalogObj: this.catalogObj,
        catalog,
      })
      this.LAY_LOCAL_GRID_1_DATA = await this.fetchGridData('LAY_LOCAL_GRID_1')
      // this.LAY_LOCAL_GRID_2_DATA = await this.fetchGridData("LAY_LOCAL_GRID_2");
      // this.LAY_LOCAL_GRID_3_DATA = await this.fetchGridData("LAY_LOCAL_GRID_3");
      // this.LAY_LOCAL_GRID_4_DATA = await this.fetchGridData("LAY_LOCAL_GRID_4");
      // this.LAY_LOCAL_GRID_5_DATA = await this.fetchGridData("LAY_LOCAL_GRID_5");
      // this.LAY_LOCAL_GRID_6_DATA = await this.fetchGridData("LAY_LOCAL_GRID_6");
      // this.LAY_LOCAL_GRID_7_DATA = await this.fetchGridData("LAY_LOCAL_GRID_7");
      this.loading = false

      // this.LAY_LOCAL_GRID_3_DATA = await this.fetchGridData("LAY_LOCAL_GRID_3");
    } else {
      this.$refs.toast.show({
        title: 'Error',
        message: 'Catalog Download Failed',
        type: 'error',
        autoHide: false,
      })
    }
    let redFlagIcon = this.getM100Values(
      'REDFLAGICON',
      this.PROGRAMID,
      'ALLOCATED_HRS_RANGEICON',
      this.TRANCODE
    )
    this.redFlagValue = redFlagIcon.VALUE1
    let greenFlagIcon = this.getM100Values(
      'GREENTICKICON',
      this.PROGRAMID,
      'ALLOCATED_HRS_RANGEICON',
      this.TRANCODE
    )
    this.greenFlagValue = greenFlagIcon.VALUE1
    let purpleFlagIcon = this.getM100Values(
      'PURPLECIRCLEICON',
      this.PROGRAMID,
      'ALLOCATED_HRS_RANGEICON',
      this.TRANCODE
    )
    this.purpleFlagValue = purpleFlagIcon.VALUE1
    let orangeFlagIcon = this.getM100Values(
      'ORANGEEXCLAMATIONICON',
      this.PROGRAMID,
      'ALLOCATED_HRS_RANGEICON',
      this.TRANCODE
    )
    this.orangeFlagValue = orangeFlagIcon.VALUE1
    let redFIcon = this.getM100Values(
      'REDCANCELICON',
      this.PROGRAMID,
      'ALLOCATED_HRS_RANGEICON',
      this.TRANCODE
    )

    this.redValue = redFIcon.VALUE1
    let alertIcon = this.getM100Values(
      'ALERTICON',
      this.PROGRAMID,
      'ALLOCATED_HRS_RANGEICON',
      this.TRANCODE
    )
    this.alertIconValue = alertIcon.VALUE1
    this.GetLayoutList()
  },
  watch: {
    ...watcher,
    currentPage(newPage) {
      this.renderCanvasItems(newPage)
    },
    catalog: {
      handler(newValue, oldValue) {
        if (JSON.stringify(newValue) !== JSON.stringify(oldValue)) {
          let globalBtns = []
          let toolbar_btns = []
          let toolbar_btns1 = []
          let LBL_3 = JSON.stringify(newValue?.LAY_LOCAL_MULTI)
          let extraDDL =
            JSON.parse(LBL_3 ? LBL_3 : '[]')?.find((item) => {
              return (
                item.VISIBLE === 'true' && item.CATALOGID.includes('DDL_1') && item.STATUS === 'X'
              )
            }) || []

          let ddl_2 = this.DDLData?.filter((item) => {
            return (
              item.CATALOGID === 'DDL_1' &&
              item.LANGUAGE === this.LANGUAGE &&
              item.PROGRAMID === this.PROGRAMID
            )
          }).map((item) => {
            return { text: item.DESCRIPTION, value: item.DDLID }
          })

          if (JSON.stringify(extraDDL) !== '[]')
            extraDDL = {
              text: extraDDL.DESCRIPTION || '',
              btnClass: extraDDL.CSSCLASS || '',
              iconClass: extraDDL.ICONCLASS || '',
              textValue: extraDDL.A119ID || '',
              ddlChange: this.ddlChange,
              // defaultSelected: ddl_2?.find((item) => {
              //   return item.value === this.$route.fullPath;
              // }),
              defaultSelected: ddl_2 && ddl_2.length > 0 ? ddl_2[0] : null,
              id: extraDDL.CATALOGID || '',
              tooltip: extraDDL.HELPTEXT || '',
              disable: false,
              sortSeq: extraDDL.SORTSEQ,
              type: 'MDDLCHKBX',
              data: ddl_2,
            }

          Object.keys(newValue).forEach((layouts) => {
            if (layouts.includes('LAY_GLOBAL_2')) {
              globalBtns = newValue[layouts]
                ?.filter((item) => {
                  return (
                    item.VISIBLE === 'true' &&
                    item.CATALOGID.includes('SF_HDR_ICON') &&
                    item.STATUS === 'X'
                  )
                })
                .map((item) => ({
                  text: item.DESCRIPTION || '',
                  btnClass: item.CSSCLASS || '',
                  iconClass: item.ICONCLASS || '',
                  clickFunction: 'toolbarClick',
                  textValue: item.A119ID || '',
                  id: item.CATALOGID || '',
                  tooltip: item.HELPTEXT || '',
                  disable: false,
                  sortSeq: item.SORTSEQ,
                  type: 'BUTTON',
                }))
                .sort((a, b) => a.sortSeq - b.sortSeq)
            }
          })

          Object.keys(newValue).forEach((layouts) => {
            if (
              layouts.includes('LAY_LOCAL_TOOLBAR_2') ||
              layouts.includes('LAY_LOCAL_TOOLBAR_3')
            ) {
              toolbar_btns = newValue[layouts]
                ?.filter((item) => {
                  return item.VISIBLE === 'true' && item.STATUS === 'X'
                })
                .map((item) => ({
                  text: item.DESCRIPTION || '',
                  btnClass: item.CSSCLASS || '',
                  iconClass: item.ICONCLASS || '',
                  textValue: item.A119ID || '',
                  clickFunction: 'toolbarClick',
                  id: item.CATALOGID || '',
                  tooltip: item.HELPTEXT || '',
                  sortSeq: item.SORTSEQ,
                  disable: false,
                  type: 'BUTTON',
                }))
                .sort((a, b) => a.sortSeq - b.sortSeq)
            } else if (layouts.includes('LAY_LOCAL_TOOLBAR_1')) {
              toolbar_btns = newValue[layouts]
                ?.filter((item) => {
                  return item.VISIBLE === 'true' && item.STATUS === 'X'
                })
                .map((item) => ({
                  text: item.DESCRIPTION || '',
                  btnClass: item.CSSCLASS || '',
                  iconClass: item.ICONCLASS || '',
                  textValue: item.A119ID || '',
                  clickFunction: 'toolbarClick',
                  id: item.CATALOGID || '',
                  tooltip: item.HELPTEXT || '',
                  sortSeq: item.SORTSEQ,
                  disable: false,
                  defaultSelected: ddl_2 && ddl_2.length > 0 ? ddl_2[0] : null,
                  data: ddl_2,
                  ddlChange: this.ddlChange,
                  type: item.CATALOGID === 'DDL_10' ? 'MDDLCHKBX' : 'BUTTON',
                }))
                .sort((a, b) => a.sortSeq - b.sortSeq)
            }

            this[layouts + '_toolbarBtns'] = [...globalBtns, ...toolbar_btns]
            if (layouts.includes('LAY_LOCAL_TOOLBAR_')) {
              this[layouts + '_toolbarBtns'] = [...this[layouts + '_toolbarBtns'], extraDDL]
            }
          })

          this.loading = false
        }
      },
    },
  },
}
</script>
  <style scoped>
/* created for calendar component  */
.gini-row-cal {
  margin-bottom: 0px !important;
  display: flex !important;
  flex-flow: row wrap !important;
  margin-top: -5px !important;
}
.gini-m-rl-grid {
  margin-left: 2px !important;
  margin-right: 2px !important;
}
</style>