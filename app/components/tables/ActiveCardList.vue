<script setup lang="ts">
import { ref } from "vue";

// --- Mock Data ---
const activeAssignments = ref([
  { id: 1, card_number: "RFID-002-EMP", holder_name: "Budi Santoso", type: "Employee", assigned_at: "2024-03-20 08:30", status: "Active" },
  { id: 2, card_number: "TEMP-VISITOR-015", holder_name: "John Smith", type: "Visitor", assigned_at: "2024-03-20 09:15", status: "Active" },
  { id: 3, card_number: "RFID-005-EMP", holder_name: "Andi Saputra", type: "Employee", assigned_at: "2024-03-19 14:00", status: "Active" },
  { id: 4, card_number: "TEMP-VISITOR-018", holder_name: "Sarah Jones", type: "Visitor", assigned_at: "2024-03-20 10:00", status: "Active" },
  { id: 5, card_number: "RFID-008-EMP", holder_name: "Michael Brown", type: "Employee", assigned_at: "2024-01-15 08:00", status: "Active" },
]);

// --- Actions ---
const releaseCard = (id: number) => {
    if(confirm("Are you sure you want to release this card?")) {
        activeAssignments.value = activeAssignments.value.filter(a => a.id !== id);
    }
}
</script>

<template>
  <div class="bg-white rounded-xl shadow-sm border border-slate-200 overflow-hidden">
    <div class="px-6 py-5 border-b border-slate-100 bg-slate-50 flex justify-between items-center">
      <h2 class="text-lg font-bold text-slate-800">Active Card Assignments</h2>
       <div class="relative">
          <input type="text" placeholder="Search card..." class="pl-9 pr-3 py-1.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-slate-200">
           <svg class="w-4 h-4 text-slate-400 absolute left-3 top-2" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"></path></svg>
       </div>
    </div>
    
    <div class="overflow-x-auto">
      <table class="w-full text-left text-sm text-slate-600">
        <thead class="bg-slate-50 border-b border-slate-100 text-xs uppercase text-slate-500 font-semibold tracking-wider">
          <tr>
            <th class="px-6 py-3">Card Number</th>
            <th class="px-6 py-3">Holder Name</th>
            <th class="px-6 py-3">Type</th>
            <th class="px-6 py-3">Assigned At</th>
            <th class="px-6 py-3">Status</th>
            <th class="px-6 py-3 text-right">Action</th>
          </tr>
        </thead>
        <tbody class="divide-y divide-slate-100">
          <tr v-for="item in activeAssignments" :key="item.id" class="hover:bg-slate-50/50 transition-colors">
            <td class="px-6 py-4 font-medium text-slate-900">{{ item.card_number }}</td>
            <td class="px-6 py-4">
                <div class="flex items-center gap-3">
                    <div class="w-8 h-8 rounded-full bg-slate-200 flex items-center justify-center text-xs font-bold text-slate-600">
                        {{ item.holder_name.charAt(0) }}
                    </div>
                    {{ item.holder_name }}
                </div>
            </td>
            <td class="px-6 py-4">
                <span 
                    class="inline-flex items-center px-2 py-0.5 rounded text-xs font-medium border"
                    :class="item.type === 'Visitor' ? 'bg-blue-50 text-blue-700 border-blue-100' : 'bg-slate-50 text-slate-700 border-slate-200'"
                >
                    {{ item.type }}
                </span>
            </td>
            <td class="px-6 py-4 text-slate-500">{{ item.assigned_at }}</td>
            <td class="px-6 py-4">
               <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-xs font-medium bg-green-50 text-green-700 border border-green-100">
                   <span class="w-1.5 h-1.5 rounded-full bg-green-500"></span>
                   {{ item.status }}
               </span>
            </td>
            <td class="px-6 py-4 text-right">
                <button 
                    @click="releaseCard(item.id)"
                    class="text-xs font-medium text-red-600 hover:text-red-800 hover:underline transition-colors"
                >
                    Release / Check-out
                </button>
            </td>
          </tr>
          <tr v-if="activeAssignments.length === 0">
              <td colspan="6" class="px-6 py-8 text-center text-slate-400">
                  No active assignments found.
              </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>
