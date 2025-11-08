<template>
  <div>
    <!-- Show shimmer until header data is loaded -->
    <div v-if="LAY_LOCAL_HEADER_1.length === 0">
      <LCSHIMMER />
    </div>

    <!-- Show main wrapper once header data is available -->
    <div v-else class="nwrapper">
      <!-- ===== Top Frame ===== -->
      <div class="n-top">
        <div class="ntop_frame_left">
          <template v-for="column in LAY_LOCAL_HEADER_1" :key="column.field">
            <div :id="column.field" class="ntop-input">
              <label :for="column.field">{{ column.header }}</label>
              <i
                v-if="column.helpText && column.pattern"
                class="fa-solid fa-circle-info ngini-helptextinfo"
                v-tooltip="column.helpText"
              ></i>

              <InputMaster
                :ref="column.field"
                :type="column.type"
                :inputID="column.field"
                :placeholder="column.pattern ? '' : column.helpText"
                v-model="formData[column.field]"
                @change="(v) => inputChanged(v, column)"
                :primaryColor="primaryColor"
                :secondaryColor="secondaryColor"
                :pattern="column.pattern"
                :searchable="true"
                :options="column.data ? column.data : []"
                :textareaSize="5"
                :maxLen="column.maxLen"
                :minLen="column.minLen"
                :inputWidth="column.inputWidth ? column.inputWidth + 'px' : '150px'"
                :required="column.required"
                :isDisabled="column.readonlyInAdd"
              />
            </div>
          </template>
        </div>

        <div class="ntop_frame_right">
          <template v-for="(btn, index) in orderedButtons1" :key="index">
            <button
              :type="btn.type || 'button'"
              class="ndialog-btn"
              :disabled="btn.disabled"
              :aria-label="btn.header"
              @click="
                () => {
                  btn.click()
                }
              "
            >
              {{ btn.header }}
            </button>
          </template>
        </div>
      </div>

      <!-- ===== Bottom Frame ===== -->
      <div class="n-bottom">
        <!-- If no form data, show message -->
        <div v-if="Object.keys(formData).length === 0" class="n-bottom-empty">
          <i class="fa fa-users icon"></i>
          <h3>Select Months to View Calendar</h3>
          <p>Choose one or more months from the filters above to display the leave calendar</p>
        </div>

        <!-- If form data available, show calendar -->
        <div v-else>
          <LCALENDAR />
        </div>
      </div>
    </div>
  </div>
  <LEAVEINFO v-if="showLeaveinfo" @removeComponent="showLeaveinfo = false" />
</template>



<script>
import { templateFunctionsMerger } from '../../common/templateFunctionsMerger.js' //Merges reusable template functions
import { defineAsyncComponent, toRef } from 'vue' // Vue composition API helper to create reactive references
import { mounted } from '../../common/pageMounted.js' // Lifecycle hook logic for mounted
import { Data } from '../../common/templateData.js' // Shared template data
export default {
  name: 'DynamicHeaderLayout',
  components: {
    LCSHIMMER: defineAsyncComponent(() => import('./components/LCSHIMMER.vue')),
    InputMaster: defineAsyncComponent(() => import('../../2508COMP/INPUTMASTER.vue')),
    LCALENDAR: defineAsyncComponent(() => import('./components/LCALENDAR.vue')),
    LEAVEINFO: defineAsyncComponent(() => import('./components/LEAVEINFO.vue')),
  },
  data() {
    return {
      ...JSON.parse(JSON.stringify(Data)), // Deep clone shared data to avoid mutation
      LAY_LOCAL_HEADER_1: [],
      BUTTON_FIELDS: [],
      formData: {},
      showLeaveinfo: false,
    }
  },
  methods: {
    // Shared helper injection
    ...templateFunctionsMerger,
    async inputChanged(value, column) {
      if (!value) return
      if (column.ddlFlag) {
        let ddlDependedGroup = this.LAY_LOCAL_HEADER_1.filter(
          (col) => col.ddlGroupId == column.ddlGroupId
        ).sort((a, b) => Number(a.ddlSeq) - Number(b.ddlSeq))

        if (column.ddlSeq == ddlDependedGroup.at(-1).ddlSeq) {
          return
        }

        let ddlJson = ddlDependedGroup.reduce((acc, item) => {
          acc[item.A119ID] = this.formData[item.field]
          return acc
        }, {})

        let nextSeq = ddlDependedGroup.find((item) => item.ddlSeq > column.ddlSeq)
        if (nextSeq) {
          nextSeq = nextSeq.ddlSeq
        } else {
          return
        }

        let ddl = await this.fetchDependencyColumnDdl(
          column.layoutId,
          column.layoutId,
          ddlJson,
          column.ddlGroupId,
          nextSeq,
          {}
        )

        ddlDependedGroup.forEach((col) => {
          if (Number(col.ddlSeq) > Number(column.ddlSeq)) {
            col.data = []
            this.formData[col.field] = ''
            if (ddl && ddl[column.layoutId] && ddl[column.layoutId][col.field]) {
              col.data = ddl[column.layoutId][col.field]
            }
          }
        })
      }
    },
    processHeader(headerObj) {
      if (!headerObj || typeof headerObj !== 'object') {
        return { fields: [], buttons: [] }
      }

      const allFields = Object.values(headerObj).map((item) => ({
        width: item.SIZE,
        visible: item.VISIBLE === 'true',
        header: item.DESCRIPTION,
        field: item.CATALOGID,
        type: item.CATALOGINPUTTYPE,
        showInEdit: item.VISIBLEEDIT === 'true',
        showInAdd: item.VISIBLECREATE === 'true',
        readonlyInEdit: item.READONLYEDIT === 'true',
        readonlyInAdd: item.READONLYCREATE === 'true',
        required: item.MANDATORYFLAG === 'X',
        sortSeq: item.SORTSEQ,
        data: this.DDLData.filter(
          (i) => i.LAYOUTID === item.LAYOUTID && i.CATALOGID === item.CATALOGID
        ).map((j) => {
          return { value: j.DDLID, label: j.DESCRIPTION }
        }),
        defaultValue: item.DEFAULTVALUE,
        DATATRANSFERFLAG: item.DATATRANSFERFLAG === 'X',
        JSONDATAFLAG: item.JSONDATAFLAG === 'X',
        A119ID: item?.A119ID,
        maxLen: item.INPUTMAXLENGTH,
        minLen: item.INPUTMINLENGTH,
        pattern: item.INPUTPATTERN,
        inputWidth: item.INPUTSIZE,
        helpText: item.HELPTEXT,
        ddlFlag: item.DDLFLAG === 'X',
        ddlGroupId: item.DDLGROUPID,
        ddlSeq: item.DDLSEQ,
        layoutId: item.LAYOUTID,
      }))

      return {
        fields: allFields.filter((item) => !item.field?.startsWith('BTN_')),
        buttons: allFields.filter((item) => item.field?.startsWith('BTN_')),
      }
    },

    createHeader() {
      const { fields, buttons } = this.processHeader(this.catalogObj?.LAY_LOCAL_HEADER_1)
      this.LAY_LOCAL_HEADER_1 = fields
      this.BUTTON_FIELDS = buttons

      this.BUTTON_FIELDS.forEach((b) => {
        b.click = () => {
          this[b.A119ID](b)
        }
      })
    },

    sortButtons(buttons) {
      const list = [...(buttons || [])]
      const withSeq = list.filter((b) => b.sortSeq)
      const withoutSeq = list.filter((b) => !b.sortSeq)

      if (withSeq.length === 0) return list

      return [...withSeq.sort((a, b) => parseInt(a.sortSeq) - parseInt(b.sortSeq)), ...withoutSeq]
    },

    mountedExtended() {
      this.createHeader()
    },
    ADD() {
      this.showLeaveinfo = true
    },
  },
  computed: {
    orderedButtons1() {
      return this.sortButtons(this.BUTTON_FIELDS)
    },
  },
  provide() {
    // Provide reactive references to child components
    return {
      catalog: toRef(this, 'catalog'),
      currentLocale: toRef(this, 'currentLocale'),
      catalogObj: toRef(this, 'catalogObj'),
      DDLData: toRef(this, 'DDLData'),
      TRANCODE: toRef(this, 'TRANCODE'),
      PROGRAMID: toRef(this, 'PROGRAMID'),
      pageGridSettings: toRef(this, 'pageGridSettings'),
    }
  },

  inject: ['mainToast'], // Inject global toast notification handler

  ...mounted, // Include mounted lifecycle logic
}
</script>

<style scoped>
.nwrapper {
  height: 98%;
}
.n-top {
  display: flex;
  align-items: center;
  gap: 10px;
  background-color: var(--hf-bg);
  border-radius: 5px;
  padding: 10px;
  margin: 5px;
  box-shadow: var(--active-shadow);
}
.n-bottom {
  margin-top: 30px;
}
.n-bottom-empty {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 10px;
  padding: 50px;
  background-color: var(--hf-bg);
  border-radius: 5px;
  margin: 5px;
  box-shadow: var(--active-shadow);
}
.ntop_frame {
  display: flex;
  align-items: center;
  gap: 10px;
}
.ntop_frame_left {
  width: 70%;
  display: flex;
  padding: 5px;
  gap: 10px;
  flex-wrap: wrap;
  align-items: flex-start;
}

.ntop_frame_right {
  flex: 1;
  padding: 5px;
  gap: 10px;
  display: flex;
  align-items: center;
  flex-wrap: wrap;
}
.ndialog-btn {
  padding: 6px 16px;
  border-radius: 8px;
  border: none;
  cursor: pointer;
  font-size: 10px;
  transition: background 0.2s ease;
  background: #2563eb;
  color: white;
}
.ndialog-btn:hover {
  background: #1d4ed8;
}
label {
  color: var(--text-color);
  white-space: nowrap;
  font-size: 10px;
}
.icon {
  color: var(--text-color);
  font-size: 25px;
}
.n-bottom h3 {
  color: var(--text-color);
  font-size: 15px;
}
.n-bottom p {
  color: var(--text-color);
  font-size: 10px;
  opacity: 0.8;
}
</style>
