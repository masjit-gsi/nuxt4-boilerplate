<script setup lang="ts">
import { ref, computed } from "vue";

// --- Mock Data ---
const hosts = [
  { id: 1, full_name: "Budi Santoso", department: "IT" },
  { id: 2, full_name: "Siti Rahmawati", department: "HR" },
];

const tempCards = [
  { id: 101, number: "TEMP-VISITOR-001", status: "available" },
  { id: 102, number: "TEMP-VISITOR-002", status: "available" },
  { id: 103, number: "TEMP-VISITOR-003", status: "available" },
];

const existingVisitors = [
  { id: 1, name: "John Doe", type: "KTP", number: "3201123456780001" },
  { id: 2, name: "Jane Smith", type: "Passport", number: "A12345678" },
];

// --- State ---
const visitorMode = ref<'new' | 'existing'>('new');
const selectedVisitorId = ref<number | null>(null);

const rfidMode = ref<'select' | 'scan'>('select');
const scannedNumber = ref('');

const form = ref({
  visitor_name: "",
  identity_type: "KTP",
  identity_number: "",
  host_id: null as number | null,
  purpose: "",
  card_id: null as number | null,
  check_in: new Date().toISOString().slice(0, 16),
});

const errors = ref({
  visitor_name: false,
  card_id: false,
  host_id: false,
});

// --- Logic ---
const handleScan = () => {
  const found = tempCards.find(c => c.number === scannedNumber.value);
  if (found) {
    form.value.card_id = found.id;
    alert(`Card Found: ${found.number}`);
  } else {
    alert("Card not found or not available!");
    form.value.card_id = null;
  }
};

watch(selectedVisitorId, (newId) => {
  if (newId) {
    const visitor = existingVisitors.find(v => v.id === newId);
    if (visitor) {
      form.value.visitor_name = visitor.name;
      form.value.identity_type = visitor.type;
      form.value.identity_number = visitor.number;
    }
  } else {
     // Optional: Reset form? Or keep it? keeping it allows editing.
  }
});

const submit = () => {
    errors.value.visitor_name = !form.value.visitor_name;
    errors.value.card_id = !form.value.card_id;
    errors.value.host_id = !form.value.host_id;

    if(!errors.value.visitor_name && !errors.value.card_id && !errors.value.host_id) {
        alert("Visitor Registered Successfully!");
    }
}
</script>

<template>
  <div class="bg-white rounded-xl shadow-sm border border-slate-200 overflow-hidden">
    <!-- Header -->
    <div class="px-6 py-5 border-b border-slate-100 bg-slate-50 flex justify-between items-center">
      <div>
        <h2 class="text-lg font-bold text-slate-800">Visitor Registration</h2>
        <p class="text-sm text-slate-500 mt-0.5">Register guest and assign temporary access card</p>
      </div>
      <span class="inline-flex items-center px-2.5 py-1 rounded-full text-xs font-semibold bg-blue-100 text-blue-700">
        Temporary Access
      </span>
    </div>

    <!-- Form Body -->
    <div class="p-6 grid grid-cols-1 md:grid-cols-2 gap-8">
      
      <!-- Column 1: Visitor Info -->
      <div class="space-y-6">
        <!-- Visitor Mode Toggle -->
        <div class="flex items-center justify-between">
           <h3 class="text-xs font-semibold uppercase tracking-wider text-slate-400">Visitor Details</h3>
           <div class="flex bg-slate-100 p-1 rounded-lg">
              <button 
                @click="visitorMode = 'new'"
                class="px-3 py-1 text-xs font-medium rounded-md transition-all"
                :class="visitorMode === 'new' ? 'bg-white text-slate-900 shadow-sm' : 'text-slate-500 hover:text-slate-700'"
              >
                New Visitor
              </button>
              <button 
                @click="visitorMode = 'existing'"
                class="px-3 py-1 text-xs font-medium rounded-md transition-all"
                :class="visitorMode === 'existing' ? 'bg-white text-slate-900 shadow-sm' : 'text-slate-500 hover:text-slate-700'"
              >
                Existing
              </button>
           </div>
        </div>
        
        <!-- Mode: Existing Visitor Select -->
        <div v-show="visitorMode === 'existing'" class="space-y-1.5 animate-fade-in">
          <label class="block text-sm font-medium text-slate-700">Select Visitor</label>
           <div class="relative">
             <select 
               v-model="selectedVisitorId" 
               class="w-full pl-3 pr-10 py-2.5 bg-white border border-slate-300 rounded-lg outline-none appearance-none transition-shadow focus:ring-2 focus:ring-blue-100 focus:border-blue-400"
             >
               <option :value="null">-- Search Previous Visitor --</option>
               <option v-for="v in existingVisitors" :key="v.id" :value="v.id">
                 {{ v.name }} - {{ v.number }}
               </option>
             </select>
              <div class="absolute inset-y-0 right-0 flex items-center px-3 pointer-events-none text-slate-500">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
             </div>
           </div>
           <p class="text-xs text-slate-500">Details will be auto-filled</p>
        </div>

        <!-- Visitor Name -->
        <div class="space-y-1.5">
          <label class="block text-sm font-medium text-slate-700">Visitor Name <span class="text-red-500">*</span></label>
          <input 
            v-model="form.visitor_name"
            type="text"
            placeholder="Full Name"
            class="w-full px-3 py-2.5 bg-white border rounded-lg outline-none transition-shadow focus:ring-2 focus:ring-blue-100 focus:border-blue-400"
            :class="errors.visitor_name ? 'border-red-300 focus:border-red-500 focus:ring-red-100' : 'border-slate-300'"
            :readonly="visitorMode === 'existing' && !!selectedVisitorId"
          />
        </div>

        <!-- Identity -->
        <div class="grid grid-cols-3 gap-3">
           <div class="col-span-1 space-y-1.5">
             <label class="block text-sm font-medium text-slate-700">Type</label>
             <select 
                v-model="form.identity_type" 
                class="w-full px-2 py-2.5 bg-white border border-slate-300 rounded-lg outline-none"
                :disabled="visitorMode === 'existing' && !!selectedVisitorId"
              >
               <option value="KTP">KTP</option>
               <option value="SIM">SIM</option>
               <option value="Passport">Passport</option>
             </select>
           </div>
           <div class="col-span-2 space-y-1.5">
             <label class="block text-sm font-medium text-slate-700">Identity Number</label>
             <input 
                type="text" 
                v-model="form.identity_number" 
                placeholder="No. Identitas" 
                class="w-full px-3 py-2.5 bg-white border border-slate-300 rounded-lg outline-none focus:ring-2 focus:ring-slate-100 focus:border-slate-400"
                :readonly="visitorMode === 'existing' && !!selectedVisitorId"
              />
           </div>
        </div>

        <!-- Host Employee -->
        <div class="space-y-1.5">
          <label class="block text-sm font-medium text-slate-700">Host Employee <span class="text-red-500">*</span></label>
          <div class="relative">
            <select 
              v-model="form.host_id" 
              class="w-full pl-3 pr-10 py-2.5 bg-white border rounded-lg outline-none appearance-none transition-shadow focus:ring-2 focus:ring-blue-100 focus:border-blue-400"
              :class="errors.host_id ? 'border-red-300 focus:border-red-500 focus:ring-red-100' : 'border-slate-300'"
            >
              <option :value="null">-- Select Host --</option>
              <option v-for="h in hosts" :key="h.id" :value="h.id">
                {{ h.full_name }} ({{ h.department }})
              </option>
            </select>
             <div class="absolute inset-y-0 right-0 flex items-center px-3 pointer-events-none text-slate-500">
               <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
            </div>
          </div>
        </div>

      </div>

      <!-- Column 2: Visit & Card -->
      <div class="space-y-6">
        <h3 class="text-xs font-semibold uppercase tracking-wider text-slate-400 mb-4">Visit & Access</h3>
        
        <!-- Purpose -->
        <div class="space-y-1.5">
           <label class="block text-sm font-medium text-slate-700">Purpose of Visit</label>
           <textarea 
             v-model="form.purpose"
             rows="3"
             placeholder="e.g. Meeting, Interview..."
             class="w-full px-3 py-2.5 bg-white border border-slate-300 rounded-lg outline-none focus:ring-2 focus:ring-slate-100 focus:border-slate-400 resize-none"
           ></textarea>
        </div>

        <!-- RFID Card -->
        <div class="space-y-3">
           <div class="flex items-center justify-between">
              <label class="block text-sm font-medium text-slate-700">Temporary Card <span class="text-red-500">*</span></label>
              <!-- RFID Mode Toggle -->
              <div class="flex bg-slate-100 p-1 rounded-lg">
                <button 
                  @click="rfidMode = 'select'"
                  class="px-3 py-1 text-xs font-medium rounded-md transition-all"
                  :class="rfidMode === 'select' ? 'bg-white text-slate-900 shadow-sm' : 'text-slate-500 hover:text-slate-700'"
                >
                  Select
                </button>
                <button 
                  @click="rfidMode = 'scan'"
                  class="px-3 py-1 text-xs font-medium rounded-md transition-all"
                  :class="rfidMode === 'scan' ? 'bg-white text-slate-900 shadow-sm' : 'text-slate-500 hover:text-slate-700'"
                >
                  Scan
                </button>
             </div>
           </div>

           <!-- Mode: Select -->
           <div v-if="rfidMode === 'select'" class="relative animate-fade-in">
            <select 
              v-model="form.card_id" 
              class="w-full pl-3 pr-10 py-2.5 bg-white border rounded-lg outline-none appearance-none transition-shadow focus:ring-2 focus:ring-blue-100 focus:border-blue-400"
              :class="errors.card_id ? 'border-red-300 focus:border-red-500 focus:ring-red-100' : 'border-slate-300'"
            >
              <option :value="null">-- Select Temporary Card --</option>
              <option v-for="card in tempCards" :key="card.id" :value="card.id">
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
               placeholder="Tab temporary card..." 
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

          <div v-if="rfidMode === 'select'" class="flex items-center gap-2 mt-1">
             <span class="inline-flex items-center px-2 py-0.5 rounded text-[10px] font-bold uppercase bg-blue-100 text-blue-700 tracking-wide">
                Temporary
             </span>
          </div>
        </div>

        <!-- Check-in Time -->
        <div class="space-y-1.5">
           <label class="block text-sm font-medium text-slate-700">Check-in Time</label>
           <input 
             v-model="form.check_in"
             type="datetime-local" 
             class="w-full px-3 py-2.5 bg-white border border-slate-300 rounded-lg outline-none focus:ring-2 focus:ring-slate-100 focus:border-slate-400 text-slate-800"
           />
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
        class="px-5 py-2 text-sm font-medium text-white bg-blue-600 hover:bg-blue-700 rounded-lg shadow-sm hover:shadow hover:shadow-blue-200 transition-all active:scale-95"
       >
         Register & Assign
       </button>
    </div>
  </div>
</template>
