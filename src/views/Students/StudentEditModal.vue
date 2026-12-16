<template>
  <div
    v-if="edit.toggle"
    class="fixed inset-0 z-50 flex items-start justify-center w-full h-full overflow-y-auto bg-[rgba(0,0,0,0.5)] sm:items-center"
  >
    <div class="relative w-full h-auto max-w-3xl p-4 m-auto">
      <div
        class="relative p-4 shadow rounded-xl sm:p-5"
        :class="navbar.userNav ? 'bg-slate-900' : 'bg-white'"
      >
        <div
          class="flex items-center justify-between pb-4 mb-4 border-b rounded-t sm:mb-5"
        >
          <h3
            class="text-lg"
            :class="navbar.userNav ? 'text-white' : 'text-black'"
          >
            O'quvchi ma'lumotlarini o'zgartirish
          </h3>
          <button
            @click="close"
            type="button"
            class="bg-transparent hover:bg-gray-200 rounded-xl text-sm p-1.5 ml-auto inline-flex items-center"
            :class="{ 'text-white': navbar.userNav }"
          >
            <i class="text-xl bx bx-x"></i>
            <span class="sr-only">Yopish</span>
          </button>
        </div>
        <form @submit.prevent="save" :class="{ darkForm: navbar.userNav }">
          <div class="grid gap-4 mb-4 font-medium sm:grid-cols-2">
            <div v-for="field in fields" :key="field.key">
              <label :for="`edit-${field.key}`" class="block mb-2 text-sm">{{
                field.label
              }}</label>
              <input
                v-model="edit[field.key]"
                type="text"
                :id="`edit-${field.key}`"
                class="bg-gray-50 border border-gray-300 text-sm rounded-xl focus:ring-blue-600 focus:border-blue-600 block w-full p-2.5"
                :placeholder="field.placeholder"
                required
              />
            </div>
          </div>

          <div
            v-if="canEditPrice && edit.groups.length"
            class="pt-4 mt-5 font-medium border-t"
          >
            <p
              class="mb-3 text-sm font-semibold"
              :class="navbar.userNav ? 'text-white' : 'text-black'"
            >
              O'quvchining oylik narxi
            </p>
            <div class="grid gap-4 sm:grid-cols-2">
              <div v-for="group in edit.groups" :key="group.id">
                <label :for="`edit-price-${group.id}`" class="block mb-2 text-sm">{{
                  group.name
                }}</label>
                <input
                  v-model="group.price"
                  type="number"
                  min="0"
                  step="1"
                  :id="`edit-price-${group.id}`"
                  class="bg-gray-50 border border-gray-300 text-sm rounded-xl focus:ring-blue-600 focus:border-blue-600 block w-full p-2.5"
                  :placeholder="String(group.groupPrice)"
                />
                <p
                  class="mt-1.5 text-xs"
                  :class="
                    isCustom(group)
                      ? 'text-orange-500'
                      : navbar.userNav
                        ? 'text-slate-400'
                        : 'text-slate-500'
                  "
                >
                  {{
                    isCustom(group) ? "Individual narx. Guruh" : "Guruh"
                  }}
                  narxi: {{ group.groupPrice.toLocaleString("uz-UZ") }} so'm
                  <button
                    v-if="isCustom(group)"
                    @click="group.price = group.groupPrice"
                    type="button"
                    class="ml-1 text-blue-600 underline"
                  >
                    Guruh narxiga qaytarish
                  </button>
                </p>
              </div>
            </div>
          </div>

          <div
            class="flex items-center justify-between w-full pt-5 mt-5 border-t"
          >
            <button
              @click="close"
              type="button"
              class="border inline-flex items-center bg-white hover:bg-red-700 hover:border-red-700 hover:text-white focus:ring-4 focus:outline-none focus:ring-red-300 font-medium rounded-xl text-sm px-5 py-2.5 text-center"
            >
              Bekor qilish
            </button>
            <button
              type="submit"
              :disabled="edit.saving"
              class="btnAdd text-white inline-flex items-center bg-[#4141eb] hover:bg-blue-600 focus:ring-4 focus:outline-none focus:ring-blue-500 font-medium rounded-xl text-sm px-5 py-2.5 text-center disabled:opacity-50"
            >
              O'zgartirish
            </button>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>

<script setup>
import { reactive } from "vue";
import axios from "@/services/axios";
import { useNavStore } from "../../stores/toggle";
import { useNotificationStore } from "../../stores/notification";

const emit = defineEmits(["saved"]);

const navbar = useNavStore();
const notification = useNotificationStore();

// Narxni faqat rahbar va administrator o'zgartiradi (backend ham shunday)
const canEditPrice = ["_ow_sch_", "_ad_sch_"].includes(
  localStorage.getItem("role"),
);

const fields = [
  {
    key: "parents_full_name",
    label: "Ota-ona ism familiyasi",
    placeholder: "Ota-ona ism familiyasi kiriting",
  },
  {
    key: "parents_phone_number",
    label: "Ota-ona raqami",
    placeholder: "Ota-ona raqamini kiriting",
  },
  { key: "full_name", label: "F . I . O", placeholder: "F . I . O" },
  {
    key: "phone_number",
    label: "Telefon raqami",
    placeholder: "Telefon raqamini kiriting",
  },
];

const edit = reactive({
  toggle: false,
  saving: false,
  id: "",
  groups: [],
});

const config = () => ({
  headers: { Authorization: `Bearer ${localStorage.getItem("token")}` },
});
const schoolId = () => localStorage.getItem("school_id");

const handleError = () =>
  notification.warning(
    "Xatolik! Nimadir noto'g'ri. Internetni tekshirib qaytadan urinib ko'ring!",
  );

// Bo'sh qoldirilsa guruh narxi amal qiladi
const priceValue = (group) =>
  group.price === "" || group.price === null
    ? group.groupPrice
    : Number(group.price);
const isCustom = (group) => priceValue(group) !== group.groupPrice;

const close = () => {
  edit.toggle = false;
};

const open = async (id) => {
  try {
    const { data } = await axios.get(
      `/v1/student/not/${schoolId()}/${id}`,
      config(),
    );
    fields.forEach(({ key }) => (edit[key] = data[key]));
    edit.id = id;
    edit.groups = (data.group || [])
      .filter((i) => i.group)
      .map((i) => {
        const groupPrice = Number(i.group.price);
        const price = i.price ?? groupPrice;
        return {
          id: i.id,
          name: i.group.name,
          groupPrice,
          price,
          savedPrice: price,
        };
      });
    edit.toggle = true;
  } catch {
    handleError();
  }
};

const save = async () => {
  if (edit.saving) return;
  edit.saving = true;

  try {
    await axios.put(
      `/v1/student/${schoolId()}/${edit.id}`,
      Object.fromEntries(fields.map(({ key }) => [key, edit[key]])),
      config(),
    );

    for (const group of edit.groups) {
      const price = priceValue(group);
      if (!canEditPrice || price === group.savedPrice) continue;
      await axios.put(
        `/v1/student-group/${schoolId()}/${group.id}`,
        { price },
        config(),
      );
      group.savedPrice = price;
    }

    notification.success("O'quvchi tahrirlandi");
    close();
    emit("saved");
  } catch {
    handleError();
  } finally {
    edit.saving = false;
  }
};

defineExpose({ open });
</script>

<style lang="scss" scoped>
.btnAdd {
  background-image: linear-gradient(to right, white -450%, #4141eb);
}

.darkForm {
  label {
    color: white;
  }
}
</style>
