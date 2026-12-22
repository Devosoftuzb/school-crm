<template>
  <section class="px-2 pt-4 pb-24">
    <!-- Sarlavha va filtrlar -->
    <div
      class="flex flex-col gap-4 p-4 mb-4 shadow rounded-xl xl:flex-row xl:items-center xl:justify-between"
      :class="navbar.userNav ? 'bg-slate-900 text-white' : 'bg-white'"
    >
      <div>
        <h1 class="text-lg font-bold text-blue-700">Qarzdorlar</h1>
        <p class="text-xs" :class="muted">
          {{ monthLabel(filter.month) }} {{ filter.year }} · bugun
          {{ formatDate(state.today) }}
        </p>
      </div>
      <div
        class="flex flex-col gap-3 sm:flex-row sm:flex-wrap sm:items-center"
        :class="{ darkForm: navbar.userNav }"
      >
        <select v-model="filter.year" :class="inputCls" aria-label="Yil">
          <option v-for="y in years" :key="y" :value="y">{{ y }}</option>
        </select>
        <select v-model="filter.month" :class="inputCls" aria-label="Oy">
          <option v-for="(name, i) in MONTHS" :key="i" :value="pad(i + 1)">
            {{ name }}
          </option>
        </select>
        <select v-model="filter.group_id" :class="inputCls" aria-label="Guruh">
          <option value="">Barcha guruhlar</option>
          <option v-for="g in state.groups" :key="g.id" :value="String(g.id)">
            {{ g.name }}
          </option>
        </select>
        <div class="relative">
          <i
            class="absolute text-lg -translate-y-1/2 bx bx-search left-3 top-1/2 text-slate-400"
          ></i>
          <input
            v-model="state.search"
            type="search"
            :class="[inputCls, 'pl-9 sm:w-60']"
            placeholder="Ism yoki telefon..."
          />
        </div>
        <button
          @click="exportExcel"
          :disabled="state.exporting || !state.pagination.total_count"
          class="inline-flex items-center justify-center gap-2 px-4 py-2.5 text-sm font-medium text-white rounded-xl bg-gradient-to-r from-green-600 to-emerald-500 disabled:opacity-50"
        >
          <i class="bx bxs-file-export"></i>
          {{ state.exporting ? "Yuklanmoqda..." : "Excel" }}
        </button>
      </div>
    </div>

    <!-- Bo'limlar -->
    <div class="grid gap-4 mb-4 md:grid-cols-3">
      <button
        v-for="tab in TABS"
        :key="tab.type"
        @click="setType(tab.type)"
        class="relative p-5 overflow-hidden text-left transition border-2 shadow rounded-2xl"
        :class="[
          navbar.userNav ? 'bg-slate-900 text-white' : 'bg-white',
          filter.type === tab.type
            ? tab.ring
            : navbar.userNav
              ? 'border-slate-800 hover:border-slate-600'
              : 'border-transparent hover:border-slate-200',
        ]"
      >
        <div class="flex items-start justify-between gap-3">
          <div>
            <p class="text-sm font-semibold" :class="tab.text">
              {{ tab.title }}
            </p>
            <p class="mt-1 text-xs" :class="muted">{{ tab.hint }}</p>
          </div>
          <span
            class="flex items-center justify-center w-11 h-11 text-2xl rounded-xl shrink-0"
            :class="tab.icon"
          >
            <i :class="tab.bx"></i>
          </span>
        </div>
        <div class="flex items-end justify-between mt-4">
          <p class="text-3xl font-bold">
            {{ state.summary[tab.type]?.count ?? 0
            }}<span class="ml-1 text-sm font-medium" :class="muted">ta</span>
          </p>
          <p class="text-sm font-semibold" :class="tab.text">
            {{ sum(state.summary[tab.type]?.debt ?? 0) }}
          </p>
        </div>
      </button>
    </div>

    <!-- Jadval -->
    <div
      class="overflow-hidden shadow rounded-xl"
      :class="navbar.userNav ? 'bg-slate-900 text-white' : 'bg-white'"
    >
      <div class="overflow-x-auto">
        <table class="w-full text-sm text-left">
          <thead
            class="text-xs text-white uppercase bg-gradient-to-r from-blue-700 to-indigo-600"
          >
            <tr>
              <th class="px-4 py-3 text-center">#</th>
              <th class="px-4 py-3">O'quvchi</th>
              <th class="px-4 py-3">Guruh</th>
              <th v-if="filter.type === 'due'" class="px-4 py-3 text-center">
                Oy
              </th>
              <th class="px-4 py-3">To'langan</th>
              <th class="px-4 py-3 text-right">Qarz</th>
              <th class="px-4 py-3">Va'da</th>
              <th v-if="canPay" class="px-4 py-3"></th>
            </tr>
          </thead>
          <tbody v-show="!state.loading">
            <tr
              v-for="(i, index) in state.records"
              :key="`${i.student_id}:${i.group_id}:${i.year}:${i.month}`"
              class="border-b last:border-b-0"
              :class="
                navbar.userNav
                  ? 'border-slate-800 hover:bg-slate-800'
                  : 'hover:bg-slate-50'
              "
            >
              <td class="px-4 py-3 text-center" :class="muted">
                {{ (state.pagination.currentPage - 1) * LIMIT + index + 1 }}
              </td>
              <td class="px-4 py-3 whitespace-nowrap">
                <button
                  @click="openStudent(i)"
                  class="font-semibold hover:text-blue-600 hover:underline"
                >
                  {{ i.student_name }}
                </button>
                <p class="flex items-center gap-2 text-xs" :class="muted">
                  <span>{{ i.parents_phone_number || i.phone_number }}</span>
                  <span
                    v-if="i.has_bot"
                    title="Ota-ona botga ulangan"
                    class="inline-flex items-center gap-0.5 px-1.5 rounded bg-sky-100 text-sky-700"
                    ><i class="bx bxl-telegram"></i>bot</span
                  >
                </p>
              </td>
              <td class="px-4 py-3 whitespace-nowrap">
                <p class="font-medium">{{ i.group_name }}</p>
                <p class="text-xs" :class="muted">{{ i.teacher_name }}</p>
              </td>
              <td
                v-if="filter.type === 'due'"
                class="px-4 py-3 text-center whitespace-nowrap"
              >
                {{ monthLabel(i.month) }} {{ i.year }}
              </td>
              <td class="px-4 py-3 min-w-[190px]">
                <div class="flex justify-between text-xs">
                  <span>{{ sum(i.paid) }}</span>
                  <span :class="muted">{{ sum(i.price) }}</span>
                </div>
                <div
                  class="h-2 mt-1 overflow-hidden rounded-full"
                  :class="navbar.userNav ? 'bg-slate-700' : 'bg-slate-100'"
                >
                  <div
                    class="h-full rounded-full"
                    :class="i.paid ? 'bg-orange-400' : 'bg-red-400'"
                    :style="{ width: progress(i) + '%' }"
                  ></div>
                </div>
                <p class="mt-1 text-xs" :class="muted">
                  {{ i.paid ? "Qisman to'lagan" : "To'lamagan" }}
                  <span v-if="i.discount">
                    · chegirma {{ sum(i.discount) }}</span
                  >
                </p>
              </td>
              <td
                class="px-4 py-3 font-bold text-right text-red-600 whitespace-nowrap"
              >
                {{ sum(i.debt) }}
              </td>
              <td class="px-4 py-3 min-w-[170px]">
                <template v-if="i.promise">
                  <p class="flex items-center gap-2 whitespace-nowrap">
                    <span class="font-medium">{{
                      formatDate(i.promise.due_date)
                    }}</span>
                    <span
                      class="px-2 py-0.5 text-xs font-semibold rounded-full"
                      :class="dueBadge(i.promise).cls"
                      >{{ dueBadge(i.promise).text }}</span
                    >
                  </p>
                  <p class="text-xs" :class="muted">{{ i.promise.reason }}</p>
                </template>
                <span v-else :class="muted">—</span>
              </td>
              <td v-if="canPay" class="px-4 py-3 text-right whitespace-nowrap">
                <button
                  @click="pay(i)"
                  class="px-4 py-2 text-sm font-medium text-white rounded-xl bg-gradient-to-r from-green-600 to-emerald-500 hover:opacity-90"
                >
                  To'lov qilish
                </button>
              </td>
            </tr>
          </tbody>
        </table>
        <div v-if="state.loading" class="p-6">
          <Placeholder2 />
        </div>
        <div
          v-else-if="!state.records.length"
          class="flex flex-col items-center gap-2 p-16 text-center"
          :class="muted"
        >
          <i class="text-5xl text-green-500 bx bx-check-circle"></i>
          <p class="text-lg font-medium">{{ emptyText }}</p>
        </div>
      </div>

      <nav
        v-if="state.pagination.total_pages > 1"
        class="flex items-center justify-between p-4 text-sm"
      >
        <button
          @click="go(-1)"
          :disabled="state.pagination.currentPage <= 1"
          class="px-5 py-2 font-semibold border rounded-xl disabled:opacity-40"
        >
          Oldingi
        </button>
        <span>
          {{ state.pagination.currentPage }} /
          {{ state.pagination.total_pages }} sahifa ·
          {{ state.pagination.total_count }} ta
        </span>
        <button
          @click="go(1)"
          :disabled="
            state.pagination.currentPage >= state.pagination.total_pages
          "
          class="px-5 py-2 font-semibold border rounded-xl disabled:opacity-40"
        >
          Keyingi
        </button>
      </nav>
    </div>
  </section>
</template>

<script setup>
import { computed, onMounted, reactive, watch } from "vue";
import { useRoute, useRouter } from "vue-router";
import * as XLSX from "xlsx";
import axios from "@/services/axios";
import { Placeholder2 } from "../../components";
import { useNavStore } from "../../stores/toggle";
import { useNotificationStore } from "../../stores/notification";

const LIMIT = 15;
const MONTHS = [
  "Yanvar",
  "Fevral",
  "Mart",
  "Aprel",
  "May",
  "Iyun",
  "Iyul",
  "Avgust",
  "Sentabr",
  "Oktabr",
  "Noyabr",
  "Dekabr",
];
const TABS = [
  {
    type: "all",
    title: "Qarzdorlar",
    hint: "Tanlangan oyda to'liq to'lamaganlar",
    bx: "bx bxs-error-circle",
    text: "text-red-600",
    icon: "bg-red-100 text-red-600",
    ring: "border-red-500",
  },
  {
    type: "partial",
    title: "Qisman to'laganlar",
    hint: "To'lov qilgan, lekin qarzi qolgan",
    bx: "bx bxs-pie-chart-alt",
    text: "text-orange-500",
    icon: "bg-orange-100 text-orange-500",
    ring: "border-orange-400",
  },
  {
    type: "due",
    title: "To'lov vaqti kelganlar",
    hint: "Va'da qilingan sana bugun yoki o'tib ketgan",
    bx: "bx bxs-alarm-exclamation",
    text: "text-violet-600",
    icon: "bg-violet-100 text-violet-600",
    ring: "border-violet-500",
  },
];

const navbar = useNavStore();
const notification = useNotificationStore();
const route = useRoute();
const router = useRouter();

const role = localStorage.getItem("role");
const schoolId = localStorage.getItem("school_id");
const userId = localStorage.getItem("id");
const canPay = role === "_ad_sch_";
const headers = () => ({
  Authorization: `Bearer ${localStorage.getItem("token")}`,
});

const pad = (n) => String(n).padStart(2, "0");
const now = new Date(Date.now() + 5 * 3600 * 1000); // Toshkent vaqti
const thisYear = now.getUTCFullYear();
const years = Array.from({ length: 5 }, (_, i) => String(thisYear - 3 + i));

// Filtrlar URL'da saqlanadi: to'lovdan qaytganda o'sha ro'yxat ochiladi
const filter = reactive({
  type: TABS.some((t) => t.type === route.query.type)
    ? route.query.type
    : "all",
  year: route.query.year || String(thisYear),
  month: route.query.month || pad(now.getUTCMonth() + 1),
  group_id: route.query.group_id || "",
  q: route.query.q || "",
  page: Number(route.query.page) || 1,
});

const state = reactive({
  records: [],
  summary: {},
  pagination: { currentPage: 1, total_pages: 0, total_count: 0 },
  today: now.toISOString().slice(0, 10),
  groups: [],
  search: filter.q,
  loading: true,
  exporting: false,
  searchTimer: null,
});

const muted = computed(() =>
  navbar.userNav ? "text-slate-400" : "text-slate-500",
);
const inputCls =
  "bg-gray-50 border border-gray-300 text-gray-900 text-sm rounded-xl focus:ring-blue-600 focus:border-blue-600 block w-full sm:w-auto p-2.5";
const emptyText = computed(
  () =>
    ({
      all: "Bu oyda qarzdorlar yo'q",
      partial: "Qisman to'laganlar yo'q",
      due: "To'lov vaqti kelgan o'quvchilar yo'q",
    })[filter.type],
);

const sum = (n) => `${Number(n || 0).toLocaleString("uz-UZ")} so'm`;
const monthLabel = (m) => MONTHS[Number(m) - 1] || m;
const formatDate = (d) =>
  d ? d.slice(0, 10).split("-").reverse().join(".") : "";
const progress = (i) =>
  i.price ? Math.min(100, Math.round((i.paid / i.price) * 100)) : 0;
const dueBadge = (p) => {
  if (p.due_date > state.today)
    return { text: "kutilmoqda", cls: "bg-slate-100 text-slate-600" };
  if (p.overdue_days === 0)
    return { text: "bugun", cls: "bg-violet-100 text-violet-700" };
  return {
    text: `${p.overdue_days} kun o'tdi`,
    cls: "bg-red-100 text-red-700",
  };
};

const params = (extra = {}) => ({
  school_id: schoolId,
  type: filter.type,
  year: filter.year,
  month: filter.month,
  ...(filter.group_id && { group_id: filter.group_id }),
  ...(filter.q && { search: filter.q }),
  ...(role === "_tch_sch_" && { employee_id: userId }),
  limit: LIMIT,
  ...extra,
});

const load = async () => {
  state.loading = true;
  try {
    const { data } = await axios.get("/v1/payment/debtors", {
      params: params({ page: filter.page }),
      headers: headers(),
    });
    Object.assign(state, {
      records: data.data.records,
      summary: data.data.summary,
      pagination: data.data.pagination,
      today: data.data.today,
    });
  } catch {
    notification.warning(
      "Xatolik! Nimadir noto'g'ri. Internetni tekshirib qaytadan urinib ko'ring!",
    );
  } finally {
    state.loading = false;
  }
};

const loadGroups = async () => {
  const url =
    role === "_tch_sch_"
      ? `/v1/group/teacher/${schoolId}/${userId}`
      : `/v1/group/add/${schoolId}`;
  try {
    const { data } = await axios.get(url, { headers: headers() });
    state.groups = Array.isArray(data) ? data : [];
  } catch {
    state.groups = [];
  }
};

const setType = (type) => {
  filter.type = type;
  filter.page = 1;
};
const go = (step) => {
  filter.page = state.pagination.currentPage + step;
};

watch(
  () => [filter.year, filter.month, filter.group_id],
  () => (filter.page = 1),
);
watch(
  () => state.search,
  (value) => {
    clearTimeout(state.searchTimer);
    state.searchTimer = setTimeout(() => {
      filter.q = value.trim();
      filter.page = 1;
    }, 350);
  },
);
watch(
  filter,
  () => {
    router.replace({
      query: Object.fromEntries(
        Object.entries(filter).filter(([, v]) => v !== "" && v !== null),
      ),
    });
    load();
  },
  { deep: true },
);

const openStudent = (i) =>
  router.push(
    `/students/${i.student_id}/${i.student_name.split(" ").join("_").toLowerCase()}`,
  );

// To'lov oynasi "To'lovlar" sahifasida ochiladi, so'ng shu yerga qaytadi
const pay = (i) =>
  router.push({
    path: "/payment",
    query: {
      pay: "1",
      student_id: i.student_id,
      student_name: i.student_name,
      group_id: i.group_id,
      group_name: i.group_name,
      teacher_name: i.teacher_name,
      group_start_date: i.group_start_date,
      price: i.price,
      debt: i.debt,
      year: i.year,
      month: i.month,
      back: router.currentRoute.value.fullPath,
    },
  });

const exportExcel = async () => {
  state.exporting = true;
  try {
    const { data } = await axios.get("/v1/payment/debtors", {
      params: params({ export: true }),
      headers: headers(),
    });
    const rows = data.data.records.map((i, index) => ({
      "№": index + 1,
      "O'quvchi": i.student_name,
      "Ota-ona telefoni": i.parents_phone_number,
      Guruh: i.group_name,
      "O'qituvchi": i.teacher_name,
      Oy: `${monthLabel(i.month)} ${i.year}`,
      "Kurs narxi": i.price,
      "To'langan": i.paid,
      Chegirma: i.discount,
      Qarz: i.debt,
      "Va'da sanasi": i.promise ? formatDate(i.promise.due_date) : "",
      Sabab: i.promise?.reason || "",
    }));
    const sheet = XLSX.utils.json_to_sheet(rows);
    sheet["!cols"] = [6, 26, 18, 20, 22, 16, 14, 14, 12, 14, 14, 30].map(
      (wch) => ({ wch }),
    );
    const book = XLSX.utils.book_new();
    const tab = TABS.find((t) => t.type === filter.type);
    XLSX.utils.book_append_sheet(book, sheet, tab.title.slice(0, 31));
    XLSX.writeFile(
      book,
      `${tab.title.replace(/\W+/g, "_")}_${filter.year}_${filter.month}.xlsx`,
    );
  } catch {
    notification.warning("Excel faylni yaratib bo'lmadi");
  } finally {
    state.exporting = false;
  }
};

onMounted(() => {
  loadGroups();
  load();
});
</script>

<style lang="scss" scoped>
.darkForm {
  select,
  input {
    background-color: #1e293b;
    color: white;
    border-color: #334155;
  }
}
</style>
