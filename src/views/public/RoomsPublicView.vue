<script setup>
import { computed, onMounted, ref, watch } from 'vue';
import { fetchRooms } from '@/services/roomService';

const rooms = ref([]);
const isLoading = ref(true);
const searchQuery = ref('');
const typeFilter = ref('');
const statusFilter = ref('');
const backendUrl = import.meta.env.VITE_BACKEND_URL || '';
const currentPage = ref(1);
const pageSize = 6;

const fallbackRooms = [
  {
    id: 'suite-101',
    room_number: '101',
    type: 'Suite',
    description: 'Suite amplia con vistas panoramicas, cama king y balcon privado.',
    capacity: 2,
    price_per_night: 250000,
    status: 'disponible',
    amenities: ['Wi-Fi', 'Bano privado', 'TV'],
  },
  {
    id: 'doble-202',
    room_number: '202',
    type: 'Doble',
    description: 'Habitacion acogedora con camas dobles y decoracion moderna.',
    capacity: 2,
    price_per_night: 180000,
    status: 'disponible',
    amenities: ['Wi-Fi', 'Aire acondicionado', 'Desayuno'],
  },
  {
    id: 'familiar-305',
    room_number: '305',
    type: 'Familiar',
    description: 'Espacio amplio ideal para familias, con zonas confortables y iluminacion natural.',
    capacity: 4,
    price_per_night: 320000,
    status: 'disponible',
    amenities: ['Wi-Fi', 'TV', 'Minibar'],
  },
  {
    id: 'estandar-108',
    room_number: '108',
    type: 'Estandar',
    description: 'Habitacion practica y comoda para viajes de negocios o escapadas cortas.',
    capacity: 2,
    price_per_night: 150000,
    status: 'ocupada',
    amenities: ['Wi-Fi', 'Escritorio', 'Bano privado'],
  },
  {
    id: 'presidencial-401',
    room_number: '401',
    type: 'Suite Presidencial',
    description: 'Lujo y amplitud con sala independiente, jacuzzi y servicio premium.',
    capacity: 4,
    price_per_night: 520000,
    status: 'disponible',
    amenities: ['Jacuzzi', 'Sala privada', 'Room service'],
  },
  {
    id: 'cabana-12',
    room_number: '12',
    type: 'Cabana',
    description: 'Refugio tranquilo rodeado de naturaleza con terraza y zona de descanso.',
    capacity: 3,
    price_per_night: 280000,
    status: 'mantenimiento',
    amenities: ['Terraza', 'Wi-Fi', 'Vista natural'],
  },
  ...Array.from({ length: 24 }, (_, index) => {
    const types = ['Estandar', 'Doble', 'Suite', 'Familiar', 'Cabana', 'Suite Presidencial'];
    const statuses = ['disponible', 'disponible', 'disponible', 'ocupada', 'mantenimiento'];
    const roomNumber = 501 + index;
    const type = types[index % types.length];

    return {
      id: `habitacion-${roomNumber}`,
      room_number: String(roomNumber),
      type,
      description: `Habitacion ${type.toLowerCase()} con espacios confortables, decoracion cuidada y servicios pensados para una estancia agradable.`,
      capacity: type === 'Familiar' || type === 'Suite Presidencial' ? 4 : type === 'Cabana' ? 3 : 2,
      price_per_night: 150000 + (index % 5) * 70000,
      status: statuses[index % statuses.length],
      amenities: ['Wi-Fi', type === 'Cabana' ? 'Terraza' : 'Bano privado', 'TV'],
    };
  }),
];

const fallbackImages = [
  'https://images.unsplash.com/photo-1618773928121-c32242e63f39?auto=format&fit=crop&w=900&q=85',
  'https://images.unsplash.com/photo-1566665797739-1674de7a421a?auto=format&fit=crop&w=900&q=85',
  'https://images.unsplash.com/photo-1590490360182-c33d57733427?auto=format&fit=crop&w=900&q=85',
  'https://images.unsplash.com/photo-1631049307264-da0ec9d70304?auto=format&fit=crop&w=900&q=85',
  'https://images.unsplash.com/photo-1591088398332-8a7791972843?auto=format&fit=crop&w=900&q=85',
  'https://images.unsplash.com/photo-1578683010236-d716f9a3f461?auto=format&fit=crop&w=900&q=85',
];

const sourceRooms = computed(() => rooms.value.length ? rooms.value : fallbackRooms);

const roomTypes = computed(() => [
  ...new Set(sourceRooms.value.map(room => room.type).filter(Boolean)),
]);

const filteredRooms = computed(() => {
  const query = searchQuery.value.toLowerCase().trim();

  return sourceRooms.value.filter(room => {
    const searchableText = [
      room.room_number,
      room.type,
      room.description,
      ...(Array.isArray(room.amenities) ? room.amenities : []),
    ].join(' ').toLowerCase();

    return (!query || searchableText.includes(query))
      && (!typeFilter.value || room.type === typeFilter.value)
      && (!statusFilter.value || room.status === statusFilter.value);
  });
});

const totalPages = computed(() =>
  Math.max(1, Math.ceil(filteredRooms.value.length / pageSize)),
);

const paginatedRooms = computed(() => {
  const start = (currentPage.value - 1) * pageSize;
  return filteredRooms.value.slice(start, start + pageSize);
});

const visiblePages = computed(() => {
  if (totalPages.value <= 5) {
    return Array.from({ length: totalPages.value }, (_, index) => index + 1);
  }

  let start = currentPage.value - 2;
  if (start < 1) start = 1;
  if (start > totalPages.value - 4) start = totalPages.value - 4;

  return Array.from({ length: 5 }, (_, index) => start + index);
});

watch([searchQuery, typeFilter, statusFilter], () => {
  currentPage.value = 1;
});

watch(totalPages, (value) => {
  if (currentPage.value > value) currentPage.value = value;
});

function changePage(page) {
  if (page < 1 || page > totalPages.value) return;
  currentPage.value = page;
  window.scrollTo({ top: 0, behavior: 'smooth' });
}

function getImageUrl(room, index) {
  const path = room.images?.[0];
  if (!path) return fallbackImages[index % fallbackImages.length];
  if (/^https?:\/\//i.test(path)) return path;
  return `${backendUrl}${path}`;
}

function formatCurrency(value) {
  return new Intl.NumberFormat('es-CO', {
    style: 'currency',
    currency: 'COP',
    maximumFractionDigits: 0,
  }).format(Number(value || 0));
}

function statusLabel(status) {
  return {
    disponible: 'Disponible',
    ocupada: 'Ocupada',
    mantenimiento: 'Mantenimiento',
  }[status] || status || 'Disponible';
}

function statusClass(status) {
  return {
    disponible: 'bg-emerald-100 text-emerald-700',
    ocupada: 'bg-amber-100 text-amber-700',
    mantenimiento: 'bg-rose-100 text-rose-700',
  }[status] || 'bg-slate-100 text-slate-700';
}

onMounted(async () => {
  try {
    const data = await fetchRooms();
    rooms.value = Array.isArray(data) ? data : data.results || [];
  } catch (error) {
    console.log('No se pudieron cargar las habitaciones:', error);
  } finally {
    isLoading.value = false;
  }
});
</script>

<template>
  <section class="min-h-screen bg-slate-50 pb-16">
    <div class="mx-auto max-w-7xl px-4 pt-10 sm:px-6 lg:px-8">
      <div class="mb-6 flex flex-col gap-2 sm:flex-row sm:items-end sm:justify-between">
        <div>
          <h1 class="text-3xl font-extrabold text-sky-950 sm:text-4xl">
            Nuestras Habitaciones
          </h1>
          <p class="mt-2 text-slate-600">Encuentra el espacio ideal para tu estadia.</p>
        </div>
        <p class="text-sm font-bold text-sky-700">
          {{ filteredRooms.length }} {{ filteredRooms.length === 1 ? 'habitacion encontrada' : 'habitaciones encontradas' }}
        </p>
      </div>

      <div class="mb-8 rounded-2xl border border-slate-200 bg-white p-4 shadow-sm">
        <div class="grid gap-3 md:grid-cols-[minmax(0,1fr)_220px_220px]">
          <label class="relative">
            <i class="fa-solid fa-magnifying-glass absolute left-4 top-1/2 -translate-y-1/2 text-slate-400"></i>
            <input
              v-model="searchQuery"
              type="search"
              placeholder="Buscar por numero, tipo, descripcion o amenidad..."
              class="h-12 w-full rounded-xl border border-slate-300 bg-slate-50 pl-11 pr-4 text-sm text-slate-700 outline-none transition placeholder:text-slate-400 focus:border-sky-500 focus:ring-2 focus:ring-sky-100"
            />
          </label>

          <select
            v-model="typeFilter"
            class="h-12 rounded-xl border border-slate-300 bg-slate-50 px-4 text-sm text-slate-700 outline-none focus:border-sky-500 focus:ring-2 focus:ring-sky-100"
          >
            <option value="">Todos los tipos</option>
            <option v-for="type in roomTypes" :key="type" :value="type">{{ type }}</option>
          </select>

          <select
            v-model="statusFilter"
            class="h-12 rounded-xl border border-slate-300 bg-slate-50 px-4 text-sm text-slate-700 outline-none focus:border-sky-500 focus:ring-2 focus:ring-sky-100"
          >
            <option value="">Todos los estados</option>
            <option value="disponible">Disponible</option>
            <option value="ocupada">Ocupada</option>
            <option value="mantenimiento">Mantenimiento</option>
          </select>
        </div>
      </div>

      <div v-if="isLoading" class="grid gap-6 md:grid-cols-2 lg:grid-cols-3">
        <div v-for="n in 6" :key="n" class="h-[430px] animate-pulse rounded-2xl bg-white shadow-sm"></div>
      </div>

      <div v-else-if="paginatedRooms.length" class="grid gap-6 md:grid-cols-2 lg:grid-cols-3">
        <article
          v-for="(room, index) in paginatedRooms"
          :key="room.id"
          class="group overflow-hidden rounded-2xl border border-slate-200 bg-white shadow-[0_12px_35px_rgba(15,23,42,0.07)] transition duration-300 hover:-translate-y-1 hover:shadow-[0_18px_45px_rgba(15,23,42,0.13)]"
        >
          <div class="relative h-56 overflow-hidden bg-slate-200">
            <img
              :src="getImageUrl(room, index)"
              :alt="`Habitacion ${room.room_number}`"
              class="h-full w-full object-cover transition duration-500 group-hover:scale-105"
            />
            <span
              class="absolute left-4 top-4 rounded-full px-3 py-1.5 text-xs font-bold shadow"
              :class="statusClass(room.status)"
            >
              {{ statusLabel(room.status) }}
            </span>
            <span class="absolute right-4 top-4 rounded-full border border-white/60 bg-slate-950/70 px-3 py-1.5 text-xs font-bold text-white backdrop-blur-sm">
              {{ room.type }}
            </span>
          </div>

          <div class="flex min-h-[300px] flex-col p-6">
            <div class="flex items-start justify-between gap-3">
              <h2 class="text-xl font-extrabold text-slate-900">Habitacion #{{ room.room_number }}</h2>
              <p class="shrink-0 text-lg font-extrabold text-sky-700">
                {{ formatCurrency(room.price_per_night) }}
              </p>
            </div>

            <p class="mt-3 line-clamp-2 min-h-12 text-sm leading-6 text-slate-500">
              {{ room.description || 'Habitacion comoda y equipada para una estancia agradable.' }}
            </p>

            <div class="mt-4 flex items-center gap-2 text-sm font-semibold text-slate-600">
              <i class="fa-solid fa-user-group text-sky-600"></i>
              Capacidad: {{ room.capacity }} {{ room.capacity === 1 ? 'persona' : 'personas' }}
            </div>

            <div v-if="room.amenities?.length" class="mt-4 flex flex-wrap gap-2">
              <span
                v-for="amenity in room.amenities.slice(0, 3)"
                :key="amenity"
                class="rounded-md bg-slate-100 px-2.5 py-1 text-xs font-semibold text-slate-600"
              >
                {{ amenity }}
              </span>
            </div>

            <router-link
              :to="typeof room.id === 'number' ? `/rooms/${room.id}` : '/rooms'"
              class="mt-auto flex items-center justify-between rounded-lg bg-sky-50 px-4 py-3 text-sm font-bold text-sky-700 transition hover:bg-sky-600 hover:text-white"
            >
              Ver detalles
              <i class="fa-solid fa-arrow-right"></i>
            </router-link>
          </div>
        </article>
      </div>

      <div v-else class="rounded-2xl border border-slate-200 bg-white px-6 py-16 text-center shadow-sm">
        <i class="fa-solid fa-bed text-5xl text-sky-200"></i>
        <h2 class="mt-5 text-lg font-extrabold text-sky-950">No hay habitaciones para mostrar</h2>
        <p class="mt-2 text-slate-500">Prueba con otro numero, tipo, descripcion o estado.</p>
      </div>

      <nav
        v-if="!isLoading && filteredRooms.length"
        class="mt-10 flex items-center justify-center gap-2"
        aria-label="Paginacion de habitaciones"
      >
        <button
          type="button"
          :disabled="currentPage === 1"
          class="flex h-10 min-w-10 items-center justify-center rounded-lg border border-slate-300 bg-white px-3 text-sm font-bold text-slate-600 transition hover:border-sky-500 hover:text-sky-700 disabled:cursor-not-allowed disabled:opacity-40"
          aria-label="Pagina anterior"
          @click="changePage(currentPage - 1)"
        >
          <i class="fa-solid fa-chevron-left"></i>
        </button>

        <button
          v-for="page in visiblePages"
          :key="page"
          type="button"
          class="h-10 min-w-10 rounded-lg border px-3 text-sm font-bold transition"
          :class="currentPage === page
            ? 'border-sky-600 bg-sky-600 text-white shadow-sm'
            : 'border-slate-300 bg-white text-slate-600 hover:border-sky-500 hover:text-sky-700'"
          :aria-current="currentPage === page ? 'page' : undefined"
          @click="changePage(page)"
        >
          {{ page }}
        </button>

        <button
          type="button"
          :disabled="currentPage === totalPages"
          class="flex h-10 min-w-10 items-center justify-center rounded-lg border border-slate-300 bg-white px-3 text-sm font-bold text-slate-600 transition hover:border-sky-500 hover:text-sky-700 disabled:cursor-not-allowed disabled:opacity-40"
          aria-label="Pagina siguiente"
          @click="changePage(currentPage + 1)"
        >
          <i class="fa-solid fa-chevron-right"></i>
        </button>
      </nav>
    </div>
  </section>
</template>
