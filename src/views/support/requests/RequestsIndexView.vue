<script setup>
import { ref, onMounted, computed, watch } from "vue";
import { useRouter } from "vue-router";
import { useI18n } from "vue-i18n";
import { useAppToast } from "@/composables/useAppToast";

import Card from "@/components/ui/Card.vue";
import Button from "@/components/ui/Button.vue";
import Table from "@/components/ui/Table.vue";
import Select from "@/components/ui/Select.vue";
import SvgIcon from "@/components/ui/SvgIcon.vue";
import contactService from "@/services/contact";
import adminDashboardService from "@/services/adminDashboard";
import employeeService from "@/services/employees";
import organizationalUnitService from "@/services/organizationalUnits";

import { Menu, MenuButton, MenuItems, MenuItem } from "@headlessui/vue";
import * as XLSX from "xlsx";
import { jsPDF } from "jspdf";
import autoTable from "jspdf-autotable";

import IBMPlexSansArabicRegular from "@/assets/fonts/IBMPlexSansArabic-Regular.ttf?url";
import IBMPlexSansArabicBold from "@/assets/fonts/IBMPlexSansArabic-Bold.ttf?url";

import { drawPdfHeader } from "@/utils/pdfHeader";
import { drawPdfFooter } from "@/utils/pdfFooter";

import { useAuthStore } from "@/stores/auth";
import { Input } from "@/components/ui";
import Modal from "@/components/ui/Modal.vue";
import Textarea from "@/components/ui/Textarea.vue";

const { t, locale } = useI18n();
const lang = computed(() => locale.value);
const toast = useAppToast();
const router = useRouter();
const authStore = useAuthStore();

const requests = ref([]);
const loading = ref(false);
const total = ref(0);
const page = ref(1);
const perPage = ref(10);

const organizations = ref([]);
const departments = ref([]);
const employees = ref([]);

const filters = ref({
  organizational_unit_id: "",
  department_id: "",
  employee_id: "",
  status: "",
  created_at: "",
  sort_by: "",
  sort_direction: "asc",
});

// =============> REJECTION MODAL STATE
const isRejectModalOpen = ref(false);
const rejectionReason = ref("");
const formToReject = ref(null);

const statusOptions = computed(() => [
  { label: t("supportRequests.status.accepted"), value: "approved" },
  { label: t("supportRequests.status.rejected"), value: "rejected" },
  { label: t("supportRequests.status.pending"), value: "pending" },
]);

const sortFieldMap = {
  employee_number: "employee_number",
  employee_name: "employee_name",
  entity: "organizational_unit_id",
  department: "department_id",
  date: "created_at",
  status: "status",
};

const handleSort = (key) => {
  const apiKey = sortFieldMap[key] || key;

  if (filters.value.sort_by === apiKey) {
    filters.value.sort_direction =
      filters.value.sort_direction === "asc" ? "desc" : "asc";
  } else {
    filters.value.sort_by = apiKey;
    filters.value.sort_direction = "asc";
  }

  applyFilters();
};

const fetchOrganizations = async () => {
  try {
    const response = await organizationalUnitService.getStructure({
      paginate: false,
    });

    const data = response?.data?.organizational_units?.[0]?.allChildren || [];

    organizations.value = data.map((b) => ({
      label: b[`name_${locale.value}`] || b.name,
      value: b.id,
    }));
  } catch (e) {
    console.error(e);
  }
};

const fetchDepartments = async () => {
  try {
    const params = {
      organizational_unit_id: filters.value.organizational_unit_id || null,
      paginate: false,
    };

    const response =
      await adminDashboardService.getAccessibleDepartments(params);

    const resData = response?.data;

    const data = Array.isArray(resData)
      ? resData
      : resData?.data || resData?.departments || [];

    departments.value = data.map((d) => ({
      label: locale.value === "ar" ? d.name_ar || d.name : d.name_en || d.name,
      value: d.id,
    }));
  } catch (e) {
    console.error(e);
  }
};

const fetchEmployees = async () => {
  try {
    const response = await employeeService.list({ paginate: false });

    const data = response?.data?.data || response?.data || [];

    employees.value = data.map((emp) => ({
      label: emp.name,
      value: emp.id,
    }));
  } catch (e) {
    console.error(e);
  }
};

const loadSummary = async () => {
  loading.value = true;

  try {
    const params = {
      page: page.value,
      per_page: perPage.value,
      ...filters.value,
    };

    // const params = Object.fromEntries(
    //   Object.entries(rawParams).filter(
    //     ([_, v]) => v !== "" && v !== null && v !== undefined,
    //   ),
    // );

    const response = await contactService.listRequests(params);

    const data =
      response?.data?.data?.device_change_requests ||
      response?.data?.device_change_requests ||
      [];

    requests.value = Array.isArray(data?.data) ? data.data : data;

    total.value =
      response?.data?.pagination?.total ||
      response?.data?.data?.pagination?.total ||
      requests.value.length;
  } catch (e) {
    console.error(e);
    toast.error(t("common.error"));
  } finally {
    loading.value = false;
  }
};

const tableHeaders = computed(() => [
  {
    key: "index",
    label: "#",
  },
  {
    key: "employee_number",
    label: t("supportRequests.columns.employeeNumber"),
  },
  {
    key: "employee_name",
    label: t("supportRequests.columns.employeeName"),
  },
  {
    key: "entity",
    label: t("supportRequests.columns.entity"),
  },
  {
    key: "department",
    label: t("supportRequests.columns.department"),
  },
  {
    key: "date",
    label: t("supportRequests.columns.date"),
  },
  {
    key: "status",
    label: t("supportRequests.columns.status"),
  },
  {
    key: "actions",
    label: t("supportRequests.columns.actions"),
    cellClass: "w-10 no-print",
  },
]);

function arrayBufferToBase64(buffer) {
  let binary = "";
  const bytes = new Uint8Array(buffer);

  for (let i = 0; i < bytes.byteLength; i++) {
    binary += String.fromCharCode(bytes[i]);
  }

  return window.btoa(binary);
}

const loadFonts = async (doc) => {
  const [regularBuf, boldBuf] = await Promise.all([
    fetch(IBMPlexSansArabicRegular).then((r) => r.arrayBuffer()),
    fetch(IBMPlexSansArabicBold).then((r) => r.arrayBuffer()),
  ]);

  doc.addFileToVFS(
    "IBMPlexSansArabic-Regular.ttf",
    arrayBufferToBase64(regularBuf),
  );

  doc.addFont("IBMPlexSansArabic-Regular.ttf", "IBMPlexSansArabic", "normal");

  doc.addFileToVFS("IBMPlexSansArabic-Bold.ttf", arrayBufferToBase64(boldBuf));

  doc.addFont("IBMPlexSansArabic-Bold.ttf", "IBMPlexSansArabic", "bold");

  doc.setFont("IBMPlexSansArabic", "normal");
};

const buildPdfContent = (data) => {
  const isArabic = locale.value === "ar";

  let heads = tableHeaders.value
    .filter((h) => h.key !== "actions")
    .map((h) => h.label);

  let rows = data.map((item, i) => [
    i + 1,
    item?.employee?.employee_number || "-",
    item?.employee?.name || "-",
    item?.employee?.organizational_unit[`name_${lang.value}`] || "-",
    item?.employee?.department[`name_${lang.value}`] || "-",
    item?.created_at || item.created_at || "-",
    item?.status_label || "-",
  ]);

  if (isArabic) {
    heads = [...heads].reverse();
    rows = rows.map((r) => [...r].reverse());
  }

  return {
    heads,
    rows,
    isArabic,
  };
};

const drawPageMeta = (doc, isArabic) => {
  const pageWidth = doc.internal.pageSize.width;

  drawPdfHeader(doc, authStore, isArabic);

  doc.setFontSize(11);
  doc.setFont("IBMPlexSansArabic", "bold");

  const title = t("supportRequests.pageTitle");

  doc.text(title, isArabic ? pageWidth - 15 : 15, 40, {
    align: isArabic ? "right" : "left",
  });
};

const exportToExcel = (data) => {
  const flattened = data.map((item, i) => ({
    "#": i + 1,
    [t("supportRequests.columns.employeeNumber")]:
      item?.employee?.employee_number,
    [t("supportRequests.columns.employeeName")]: item?.employee?.name,
    [t("supportRequests.columns.entity")]:
      item?.employee?.organizational_unit[`name_${lang.value}`],
    [t("supportRequests.columns.department")]:
      item?.employee?.department[`name_${lang.value}`],
    [t("supportRequests.columns.date")]: item.created_at || item.created_at,
    [t("supportRequests.columns.status")]: item.status_label,
  }));

  const ws = XLSX.utils.json_to_sheet(flattened);
  const wb = XLSX.utils.book_new();

  XLSX.utils.book_append_sheet(wb, ws, "Support Requests");

  XLSX.writeFile(wb, `support_requests_${Date.now()}.xlsx`);
};

const exportToPDF = async (data) => {
  const doc = new jsPDF({
    orientation: "l",
    unit: "mm",
    format: "a4",
  });

  try {
    await loadFonts(doc);

    const { heads, rows, isArabic } = buildPdfContent(data);

    autoTable(doc, {
      head: [heads],
      body: rows,
      startY: 55,
      styles: {
        font: "IBMPlexSansArabic",
        halign: isArabic ? "right" : "left",
        fontSize: 8,
      },
      headStyles: {
        font: "IBMPlexSansArabic",
        fillColor: [14, 95, 74],
        textColor: [255, 255, 255],
      },
      didDrawPage: () => drawPageMeta(doc, isArabic),
      margin: {
        top: 50,
        bottom: 30,
      },
    });

    const totalPagesPDF = doc.internal.getNumberOfPages();

    for (let i = 1; i <= totalPagesPDF; i++) {
      doc.setPage(i);

      drawPdfFooter(doc, authStore, i, totalPagesPDF, isArabic, true);
    }

    doc.save(`support_requests_${Date.now()}.pdf`);
  } catch (err) {
    console.error(err);
    toast.error(t("common.error"));
  }
};

const handleExport = async (format = "excel") => {
  try {
    const params = {
      paginate: false,
      ...filters.value,
    };

    const response = await contactService.listRequests(params);

    const data =
      response?.data?.data?.device_change_requests ||
      response?.data?.device_change_requests ||
      [];

    if (format === "excel") {
      exportToExcel(data);
    } else {
      await exportToPDF(data);
    }
  } catch (e) {
    console.error(e);
    toast.error(t("common.error"));
  }
};

const handlePrint = async () => {
  try {
    const params = {
      paginate: false,
      ...filters.value,
    };

    const response = await contactService.listRequests(params);

    const data =
      response?.data?.data?.device_change_requests ||
      response?.data?.device_change_requests ||
      [];

    const doc = new jsPDF({
      orientation: "l",
      unit: "mm",
      format: "a4",
    });

    await loadFonts(doc);

    const { heads, rows, isArabic } = buildPdfContent(data);

    autoTable(doc, {
      head: [heads],
      body: rows,
      startY: 55,
      styles: {
        font: "IBMPlexSansArabic",
        halign: isArabic ? "right" : "left",
        fontSize: 8,
      },
      headStyles: {
        font: "IBMPlexSansArabic",
        fillColor: [14, 95, 74],
        textColor: [255, 255, 255],
      },
      didDrawPage: () => drawPageMeta(doc, isArabic),
      margin: {
        top: 50,
        bottom: 30,
      },
    });

    const totalPages = doc.internal.getNumberOfPages();

    for (let i = 1; i <= totalPages; i++) {
      doc.setPage(i);

      drawPdfFooter(doc, authStore, i, totalPages, isArabic, true);
    }

    const blob = doc.output("blob");
    const url = URL.createObjectURL(blob);

    const iframe = document.createElement("iframe");

    iframe.style.cssText = "position:fixed;width:0;height:0;border:0;";

    iframe.src = url;

    document.body.appendChild(iframe);

    iframe.onload = () => {
      setTimeout(() => {
        iframe.contentWindow.focus();
        iframe.contentWindow.print();
      }, 300);
    };
  } catch (e) {
    console.error(e);
    toast.error(t("common.error"));
  }
};

const applyFilters = () => {
  page.value = 1;
  loadSummary();
};

const resetFilters = () => {
  filters.value = {
    organizational_unit_id: "",
    department_id: "",
    employee_id: "",
    status: "",
    date: "",
    sort_by: "",
    sort_direction: "asc",
  };

  applyFilters();
};

const changePage = (newPage) => {
  page.value = newPage;
  loadSummary();
};

watch(
  () => filters.value.organizational_unit_id,
  () => {
    filters.value.department_id = "";
    fetchDepartments();
  },
);

const handleReject = (id) => {
  formToReject.value = id;
  isRejectModalOpen.value = true;
};

const confirmRejection = async () => {
  if (!rejectionReason.value.trim()) {
    toast.warning(t("supportRequests.messages.reasonRequired"));
    return;
  }

  loading.value = true;
  try {
    const response = await contactService.rejectRequest(
      formToReject.value,
      rejectionReason.value,
    );
    if (response) {
      toast.success(response?.message);
      await loadSummary();
    }
    isRejectModalOpen.value = false;
    await loadSummary();
  } catch (e) {
    console.error(e);
    toast.error(e);
  } finally {
    loading.value = false;
  }
};

const closeRejectModal = () => {
  isRejectModalOpen.value = false;
  formToReject.value = null;
  rejectionReason.value = "";
};

const handleApprove = async (id) => {
  try {
    const response = await contactService.acceptRequest(id);
    if (response) {
      toast.success(response?.message);
      await loadSummary();
    }
  } catch (e) {
    console.error(e);
    toast.error(e);
  } finally {
    loading.value = false;
  }
};

onMounted(() => {
  loadSummary();
  fetchOrganizations();
  fetchDepartments();
  fetchEmployees();
});
</script>

<template>
  <section class="space-y-6">
    <header
      class="flex flex-wrap gap-x-10 gap-y-5 items-center justify-between no-print"
    >
      <h1 class="text-[20px] font-[600] text-[#000000]">
        {{ t("supportRequests.pageTitle") }}
      </h1>

      <div class="flex items-center gap-2">
        <Button
          @click="handlePrint"
          class="bg-[#E7EFED] border border-[#0E5F4A] !px-2 !py-2"
        >
          <SvgIcon name="printer" />
        </Button>

        <Menu as="div" class="relative inline-block text-left">
          <MenuButton as="template">
            <Button variant="primary" size="md">
              <SvgIcon name="export" />
              <span class="ms-1 me-2">
                {{ t("supportRequests.actions.export") }}
              </span>
              <SvgIcon name="down" />
            </Button>
          </MenuButton>

          <MenuItems
            class="absolute end-0 mt-2 w-30 bg-white shadow-lg rounded-md z-50"
          >
            <div class="px-1 py-1">
              <MenuItem v-slot="{ active }">
                <button
                  @click="handleExport('pdf')"
                  :class="[
                    active ? 'bg-[#0E5F4A] text-white' : 'text-[#384250]',
                    'w-full text-start px-3 py-2 text-sm rounded-md',
                  ]"
                >
                  PDF
                </button>
              </MenuItem>

              <MenuItem v-slot="{ active }">
                <button
                  @click="handleExport('excel')"
                  :class="[
                    active ? 'bg-[#0E5F4A] text-white' : 'text-[#384250]',
                    'w-full text-start px-3 py-2 text-sm rounded-md',
                  ]"
                >
                  Excel
                </button>
              </MenuItem>
            </div>
          </MenuItems>
        </Menu>
      </div>
    </header>

    <Card class="no-print">
      <template #header>
        <h2 class="text-[16px] font-[600] text-[#333333]">
          {{ t("supportRequests.filters.title") }}
        </h2>
      </template>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-4 items-end mb-5">
        <Select
          v-if="!authStore.isEmployee"
          v-model="filters.employee_id"
          :options="employees"
          :label="t('supportRequests.filters.employee')"
          :placeholder="t('supportRequests.filters.employeePlaceholder')"
        />

        <Select
          v-model="filters.organizational_unit_id"
          :options="organizations"
          :label="t('supportRequests.filters.entity')"
          :placeholder="t('supportRequests.filters.entityPlaceholder')"
        />

        <Select
          v-model="filters.department_id"
          :options="departments"
          :label="t('supportRequests.filters.department')"
          :placeholder="t('supportRequests.filters.departmentPlaceholder')"
        />

        <Select
          v-model="filters.status"
          :options="statusOptions"
          :label="t('supportRequests.filters.status')"
          :placeholder="t('supportRequests.filters.statusPlaceholder')"
        />

        <Input
          type="date"
          v-model="filters.created_at"
          :label="t('supportRequests.filters.date')"
        />
      </div>

      <div class="flex justify-end gap-2">
        <Button variant="ghost" @click="resetFilters">
          {{ t("supportRequests.actions.resetFilters") }}
        </Button>

        <Button variant="primary" @click="applyFilters" :loading="loading">
          {{ t("supportRequests.actions.search") }}
        </Button>
      </div>
    </Card>

    <Card>
      <template #header>
        <h2 class="text-[16px] font-[600] text-[#333333]">
          {{ t("supportRequests.pageTitle") }}
        </h2>
      </template>

      <Table
        :loading="loading"
        :items="requests"
        :headers="tableHeaders"
        :page="page"
        :total-pages="Math.ceil(total / perPage)"
        @change-page="changePage"
      >
        <template
          v-for="header in tableHeaders.filter(
            (h) => h.key !== 'actions' && h.key !== 'index',
          )"
          :key="header.key"
          #[`header-${header.key}`]
        >
          <div
            class="flex items-center justify-between cursor-pointer"
            @click="handleSort(header.key)"
          >
            {{ header.label }}

            <SvgIcon
              name="sort"
              class="w-4 h-4"
              :class="{
                'text-primary':
                  filters.sort_by === (sortFieldMap[header.key] || header.key),
              }"
            />
          </div>
        </template>

        <template #cell-index="{ index }">
          {{ (page - 1) * perPage + index + 1 }}
        </template>

        <template #cell-employee_number="{ item }">
          {{ item?.employee?.employee_number || "---" }}
        </template>

        <template #cell-employee_name="{ item }">
          {{ item?.employee?.name || "---" }}
        </template>

        <template #cell-entity="{ item }">
          {{
            item?.employee?.organizational_unit?.[`name_${lang}`] ||
            item?.employee?.organizational_unit?.name ||
            "---"
          }}
        </template>

        <template #cell-department="{ item }">
          {{
            item?.employee?.department?.[`name_${lang}`] ||
            item?.employee?.department?.name ||
            "---"
          }}
        </template>

        <template #cell-date="{ item }">
          {{ item?.created_at || "---" }}
        </template>

        <template #cell-status="{ item }">
          <span
            class="inline-flex items-center gap-1.5 text-[14px] font-[500] px-3 py-0.5 rounded-full flex-shrink-0"
            :class="{
              'bg-[#ECFDF3] text-[#065F46]': item.status === 'approved',
              'bg-[#FFFAEB] text-[#93370D]': item.status === 'pending',
              'bg-[#FEE2E2] text-[#B91C1C]': item.status === 'rejected',
            }"
          >
            <span
              class="w-2 h-2 rounded-full"
              :class="{
                'bg-[#065F46]': item.status === 'approved',
                'bg-[#93370D]': item.status === 'pending',
                'bg-[#B91C1C]': item.status === 'rejected',
              }"
            />

            {{ item?.status_label || "---" }}
          </span>
        </template>

        <template #cell-actions="{ item }">
          <div class="flex gap-5">
            <button
              class="cursor-pointer text-[#667085] hover:text-[#0E5F4A]"
              @click="handleApprove(item?.id)"
            >
              <SvgIcon name="approve_icon" />
            </button>
            <button
              class="cursor-pointer text-[#667085] hover:text-[#0E5F4A]"
              @click="handleReject(item?.id)"
            >
              <SvgIcon name="reject_icon" />
            </button>
          </div>
        </template>
      </Table>
    </Card>

    <!-- Rejection Modal -->
    <Modal
      v-model="isRejectModalOpen"
      :title="t('supportRequests.modals.rejectTitle')"
      type="danger"
      width="md"
    >
      <div class="space-y-4 pt-4">
        <Textarea
          v-model="rejectionReason"
          :label="t('supportRequests.modals.rejectReason')"
          :placeholder="t('supportRequests.modals.rejectReasonPlaceholder')"
          rows="4"
          required
        />
      </div>
      <template #footer>
        <div class="flex gap-2">
          <Button variant="ghost" @click="closeRejectModal">
            {{ t("common.cancel") }}
          </Button>
          <Button
            variant="danger"
            :loading="loading"
            :disabled="!rejectionReason || rejectionReason.trim().length < 3"
            @click="confirmRejection"
          >
            {{ t("common.confirm") }}
          </Button>
        </div>
      </template>
    </Modal>
  </section>
</template>

<style scoped>
/* Table horizontal scroll + centered cells */
.report-table :deep(table) {
  min-width: 1400px;
}
.report-table :deep(th),
.report-table :deep(td) {
  text-align: center;
  padding-left: 1rem;
  padding-right: 1rem;
}

/* ── Print styles ──────────────────────────────────────────────────────────── */
@media print {
  .no-print {
    display: none !important;
  }
  .print-only {
    display: block !important;
  }

  header,
  .card,
  #print-area,
  .breadcrumb {
    display: none !important;
  }

  tbody,
  tr,
  td,
  th {
    page-break-inside: avoid !important;
  }
  table {
    page-break-inside: auto !important;
  }

  :deep(.min-h-screen),
  main {
    min-height: auto !important;
    background: white !important;
    padding: 0 !important;
    margin: 0 !important;
  }

  table {
    border-collapse: collapse !important;
    margin: 0 !important;
  }
  thead {
    display: table-header-group;
  }
  tfoot {
    display: table-footer-group;
  }

  th {
    background-color: #0e5f4a !important;
    color: white !important;
    padding: 12px 8px !important;
    font-size: 11px !important;
    border: 1px solid #d2d6db !important;
    -webkit-print-color-adjust: exact;
    print-color-adjust: exact;
    text-align: center !important;
  }

  td {
    padding: 10px 8px !important;
    font-size: 10px !important;
    border: 1px solid #d2d6db !important;
    text-align: center !important;
  }
}

@media screen {
  .print-only {
    display: none !important;
  }
}
</style>

<style>
/* Global print resets (non-scoped so they override layout wrappers) */
@media print {
  html,
  body,
  #app,
  main,
  .p-4,
  .p-6,
  .flex-1 {
    overflow: visible !important;
    height: auto !important;
    min-height: 0 !important;
    margin: 0 !important;
    padding: 0 !important;
    background: white !important;
    float: none !important;
  }
  html,
  body {
    counter-reset: page 0;
  }
}
</style>
