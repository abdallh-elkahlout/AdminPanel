<template>
  <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mb-6">
    <div
      v-for="(stat, index) in statsData"
      :key="stat"
      class="stats bg-base-100 shadow dark:bg-whtie/5 dark:backdropb-blur-md dark:[--webkit-backdrop-filter:blur(10px)] dark:border-white/20"
    >
      <div class="stat">
        <div class="stat-title">
          {{ stat.title }}
        </div>
        <div class="stat-value">
          {{ stat.value }}
        </div>
        <div
          class="stat-desc"
          :class="{
            'text-green-500': isPositiveChange(stat.desc),
            'text-red-500': !isPositiveChange(stat.desc),
          }"
        >
          {{ stat.desc }}
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";
const statsData = ref([
  {
    title: "Title Users",
    value: "12.123",
    desc: "↗ 14% from last month",
  },
  {
    title: "Revenue",
    value: "$42.431",
    desc: "↗ 34% from last month",
  },
  {
    title: "New Orders",
    value: "44",
    desc: "↙ 4% from last month",
  },
  {
    title: "Active Project",
    value: "78",
    desc: "↗ 8% from last month",
  },
]);
const isPositiveChange = (desc) => {
  return desc.includes("↗");
};
</script>
