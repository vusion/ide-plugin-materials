<template>
  <div ref="rootRef" v-bind="attrs" :class="$style.root">
    <div :class="$style.container" v-if="exportedRecords.length">
      <div :class="$style.header">
        <el-button type="primary" @click="handleExport">导出应用</el-button>
      </div>
      <el-table
        :data="exportedRecords"
        key="exportedRecordsTable"
        :loading="listLoading"
        :class="$style.exportedRecordsTable"
        :height="360"
        @sort-change="onSortChange"
      >
        <el-table-column
          prop="ideVersion"
          label="IDE版本"
          width="80"
          show-overflow-tooltip
        >
          <template #default="scope">
            <template v-if="scope.$index === -1" />
            <span v-else>{{ scope.row.ideVersion || "-" }}</span>
          </template>
        </el-table-column>
        <el-table-column
          prop="branchName"
          label="所属分支"
          width="80"
          show-overflow-tooltip
        >
          <template #default="scope">
            <template v-if="scope.$index === -1" />
            <span v-else>{{ scope.row.branchName || "-" }}</span>
          </template>
        </el-table-column>
        <el-table-column
          prop="typeLabel"
          label="导出类型"
          width="100"
          show-overflow-tooltip
        >
          <template #default="{ row: item, $index }">
            <template v-if="$index === -1" />
            <template v-else>
              {{ item.typeLabel }}
              <el-tooltip
                trigger="hover"
                placement="top"
                :show-after="500"
                v-if="item.subTypeLabel"
              >
                <s-others-icon name="info" :class="$style.iconInfo">
                </s-others-icon>
                <template #content>
                  <slot name="tooltip">{{ item.subTypeLabel }}</slot>
                </template>
              </el-tooltip>
            </template>
          </template>
        </el-table-column>
        <el-table-column
          prop="status"
          label="导出状态"
          width="100"
          show-overflow-tooltip
        >
          <template #default="{ row: item, $index }">
            <template v-if="$index === -1" />
            <template v-else>
              <div
                v-if="item.message === '导出中'"
                :class="$style.loading"
              ></div>
              <s-others-icon
                v-if="['上传失败', '导出失败'].includes(item.message)"
                name="fail"
                :class="$style.statusicon"
              ></s-others-icon>
              <s-others-icon
                v-if="item.message === '已上传'"
                name="success"
                :class="$style.statusicon"
              ></s-others-icon>
              <s-others-icon
                v-if="item.message === '已导出'"
                name="primary"
                :class="$style.statusicon"
              ></s-others-icon>
              {{ item.message }}
            </template>
          </template>
        </el-table-column>
        <el-table-column
          prop="createdBy"
          label="导出人"
          width="100"
          show-overflow-tooltip
        >
          <template #default="scope">
            <template v-if="scope.$index === -1" />
            <span v-else>{{ scope.row.createdBy || "-" }}</span>
          </template>
        </el-table-column>
        <el-table-column
          prop="createdTime"
          sortable="custom"
          label="导出时间"
          width="160"
          show-overflow-tooltip
        >
          <template #default="scope">
            <template v-if="scope.$index === -1" />
            <span v-else>{{ scope.row.createdTime || "-" }}</span>
          </template>
        </el-table-column>
        <el-table-column
          prop="version"
          label="版本"
          width="100"
          show-overflow-tooltip
        >
          <template #default="scope">
            <template v-if="scope.$index === -1" />
            <span v-else>{{ getRowVersion(scope.row) }}</span>
          </template>
        </el-table-column>
        <el-table-column label="操作">
          <template #default="scope">
            <template v-if="scope.$index === -1" />
            <div v-else>
              <span
                v-if="isMatchedPushStatus(scope.row)"
                style="margin-right: 10px"
                >{{
                  getPushStatusLabel(getPushStatusForRow(scope.row)?.status)
                }}</span
              >
              <el-link
                v-if="canShowSyncMirror(scope.row, scope.$index)"
                @click="syncMirror(scope.row)"
                style="margin-right: 10px"
                >同步镜像</el-link
              >
              <el-link
                v-if="scope.row.message === '已导出' && needDownload(scope.row)"
                @click="download(scope.row)"
                style="margin-right: 10px"
                >下载</el-link
              >
              <el-popover
                v-if="
                  scope.row.message === '已导出' && !needDownload(scope.row)
                "
                placement="bottom"
                :width="60"
                trigger="click"
              >
                <div
                  style="
                    display: flex;
                    align-items: center;
                    justify-content: space-between;
                    padding: 12px;
                  "
                >
                  <el-button link @click="goGitRepo(scope.row, 'frontend')"
                    >前端源码</el-button
                  >
                  <el-button link @click="goGitRepo(scope.row, 'backend')"
                    >后端源码</el-button
                  >
                </div>
                <template #reference>
                  <el-link
                    @click="0 && download(scope.row)"
                    style="margin-right: 10px"
                    >下载</el-link
                  >
                </template>
              </el-popover>
              <el-link
                v-if="scope.row.message === '已上传'"
                @click="viewOutput(scope.row)"
                style="margin-right: 10px"
                >查看</el-link
              >
              <el-link @click="viewLog(scope.row)" style="margin-right: 10px"
                >日志</el-link
              >
              <el-link
                @click="remove(scope.row)"
                :disabled="scope.row.message === '导出中'"
                style="margin-right: 10px"
                >删除</el-link
              >
            </div>
          </template>
        </el-table-column>
      </el-table>
      <el-pagination
        v-bind="tableProps.pagination"
        :current-page="tableProps.pageNo"
        :total="tableProps.count"
        :page-size="tableProps.pageSize"
        @current-change="changePage"
        class="s-table-pagination"
      ></el-pagination>
    </div>
    <div v-else :class="$style.emptyContent">
      <div :class="$style.emptyInner">
        <p>没有导出应用记录</p>
        <el-button style="width: 100%" type="primary" @click="handleExport"
          >导出应用</el-button
        >
      </div>
    </div>
    <!-- 同步镜像 · 选择 Harbor 项目 -->
    <el-dialog
      v-model="harborDialogVisible"
      title="同步镜像 · 选择 Harbor 项目"
      width="820px"
      append-to-body
      destroy-on-close
      @closed="onHarborDialogClosed"
    >
      <el-alert
        type="info"
        :closable="false"
        show-icon
        :class="$style.harborTip"
        title="请选择镜像要推送到的目标 Harbor 项目。选定后将以该项目的仓库地址与凭据推送本次导出镜像，推送受理后可在列表中轮询同步状态。"
      />
      <el-table
        :data="harborList"
        v-loading="harborListLoading"
        highlight-current-row
        height="360"
        :class="$style.harborTable"
        @current-change="onHarborRowSelect"
        @row-click="onHarborRowSelect"
      >
        <el-table-column width="48" align="center">
          <template #default="{ row }">
            <el-radio
              :class="$style.harborRadio"
              v-model="selectedHarborKey"
              :label="getHarborRowKey(row)"
              @change="onHarborRowSelect(row)"
            />
          </template>
        </el-table-column>
        <el-table-column
          prop="harborProjectName"
          label="Harbor 项目名"
          min-width="160"
          show-overflow-tooltip
        />
        <el-table-column
          prop="registryAddr"
          label="仓库服务地址"
          min-width="220"
          show-overflow-tooltip
        />
        <el-table-column
          prop="harborUsername"
          label="登录用户"
          width="140"
          show-overflow-tooltip
        />
      </el-table>
      <template #footer>
        <div :class="$style.harborFooter">
          <div :class="$style.harborPagination">
            <span :class="$style.harborRange">{{ harborRangeText }}</span>
            <el-pagination
              layout="prev, pager, next"
              :current-page="harborPage"
              :page-size="harborPageSize"
              :total="harborTotal"
              @current-change="onHarborPageChange"
            />
          </div>
          <div :class="$style.harborActions">
            <span :class="$style.harborSelectHint">{{
              selectedHarbor
                ? `已选择：${selectedHarbor.harborProjectName}`
                : "未选择项目"
            }}</span>
            <el-button
              type="primary"
              :loading="syncMirrorLoading"
              :disabled="!selectedHarbor"
              @click="confirmSyncMirror"
            >
              确认推送
            </el-button>
          </div>
        </div>
      </template>
    </el-dialog>
    <!-- 导出源码 -->
    <skeleton-render
      name="views/head/export-source-code/index"
      ref="exportSourceCodeRef"
    />
    <!-- 查看日志 -->
    <skeleton-render
      name="views/head/export-log-modal/index"
      ref="exportLogModal"
      @close="handleReloadList"
    />
  </div>
</template>

<script setup>
import {
  computed,
  inject,
  nextTick,
  onMounted,
  onUnmounted,
  ref,
  useAttrs,
  watch,
} from "vue";
import { ElMessage } from "element-plus";

const attrs = useAttrs();
const rootRef = ref(null);
/** 外层「导出应用」弹窗默认偏窄，加宽后容纳新增「版本」列 */
const EXPORT_DIALOG_WIDTH = "1080px";
let previousExportDialogWidth = "";

const {
  /**
   * 导出记录列表
   *
   * @type {Vue.ref<Array>}
   */
  exportedRecords,
  /**
   * 列表加载中状态
   *
   * @type {Vue.ref<boolean>}
   */
  listLoading,
  /**
   * 分页及表格属性
   *
   * @type {Vue.ref<object>}
   */
  tableProps,
  /**
   * 导出源码 skeleton 实例
   *
   * @type {Vue.ref<any>}
   */
  exportSourceCodeRef,
  /**
   * 日志弹窗实例 (skeleton-render 通过 instanceRef 获取内部逻辑组件实例)
   *
   * @type {Vue.ref<any>}
   */
  exportLogModal,
  /**
   * 切换页码
   *
   * @function
   */
  changePage,
  /**
   * 排序变更
   *
   * @function
   */
  onSortChange,
  /**
   * 导出应用操作
   *
   * @function
   */
  handleExport,
  /**
   * 重新加载列表
   *
   * @function
   */
  handleReloadList,
  /**
   * 查看上传结果
   *
   * @function
   */
  viewOutput,
  /**
   * 查看日志
   *
   * @function
   */
  viewLog,
  /**
   * 删除记录
   *
   * @function
   */
  remove,
  /**
   * 判断是否需要下载
   *
   * @function
   */
  needDownload,
  /**
   * 下载导出结果
   *
   * @function
   */
  download,
  /**
   * 跳转到 Git 仓库
   *
   * @function
   */
  goGitRepo,
} = inject("$context");

// const PUSH_API_BASE = "http://htyw.lcap.liuy121-lowcode.com";
// const PUSH_API_BASE = "https://htyw.lcap.boe401-lowcode.com";
// const PUSH_API_BASE = "http://defaulttenant.lcap.boe401-lowcode.com/";
const PUSH_API_BASE = "https://htyw.onealum.com";
const PUSH_STATUS_API = `${PUSH_API_BASE}/api/v1/push/status`;
const PUSH_HARBOR_API = `${PUSH_API_BASE}/api/v1/push/harbor`;
const HARBOR_LIST_API = `${PUSH_API_BASE}/api/v1/harbor/list`;
const AUTH_CHECK_LOGIN_API = `/api/v1/auth/check/login`;
const PUSH_STATUS_POLL_INTERVAL = 3000;
const PUSH_PENDING_STATUS = "PENDING";
const HARBOR_DEFAULT_PAGE_SIZE = 10;
const PUSH_STATUS_LABEL_MAP = {
  PENDING: "同步中",
  RUNNING: "同步中",
  SUCCESS: "同步成功",
  SUCCESSFUL: "同步成功",
  FAILED: "同步失败",
  FAILURE: "同步失败",
  ERROR: "同步失败",
};

const appId = window.$data?.app?.id || "";
/** @type {Vue.ref<Record<string, {appId:string,jobId:string,name:string,status:string,version?:string,exportTime:string}>>} */
const pushStatusMap = ref({});
const syncMirrorLoading = ref(false);
let pushStatusPollTimer = null;

/** 待推送的导出记录 jobId */
const pendingSyncJobId = ref("");
const harborDialogVisible = ref(false);
const harborListLoading = ref(false);
const harborList = ref([]);
const harborTotal = ref(0);
const harborPage = ref(1);
const harborPageSize = ref(HARBOR_DEFAULT_PAGE_SIZE);
/** @type {Vue.ref<object|null>} */
const selectedHarbor = ref(null);
const selectedHarborKey = ref("");
const cachedUserName = ref("");

const harborRangeText = computed(() => {
  const total = harborTotal.value;
  if (!total) {
    return "第 0-0 条 / 共 0 条";
  }
  const start = (harborPage.value - 1) * harborPageSize.value + 1;
  const end = Math.min(harborPage.value * harborPageSize.value, total);
  return `第 ${start}-${end} 条 / 共 ${total} 条`;
});

const getRowJobId = (row) => row?.jobId || row?.id || "";

/** 当前分页列表的 jobIds */
const getCurrentPageJobIds = () => {
  return (exportedRecords.value || []).map(getRowJobId).filter(Boolean);
};

const getHarborRowKey = (row) => {
  if (!row) {
    return "";
  }
  return [
    row.harborProjectName || "",
    row.registryAddr || "",
    row.harborUsername || "",
  ].join("|");
};

const getPushStatusLabel = (status) => {
  if (!status) {
    return "-";
  }
  return PUSH_STATUS_LABEL_MAP[status] || status;
};

const getPushStatusForRow = (row) => {
  const jobId = getRowJobId(row);
  return jobId ? pushStatusMap.value[jobId] || null : null;
};

/** 推送状态接口未返回 version 时展示 - */
const getRowVersion = (row) => {
  const version = getPushStatusForRow(row)?.version;
  return version || "-";
};

/** status.jobId 与列表行 jobId 一致时，展示当前推送状态 */
const isMatchedPushStatus = (row) => Boolean(getPushStatusForRow(row));

const isSyncingStatus = (status) => {
  return status === PUSH_PENDING_STATUS || status === "RUNNING";
};

const isFailedStatus = (status) => {
  return ["FAILED", "FAILURE", "ERROR"].includes(status);
};

const hasSyncingStatus = (statusList) => {
  return (statusList || []).some((item) => isSyncingStatus(item?.status));
};

/**
 * 仅第一行展示「同步镜像」；
 * - 无推送状态：可首次同步
 * - 同步中 / 同步成功：不展示
 * - 同步失败：可再次点击同步
 */
const canShowSyncMirror = (row, index) => {
  if (index !== 0) {
    return false;
  }
  const status = getPushStatusForRow(row)?.status;
  if (!status) {
    return true;
  }
  return isFailedStatus(status);
};

const stopPollingPushStatus = () => {
  if (pushStatusPollTimer) {
    clearInterval(pushStatusPollTimer);
    pushStatusPollTimer = null;
  }
};

const fetchPushStatus = async () => {
  if (!appId) {
    console.warn("[cust-htyw-sync-mirror] 缺少 appId，跳过推送状态查询");
    return [];
  }

  const jobIds = getCurrentPageJobIds();
  if (!jobIds.length) {
    pushStatusMap.value = {};
    return [];
  }

  try {
    const response = await fetch(PUSH_STATUS_API, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify({ appId, jobIds }),
    });

    if (!response.ok) {
      throw new Error(`查询推送状态失败: ${response.status}`);
    }

    const data = await response.json();
    if (!data?.success) {
      throw new Error(data?.msg || "查询推送状态失败");
    }

    const list = Array.isArray(data.result)
      ? data.result
      : data.result
        ? [data.result]
        : [];
    const nextMap = {};
    list.forEach((item) => {
      if (item?.jobId) {
        nextMap[item.jobId] = item;
      }
    });
    pushStatusMap.value = nextMap;
    console.log("[cust-htyw-sync-mirror] 推送状态", list);
    return list;
  } catch (error) {
    console.error("[cust-htyw-sync-mirror] 查询推送状态异常", error);
    return [];
  }
};

const startPollingPushStatus = () => {
  stopPollingPushStatus();
  pushStatusPollTimer = setInterval(async () => {
    const statusList = await fetchPushStatus();
    if (!hasSyncingStatus(statusList)) {
      stopPollingPushStatus();
      if (statusList.length) {
        console.log("[cust-htyw-sync-mirror] 推送终态", statusList);
      }
    }
  }, PUSH_STATUS_POLL_INTERVAL);
};

const refreshPushStatusAndPoll = async () => {
  stopPollingPushStatus();
  const statusList = await fetchPushStatus();
  if (hasSyncingStatus(statusList)) {
    startPollingPushStatus();
  }
  return statusList;
};

/** 从登录校验接口响应中提取 userName（对应 result.accountId） */
const pickUserName = (data) => {
  const userId = data?.result?.userId;
  if (typeof userId === "string" && userId.trim()) {
    return userId.trim();
  }
  return "";
};

const fetchLoginUserName = async () => {
  if (cachedUserName.value) {
    return cachedUserName.value;
  }

  const response = await fetch(AUTH_CHECK_LOGIN_API);
  const data = await response.json().catch(() => null);
  if (!data) {
    throw new Error(`获取登录信息失败: ${response.status}`);
  }
  if (data.success === false || (data.code && data.code !== 200)) {
    throw new Error(data.msg || "用户未登录或已失效");
  }

  const userId = pickUserName(data);
  if (!userId) {
    throw new Error("登录信息中缺少 userId");
  }
  cachedUserName.value = userId;
  return userId;
};

const fetchHarborList = async (page = harborPage.value) => {
  const userId = await fetchLoginUserName();
  harborListLoading.value = true;
  try {
    const response = await fetch(HARBOR_LIST_API, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        userId,
        page,
        pageSize: harborPageSize.value,
      }),
    });

    const data = await response.json().catch(() => null);
    if (!data) {
      throw new Error(`查询 Harbor 列表失败: ${response.status}`);
    }
    if (!data.success || data.code !== 200) {
      throw new Error(data.msg || "查询 Harbor 列表失败");
    }

    const result = data.result || {};
    harborList.value = Array.isArray(result.list) ? result.list : [];
    harborTotal.value = Number(result.total) || 0;
    harborPage.value = Number(result.page) || page;
    harborPageSize.value =
      Number(result.pageSize) || harborPageSize.value || HARBOR_DEFAULT_PAGE_SIZE;
  } finally {
    harborListLoading.value = false;
  }
};

const onHarborRowSelect = (row) => {
  if (!row) {
    return;
  }
  selectedHarbor.value = row;
  selectedHarborKey.value = getHarborRowKey(row);
};

const onHarborPageChange = async (page) => {
  try {
    await fetchHarborList(page);
  } catch (error) {
    console.error("[cust-htyw-sync-mirror] Harbor 列表翻页异常", error);
    ElMessage.error(error?.message || "查询 Harbor 列表失败");
  }
};

const resetHarborDialogState = () => {
  pendingSyncJobId.value = "";
  harborList.value = [];
  harborTotal.value = 0;
  harborPage.value = 1;
  harborPageSize.value = HARBOR_DEFAULT_PAGE_SIZE;
  selectedHarbor.value = null;
  selectedHarborKey.value = "";
};

const onHarborDialogClosed = () => {
  resetHarborDialogState();
};

const hasHarborRequiredFields = (harbor) => {
  return Boolean(
    harbor?.harborProjectName &&
      harbor?.harborUsername &&
      harbor?.harborPassword &&
      harbor?.registryAddr
  );
};

const syncMirror = async (row) => {
  const jobId = getRowJobId(row);
  if (!appId) {
    ElMessage.warning("缺少 appId，无法同步镜像");
    return;
  }
  if (!jobId) {
    ElMessage.warning("缺少 jobId，无法同步镜像");
    return;
  }
  if (syncMirrorLoading.value || harborListLoading.value) {
    return;
  }

  pendingSyncJobId.value = jobId;
  selectedHarbor.value = null;
  selectedHarborKey.value = "";
  harborPage.value = 1;

  try {
    await fetchHarborList(1);
    harborDialogVisible.value = true;
    if (!harborTotal.value) {
      ElMessage.warning("当前用户暂无关联 Harbor 项目");
    }
  } catch (error) {
    console.error("[cust-htyw-sync-mirror] 打开 Harbor 选择弹窗异常", error);
    ElMessage.error(error?.message || "查询 Harbor 列表失败");
    resetHarborDialogState();
  }
};

const confirmSyncMirror = async () => {
  const jobId = pendingSyncJobId.value;
  const harbor = selectedHarbor.value;
  if (!appId || !jobId) {
    ElMessage.warning("缺少 appId 或 jobId，无法同步镜像");
    return;
  }
  if (!harbor) {
    ElMessage.warning("请先选择 Harbor 项目");
    return;
  }
  if (!hasHarborRequiredFields(harbor)) {
    ElMessage.warning("所选 Harbor 项目四要素不完整，请重新选择");
    return;
  }
  if (syncMirrorLoading.value) {
    return;
  }

  syncMirrorLoading.value = true;
  try {
    const response = await fetch(PUSH_HARBOR_API, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        appId,
        jobId,
        harborProjectName: harbor.harborProjectName,
        harborUsername: harbor.harborUsername,
        harborPassword: harbor.harborPassword,
        registryAddr: harbor.registryAddr,
      }),
    });

    const data = await response.json().catch(() => null);
    if (!data) {
      throw new Error(`推送失败: ${response.status}`);
    }

    // code=200 仅表示已受理，不代表推送完成
    if (!data.success || data.code !== 200) {
      ElMessage.error(data.msg || "同步镜像失败");
      return;
    }

    ElMessage.success(data.msg || "推送已受理");
    harborDialogVisible.value = false;
    await refreshPushStatusAndPoll();
  } catch (error) {
    console.error("[cust-htyw-sync-mirror] 同步镜像异常", error);
    ElMessage.error(error?.message || "同步镜像失败");
  } finally {
    syncMirrorLoading.value = false;
  }
};

/** 分页列表变化时，按当前页 jobIds 重新查询推送状态 */
watch(
  exportedRecords,
  () => {
    refreshPushStatusAndPoll();
  },
  { deep: true, immediate: true }
);

const getParentExportDialog = () => {
  return rootRef.value?.closest?.(".el-dialog") || null;
};

const widenParentExportDialog = () => {
  const dialog = getParentExportDialog();
  if (!dialog) {
    return;
  }
  previousExportDialogWidth = dialog.style.width || "";
  dialog.style.width = EXPORT_DIALOG_WIDTH;
};

const restoreParentExportDialog = () => {
  const dialog = getParentExportDialog();
  if (!dialog) {
    return;
  }
  dialog.style.width = previousExportDialogWidth;
};

onMounted(() => {
  nextTick(widenParentExportDialog);
});

onUnmounted(() => {
  restoreParentExportDialog();
  stopPollingPushStatus();
});
</script>

<style module>
.root {
  height: 458px;
  min-width: 1000px;
  overflow: auto;
}

.header {
  padding: 0 0 15px;
  text-align: right;
}

.emptyContent {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100%;
  height: 100%;
}

.emptyInner {
  display: inline-block;
  transform: translateY(-50%);
}

.emptyInner p {
  text-align: center;
  color: #999;
}

.iconInfo {
  font-size: 16px;
  vertical-align: top;
  color: #666;
}

.statusicon svg {
  cursor: pointer;
  width: 16px;
  height: 16px;
  vertical-align: sub;
}

.s-table-pagination {
  justify-content: flex-end;
  --pagination-item-background-selected: var(--fill-color-active);
  --pagination-item-color-selected: var(--text-color-primary);
  margin-top: 10px;
}

.s-table-pagination .el-pager li.is-active {
  background-color: var(--pagination-item-background-selected);
  color: var(--pagination-item-color-selected);
  border-radius: 4px;
}
.s-table-pagination .el-pager li + li {
  margin-left: 4px;
}

.harborTip {
  margin-bottom: 12px;
}

.harborTable {
  width: 100%;
}

.harborRadio :global(.el-radio__label) {
  display: none;
}

.harborFooter {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  width: 100%;
}

.harborPagination {
  display: flex;
  align-items: center;
  gap: 12px;
  flex: 1;
  min-width: 0;
}

.harborRange {
  color: #909399;
  font-size: 13px;
  white-space: nowrap;
}

.harborActions {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-shrink: 0;
}

.harborSelectHint {
  margin-right: 4px;
  color: #909399;
  font-size: 13px;
  white-space: nowrap;
}

.loading {
  display: inline-block;
  position: relative;
  width: 16px;
  height: 16px;
  vertical-align: sub;
  border: 2px solid #337eff;
  border-top-color: rgba(0, 0, 0, 0.2);
  border-right-color: #00000033;
  border-bottom-color: rgba(0, 0, 0, 0.2);
  border-radius: 100%;
  animation: circle infinite 0.75s linear;
}

@keyframes circle {
  0% {
    transform: rotate(0);
  }

  100% {
    transform: rotate(360deg);
  }
}
</style>
