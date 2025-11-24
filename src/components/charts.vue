<template>
  <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-6">
    <div
      class="bg-base-100 p-6 rounded-xl shadow-md dark:bg-white/5 dark:backdrop-blur-md dark:[--webkit-backdrop-filter:blur(10px)] dark:border-white/20"
    >
      <h2 class="text-lg font-semibold mb-4">Monthly Revenue</h2>
      <Line
        :data="revenuChartData"
        :options="LineChartOptions"
        class="max-h-[300px]"
        :key="lineChartKey"
      />
    </div>
    <!-- animated chart -->
    <div
      class="bg-base-100 p-6 pr-2 pl-2 rounded-xl shadow-md dark:bg-white/1 dark:backdrop-blur-md dark:[--webkit-backdrop-filter:blur(10px)] dark:border-white/20"
    >
      <h2 class="text-lg font-semibold mb-5 pl-5">Revenue Sources</h2>
      <Doughnut
        :data="doughnutChartData"
        :options="doughnutChartOptions"
        class="max-h-[300px]"
        :key="doughnutKey"
      ></Doughnut>
    </div>
  </div>
</template>
<script setup>
import { ref } from "vue";
import { Doughnut, Line } from "vue-chartjs";
import { onMounted } from "vue";
import {
  Chart as ChartsJS,
  Title,
  Tooltip,
  Legend,
  LineElement,
  CategoryScale,
  LinearScale,
  PointElement,
  ArcElement,
} from "chart.js";

ChartsJS.register(
  Title,
  Tooltip,
  Legend,
  LineElement,
  CategoryScale,
  LinearScale,
  PointElement,
  ArcElement
);
const doughnutKey = ref(0);
const doughnutChartData = ref({
  labels: ["Products", "Services", "Subscription", "Consulting"],
  datasets: [
    {
      data: [23, 25, 20, 50],
      backgroundColor: ["#4635B1", "#E82561", "#ECE852", "#FFA24C"],
      borderWidth: 0,
      hoverOffset: 10,
    },
  ],
});
const revenuChartData = ref({
  labels: ["Jan", "Feb", "Mar", "Apr", "May", "Jun"],
  datasets: [
    {
      label: "revenue ($)",
      data: [1200, 19200, 3000, 5400, 20000, 30300],
      fill: false,
      backgroundColor: "#E82561",
      borderColor: "#E82561",
      tension: 0.4,
    },
  ],
});
const doughnutChartOptions = ref({
  responsive: true,
  maintainAspectRatio: false,
  cutout: "60%",
  animations: {
    duration: 1000,
    easing: "easeOutQuart",
    animateScale: true,
    animateRoute: true,
  },
  plugins: {
    legend: {
      position: "right",
      labels: {
        color: "#64748b",
        boxWidth: 12,
        padding: 16,
      },
    },
    Tooltip: {
      callbacks: {
        label: function (context) {
          return `${context.label}:${context.raw}`;
        },
      },
    },
  },
});
const LineChartOptions = ref({
  responsive: true,
  maintainAspectRatio: false,
  animations: {
    tension: {
      loop: false,
    },
  },
  plugins: {
    legend: {
      labels: {
        color: "#64748b",
      },
    },
  },
  scales: {
    x: {
      grid: {
        color: "rgba(0,0,0,0.1)",
      },
      ticks: {
        color: "#64748b",
      },
    },
    y: {
      grid: {
        color: "rgba(0,0,0,0.1)",
      },
      ticks: {
        color: "#64748b",
      },
    },
  },
});

const lineChartKey = ref(0);

onMounted(() => {
  lineChartKey.value++;
  doughnutKey.value++;
});
</script>
