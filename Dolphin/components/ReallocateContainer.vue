<template>
  <div class="gini-container">
    <h4>{{ catalogObj?.LAY_GLOBAL_2?.LBL_CURRENT_ALLOCATION?.DESCRIPTION }}</h4>
    <div class="gini-row">
      <CustomZessGrid
        :key="LAY_LOCAL_GRID_1_DATA"
        v-if="JSON.stringify(LAY_LOCAL_GRID_1_COL) !== '[]'"
        width="100%"
        height="160px"
        GRIDID="LAY_LOCAL_GRID_1"
        ref="LAY_LOCAL_GRID_1"
        :columns="LAY_LOCAL_GRID_1_COL"
        :data="LAY_LOCAL_GRID_1_DATA"
        :currentLocale="currentLocale"
        :updateEditData="() => {}"
        :updateInsertData="() => {}"
        :toolbarClicked="toolbarClicked"
        :showSaveLayoutList="false"
        :visibleSaveLayout="false"
        :settings="gridSettings"
        :queryCellInfoCustomGrid="queryCellInfo"
      />
    </div>
    <h4>{{ catalogObj?.LAY_GLOBAL_2?.LBL_REALLOCATE_DESC?.DESCRIPTION }}</h4>
    <div class="gini-row">
      <CustomZessGrid
        :key="LAY_LOCAL_GRID_2_DATA"
        v-if="JSON.stringify(LAY_LOCAL_GRID_2_COL) !== '[]'"
        width="100%"
        height="160px"
        GRIDID="LAY_LOCAL_GRID_2"
        ref="LAY_LOCAL_GRID_2"
        :columns="LAY_LOCAL_GRID_2_COL"
        :data="LAY_LOCAL_GRID_2_DATA"
        :toolbarItems="LAY_LOCAL_TOOLBAR_2_toolbarBtns"
        :currentLocale="currentLocale"
        :updateEditData="() => {}"
        :updateInsertData="() => {}"
        :toolbarClicked="toolbarClicked"
        :showSaveLayoutList="false"
        :visibleSaveLayout="false"
        :settings="gridSettings"
        :queryCellInfoCustomGrid="queryCellInfo"
      />
    </div>
  </div>

  <ZessDialogComponent
    ref="reallocateAdd"
    width="350px"
    :closeOnBackdropClick="false"
    :dragable="false"
    :buttons="reallocateAddButtons"
    :title="'Reallocate To'"
    :showCloseButton="true"
  >
    <template #body>
      <label for="">{{ catalogObj.LAY_LOCAL_GRID_4.COL_9.DESCRIPTION }}</label>
      <!-- <ZessDropdownComponent
        :dataSource="getDdl('COL_4')"
        :id="catalogObj.LAY_LOCAL_GRID_4.COL_4.A119ID"
        @onChange="addInputFormChange"
        :required="true"
        :requiredMsg="currentLocale?.mandatoryFieldMsg"
      /> -->
      <!-- topGridSelectedAllocation -->
      <ZessInputComponent
        :ref="catalogObj.LAY_LOCAL_GRID_4.COL_9.CATALOGID"
        :id="catalogObj.LAY_LOCAL_GRID_4.COL_9.CATALOGID"
        @onChange="addInputFormChange"
        :requiredMsg="currentLocale?.mandatoryFieldMsg"
        :value="topGridSelectedAllocation?.COL_4"
        :isDisabled="true"
        :required="true"
      />
      <label for="">{{ catalogObj.LAY_LOCAL_GRID_4.COL_6.DESCRIPTION }}</label>
      <ZessDropdownComponent
        :ref="catalogObj.LAY_LOCAL_GRID_4.COL_6.CATALOGID"
        :dataSource="getDdl('COL_1')"
        :searchable="true"
        :id="catalogObj.LAY_LOCAL_GRID_4.COL_6.CATALOGID"
        @onChange="addInputFormChange"
        :required="true"
        :requiredMsg="currentLocale?.mandatoryFieldMsg"
      />
      <label for="">{{ catalogObj.LAY_LOCAL_GRID_4.COL_7.DESCRIPTION }}</label>
      <ZessDropdownComponent
        :ref="catalogObj.LAY_LOCAL_GRID_4.COL_7.CATALOGID"
        :dataSource="getDdl('COL_2')"
        :searchable="true"
        :id="catalogObj.LAY_LOCAL_GRID_4.COL_7.CATALOGID"
        @onChange="addInputFormChange"
        :required="true"
        :requiredMsg="currentLocale?.mandatoryFieldMsg"
      />
      <label for="">{{ catalogObj.LAY_LOCAL_GRID_4.COL_8.DESCRIPTION }}</label>
      <ZessDropdownComponent
        :ref="catalogObj.LAY_LOCAL_GRID_4.COL_8.CATALOGID"
        :key="taskList"
        :dataSource="taskList"
        :id="catalogObj.LAY_LOCAL_GRID_4.COL_8.CATALOGID"
        @onChange="addInputFormChange"
        :required="true"
        :requiredMsg="currentLocale?.mandatoryFieldMsg"
        :searchable="true"
      />
      <label for="">{{ catalogObj.LAY_LOCAL_GRID_4.COL_10.DESCRIPTION }}</label>
      <!-- <ZessInputComponent
        :id="catalogObj.LAY_LOCAL_GRID_4.COL_10.A119ID"
        @onChange="addInputFormChange"
        :requiredMsg="currentLocale?.mandatoryFieldMsg"
        :type="'number'"
      /> -->
      <ZessDropdownComponent
        :ref="catalogObj.LAY_LOCAL_GRID_4.COL_10.CATALOGID"
        :key="hrsList"
        :dataSource="hrsList"
        :id="catalogObj.LAY_LOCAL_GRID_4.COL_10.CATALOGID"
        @onChange="addInputFormChange"
        :required="true"
        :requiredMsg="currentLocale?.mandatoryFieldMsg"
      />
    </template>
  </ZessDialogComponent>

  <CustomPopup
    ref="customPop"
    :visible="false"
    :header="'No project selected for reallocation'"
    @close="closeEditMsgModal"
    :currentLocale="currentLocale"
    :buttons="customPopBtns"
  >
  </CustomPopup>
</template>

<script>
import CustomZessGrid from '../../components/CustomZessGrid.vue'
import ZessDialogComponent from '../../components/ZessDialogComponent/index.vue'
import ZessDropdownComponent from '../../components/ZessDropdownComponent/index.vue'
import ZessInputComponent from '../../components/ZessInputComponent/index.vue'
import CustomPopup from '../../components/CustomPopup.vue'

import { getRequestBody } from '../../common/commonFunctions.js'
import { ApiService } from '../../Service/functional.js'

export default {
  name: 'ReallocateContainer',
  components: {
    CustomZessGrid,
    ZessDialogComponent,
    ZessDropdownComponent,
    ZessInputComponent,
    CustomPopup,
  },
  props: {
    gid1Column: {
      type: Array,
      default: [],
    },
    gid1Data: {
      type: Array,
      default: [],
    },
    gird2Column: {
      type: Array,
      default: [],
    },
    catalogObj: {
      type: Object,
      default: {},
    },
    currentLocale: {
      type: Object,
      default: {},
    },
    toast: {
      type: Object,
      default: {},
    },
    DDL: {
      type: Array,
      default: [],
    },
    queryCellInfo: {
      type: Function,
      default: () => {},
    },
  },
  data() {
    return {
      LAY_LOCAL_GRID_1_COL: [],
      LAY_LOCAL_GRID_1_DATA: [],
      LAY_LOCAL_GRID_2_COL: [],
      LAY_LOCAL_GRID_2_DATA: [],

      reallocateData: {},

      TRANCODE: '',
      PROGRAMID: '',
      gridSettings: {
        currentPage: 1,
        pageSize: 50,
        pageSizes: [50, 100, 150, 200, 250, 300, 'All'],
        groupSize: 3,
      },
      LAY_LOCAL_TOOLBAR_2_toolbarBtns: [
        {
          text: 'Edit',
          btnClass: 'btn btn-secondary me-2',
          iconClass: 'fa-solid fa-pen',
          clickFunction: 'toolbarClick',
          id: 'SF_HDR_ICONEDIT',
          tooltip: 'Edit',
          sortSeq: '86',
          disable: false,
          type: 'BUTTON',
        },
        {
          text: 'Delete',
          btnClass: 'btn btn-secondary me-2',
          iconClass: 'fa-solid fa-trash',
          clickFunction: 'toolbarClick',
          id: 'SF_HDR_ICONDELETE',
          tooltip: 'Delete',
          sortSeq: '85',
          disable: false,
          type: 'BUTTON',
        },
        {
          text: 'Add',
          btnClass: 'btn btn-secondary me-2',
          iconClass: 'fa-solid fa-plus',
          clickFunction: 'toolbarClick',
          id: 'SF_HDR_ICONADD',
          tooltip: 'Add',
          sortSeq: '84',
          disable: false,
          type: 'BUTTON',
        },
      ],
      reallocateAddButtons: [
        {
          text: this.currentLocale?.okBtn,
          onclick: this.reallocate,
          value: '',
          isPrimary: true,
        },
        {
          text: this.currentLocale?.cancelBtn,
          onclick: (e) => {
            this.$refs.reallocateAdd.hide()
          },
          value: '',
        },
      ],

      customPopBtns: [
        {
          text: this.currentLocale?.okBtn,
          onclick: (e) => {
            this.$refs.customPop.hide()
          },
          value: 'ok',
          isPrimary: true,
        },
      ],

      taskList: [],
      hrsList: [],
      inputFormData: {},
      inputFormText: {},
      dayAndColMapping: {},
      topGridSelectedAllocation: {},
    }
  },
  mounted() {
    this.TRANCODE = this.$route.query.Tcode || this.$route.query.tcode
    this.PROGRAMID = this.$route.query.programID

    this.LAY_LOCAL_GRID_1_COL = this.gid1Column
    this.LAY_LOCAL_GRID_1_DATA = this.gid1Data
    this.LAY_LOCAL_GRID_2_COL = this.gird2Column
  },
  methods: {
    toolbarClicked(id, row, obj, gridId) {
      if (id.id === 'SF_HDR_ICONADD') {
        debugger
        if (this.$refs.LAY_LOCAL_GRID_1.getSelectedRecords().length === 1) {
          this.topGridSelectedAllocation = JSON.parse(
            JSON.stringify(this.$refs.LAY_LOCAL_GRID_1.getSelectedRecords()[0])
          )
          this.hrsList = []
          for (let i = 1; i <= parseInt(this.topGridSelectedAllocation.COL_5); i++) {
            this.hrsList.push({
              value: i,
              text: i,
            })
          }

          this.$refs.reallocateAdd.show()
        } else if (this.$refs.LAY_LOCAL_GRID_1.getSelectedRecords().length > 1) {
          obj.$refs.selectOnlyOneRecord.show()
        } else {
          this.$refs.customPop.show()
        }
      } else if (id.id === 'SF_HDR_ICONDELETE') {
        if (obj.getSelectedRecords().length === 1) {
          this.deleteBottomGrindRecord(row)
        } else if (obj.getSelectedRecords().length > 1) {
          obj.$refs.selectOnlyOneRecord.show()
        } else {
          obj.$refs.deleteMsg.show()
        }
      }
    },
    getDdl(catalog) {
      return this.DDL.filter(
        (item) => item.LAYOUTID === 'LAY_LOCAL_GRID_4' && item.CATALOGID === catalog
      ).map((item) => {
        return { value: item.DDLID, text: item.DESCRIPTION }
      })
    },
    addInputFormChange(e) {
      debugger
      let value = ''
      let text = ''
      if (e.type === 'DROPDOWN') {
        value = e.data.value
        text = e.data.text
      } else {
        value = e.data
        text = e.data
      }
      if (e) {
        this.inputFormData = { ...this.inputFormData, [e.id]: value }
        this.inputFormText = { ...this.inputFormText, [e.id]: text }
      }
      debugger
      if (e.id === 'COL_7') {
        this.fetchTaskList(value)
      }
    },
    async fetchTaskList(value) {
      let stdRequestBody = getRequestBody(this.TRANCODE, this.PROGRAMID, 'FETCH_TASK')
      stdRequestBody.dataPayload.keyValueParameters = {
        ...stdRequestBody.dataPayload.keyValueParameters,
        ACTIVITYID: value,
      }
      await ApiService(COCKPIT_API_URL, {
        ...stdRequestBody,
      }).then((response) => {
        if (response.errorHeader.errorType === 'S') {
          this.taskList = response.results.Table.map((item) => {
            return {
              value: item.TASKID,
              text: item.DESCRIPTION,
            }
          })
        }
      })
    },
    reallocate() {
      debugger
      let validateRes = true
      Object.keys(this.$refs).forEach((item) => {
        if (typeof this.$refs[item]?.validate == 'function') {
          let isValid = this.$refs[item]?.validate()?.isValid
          validateRes = validateRes && isValid
        }
      })
      if (!validateRes) return
      debugger
      let girdData = this.LAY_LOCAL_GRID_1_DATA.map((item) => {
        if (
          item.COL_1 === this.topGridSelectedAllocation.COL_1 &&
          item.COL_2 === this.topGridSelectedAllocation.COL_2 &&
          item.COL_3 === this.topGridSelectedAllocation.COL_3 &&
          item.COL_4 === this.topGridSelectedAllocation.COL_4
        ) {
          return {
            ...item,
            COL_5: this.topGridSelectedAllocation.COL_5 - this.inputFormData.COL_10,
          }
        } else {
          return item
        }
      })
      this.LAY_LOCAL_GRID_1_DATA = girdData

      let keyMaker = JSON.parse(JSON.stringify(this.topGridSelectedAllocation))
      let keyMaker2 = JSON.parse(JSON.stringify(this.inputFormText))
      delete keyMaker.COL_5
      delete keyMaker.id
      delete keyMaker.selected
      delete keyMaker2.COL_10

      let recordKey = this.simpleHash({ ...keyMaker, ...keyMaker2 })

      if (this.reallocateData[recordKey]) {
        this.reallocateData[recordKey].COL_5 =
          this.reallocateData[recordKey].COL_5 + this.inputFormData.COL_10

        this.reallocateData[recordKey].COL_10 =
          this.reallocateData[recordKey].COL_10 + this.inputFormData.COL_10

        let grid2Data = this.LAY_LOCAL_GRID_2_DATA.map((item) => {
          if (
            item.COL_1 === this.topGridSelectedAllocation.COL_1 &&
            item.COL_2 === this.topGridSelectedAllocation.COL_2 &&
            item.COL_3 === this.topGridSelectedAllocation.COL_3 &&
            item.COL_4 === this.topGridSelectedAllocation.COL_4 &&
            item.COL_6 === this.inputFormText.COL_6 &&
            item.COL_7 === this.inputFormText.COL_7 &&
            item.COL_8 === this.inputFormText.COL_8 &&
            item.COL_9 === this.inputFormText.COL_9
          ) {
            item.COL_5 = item.COL_5 + this.inputFormData.COL_10
            item.COL_10 = item.COL_10 + this.inputFormData.COL_10
          }
          return item
        })

        this.LAY_LOCAL_GRID_2_DATA = grid2Data
      } else {
        this.topGridSelectedAllocation.COL_5 = this.inputFormData.COL_10

        let adder = JSON.parse(JSON.stringify(this.topGridSelectedAllocation))
        delete adder.id
        delete adder.selected

        this.reallocateData[recordKey] = {
          ...adder,
          ...this.inputFormData,
        }

        this.LAY_LOCAL_GRID_2_DATA = [
          ...this.LAY_LOCAL_GRID_2_DATA,
          { ...adder, ...this.inputFormText },
        ]
      }

      this.$refs.reallocateAdd.hide()
    },
    simpleHash(s) {
      return Object.values(s)
        .map((v) => v.toString().replace(/\s+/g, '')) // removes all spaces
        .join('-')
    },
    deleteBottomGrindRecord(row) {
      debugger
      let currectHour = row[0].COL_10
      let girdData = this.LAY_LOCAL_GRID_1_DATA.map((item) => {
        debugger
        if (
          item.COL_1 === row[0].COL_1 &&
          item.COL_2 === row[0].COL_2 &&
          item.COL_3 === row[0].COL_3 &&
          item.COL_4 === row[0].COL_4
        ) {
          return {
            ...item,
            COL_5: item.COL_5 + currectHour,
          }
        } else {
          return item
        }
      })
      this.LAY_LOCAL_GRID_1_DATA = girdData
      delete row[0].id
      delete row[0].selected
      let grid2Data = this.LAY_LOCAL_GRID_2_DATA.filter((item) => {
        delete item.id
        delete item.selected
        return !this.areObjectsEqual(item, row[0])
      })

      let keyMaker = JSON.parse(JSON.stringify(row[0]))
      delete keyMaker.COL_5
      delete keyMaker.id
      delete keyMaker.selected
      delete keyMaker.COL_10

      let recordKey = this.simpleHash({ ...keyMaker })

      delete this.reallocateData[recordKey]

      this.LAY_LOCAL_GRID_2_DATA = []
      this.LAY_LOCAL_GRID_2_DATA = grid2Data
    },
    areObjectsEqual(obj1, obj2) {
      debugger
      const keys1 = Object.keys(obj1)
      const keys2 = Object.keys(obj2)

      if (keys1.length !== keys2.length) return false

      for (let key of keys1) {
        if (obj1[key] !== obj2[key]) return false
      }

      return true
    },
  },
}
</script>

<style>
</style>