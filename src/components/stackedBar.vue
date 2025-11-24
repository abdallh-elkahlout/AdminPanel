<template>
  <div
    class="bg-base-100 p-6 rounded-xl shadow-md dark:bg-white/5 dark:backdrop-blur-md dark:[--webkit-backdrop-filter:blur(10px)] dark:border-white/20 mb-6"
  >
    <h2 class="text-lg font-semibold mb-4">Product Performance By Region</h2>
    <Bar
      :data="stackedBarData"
      :options="stackedBarOptions"
      class="max-h-[400px]"
    />
  </div>
</template>
<script setup>
import { ref } from "vue";
import { Bar } from "vue-chartjs";
import {
  Chart as ChartsJS,
  Title,
  Tooltip,
  Legend,
  BarElement,
  CategoryScale,
  LinearScale,
} from "chart.js";

ChartsJS.register(
  Title,
  Tooltip,
  Legend,
  BarElement,
  CategoryScale,
  LinearScale
);

const stackedBarData = ref({
  labels: ["Q1", "Q2", "Q3", "Q4"],
  datasets: [
    {
      label: "North",
      data: [2200, 2200, 1400, 5200, 2000],
      fill: false,
      backgroundColor: "#463581",
      stack: "Region",
    },
    {
      label: "South",
      data: [3200, 3200, 2500, 1400, 2800],
      fill: false,
      backgroundColor: "#E82561",
      stack: "Region",
    },
    {
      label: "West",
      data: [2200, 2921, 2200, 2400, 1200],
      fill: false,
      backgroundColor: "#ECE852",
      stack: "Region",
    },
    {
      label: "East",
      data: [1400, 2000, 3400, 2400, 500],
      fill: false,
      backgroundColor: "#C47892",
      stack: "Region",
    },
  ],
});

const stackedBarOptions = ref({
  responsive: true,
  maintainAspectRatio: false,
  plugins: {
    title: {
      display: false,
    },
    legend: {
      position: "top",
      label: {
        color: "#64748b",
        boxWidth: 12,
        padding: 16,
        usePointStyle: true,
      },
    },
    Tooltip: {
      callback: {
        afterLabel: function (context) {
          const total = context.datset.data.reduce((a, b) => a + b, 0);
          const percentage = Math.round((context.raw / total) * 100);
          return `Contribution: ${percentage}%`;
        },
      },
    },
  },
  scales: {
    x: {
      stacked: true,
      grid: {
        display: false,
      },
      ticks: {
        color: "#64748b",
      },
    },
    y: {
        stacked:true,
      grid: {
        color: "rgba(0,0,0,0.1)",
      },
      ticks: {
        color: "#64748b",
        callback:function(value){
            return '$'+value.toLocaleString();
        }
      },
    },
  },
});
</script>
