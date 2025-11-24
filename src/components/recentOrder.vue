<template>
  <div
    class="card bg-base-100 shadow dark:bg-white/5 dark:backdrop-blur-md dark:[--webkit-backdrop-filter:blur(100) dark:border:white/50]"
  >
    <div class="card-body">
      <h2 class="card-title">Recent Orders</h2>
      <div class="overflow-x-auto">
        <table class="table">
          <thead>
            <tr>
              <th>Order Id</th>
              <th>Customer</th>
              <th>Date</th>
              <th>Amount</th>
              <th>Status</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="(order, index) in recentOrders" :key="index">
              <td>{{ order.id }}</td>
              <td>{{ order.customer }}</td>
              <td>{{ order.date }}</td>
              <td>{{ order.amount }}</td>
              <td>
                <span :class="['badge', getStatusClass(order.status)]">
                  {{ order.status }}
                </span>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
      <div class="card-actions justify-end mt-4">
        <button class="btn btn-primary">View All</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";

const recentOrders = ref([
  {
    id: "#12345",
    customer: "John Doe",
    date: "24-04-2024",
    amount: "$100",
    status: "Completed",
  },
  {
    id: "#12346",
    customer: "Hari Wid",
    date: "24-04-2024",
    amount: "$320",
    status: "Pending",
  },
  {
    id: "#12347",
    customer: "Mars Doe",
    date: "22-01-2021",
    amount: "$280",
    status: "Completed",
  },
  {
    id: "#12345",
    customer: "mai joe",
    date: "15-12-2024",
    status: "Cancelled",
  },
]);

function getStatusClass(status) {
  const statusMap = {
    Completed:
      "bg-green-100 text-green-800 dark:bg-green-900/40 dark:text-green-100",
    Pending:
      "bg-yellow-100 text-yellow-800 dark:bg-yellow-900/40 dark:text-yellow-100",
    Cancelled: "bg-red-100 text-red-800 dark:bg-red-900/40 dark:text-red-100",
  };
  return statusMap[status] || "bg-neutral-200 text-neutral-800";
}
</script>
