<template>
  <div class="p-4 border border-red-400 rounded-xl">
    <p class="mb-4 text-sm font-semibold text-red-600">
      To'lov to'liq emas: {{ Number(remaining).toLocaleString("uz-UZ") }} so'm
      qoldi. To'lovni qabul qilish uchun sabab va muddatni kiriting.
    </p>
    <div class="grid gap-4 sm:grid-cols-2">
      <div>
        <label :for="`${idPrefix}-debt-reason`" class="block mb-2 text-sm"
          >Kam to'lash sababi</label
        >
        <input
          v-model="reason"
          :id="`${idPrefix}-debt-reason`"
          type="text"
          class="bg-gray-50 border border-gray-300 text-sm rounded-xl focus:ring-blue-600 focus:border-blue-600 block w-full py-3 p-2.5"
          placeholder="Sababni kiriting"
          required
        />
      </div>
      <div>
        <label :for="`${idPrefix}-debt-due-date`" class="block mb-2 text-sm"
          >Qolganini qachon to'laydi</label
        >
        <input
          v-model="dueDate"
          :id="`${idPrefix}-debt-due-date`"
          type="date"
          :min="minDate"
          class="bg-gray-50 border border-gray-300 text-sm rounded-xl focus:ring-blue-600 focus:border-blue-600 block w-full py-3 p-2.5"
          required
        />
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from "vue";

const props = defineProps({
  idPrefix: { type: String, required: true },
  remaining: { type: Number, default: 0 },
  modelReason: { type: String, default: "" },
  modelDueDate: { type: String, default: "" },
});
const emit = defineEmits(["update:modelReason", "update:modelDueDate"]);

const reason = computed({
  get: () => props.modelReason,
  set: (value) => emit("update:modelReason", value),
});
const dueDate = computed({
  get: () => props.modelDueDate,
  set: (value) => emit("update:modelDueDate", value),
});

// Backend kabi Toshkent vaqti (UTC+5) bo'yicha ertangi kun
const minDate = new Date(Date.now() + (24 + 5) * 60 * 60 * 1000)
  .toISOString()
  .slice(0, 10);
</script>
