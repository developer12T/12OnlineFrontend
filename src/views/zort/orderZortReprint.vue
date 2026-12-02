<template>
  <div :class="[
    'p-4 transition-all duration-100 ease-in-out',
    isCollapsed ? 'ml-20' : 'ml-64',
  ]">
    <div class="p-4">
      <div class="flex flex-col-reverse sm:flex-row justify-between items-center mb-4 gap-4">
        <!-- Date Range Inputs (Left) -->
        <div class="flex items-center gap-2">
          <!-- Date Range Inputs -->
          <div class="flex items-center gap-1 bg-white rounded-lg p-2 shadow-md">
            <label class="text-xs font-medium text-gray-700 whitespace-nowrap">วันที่:</label>
            <input v-model="startDate" type="text" placeholder="YYYY-MM-DD"
              class="px-2 py-1 border border-gray-300 rounded focus:ring-2 focus:ring-blue-500 focus:border-blue-500 text-xs w-28" />
            <label class="text-xs font-medium text-gray-700">-</label>
            <input v-model="endDate" type="text" placeholder="YYYY-MM-DD"
              class="px-2 py-1 border border-gray-300 rounded focus:ring-2 focus:ring-blue-500 focus:border-blue-500 text-xs w-28" />

            <button @click="searchDate"
              class="bg-blue-500 hover:bg-blue-600 text-white px-3 py-1 rounded text-xs font-medium transition-colors">
              ค้นหา
            </button>

            <button @click="clearDateFilter"
              class="bg-gray-500 hover:bg-gray-600 text-white px-3 py-1 rounded text-xs font-medium transition-colors">
              ล้าง
            </button>
          </div>
        </div>

        <!-- Print Buttons (Center) -->
        <div class="flex items-center gap-2">
          <button @click="printOriginal"
            class="bg-[#C81E1E] hover:bg-[#C81E1E]/80 text-white shadow-lg border border-[#C81E1E] focus:ring-4 focus:outline-none focus:ring-red-300 font-medium rounded-md text-sm px-5 py-2 text-center mb-2 sm:mb-0"
            :class="{ 'pointer-events-none opacity-50': !isItemSelected }">
            พิมพ์ต้นฉบับ
            {{ selected.length > 0 ? selected.length + " ใบ" : "" }}
          </button>

          <button @click="printCopy"
            class="bg-green-500 hover:bg-green-600 text-white shadow-lg border border-green-500 hover:border-green-600 focus:ring-4 focus:outline-none focus:ring-green-300 font-medium rounded-md text-sm px-5 py-2 text-center mb-2 sm:mb-0 dark:bg-green-600 dark:text-green-500 dark:hover:text-white dark:hover:bg-green-700 dark:focus:ring-green-800"
            :class="{ 'pointer-events-none opacity-50': !isItemSelected }">
            พิมพ์สำเนา
            {{ selected.length > 0 ? selected.length + " ใบ" : "" }}
          </button>

          <button @click="printAll"
            class="bg-blue-500 hover:bg-blue-600 text-white shadow-lg border border-blue-500 hover:border-blue-600 focus:ring-4 focus:outline-none focus:ring-blue-300 font-medium rounded-md text-sm px-5 py-2 text-center mb-2 sm:mb-0 dark:bg-blue-600 dark:text-blue-500 dark:hover:text-white dark:hover:bg-blue-700 dark:focus:ring-blue-800">
            พิมพ์
            {{ filteredItems.length > 0 ? filteredItems.length + " ใบ" : "" }}
          </button>

          <button @click="printSummary"
            class="bg-[#007BFF] shadow-md flex items-center hover:bg-green-600 text-white border border-[#007BFF] hover:border-green-600 focus:ring-4 focus:outline-none focus:ring-green-300 gap-2 font-medium rounded-md text-sm px-5 py-2 text-center mb-2 sm:mb-0 dark:bg-green-600 dark:text-green-500 dark:hover:text-white dark:hover:bg-green-700 dark:focus:ring-green-800"
            :class="{ 'pointer-events-none opacity-50': !isItemSelected }">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24">
              <path fill="currentColor"
                d="M9 18q-.825 0-1.412-.587T7 16V4q0-.825.588-1.412T9 2h9q.825 0 1.413.588T20 4v12q0 .825-.587 1.413T18 18zm0-2h9V4H9zM4 8q-.425 0-.712-.288T3 7t.288-.712T4 6t.713.288T5 7t-.288.713T4 8m0 3.5q-.425 0-.712-.288T3 10.5t.288-.712T4 9.5t.713.288T5 10.5t-.288.713T4 11.5M4 15q-.425 0-.712-.288T3 14t.288-.712T4 13t.713.288T5 14t-.288.713T4 15m0 3.5q-.425 0-.712-.288T3 17.5t.288-.712T4 16.5t.713.288T5 17.5t-.288.713T4 18.5M4 22q-.425 0-.712-.288T3 21t.288-.712T4 20t.713.288T5 21t-.288.713T4 22m3.5 0q-.425 0-.712-.288T6.5 21t.288-.712T7.5 20t.713.288T8.5 21t-.288.713T7.5 22m3.5 0q-.425 0-.712-.288T10 21t.288-.712T11 20t.713.288T12 21t-.288.713T11 22m3.5 0q-.425 0-.712-.288T13.5 21t.288-.712T14.5 20t.713.288t.287.712t-.288.713T14.5 22" />
            </svg>
            ใบรวม
            {{ selected.length > 0 ? selected.length + " รายการ" : "" }}
          </button>
        </div>

        <!-- Search Bar & INVNO (Right) -->
        <div class="flex items-center gap-2">
          <SearchOrder :searchBar="textInput" @search="handleSearch" />

          <!-- INVNO Range Inputs -->
          <div class="flex items-center gap-1 rounded-lg p-2 bg-white  shadow-md">
            <label class="text-xs font-medium text-gray-700 whitespace-nowrap">INVNO:</label>
            <input v-model="invnoMin" type="text" placeholder="Min"
              class="px-2 py-1 border border-gray-300 rounded focus:ring-2 focus:ring-blue-500 focus:border-blue-500 text-xs w-40" />
            <label class="text-xs font-medium text-gray-700">-</label>
            <input v-model="invnoMax" type="text" placeholder="Max"
              class="px-2 py-1 border border-gray-300 rounded focus:ring-2 focus:ring-blue-500 focus:border-blue-500 text-xs w-40" />

            <button @click="clearInvnoFilter"
              class="bg-gray-500 hover:bg-gray-600 text-white px-3 py-1 rounded text-xs font-medium transition-colors">
              ล้าง
            </button>
          </div>
        </div>
      </div>

      <!-- Count Display -->
      <div class="mb-4">
        <div class="bg-blue-50 border border-blue-200 rounded-lg p-3">
          <div class="flex items-center flex-wrap gap-2">
            <div v-if="dateWiseCounts.length > 0" class="flex items-center space-x-2 flex-wrap">
              <span v-for="dateCount in dateWiseCounts" :key="dateCount.date"
                class="bg-purple-100 text-purple-800 text-xs font-medium px-2.5 py-0.5 rounded-full">
                {{ dateCount.date }} : {{ dateCount.count }} รายการ
              </span>
            </div>

            <span v-if="selected.length > 0" class="ml-4 text-green-700 font-medium">
              เลือกแล้ว: <span class="font-bold">{{ selected.length }}</span> รายการ
            </span>
          </div>
        </div>
      </div>

      <!-- Table Container -->
      <div
        class="relative flex justify-center m-2 mt-0 md:h-[470px] lg:h-[650px] overflow-y-scroll shadow-md sm:rounded-lg"
        style="height: calc(100vh - 280px)" @scroll="onTableScroll">
        <!-- Loading Overlay -->
        <div v-if="isLoading" class="absolute inset-0 bg-white flex items-center justify-center z-50">
          <div class="flex flex-col items-center space-y-6">
            <div class="relative w-64 h-16 overflow-hidden">
              <div class="absolute bottom-0 w-full h-2 bg-gray-400 rounded-full"></div>
              <div class="absolute bottom-2 animate-car">
                <div class="relative">
                  <div class="w-16 h-8 bg-[#0369A1] rounded-lg relative">
                    <div class="absolute top-1 left-2 w-3 h-2 bg-blue-200 rounded-sm"></div>
                    <div class="absolute top-1 right-2 w-3 h-2 bg-blue-200 rounded-sm"></div>
                    <div class="absolute top-1 left-1 w-1 h-1 bg-yellow-300 rounded-full"></div>
                    <div class="absolute top-1 right-1 w-1 h-1 bg-yellow-300 rounded-full"></div>
                  </div>
                  <div class="absolute -bottom-1 left-1 w-3 h-3 bg-gray-800 rounded-full border-2 border-gray-600">
                  </div>
                  <div class="absolute -bottom-1 right-1 w-3 h-3 bg-gray-800 rounded-full border-2 border-gray-600">
                  </div>
                </div>
              </div>
            </div>
            <div class="text-center">
              <div class="text-lg font-semibold text-gray-700 mb-2">กำลังโหลดข้อมูล...</div>
              <div class="text-sm text-gray-500">กรุณารอสักครู่</div>
            </div>
          </div>
        </div>

        <!-- Table -->
        <div v-else class="w-full">
          <TableOrder :data="filteredItems" :columns="tableColumns" :selected="selected"
            @selected-update="onSelectedUpdate" :isLoading="isLoading" :currentSort="sortConfig"
            :renderLimit="renderLimit" @sort-column="handleSort">
            <template v-slot:orderdate="{ row }">
              {{ formatDateTime(row.orderdate) }}
            </template>

            <template v-slot:detail="{ row }">
              <button type="button" @click="openDetail(row)" title="ดูรายละเอียด"
                class="p-1.5 rounded-full text-gray-500 hover:text-blue-600 hover:bg-blue-50">
                <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24">
                  <path fill="currentColor"
                    d="M12 9a3 3 0 1 0 0 6a3 3 0 0 0 0-6m0 8a5 5 0 1 1 0-10a5 5 0 0 1 0 10m0-12.5C7 4.5 2.73 7.61 1 12c1.73 4.39 6 7.5 11 7.5s9.27-3.11 11-7.5c-1.73-4.39-6-7.5-11-7.5" />
                </svg>
              </button>
            </template>

            <template v-slot:status="{ row }">
              <div class="flex items-center justify-center" v-if="row.statusText !== 'พบข้อผิดพลาด'">

                <span v-if="row.status === 'Cancelled'"
                  class="bg-red-100 text-red-800 text-xs font-medium mr-2 px-2.5 py-0.5 rounded-full dark:bg-red-900 dark:text-red-300">
                  {{ row.status }}
                </span>
                <span v-if="row.status === 'Shipped'"
                  class="bg-yellow-100 text-yellow-800 text-xs font-medium mr-2 px-2.5 py-0.5 rounded-full dark:bg-yellow-900 dark:text-yellow-300">
                  {{ row.status }}
                </span>
              </div>
              <div class="flex items-center justify-center" v-else>-</div>
            </template>
          </TableOrder>
          <div v-if="renderLimit < filteredItems.length" class="text-center text-xs text-gray-400 py-3">
            แสดง {{ renderLimit }} จาก {{ filteredItems.length }} รายการ — เลื่อนลงเพื่อดูเพิ่ม
          </div>
        </div>
      </div>

      <!-- Order Detail Modal -->
      <OrderDetailModal v-if="detailOrder" :row="detailOrder" @close="closeDetail" />
      <button @click="exportExcel"
        class="bg-green-500 hover:bg-green-600 text-white shadow-lg border border-green-500 hover:border-green-600 focus:ring-4 focus:outline-none focus:ring-green-300 font-medium rounded-md text-sm px-5 py-2 text-center mb-2 sm:mb-0 dark:bg-green-600 dark:text-green-500 dark:hover:text-white dark:hover:bg-green-700 dark:focus:ring-green-800">
        Export Excel {{ startDate }} - {{ endDate }}
      </button>
    </div>

  </div>

</template>

<script>
import { onMounted, onUnmounted, computed, ref, watch } from "vue";
import { useOrderStore } from "../../stores";
import Swal from "sweetalert2";
import SearchOrder from "../../components/searchbar.vue";
import TableOrder from "../../components/tableCheckbox.vue";
import OrderDetailModal from "./orderDetailModal.vue";
import { saveSummaryData } from "../../utils/summaryStorage";

export default {
  components: { SearchOrder, TableOrder, OrderDetailModal },


  setup() {
    const store = useOrderStore();

    const isCollapsed = ref(true);
    const isLoading = ref(false);

    const orders = ref([]);
    const sortConfig = ref({ column: 'invno', direction: 'asc' });

    // Date range
    const startDate = ref("");
    const endDate = ref("");

    // INVNO range
    const invnoMin = ref("");
    const invnoMax = ref("");

    // Search
    const textInput = ref("");

    // Selection
    const selected = ref([]);
    const isItemSelected = ref(false);

    const tableColumns = computed(() => [
      { id: "orderdate", title: "Order Date" },
      { id: "number", title: "หมายเลขออเดอร์" },
      { id: "saleschannel", title: "ช่องทางขาย" },
      { id: "invno", title: "invno" },
      { id: "cono", title: "cono" },
      { id: "status", title: "status" },
      { id: "detail", title: "ดู" },
    ]);

    // Rendering 10,000+ rows at once is what makes this page slow, so the
    // table renders a page at a time and grows as the user scrolls.
    const PAGE_ROWS = 200;
    const renderLimit = ref(PAGE_ROWS);
    const onTableScroll = (e) => {
      const el = e.target;
      if (el.scrollTop + el.clientHeight >= el.scrollHeight - 300) {
        renderLimit.value += PAGE_ROWS;
      }
    };

    // Order detail (eye button)
    const detailOrder = ref(null);
    const openDetail = (row) => {
      detailOrder.value = row;
    };
    const closeDetail = () => {
      detailOrder.value = null;
    };

    /* =========================
     * Helpers
     * ========================= */
    function formatLocalDate(date) {
      const y = date.getFullYear();
      const m = String(date.getMonth() + 1).padStart(2, "0");
      const d = String(date.getDate()).padStart(2, "0");
      return `${y}-${m}-${d}`;
    }

    function normalizeOrder(o) {
      // แก้ปัญหา field ชื่อไม่ตรงกันจาก API
      // - orderdate vs orderdateetime
      const orderdate =
        o.orderdate ||
        o.orderdateetime ||
        o.orderdateetime ||
        o.orderdateeTime ||
        "";

      return {
        ...o,
        orderdate,
      };
    }

    const checkSidebarState = () => {
      isCollapsed.value = !!document.querySelector('[class*="w-18"]');
    };



    /* =========================
     * API
     * ========================= */

    const exportExcel = async () => {
      try {
        if (!startDate.value || !endDate.value) {
          Swal.fire({
            icon: "warning",
            title: "กรุณาเลือกช่วงวันที่",
            text: "ต้องเลือกวันที่เริ่มต้นและวันที่สิ้นสุดก่อน Export",
          })
          return
        }

        Swal.fire({
          icon: "info",
          title: "กำลัง Export Excel",
          text: "กรุณารอสักครู่...",
          showConfirmButton: false,
          allowOutsideClick: false,
        })

        const token = JSON.parse(localStorage.getItem("token"))

        const query = new URLSearchParams({
          startDate: startDate.value,
          endDate: endDate.value,
        }).toString()

        const url =
          import.meta.env.VITE_API_BASE_URL +
          `/online/api/order/export/excel?${query}`

        const response = await fetch(url, {
          method: "GET",
          headers: {
            Authorization: `Bearer ${token}`,
            "x-channel": "uat",
          },
        })

        if (!response.ok) {
          throw new Error(`HTTP ${response.status}`)
        }

        // 🔥 รับไฟล์ Excel
        const blob = await response.blob()

        // 🔥 สร้างลิงก์ดาวน์โหลด
        const downloadUrl = window.URL.createObjectURL(blob)
        const a = document.createElement("a")

        a.href = downloadUrl
        a.download = `Order_${startDate.value}_${endDate.value}.xlsx`

        document.body.appendChild(a)
        a.click()

        // cleanup
        a.remove()
        window.URL.revokeObjectURL(downloadUrl)

        Swal.close()
      } catch (error) {
        console.error("Export Excel error:", error)
        Swal.fire({
          icon: "error",
          title: "Export ไม่สำเร็จ",
          text: "ไม่สามารถดาวน์โหลดไฟล์ Excel ได้",
        })
      }
    }

    const loadData = async () => {
      try {
        isLoading.value = true;
        const token = JSON.parse(localStorage.getItem("token"));

        const request = () =>
          fetch(import.meta.env.VITE_API_BASE_URL + "/online/api/order/all", {
            method: "POST",
            headers: {
              "Content-Type": "application/json",
              Authorization: `Bearer ${token}`,
              "x-channel": "uat",
            },
            body: JSON.stringify({
              page: "reprint",
              startDate: startDate.value || "",
              endDate: endDate.value || "",
            }),
          });

        // ลองใหม่สูงสุด 3 ครั้ง กรณี server ยังไม่พร้อม (กำลัง restart / deploy)
        // หรือตอบ 5xx ชั่วคราว แทนที่จะขึ้น error ทันที
        let response;
        for (let attempt = 1; attempt <= 3; attempt++) {
          try {
            response = await request();
            if (response.ok || response.status < 500) break;
          } catch (networkError) {
            if (attempt === 3) throw new Error("เชื่อมต่อ server ไม่ได้");
          }
          await new Promise((resolve) => setTimeout(resolve, 2000));
        }

        if (!response.ok) throw new Error(`server ตอบกลับ HTTP ${response.status}`);

        const data = await response.json();
        const list = Array.isArray(data) ? data.map(normalizeOrder) : [];

        orders.value = list;
        // ไม่ cache ทั้งก้อนลง localStorage แล้ว: หมื่นกว่ารายการทำให้ช้า
        // และเกินโควต้า (ทำให้ขึ้น error ทั้งที่โหลดสำเร็จ)
        localStorage.removeItem("reprintOrders");
      } catch (error) {
        console.error("Error loading data:", error);
        Swal.fire({
          icon: "error",
          title: "เกิดข้อผิดพลาด!",
          text: `ไม่สามารถโหลดข้อมูลได้ (${error.message}) กด "ค้นหา" เพื่อลองใหม่`,
        });
      } finally {
        isLoading.value = false;
      }
    };

    /* =========================
     * Filters
     * ========================= */
    const filteredItems = computed(() => {
      let filtered = [...orders.value];

      // date filter
      if (startDate.value || endDate.value) {
        const start = startDate.value ? new Date(startDate.value) : null;
        const end = endDate.value ? new Date(endDate.value) : null;
        if (end) end.setHours(23, 59, 59, 999);

        filtered = filtered.filter((item) => {
          const itemDate = item.orderdate ? new Date(item.orderdate) : null;
          if (!itemDate || Number.isNaN(itemDate.getTime())) return false;

          if (start && end) return itemDate >= start && itemDate <= end;
          if (start) return itemDate >= start;
          if (end) return itemDate <= end;
          return true;
        });
      }

      // INVNO between filter
      if (invnoMin.value || invnoMax.value) {
        filtered = filtered.filter((item) => {
          const invno = String(item.invno || "").trim();
          if (!invno) return false;

          const min = invnoMin.value.trim();
          const max = invnoMax.value.trim();

          if (min && max) return invno >= min && invno <= max;
          if (min) return invno >= min;
          if (max) return invno <= max;
          return true;
        });
      }

      // search filter (ไม่ยิง API ซ้ำแล้ว)
      if (textInput.value) {
        const keyword = textInput.value.toLowerCase();
        filtered = filtered.filter((item) => {
          return (
            String(item.number || "").toLowerCase().includes(keyword) ||
            String(item.id || "").toLowerCase().includes(keyword) ||
            String(item.orderdate || "").toLowerCase().includes(keyword) ||
            String(item.saleschannel || "").toLowerCase().includes(keyword) ||
            String(item.invno || "").toLowerCase().includes(keyword) ||
            String(item.cono || "").toLowerCase().includes(keyword)
          );
        });
      }

      // sorting
      filtered.sort((a, b) => {
        const aVal = a[sortConfig.value.column];
        const bVal = b[sortConfig.value.column];

        // Handle null/undefined values
        if (aVal == null && bVal == null) return 0;
        if (aVal == null) return sortConfig.value.direction === 'asc' ? 1 : -1;
        if (bVal == null) return sortConfig.value.direction === 'asc' ? -1 : 1;

        // Compare values
        let comparison = 0;
        if (typeof aVal === 'number' && typeof bVal === 'number') {
          comparison = aVal - bVal;
        } else {
          comparison = String(aVal).localeCompare(String(bVal), 'th');
        }

        return sortConfig.value.direction === 'asc' ? comparison : -comparison;
      });

      return filtered;
    });

    // filter/sort/search changed → start the table from the top page again
    watch(filteredItems, () => {
      renderLimit.value = PAGE_ROWS;
    });

    const dateWiseCounts = computed(() => {
      const counts = {};

      filteredItems.value.forEach((item) => {
        // โชว์เป็น YYYY-MM-DD
        const d = item.orderdate ? String(item.orderdate).split("T")[0] : "";
        if (!d) return;
        counts[d] = (counts[d] || 0) + 1;
      });

      return Object.entries(counts)
        .map(([date, count]) => ({ date, count }))
        .sort((a, b) => new Date(a.date) - new Date(b.date));
    });

    /* =========================
     * Events
     * ========================= */
    const handleSearch = (searchText) => {
      textInput.value = searchText;
      // ✅ ไม่ต้อง loadData() แล้ว (เดี๋ยวเปลืองและทำให้กระตุก)
    };

    const handleSort = (columnId) => {
      if (sortConfig.value.column === columnId) {
        // Toggle direction if same column
        sortConfig.value.direction = sortConfig.value.direction === 'asc' ? 'desc' : 'asc';
      } else {
        // Set new column with ascending direction
        sortConfig.value.column = columnId;
        sortConfig.value.direction = 'asc';
      }
    };

    const onSelectedUpdate = (newValue) => {
      selected.value = newValue;
      isItemSelected.value = selected.value.length > 0;
    };

    const searchDate = () => {
      // ✅ เก็บค่าที่เป็น local date เท่านั้น
      if (startDate.value) localStorage.setItem("reprintStartDate", startDate.value);
      if (endDate.value) localStorage.setItem("reprintEndDate", endDate.value);
      loadData();
    };

    const clearDateFilter = () => {
      startDate.value = "";
      endDate.value = "";
      localStorage.removeItem("reprintStartDate");
      localStorage.removeItem("reprintEndDate");
      loadData();
    };

    const clearInvnoFilter = () => {
      invnoMin.value = "";
      invnoMax.value = "";
    };

    /* =========================
     * Print
     * ========================= */
    const openPrint = (ids, path = "/online/print/copy") => {
      const PRINT_API = import.meta.env.VITE_API_BASE_URL + path;

      const form = document.createElement("form");
      form.method = "POST";
      form.action = PRINT_API;
      form.target = "_blank";

      const input = document.createElement("input");
      input.type = "hidden";
      input.name = "checklist";
      input.value = JSON.stringify(ids);

      form.appendChild(input);
      document.body.appendChild(form);
      form.submit();
      document.body.removeChild(form);
    };

    const printCopy = () => {
      if (!selected.value.length) {
        Swal.fire({
          icon: "warning",
          title: "กรุณาเลือกรายการ",
          text: "โปรดเลือกรายการที่ต้องการพิมพ์สำเนา",
        });
        return;
      }

      Swal.fire({
        icon: "info",
        title: "กำลังเปิดหน้าพิมพ์",
        text: `กำลังพิมพ์ ${selected.value.length} ใบ...`,
        showConfirmButton: false,
        allowOutsideClick: false,
      });

      openPrint(selected.value);

      setTimeout(() => Swal.close(), 500);
    };

    // พิมพ์ต้นฉบับซ้ำ: ใช้ endpoint ที่ไม่ออกเลข invno ใหม่
    const printOriginal = () => {
      if (!selected.value.length) {
        Swal.fire({
          icon: "warning",
          title: "กรุณาเลือกรายการ",
          text: "โปรดเลือกรายการที่ต้องการพิมพ์ต้นฉบับ",
        });
        return;
      }

      Swal.fire({
        icon: "info",
        title: "กำลังเปิดหน้าพิมพ์",
        text: `กำลังพิมพ์ต้นฉบับ ${selected.value.length} ใบ...`,
        showConfirmButton: false,
        allowOutsideClick: false,
      });

      openPrint(selected.value, "/online/print/original-reprint");

      setTimeout(() => Swal.close(), 500);
    };

    const printAll = () => {
      if (!filteredItems.value.length) {
        Swal.fire({
          icon: "warning",
          title: "ไม่มีข้อมูล",
          text: "ไม่พบรายการที่สามารถพิมพ์ได้",
        });
        return;
      }

      Swal.fire({
        icon: "info",
        title: "กำลังเปิดหน้าพิมพ์",
        text: `กำลังพิมพ์ ${filteredItems.value.length} ใบ...`,
        showConfirmButton: false,
        allowOutsideClick: false,
      });

      openPrint(filteredItems.value.map((item) => item.id));

      setTimeout(() => Swal.close(), 500);
    };

    const printSummary = () => {
      if (!selected.value.length) {
        Swal.fire({
          icon: "warning",
          title: "กรุณาเลือกรายการ",
          text: "โปรดเลือกรายการก่อน",
        });
        return;
      }

      const selectedOrders = orders.value.filter((o) => selected.value.includes(o.id));
      if (!saveSummaryData(selectedOrders)) {
        Swal.fire({ icon: "error", title: "เปิดใบรวมไม่ได้", text: "ข้อมูลมากเกินไป ลองเลือกรายการให้น้อยลง" });
        return;
      }
      window.open(import.meta.env.BASE_URL + "onlineManage/order/summary", "_blank");

    };

    /* =========================
     * Mounted / Unmounted
     * ========================= */
    let observer = null;

    onMounted(async () => {
      checkSidebarState();

      // ✅ โหลดค่าที่เคยเลือกไว้
      const savedStartDate = localStorage.getItem("reprintStartDate");
      const savedEndDate = localStorage.getItem("reprintEndDate");

      if (savedStartDate && savedEndDate) {
        startDate.value = savedStartDate;
        endDate.value = savedEndDate;
      } else {
        // ✅ default: วันแรกของเดือน -> วันนี้ (แบบ local date ไม่ใช้ toISOString)
        const now = new Date();
        const firstDay = new Date(now.getFullYear(), now.getMonth(), 1);

        startDate.value = formatLocalDate(firstDay);
        endDate.value = formatLocalDate(now);

        // ✅ เก็บแบบ local
        localStorage.setItem("reprintStartDate", startDate.value);
        localStorage.setItem("reprintEndDate", endDate.value);
      }

      await loadData();

      observer = new MutationObserver(checkSidebarState);
      observer.observe(document.body, {
        attributes: true,
        subtree: true,
        attributeFilter: ["class"],
      });
    });

    const formatDateTime = (iso) => {
      if (!iso) return "-";
      const d = new Date(iso);
      return d.toLocaleString("th-TH", {
        day: "2-digit",
        month: "2-digit",
        year: "numeric",
        hour: "2-digit",
        minute: "2-digit",
      });
    };

    onUnmounted(() => {
      if (observer) observer.disconnect();
    });

    return {
      store,
      isCollapsed,
      orders,
      tableColumns,
      startDate,
      endDate,
      invnoMin,
      invnoMax,
      isLoading,
      textInput,
      selected,
      isItemSelected,
      filteredItems,
      dateWiseCounts,
      clearDateFilter,
      clearInvnoFilter,
      searchDate,
      handleSearch,
      handleSort,
      onSelectedUpdate,
      printCopy,
      printOriginal,
      printAll,
      renderLimit,
      onTableScroll,
      detailOrder,
      openDetail,
      closeDetail,
      printSummary,
      formatDateTime,
      exportExcel,
      sortConfig,
    };
  },
};
</script>

<style scoped>
/* Car Animation */
@keyframes carMove {
  0% {
    transform: translateX(-100%);
  }

  50% {
    transform: translateX(250%);
  }

  100% {
    transform: translateX(-100%);
  }
}

@keyframes dustEffect {
  0% {
    transform: translateX(0) scale(0);
    opacity: 0;
  }

  50% {
    opacity: 0.6;
  }

  100% {
    transform: translateX(60px) scale(1);
    opacity: 0;
  }
}

.animate-car {
  animation: carMove 4s ease-in-out infinite;
}

.animate-dust {
  animation: dustEffect 1s ease-out infinite;
  animation-delay: 0.5s;
}

.animate-car .absolute.-bottom-1 {
  animation: spin 0.5s linear infinite;
}

@keyframes spin {
  from {
    transform: rotate(0deg);
  }

  to {
    transform: rotate(360deg);
  }
}

/* Custom Scrollbar */
.scrollbar-thin::-webkit-scrollbar {
  width: 6px;
}

.scrollbar-thin::-webkit-scrollbar-track {
  background: #f1f5f9;
  border-radius: 3px;
}

.scrollbar-thin::-webkit-scrollbar-thumb {
  background: #cbd5e1;
  border-radius: 3px;
  transition: background 0.2s ease;
}

.scrollbar-thin::-webkit-scrollbar-thumb:hover {
  background: #94a3b8;
}

/* Dropdown Enhancements */
.dropdown-enter-active,
.dropdown-leave-active {
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

.dropdown-enter-from,
.dropdown-leave-to {
  opacity: 0;
  transform: translateY(-10px) scale(0.95);
}

/* Glassmorphism effect */
.backdrop-blur-sm {
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
}

/* Enhanced shadows */
.shadow-2xl {
  box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.25);
}

/* Smooth transitions */
* {
  transition-property: all;
  transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
}

.hover\:scale-105:hover {
  transform: scale(1.05);
}

.hover\:shadow-xl:hover {
  box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
}
</style>
