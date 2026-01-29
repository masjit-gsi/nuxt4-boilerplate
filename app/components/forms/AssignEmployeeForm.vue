<script setup lang="ts">
import { ref, computed, watch } from "vue";

// --- Mock Data ---
const personnelList = [
  { id: 1, full_name: "Budi Santoso", department: "IT", type: "Permanent" },
  { id: 2, full_name: "Siti Rahmawati", department: "HR", type: "Contract" },
  { id: 3, full_name: "Andi Saputra", department: "Finance", type: "Permanent" },
];

const identities = [
  { id: 101, personnel_id: 1, type: "KTP", number: "3509xxxxxxxx0001" },
  { id: 102, personnel_id: 1, type: "SIM", number: "1234-5678" },
  { id: 201, personnel_id: 2, type: "KTP", number: "3201xxxxxxxx0002" },
];

const cards = [
  { id: 1, number: "RFID-001-EMP", status: "available" },
  { id: 3, number: "RFID-003-EMP", status: "available" },
  { id: 5, number: "RFID-005-EMP", status: "available" },
];

// --- State ---
const form = ref({
  personnel_id: null as number | null,
  identity_id: null as number | null,
  card_id: null as number | null,
  assigned_at: new Date().toISOString().slice(0, 16),
  is_active: true,
});

const errors = ref({
  personnel_id: false,
  card_id: false,
});

// --- Logic ---
const rfidMode = ref<'select' | 'scan'>('select');
const scannedNumber = ref('');

const availableIdentities = computed(() => 
  identities.filter(i => i.personnel_id === form.value.personnel_id)
);

const availableCards = computed(() => cards.filter(c => c.status === "available"));

const handleScan = () => {
  const found = availableCards.value.find(c => c.number === scannedNumber.value);
  if (found) {
    form.value.card_id = found.id;
    alert(`Card Found: ${found.number}`);
  } else {
    alert("Card not found or not available!");
    form.value.card_id = null;
  }
};

watch(() => form.value.personnel_id, () => {
  form.value.identity_id = null;
  // Auto select first identity if available
  const ids = availableIdentities.value;
  if(ids.length > 0) form.value.identity_id = ids[0].id;
});

const submit = () => {
    errors.value.personnel_id = !form.value.personnel_id;
    errors.value.card_id = !form.value.card_id;

    if(!errors.value.personnel_id && !errors.value.card_id) {
        alert("Card Assigned Successfully!");
    }
}
</script>

<template>
  <div class="bg-white rounded-xl shadow-sm border border-slate-200 overflow-hidden">
    <!-- Header -->
    <div class="px-6 py-5 border-b border-slate-100 bg-slate-50 flex justify-between items-center">
      <div>
        <h2 class="text-lg font-bold text-slate-800">Assign RFID Card (Employee)</h2>
        <p class="text-sm text-slate-500 mt-0.5">Link physical card to permanent or contract employees</p>
      </div>
    </div>

    <!-- Form Body -->
    <div class="p-6 grid grid-cols-1 md:grid-cols-2 gap-8">
      
      <!-- Column 1: Employee Details -->
      <div class="space-y-6">
        <h3 class="text-xs font-semibold uppercase tracking-wider text-slate-400 mb-4">Employee Information</h3>
        
        <!-- Employee Select -->
        <div class="space-y-1.5">
          <label class="block text-sm font-medium text-slate-700">Select Employee <span class="text-red-500">*</span></label>
          <div class="relative">
            <select 
              v-model="form.personnel_id" 
              class="w-full pl-3 pr-10 py-2.5 bg-white border rounded-lg outline-none appearance-none transition-shadow focus:ring-2 focus:ring-slate-900/10 focus:border-slate-400"
              :class="errors.personnel_id ? 'border-red-300 focus:border-red-500 focus:ring-red-100' : 'border-slate-300'"
            >
              <option :value="null">-- Search Employee --</option>
              <option v-for="p in personnelList" :key="p.id" :value="p.id">
                {{ p.full_name }} ({{ p.department }})
              </option>
            </select>
            <div class="absolute inset-y-0 right-0 flex items-center px-3 pointer-events-none text-slate-500">
               <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
            </div>
          </div>
          <p class="text-xs text-slate-500">Select employee from database</p>
        </div>

        <!-- Identity Select -->
        <div class="space-y-1.5">
          <label class="block text-sm font-medium text-slate-700">Identity Used</label>
           <div class="relative">
            <select 
              v-model="form.identity_id"
              :disabled="!form.personnel_id"
              class="w-full pl-3 pr-10 py-2.5 bg-white border border-slate-300 rounded-lg outline-none appearance-none disabled:bg-slate-100 disabled:text-slate-400"
            >
              <option :value="null">-- Select Identity --</option>
              <option v-for="id in availableIdentities" :key="id.id" :value="id.id">
                {{ id.type }} - {{ id.number }}
              </option>
            </select>
             <div class="absolute inset-y-0 right-0 flex items-center px-3 pointer-events-none text-slate-500">
               <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
            </div>
          </div>
          <p class="text-xs text-slate-500">Main identity document for verification</p>
        </div>
      </div>

      <!-- Column 2: Card Details -->
      <div class="space-y-6">
        <h3 class="text-xs font-semibold uppercase tracking-wider text-slate-400 mb-4">Assignment Details</h3>

        <!-- RFID Card Select -->
        <div class="space-y-1.5">
        <!-- RFID Card Select -->
        <div class="space-y-3">
          <div class="flex items-center justify-between">
            <label class="block text-sm font-medium text-slate-700">RFID Card <span class="text-red-500">*</span></label>
            
            <!-- Toggle Mode -->
            <div class="flex bg-slate-100 p-1 rounded-lg">
                <button 
                  @click="rfidMode = 'select'"
                  class="px-3 py-1 text-xs font-medium rounded-md transition-all"
                  :class="rfidMode === 'select' ? 'bg-white text-slate-900 shadow-sm' : 'text-slate-500 hover:text-slate-700'"
                >
                  Select Manual
                </button>
                <button 
                  @click="rfidMode = 'scan'"
                  class="px-3 py-1 text-xs font-medium rounded-md transition-all"
                  :class="rfidMode === 'scan' ? 'bg-white text-slate-900 shadow-sm' : 'text-slate-500 hover:text-slate-700'"
                >
                  Scan Card
                </button>
            </div>
          </div>

           <!-- Mode: Select -->
           <div v-if="rfidMode === 'select'" class="relative animate-fade-in">
            <select 
              v-model="form.card_id" 
              class="w-full pl-3 pr-10 py-2.5 bg-white border rounded-lg outline-none appearance-none transition-shadow focus:ring-2 focus:ring-slate-900/10 focus:border-slate-400"
              :class="errors.card_id ? 'border-red-300 focus:border-red-500 focus:ring-red-100' : 'border-slate-300'"
            >
              <option :value="null">-- Select Available Card --</option>
              <option v-for="card in availableCards" :key="card.id" :value="card.id">
                 {{ card.number }}
              </option>
            </select>
             <div class="absolute inset-y-0 right-0 flex items-center px-3 pointer-events-none text-slate-500">
               <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
            </div>
          </div>

          <!-- Mode: Scan -->
          <div v-else class="flex gap-2 animate-fade-in">
             <input 
               v-model="scannedNumber"
               type="text" 
               placeholder="Tab card on reader..." 
               class="flex-1 px-3 py-2.5 bg-white border border-slate-300 rounded-lg outline-none focus:ring-2 focus:ring-slate-900/10 focus:border-slate-400"
               @keyup.enter="handleScan"
               autofocus
             />
             <button 
               @click="handleScan"
               class="px-4 py-2 bg-slate-900 text-white text-sm font-medium rounded-lg hover:bg-slate-800 transition-colors"
             >
               Scan
             </button>
          </div>
          
           <!-- Helper Text -->
           <div v-if="rfidMode === 'select'" class="flex items-center gap-2 mt-1">
              <span class="inline-flex items-center px-2 py-0.5 rounded text-[10px] font-bold uppercase bg-green-100 text-green-700 tracking-wide">Available</span>
              <span class="text-xs text-slate-500">Displaying valid cards only</span>
           </div>
           <div v-else class="mt-1">
              <p class="text-xs text-slate-500">Focus on the input field and tap your card</p>
           </div>
        </div>
          
          <div class="flex items-center gap-2 mt-1">
             <span class="inline-flex items-center px-2 py-0.5 rounded text-[10px] font-bold uppercase bg-green-100 text-green-700 tracking-wide">
                Available
             </span>
             <span class="text-xs text-slate-500">Displaying valid cards only</span>
          </div>
        </div>

        <!-- Assigned At -->
        <div class="space-y-1.5">
           <label class="block text-sm font-medium text-slate-700">Assigned At</label>
           <input 
             v-model="form.assigned_at"
             type="datetime-local" 
             class="w-full px-3 py-2.5 bg-white border border-slate-300 rounded-lg outline-none focus:ring-2 focus:ring-slate-900/10 focus:border-slate-400 text-slate-800"
           />
        </div>

        <!-- Status -->
        <div class="pt-2">
           <label class="inline-flex items-center cursor-pointer">
              <input type="checkbox" v-model="form.is_active" class="w-4 h-4 text-slate-900 border-slate-300 rounded focus:ring-slate-900">
              <span class="ml-2 text-sm font-medium text-slate-700">Active Assignment</span>
           </label>
           <p class="text-xs text-slate-500 ml-6 mt-0.5">Card will be immediately valid for access</p>
        </div>

      </div>
    </div>

    <!-- Actions -->
    <div class="px-6 py-4 bg-slate-50 border-t border-slate-100 flex items-center justify-end gap-3">
       <button class="px-4 py-2 text-sm font-medium text-slate-600 hover:text-slate-800 hover:bg-slate-200 rounded-lg transition-colors">
         Cancel
       </button>
       <button 
        @click="submit"
        class="px-5 py-2 text-sm font-medium text-white bg-slate-900 hover:bg-slate-800 rounded-lg shadow-sm hover:shadow transition-all active:scale-95"
       >
         Assign Card
       </button>
    </div>
  </div>
</template>
