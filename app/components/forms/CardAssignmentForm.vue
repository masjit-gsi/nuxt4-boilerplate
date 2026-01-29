<script setup lang="ts">
import { ref, computed, watch } from "vue";

// --- Mock Data ---
const personnelList = [
  {
    id: 1,
    full_name: "Budi Santoso",
    personnel_type: "regular",
    department: "IT",
    avatar: "https://i.pravatar.cc/150?u=budi",
  },
  {
    id: 2,
    full_name: "Siti Rahmawati",
    personnel_type: "regular",
    department: "HR",
    avatar: "https://i.pravatar.cc/150?u=siti",
  },
  {
    id: 3,
    full_name: "John Doe (Visitor)",
    personnel_type: "guest",
    department: "External",
    avatar: null,
  },
];

const identitiesList = [
  { id: 101, personnel_id: 1, type: "KTP", number: "3509123456780001" },
  { id: 102, personnel_id: 1, type: "SIM", number: "1234-5678-9012" },
  { id: 201, personnel_id: 2, type: "KTP", number: "3201123456780002" },
  { id: 301, personnel_id: 3, type: "Passport", number: "A12345678" },
];

const rfidCards = [
  { id: 1, number: "RFID-001-2024", status: "available" },
  { id: 2, number: "RFID-002-2024", status: "assigned" },
  { id: 3, number: "RFID-003-2024", status: "available" },
  { id: 4, number: "RFID-TEMP-001", status: "available" },
];

// --- Form State ---
const form = ref({
  employee_id: null as number | null,
  identity_id: null as number | null,
  rfid_card_id: null as number | null,
  is_temporary: false,
  assigned_at: new Date().toISOString().slice(0, 16), // datetime-local format
  is_active: true,
  // Visitor fields
  visitor_host_id: null as number | null,
  visitor_purpose: "",
  visitor_check_in: "",
});

// --- Computed & Logic ---

const selectedEmployee = computed(() =>
  personnelList.find((p) => p.id === form.value.employee_id)
);

const isVisitor = computed(
  () => selectedEmployee.value?.personnel_type === "guest"
);

const availableIdentities = computed(() =>
  identitiesList.filter((i) => i.personnel_id === form.value.employee_id)
);

const availableCards = computed(() =>
  rfidCards.filter((c) => c.status === "available")
);

const selectedCard = computed(() =>
  rfidCards.find((c) => c.id === form.value.rfid_card_id)
);

// Reset dependent fields when employee changes
watch(
  () => form.value.employee_id,
  () => {
    form.value.identity_id = null;
    form.value.visitor_host_id = null;
    form.value.visitor_purpose = "";
  }
);
</script>

<template>
  <div class="w-full">
    <div class="bg-white dark:bg-slate-900 rounded-xl shadow-sm border border-slate-200 dark:border-slate-800 overflow-hidden">
      
      <!-- Header -->
      <div class="px-6 py-4 border-b border-slate-200 dark:border-slate-800 bg-slate-50 dark:bg-slate-900/50 flex justify-between items-center">
        <div>
          <h2 class="text-lg font-semibold text-slate-900 dark:text-white">
            Assign RFID Card
          </h2>
          <p class="text-sm text-slate-500 dark:text-slate-400">
            Link a physical card to an employee or visitor
          </p>
        </div>
        <div class="hidden sm:block">
           <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium bg-blue-100 text-blue-800 dark:bg-blue-900 dark:text-blue-200">
             New Assignment
           </span>
        </div>
      </div>

      <div class="p-6 grid grid-cols-1 lg:grid-cols-2 gap-8">
        
        <!-- LEFT COLUMN: Employee Info -->
        <div class="space-y-6">
          <div class="flex items-center gap-3 mb-2">
            <div class="w-8 h-8 rounded-full bg-primary-100 text-primary-600 dark:bg-primary-900/30 dark:text-primary-400 flex items-center justify-center font-bold text-sm">1</div>
            <h3 class="text-sm font-semibold uppercase tracking-wider text-slate-500 dark:text-slate-400">Employee Information</h3>
          </div>

          <!-- Employee Dropdown -->
          <div class="space-y-1.5">
            <label class="block text-sm font-medium text-slate-700 dark:text-slate-300">
              Select Employee <span class="text-red-500">*</span>
            </label>
            <div class="relative">
               <select
                v-model="form.employee_id"
                class="w-full pl-3 pr-10 py-2.5 bg-white dark:bg-slate-950 border border-slate-300 dark:border-slate-700 rounded-lg focus:ring-2 focus:ring-primary-500 focus:border-primary-500 outline-none transition-shadow appearance-none"
                :class="{'border-red-300 focus:border-red-500 focus:ring-red-200': !form.employee_id}"
               >
                <option :value="null" disabled>-- Choose Personnel --</option>
                <option v-for="p in personnelList" :key="p.id" :value="p.id">
                  {{ p.full_name }} ({{ p.department }})
                </option>
              </select>
              <div class="absolute inset-y-0 right-0 flex items-center px-2 pointer-events-none text-slate-500">
                <svg class="h-4 w-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
              </div>
            </div>
          </div>

          <!-- Selected Employee Preview -->
          <div v-if="selectedEmployee" class="flex items-center gap-4 p-4 bg-slate-50 dark:bg-slate-800/50 rounded-lg border border-slate-100 dark:border-slate-800 animate-fade-in">
             <div class="shrink-0">
               <img 
                :src="selectedEmployee.avatar || `https://ui-avatars.com/api/?name=${selectedEmployee.full_name}&background=random`" 
                alt="Avatar" 
                class="w-12 h-12 rounded-full object-cover ring-2 ring-white dark:ring-slate-700 shadow-sm"
               />
             </div>
             <div>
               <p class="font-medium text-slate-900 dark:text-white">{{ selectedEmployee.full_name }}</p>
               <div class="flex gap-2 text-xs mt-0.5">
                  <span class="px-2 py-0.5 rounded text-slate-600 bg-slate-200 dark:bg-slate-700 dark:text-slate-300">{{ selectedEmployee.department }}</span>
                  <span 
                    class="px-2 py-0.5 rounded capitalize"
                    :class="selectedEmployee.personnel_type === 'guest' ? 'bg-amber-100 text-amber-700 dark:bg-amber-900/30 dark:text-amber-400' : 'bg-green-100 text-green-700 dark:bg-green-900/30 dark:text-green-400'"
                  >
                    {{ selectedEmployee.personnel_type }}
                  </span>
               </div>
             </div>
          </div>

          <!-- Identity Dropdown -->
          <div class="space-y-1.5">
            <label class="block text-sm font-medium text-slate-700 dark:text-slate-300">
              Identity Document
            </label>
            <div class="relative">
              <select
                v-model="form.identity_id"
                :disabled="!form.employee_id"
                class="w-full pl-3 pr-10 py-2.5 bg-white dark:bg-slate-950 border border-slate-300 dark:border-slate-700 rounded-lg focus:ring-2 focus:ring-primary-500 focus:border-primary-500 outline-none transition-shadow appearance-none disabled:bg-slate-100 dark:disabled:bg-slate-900 disabled:text-slate-400 disabled:cursor-not-allowed"
              >
                <option :value="null">-- Select Identity (Optional) --</option>
                <option v-for="id in availableIdentities" :key="id.id" :value="id.id">
                  {{ id.type }} - {{ id.number }}
                </option>
              </select>
               <div class="absolute inset-y-0 right-0 flex items-center px-2 pointer-events-none text-slate-500">
                <svg class="h-4 w-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
              </div>
            </div>
            <p v-if="!form.employee_id" class="text-xs text-slate-500">Please select an employee first.</p>
          </div>

        </div>

        <!-- RIGHT COLUMN: Card & Assignment Info -->
        <div class="space-y-8">
          
          <!-- Section 2: Card Info -->
          <div class="space-y-6">
             <div class="flex items-center gap-3 mb-2">
                <div class="w-8 h-8 rounded-full bg-primary-100 text-primary-600 dark:bg-primary-900/30 dark:text-primary-400 flex items-center justify-center font-bold text-sm">2</div>
                <h3 class="text-sm font-semibold uppercase tracking-wider text-slate-500 dark:text-slate-400">Card Configuration</h3>
             </div>

            <div class="grid grid-cols-1 gap-5">
               <!-- RFID Card Select -->
               <div class="space-y-1.5">
                <label class="block text-sm font-medium text-slate-700 dark:text-slate-300">
                  RFID Card <span class="text-red-500">*</span>
                </label>
                <div class="relative">
                  <select
                    v-model="form.rfid_card_id"
                    class="w-full pl-3 pr-10 py-2.5 bg-white dark:bg-slate-950 border border-slate-300 dark:border-slate-700 rounded-lg focus:ring-2 focus:ring-primary-500 focus:border-primary-500 outline-none transition-shadow appearance-none"
                  >
                    <option :value="null" disabled>-- Select Available Card --</option>
                    <option v-for="card in availableCards" :key="card.id" :value="card.id">
                      {{ card.number }}
                    </option>
                  </select>
                   <div class="absolute inset-y-0 right-0 flex items-center px-2 pointer-events-none text-slate-500">
                    <svg class="h-4 w-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                  </div>
                </div>
                 <!-- Status Badge Helper -->
                 <div v-if="selectedCard" class="mt-2 flex items-center gap-2">
                    <span class="inline-flex items-center px-2 py-0.5 rounded text-xs font-medium bg-green-100 text-green-800 dark:bg-green-900/30 dark:text-green-400">
                      <svg class="mr-1.5 h-2 w-2 text-green-400" fill="currentColor" viewBox="0 0 8 8"><circle cx="4" cy="4" r="3" /></svg>
                      Available
                    </span>
                    <span class="text-xs text-slate-500">Ready to assign</span>
                 </div>
               </div>

               <!-- Temporary Checkbox -->
               <div class="flex items-start">
                  <div class="flex items-center h-5">
                    <input
                      id="is_temporary"
                      v-model="form.is_temporary"
                      type="checkbox"
                      class="h-4 w-4 text-primary-600 border-slate-300 rounded focus:ring-primary-500 dark:border-slate-600 dark:bg-slate-800 cursor-pointer"
                    />
                  </div>
                  <div class="ml-3 text-sm">
                    <label for="is_temporary" class="font-medium text-slate-700 dark:text-slate-300 cursor-pointer">Temporary Card</label>
                    <p class="text-slate-500 dark:text-slate-400">Card will be returned after use (e.g., visitor pass)</p>
                  </div>
                </div>
            </div>
          </div>

          <!-- Section 3: Assignment Info -->
          <div class="space-y-6 pt-6 border-t border-slate-200 dark:border-slate-800">
             <div class="flex items-center gap-3 mb-2">
                <div class="w-8 h-8 rounded-full bg-primary-100 text-primary-600 dark:bg-primary-900/30 dark:text-primary-400 flex items-center justify-center font-bold text-sm">3</div>
                <h3 class="text-sm font-semibold uppercase tracking-wider text-slate-500 dark:text-slate-400">Assignment Details</h3>
             </div>

             <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
                <!-- Assigned At -->
                <div class="space-y-1.5">
                   <label class="block text-sm font-medium text-slate-700 dark:text-slate-300">Assigned Date</label>
                   <input 
                    v-model="form.assigned_at"
                    type="datetime-local" 
                    class="w-full px-3 py-2.5 bg-white dark:bg-slate-950 border border-slate-300 dark:border-slate-700 rounded-lg focus:ring-2 focus:ring-primary-500 focus:border-primary-500 outline-none text-slate-900 dark:text-white"
                   />
                </div>
                
                <!-- Released At (Disabled) -->
                <div class="space-y-1.5">
                   <label class="block text-sm font-medium text-slate-400 dark:text-slate-500">Released Date</label>
                   <input 
                    type="text" 
                    disabled 
                    placeholder="-" 
                    class="w-full px-3 py-2.5 bg-slate-100 dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-lg text-slate-400 cursor-not-allowed"
                   />
                </div>
             </div>
             
             <!-- Active Checkbox -->
             <div class="flex items-center">
                <input
                  id="is_active"
                  v-model="form.is_active"
                  type="checkbox"
                  class="h-4 w-4 text-primary-600 border-slate-300 rounded focus:ring-primary-500 dark:border-slate-600 dark:bg-slate-800 cursor-pointer"
                />
                <label for="is_active" class="ml-2 block text-sm font-medium text-slate-700 dark:text-slate-300 cursor-pointer">
                  Activate Assignment Immediately
                </label>
             </div>
          </div>

        </div>
      </div>
      
      <!-- Section 4: Visitor (Conditional) -->
      <div v-show="isVisitor" class="bg-amber-50 dark:bg-amber-900/10 border-t border-amber-100 dark:border-amber-900/20 p-6 animate-slide-down">
         <div class="flex items-start gap-4">
             <div class="p-2 bg-amber-100 text-amber-600 dark:bg-amber-900/30 dark:text-amber-400 rounded-lg shrink-0">
               <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197M13 7a4 4 0 11-8 0 4 4 0 018 0z"></path></svg>
             </div>
             <div class="flex-1 space-y-4">
                <h3 class="text-base font-semibold text-amber-900 dark:text-amber-400">Visitor Details</h3>
                
                <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                   <!-- Host Employee -->
                   <div class="space-y-1.5">
                      <label class="block text-sm font-medium text-slate-700 dark:text-slate-300">Host Employee</label>
                       <div class="relative">
                          <select
                            v-model="form.visitor_host_id"
                            class="w-full pl-3 pr-10 py-2.5 bg-white dark:bg-slate-950 border border-slate-300 dark:border-slate-700 rounded-lg focus:ring-2 focus:ring-amber-500 focus:border-amber-500 outline-none transition-shadow appearance-none"
                          >
                            <option :value="null">-- Select Host --</option>
                            <option v-for="p in personnelList.filter(x => x.personnel_type === 'regular')" :key="p.id" :value="p.id">
                              {{ p.full_name }}
                            </option>
                          </select>
                           <div class="absolute inset-y-0 right-0 flex items-center px-2 pointer-events-none text-slate-500">
                            <svg class="h-4 w-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                          </div>
                      </div>
                   </div>

                   <!-- Check-in Time -->
                   <div class="space-y-1.5">
                      <label class="block text-sm font-medium text-slate-700 dark:text-slate-300">Expected Check-in</label>
                      <input 
                        v-model="form.visitor_check_in"
                        type="datetime-local" 
                        class="w-full px-3 py-2.5 bg-white dark:bg-slate-950 border border-slate-300 dark:border-slate-700 rounded-lg focus:ring-2 focus:ring-amber-500 focus:border-amber-500 outline-none"
                      />
                   </div>
                   
                   <!-- Purpose -->
                   <div class="md:col-span-2 space-y-1.5">
                       <label class="block text-sm font-medium text-slate-700 dark:text-slate-300">Purpose of Visit</label>
                       <textarea 
                         v-model="form.visitor_purpose"
                         rows="2"
                         class="w-full px-3 py-2 bg-white dark:bg-slate-950 border border-slate-300 dark:border-slate-700 rounded-lg focus:ring-2 focus:ring-amber-500 focus:border-amber-500 outline-none resize-none"
                         placeholder="e.g. Meeting with IT Director"
                       ></textarea>
                   </div>
                </div>
             </div>
         </div>
      </div>
      
      <!-- Footer Actions -->
      <div class="bg-slate-50 dark:bg-slate-900/50 px-6 py-4 flex items-center justify-end gap-3 border-t border-slate-200 dark:border-slate-800">
        <button class="px-5 py-2.5 text-sm font-medium text-slate-700 dark:text-slate-300 hover:bg-white dark:hover:bg-slate-800 border border-slate-300 dark:border-slate-700 rounded-lg transition-colors shadow-sm">
          Cancel
        </button>
        <button class="px-5 py-2.5 text-sm font-medium text-white bg-primary-600 hover:bg-primary-700 rounded-lg shadow-md hover:shadow-lg transition-all active:scale-95 flex items-center gap-2">
           <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path></svg>
           Confirm Assignment
        </button>
      </div>

    </div>
  </div>
</template>

<style scoped>
.animate-fade-in {
  animation: fadeIn 0.3s ease-out;
}
.animate-slide-down {
  animation: slideDown 0.3s ease-out;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(5px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes slideDown {
  from { opacity: 0; transform: translateY(-10px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>
