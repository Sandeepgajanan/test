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
    <!-- GP-20366 -->

    <div class="wrapper-div gini-m-rl-grid">
      <div class="gini-row-cal">
        <CalendarWeekSelector
          :initialWeek="1"
          :initialYear="2025"
          @week-selected="handleWeekSelected"
        />
      </div>
      <div class="gini-row" v-if="!loading && JSON.stringify(LAY_LOCAL_GRID_1_COL) !== '[]'">
        <!-- :style="{ width: tableWidth + 'px', position: 'relative' }" -->
        <div class="gini-col-sm-7">
          <!-- :width="tableWidth + 'px'" -->
          <ZessGrid
            GRIDID="LAY_LOCAL_GRID_1"
            ref="LAY_LOCAL_GRID_1"
            v-if="!loading && JSON.stringify(LAY_LOCAL_GRID_1_COL) !== '[]'"
            :columns="LAY_LOCAL_GRID_1_COL"
            :data="LAY_LOCAL_GRID_1_DATA"
            height="250px"
            :settings="gridSettings"
            :queryCellInfo="queryCellInfo"
            :recordDeselected="recordDeselectedAP"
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
            :rejectAssignmentData="rejectAssignmentData"
            :updateStatusData="updateStatusData"
            :isGridLoading="LAY_LOCAL_GRID_1_loading"
            style="margin-right: 0px !important"
            :visibleSaveLayout="false"
          >
            <template
              v-if="getM100Values('MEDIA_ICON').VALUE1 === 'X'"
              #COL_85="{ column, row, queryCellInfo }"
            >
              <a href="#" @click="handleFlagClick($event, row)" v-if="row['COL_85'] === 'X'">
                <img
                  :src="this.redFlagValue[0]"
                  alt="Red Flag Icon"
                  style="width: 20px; height: 20px"
                />
              </a>
              <i class="" v-else></i>
            </template>
          </ZessGrid>
          <!-- <SplitterComponent
          :enabled="true"
          :horizontal="true"
          @resizeWidth="resizeWidth"
        /> -->
        </div>
        <!-- :style="{
              width: `calc(100% - ${tableWidth + 2}px)`,
              position: 'relative',
            }" -->
        <div class="gini-col-sm-5">
          <CustomZessGrid
            GRIDID="LAY_LOCAL_GRID_2"
            ref="LAY_LOCAL_GRID_2"
            :depandentOn="$refs.LAY_LOCAL_GRID_1"
            v-if="!loading && JSON.stringify(LAY_LOCAL_GRID_2_COL) !== '[]'"
            :columns="LAY_LOCAL_GRID_2_COL"
            :data="LAY_LOCAL_GRID_2_DATA"
            height="250px"
            :settings="gridSettings"
            :queryCellInfoCustomGrid="queryCellInfoCustomGrid"
            :recordDeselected="recordDeselectedAP"
            :recordSelected="recordSelectedAP"
            :templateIndex="templateIndex"
            :updateEditData="updateEditData"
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
            :isGridLoading="LAY_LOCAL_GRID_2_loading"
            :visibleSaveLayout="false"
            style="margin-left: 0px !important"
          />
        </div>
      </div>

      <center v-else>
        <ZessSkeletonComponent class="mt-5" />
      </center>
      <!-- <SplitterComponent :horizontalBar="true" @moveContent="onMoveContent"></SplitterComponent> -->

      <div class="gini-row">
        <div class="gini-col-sm-7">
          <DolphinTab
            v-if="!loading && JSON.stringify(LAY_LOCAL_GRID_3_COL) !== '[]'"
            ref="Dolphintab1"
            id="Dolphintab1"
            defaultSelected="LAY_LOCAL_GRID_3"
            :headings="[
              {
                heading: catalogObj?.LAY_LOCAL_2?.SF_TAB_TITLE3?.DESCRIPTION,
                gridid: 'LAY_LOCAL_GRID_3',
              },
            ]"
            :tabClicked="Tab1Clicked"
          />
          <CustomZessGrid
            GRIDID="LAY_LOCAL_GRID_3"
            ref="LAY_LOCAL_GRID_3"
            :depandentOn="$refs.LAY_LOCAL_GRID_2"
            v-if="!loading && JSON.stringify(LAY_LOCAL_GRID_3_COL) !== '[]'"
            :columns="LAY_LOCAL_GRID_3_COL"
            :data="LAY_LOCAL_GRID_3_DATA"
            height="400px"
            :settings="gridSettings"
            :recordDeselected="recordDeselectedAP"
            :recordSelected="recordSelectedAP"
            :queryCellInfoCustomGrid="queryCellInfoCustomGrid"
            :templateIndex="templateIndex"
            :updateEditData="updateEditDataGrid3"
            :updateInsertData="updateInsertDataGrid3"
            :deletedData="deletedDataGrid3"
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
            :visibleSaveLayout="false"
            :isGridLoading="LAY_LOCAL_GRID_3_loading"
            style="margin-right: 0px !important"
          >
            <template #COL_8="{ column, row, queryCellInfo }">
              <a
                href="#"
                @click="
                  (event) => {
                    event.preventDefault()
                    handleDescription(event, row.COL_8)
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
            <template #COL_15="{ column, row, queryCellInfo }">
              <a
                href="#"
                @click="
                  (event) => {
                    event.preventDefault()
                    handleDescription(event, row.COL_15)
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
        </div>
        <div class="gini-col-sm-5">
          <DolphinTab
            v-if="!loading && JSON.stringify(LAY_LOCAL_GRID_4_COL) !== '[]'"
            ref="Dolphintab2"
            id="Dolphintab2"
            defaultSelected="LAY_LOCAL_GRID_4"
            :headings="[
              {
                heading: catalogObj?.LAY_LOCAL_2?.SF_TAB_TITLE4?.DESCRIPTION,
                gridid: 'LAY_LOCAL_GRID_4',
              },
            ]"
            :tabClicked="Tab1Clicked"
            style="margin-left: 0px"
          />
          <CustomZessGrid
            GRIDID="LAY_LOCAL_GRID_4"
            ref="LAY_LOCAL_GRID_4"
            :depandentOn="$refs.LAY_LOCAL_GRID_1"
            v-if="!loading && JSON.stringify(LAY_LOCAL_GRID_4_COL) !== '[]'"
            :columns="LAY_LOCAL_GRID_4_COL"
            :data="LAY_LOCAL_GRID_4_DATA"
            height="400px"
            :settings="gridSettings"
            :queryCellInfoCustomGrid="queryCellInfoCustomGrid"
            :templateIndex="templateIndex"
            :updateEditData="updateEditDataGrid3"
            :updateInsertData="updateInsertDataGrid3"
            :deletedData="deletedDataGrid3"
            :saveLayoutData="saveLayoutData"
            :columnWidth="columnWidth"
            :toolbarItems="LAY_LOCAL_TOOLBAR_4_toolbarBtns"
            :callListlayout="callListlayout"
            :deleteLayoutList="deleteLayoutList"
            @column-field="handleColumnField"
            :GetRefreshData="GetRefreshData"
            :dropdownLayout="LAY_LOCAL_GRID_4_Layout_List"
            :currentLocale="currentLocale"
            :toolbarClicked="toolbarClickedAP"
            :visibleSaveLayout="false"
            :isGridLoading="LAY_LOCAL_GRID_4_loading"
            style="margin-left: 0px !important"
          >
            <!-- <template
                v-if="getM100Values('MEDIA_ICON').VALUE1 === 'X'"
                #COL_15="{ column, row, queryCellInfo }"
              >
                <a
                  href="#"
                  @click="
                    hasTable1
                      ? handleDescription($event, row.COL_85)
                      : $event.preventDefault()
                  "
                >
                  <center>
                    <i
                      :class="hasTable1 ? 'fas fa-image' : 'fas fa-ban'"
                      :style="{ color: row['COL_85'] ? '#36454F' : '#36454F' }"
                    ></i>
                  </center>
                </a>
              </template> -->

            <template #COL_15="{ column, row, queryCellInfo }">
              <a
                href="#"
                @click="
                  (event) => {
                    event.preventDefault()
                    handleDescription(event, row.COL_15)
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
        </div>
      </div>

      <PopUp
        v-if="contextMenuVisible"
        :visible="contextMenuVisible"
        :position="contextMenuPosition"
        :row="contextMenuRow"
        @copyRow="copyRow"
        @exportToPdf="exportToPdf"
        @exportToExcel="exportToExcel"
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
    </div>
  </div>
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
    async handleWeekSelected(weekData) {
      debugger
      this.weekNumber = weekData.weekNumber
      this.yearNumber = weekData.year
      this.LAY_LOCAL_GRID_1_DATA = []
      let stdRequestBody = getRequestBody(this.TRANCODE, this.PROGRAMID, 'Fetch_LAY_LOCAL_GRID_1')
      stdRequestBody.dataPayload.keyValueParameters.DEPARTMENTID = this.selectedIdentifier
      stdRequestBody.dataPayload.keyValueParameters.WEEKID = String(this.weekNumber)
      stdRequestBody.dataPayload.keyValueParameters.YEAR = String(this.yearNumber)
      stdRequestBody.dataPayload.keyValueParameters.TABLENAME = this.TRANCODE
      stdRequestBody.dataPayload.keyValueParameters.LAYOUTID = 'LAY_LOCAL_GRID_1'

      await ApiService(COCKPIT_API_URL, {
        ...stdRequestBody,
      }).then((response) => {
        if (response.errorHeader.errorType === 'S') {
          this.LAY_LOCAL_GRID_1_DATA = response.results.Table
          // setTimeout(() => {
          //   this.$refs.LAY_LOCAL_GRID_1.setSelectedRecord(0);
          // }, 200);
          const selectedRecord = localStorage.getItem('LAY_LOCAL_GRID_1selected_record')
          if (selectedRecord) {
            setTimeout(() => {
              const parsedRecord = JSON.parse(selectedRecord)
              const element = document.getElementById(parsedRecord.row.id)

              if (element) {
                element.click()
              } else {
              }
            }, 500)
          } else {
            setTimeout(() => {
              this.$refs.LAY_LOCAL_GRID_1?.setSelectedRecord(0)
            }, 200)
          }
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
          let gridData1 = await this.fetchGridBottomData(
            obj.GRIDID,
            this.$refs.LAY_LOCAL_GRID_2.selectedRecords[0].COL_99
          )
          this.LAY_LOCAL_GRID_3_DATA = []
          this.LAY_LOCAL_GRID_3_DATA = gridData1
        }
        if (obj.GRIDID === 'LAY_LOCAL_GRID_4') {
          let gridData1 = await this.fetchGridBottomData(
            obj.GRIDID,
            this.$refs.LAY_LOCAL_GRID_3.selectedRecords[0].COL_99
          )
          this.LAY_LOCAL_GRID_4_DATA = []
          this.LAY_LOCAL_GRID_4_DATA = gridData1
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
        debugger
        if (Array.isArray(obj.depandentOn.data) && obj.depandentOn.data.length > 0) {
          obj.$refs.addDialog.show()
          let stdRequestBodySecondCall = getRequestBody()
          stdRequestBodySecondCall.dataHeader = {
            ...stdRequestBodySecondCall.dataHeader,
            lang: this.LANGUAGE,
          }
          stdRequestBodySecondCall.dataPayload.keyValueParameters.LAYOUTID = 'LAY_LOCAL_GRID_3'
          stdRequestBodySecondCall.dataPayload.keyValueParameters = {
            ...stdRequestBodySecondCall.dataPayload.keyValueParameters,
            OBJECTNAME: 'FETCH_SUBTASK',
            TRANCODE: this.TRANCODE,
            PROGRAMID: this.PROGRAMID,
            FILENAMES: '',
            TASKID: this.$refs.LAY_LOCAL_GRID_2.getSelectedRecords()[0].COL_17,
          }

          await service
            .ApiService(COCKPIT_API_URL, {
              ...stdRequestBodySecondCall,
            })

            .then((response) => {
              if (response.errorHeader.errorType === 'S') {
                refs.COL_4.searchText = ''
                this.LAY_LOCAL_GRID_3_COL.forEach((item) => {
                  if (item.field === 'COL_4') {
                    item.data = response.results?.Table.map((item) => {
                      return { value: item.SUBTASKID, text: item.DESCRIPTION }
                    })
                  }
                })
              } else {
              }
            })
        } else {
        }
      } else if (id.id === 'SF_HDR_ICONEDIT') {
        debugger
        if (obj.getSelectedRecords().length === 1) {
          obj.$refs.editDialog.show()
          let stdRequestBodySecondCall = getRequestBody()
          stdRequestBodySecondCall.dataHeader = {
            ...stdRequestBodySecondCall.dataHeader,
            lang: this.LANGUAGE,
          }
          stdRequestBodySecondCall.dataPayload.keyValueParameters.LAYOUTID = 'LAY_LOCAL_GRID_3'
          stdRequestBodySecondCall.dataPayload.keyValueParameters = {
            ...stdRequestBodySecondCall.dataPayload.keyValueParameters,
            OBJECTNAME: 'FETCH_SUBTASK',
            TRANCODE: this.TRANCODE,
            PROGRAMID: this.PROGRAMID,
            FILENAMES: '',
            TASKID: this.$refs.LAY_LOCAL_GRID_2.getSelectedRecords()[0].COL_17,
          }

          await service
            .ApiService(COCKPIT_API_URL, {
              ...stdRequestBodySecondCall,
            })

            .then((response) => {
              if (response.errorHeader.errorType === 'S') {
                refs.COL_4.searchText = ''
                this.LAY_LOCAL_GRID_3_COL.forEach((item) => {
                  if (item.field === 'COL_4') {
                    item.data = response.results?.Table.map((item) => {
                      return { value: item.SUBTASKID, text: item.DESCRIPTION }
                    })
                  }
                })
              } else {
              }
            })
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
        debugger
        this.handleCancel()
      }
    },

    clearLayout() {
      this.saveLayoutName = ''
      this.$refs.saveLayout.hide()
    },
    async recordSelectedAP(args) {
      debugger
      if (args.id === 'LAY_LOCAL_GRID_1') {
        let gridData = await this.fetchGridBottomData('LAY_LOCAL_GRID_2', args.row.COL_99)
        this.LAY_LOCAL_GRID_2_DATA = []
        this.LAY_LOCAL_GRID_3_DATA = []
        this.LAY_LOCAL_GRID_2_DATA = gridData
        setTimeout(() => {
          this.$refs.LAY_LOCAL_GRID_2.setSelectedRecord(0)
        }, 200)
        let gridData1 = await this.fetchGridBottomData('LAY_LOCAL_GRID_4', args.row.COL_99)
        this.LAY_LOCAL_GRID_4_DATA = []
        this.LAY_LOCAL_GRID_4_DATA = gridData1
        setTimeout(() => {
          this.$refs.LAY_LOCAL_GRID_4.setSelectedRecord(0)
        }, 200)
      } else if (args.id === 'LAY_LOCAL_GRID_2') {
        let gridData = await this.fetchGridBottomData('LAY_LOCAL_GRID_3', args.row.COL_99)
        this.LAY_LOCAL_GRID_3_DATA = []
        this.LAY_LOCAL_GRID_3_DATA = gridData
        setTimeout(() => {
          this.$refs.LAY_LOCAL_GRID_3.setSelectedRecord(0)
        }, 200)
      } else if (args.id === 'LAY_LOCAL_GRID_3') {
      }
    },
    async recordDeselectedAP(args) {
      if (args.id === 'LAY_LOCAL_GRID_1') {
        this.LAY_LOCAL_GRID_2_DATA = []
        this.$refs.LAY_LOCAL_GRID_2.selectedRecords = []
        this.LAY_LOCAL_GRID_3_DATA = []
        this.$refs.LAY_LOCAL_GRID_3.selectedRecords = []
        this.LAY_LOCAL_GRID_4_DATA = []
        this.$refs.LAY_LOCAL_GRID_4.selectedRecords = []
      } else if (args.id === 'LAY_LOCAL_GRID_2') {
        this.LAY_LOCAL_GRID_3_DATA = []
        this.$refs.LAY_LOCAL_GRID_3.selectedRecords = []
      }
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

    async fetchGridBottomData(layoutID, IDENTIFIER, paginationParameters, extraPayload = {}) {
      debugger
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
      debugger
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
    async ddlChange(args) {
      debugger
      this.LAY_LOCAL_GRID_1_DATA = []
      this.selectedIdentifier = args.data.value
      let stdRequestBody = getRequestBody(this.TRANCODE, this.PROGRAMID, 'Fetch_LAY_LOCAL_GRID_1')
      stdRequestBody.dataPayload.keyValueParameters.DEPARTMENTID = args.data.value
      stdRequestBody.dataPayload.keyValueParameters.WEEKID = String(this.weekNumber)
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
      debugger
      this.$refs.LAY_LOCAL_GRID_2.cancelInlineEditing()
    },

    async onInlineEditingEnd(args) {
      debugger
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
    },

    async updateInsertDataGrid3(obj, args, depandentOn) {
      let insert_request = getCUDPayload(obj.data, this.catalog, 'C', obj.id)
      insert_request.dataPayload.keyValueParameters.TRANCODE = this.TRANCODE
      insert_request.dataPayload.keyValueParameters.PROGRAMID = this.PROGRAMID

      insert_request.dataPayload.keyValueParameters.WEEKID = String(this.weekNumber)
      insert_request.dataPayload.keyValueParameters.YEAR = String(this.yearNumber)
      insert_request.dataPayload.keyValueParameters.RISTT301ID =
        this.$refs.LAY_LOCAL_GRID_2.getSelectedRecords()[0].COL_14
      args.addDialog.hide()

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
        let gridData1 = await this.fetchGridBottomData(
          'LAY_LOCAL_GRID_3',
          this.$refs.LAY_LOCAL_GRID_2.selectedRecords[0].COL_99
        )
        this.LAY_LOCAL_GRID_3_DATA = []
        this.LAY_LOCAL_GRID_3_DATA = gridData1
        let gridData2 = await this.fetchGridBottomData(
          'LAY_LOCAL_GRID_2',
          this.$refs.LAY_LOCAL_GRID_1.selectedRecords[0].COL_99
        )
        this.LAY_LOCAL_GRID_2_DATA = []
        this.LAY_LOCAL_GRID_2_DATA = gridData2
        setTimeout(() => {
          this.$refs.LAY_LOCAL_GRID_2.setSelectedRecord(0)
        }, 200)
      })
    },
    async updateEditDataGrid3(obj, args, depandentOn) {
      debugger
      let insert_request = getCUDPayload(obj.data, this.catalog, 'U', obj.id)
      insert_request.dataPayload.keyValueParameters.TRANCODE = this.TRANCODE
      insert_request.dataPayload.keyValueParameters.PROGRAMID = this.PROGRAMID

      insert_request.dataPayload.keyValueParameters.WEEKID = String(this.weekNumber)
      insert_request.dataPayload.keyValueParameters.YEAR = String(this.yearNumber)
      insert_request.dataPayload.keyValueParameters.RISTT301ID =
        this.$refs.LAY_LOCAL_GRID_2.getSelectedRecords()[0].COL_14
      args.editDialog.hide()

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
        if (obj.id === 'LAY_LOCAL_GRID_4') {
          let gridData1 = await this.fetchGridBottomData(
            'LAY_LOCAL_GRID_3',
            this.$refs.LAY_LOCAL_GRID_2.selectedRecords[0].COL_99
          )
          this.LAY_LOCAL_GRID_3_DATA = []
          this.LAY_LOCAL_GRID_3_DATA = gridData1
          let gridData2 = await this.fetchGridBottomData(
            'LAY_LOCAL_GRID_4',
            this.$refs.LAY_LOCAL_GRID_1.selectedRecords[0].COL_99
          )
          this.LAY_LOCAL_GRID_4_DATA = []
          this.LAY_LOCAL_GRID_4_DATA = gridData2
          setTimeout(() => {
            this.$refs.LAY_LOCAL_GRID_4.setSelectedRecord(0)
          }, 200)
        } else {
          let gridData1 = await this.fetchGridBottomData(
            'LAY_LOCAL_GRID_3',
            this.$refs.LAY_LOCAL_GRID_2.selectedRecords[0].COL_99
          )
          this.LAY_LOCAL_GRID_3_DATA = []
          this.LAY_LOCAL_GRID_3_DATA = gridData1
          let gridData2 = await this.fetchGridBottomData(
            'LAY_LOCAL_GRID_2',
            this.$refs.LAY_LOCAL_GRID_1.selectedRecords[0].COL_99
          )
          this.LAY_LOCAL_GRID_2_DATA = []
          this.LAY_LOCAL_GRID_2_DATA = gridData2
          setTimeout(() => {
            this.$refs.LAY_LOCAL_GRID_2.setSelectedRecord(0)
          }, 200)
        }
      })
    },
    async deletedDataGrid3(obj, args, depandentOn) {
      let insert_request = getCUDPayload(obj.data, this.catalog, 'D', obj.id)
      insert_request.dataPayload.keyValueParameters.TRANCODE = this.TRANCODE
      insert_request.dataPayload.keyValueParameters.PROGRAMID = this.PROGRAMID

      insert_request.dataPayload.keyValueParameters.WEEKID = String(this.weekNumber)
      insert_request.dataPayload.keyValueParameters.YEAR = String(this.yearNumber)
      insert_request.dataPayload.keyValueParameters.RISTT301ID =
        this.$refs.LAY_LOCAL_GRID_2.getSelectedRecords()[0].COL_14
      args.deleteDialog.hide()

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
        let gridData1 = await this.fetchGridBottomData(
          'LAY_LOCAL_GRID_3',
          this.$refs.LAY_LOCAL_GRID_2.selectedRecords[0].COL_99
        )
        this.LAY_LOCAL_GRID_3_DATA = []
        this.LAY_LOCAL_GRID_3_DATA = gridData1
        let gridData2 = await this.fetchGridBottomData(
          'LAY_LOCAL_GRID_2',
          this.$refs.LAY_LOCAL_GRID_1.selectedRecords[0].COL_99
        )
        this.LAY_LOCAL_GRID_2_DATA = []
        this.LAY_LOCAL_GRID_2_DATA = gridData2
        setTimeout(() => {
          this.$refs.LAY_LOCAL_GRID_2.setSelectedRecord(0)
        }, 200)
      })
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
      //this.handleWeekSelected();
      //this.LAY_LOCAL_GRID_1_DATA = await this.fetchGridData("LAY_LOCAL_GRID_1");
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

    this.GetLayoutList()
  },
  watch: watcher,
}
</script>
   
  
  <style>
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
  