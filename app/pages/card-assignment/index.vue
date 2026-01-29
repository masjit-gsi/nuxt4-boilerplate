<script setup lang="ts">
import { ref } from 'vue';

definePageMeta({
  layout: 'admin',
  title: 'Card Assignment',
  breadcrumb: [
    { label: 'Access Control', to: '#' },
    { label: 'Card Assignment', to: '/card-assignment' }
  ]
})

const activeTab = ref('employee'); // employee | visitor | list

const tabs = [
    { id: 'employee', label: 'Assign Employee', icon: 'M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z' },
    { id: 'visitor', label: 'Visitor Registration', icon: 'M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z' },
    { id: 'list', label: 'Active Card List', icon: 'M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2' }
];
</script>

<template>
  <div class="space-y-6">
    <!-- Header -->
    <div class="flex flex-col md:flex-row md:items-center justify-between gap-4">
      <div>
        <h1 class="text-2xl font-bold text-slate-900 dark:text-white">RFID Card Management</h1>
        <p class="text-slate-500 dark:text-slate-400 mt-1">
          Manage employee cards, visitor access, and monitor active assignments.
        </p>
      </div>
    </div>

    <!-- Tabs Navigation -->
    <div class="border-b border-slate-200">
        <nav class="-mb-px flex space-x-8" aria-label="Tabs">
            <button 
                v-for="tab in tabs" 
                :key="tab.id"
                @click="activeTab = tab.id"
                class="whitespace-nowrap py-4 px-1 border-b-2 font-medium text-sm flex items-center gap-2 transition-colors"
                :class="activeTab === tab.id ? 'border-slate-900 text-slate-900' : 'border-transparent text-slate-500 hover:text-slate-700 hover:border-slate-300'"
            >
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" :d="tab.icon"></path></svg>
                {{ tab.label }}
            </button>
        </nav>
    </div>

    <!-- Tab Content -->
    <div class="min-h-[400px]">
        <Transition name="fade" mode="out-in">
            <FormsAssignEmployeeForm v-if="activeTab === 'employee'" />
            <FormsVisitorRegistrationForm v-else-if="activeTab === 'visitor'" />
            <TablesActiveCardList v-else-if="activeTab === 'list'" />
        </Transition>
    </div>

  </div>
</template>

<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.2s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
