<script setup>
import { computed, onMounted, ref } from 'vue';
import { fetchRooms } from '@/services/roomService';

const rooms = ref([]);
const isLoading = ref(true);
const backendUrl = import.meta.env.VITE_BACKEND_URL || '';

const fallbackRooms = [
  {
    id: 'suite-101',
    room_number: '101',
    type: 'Suite',
    description: 'Suite amplia con vistas, cama king y balcón privado para una estancia exclusiva.',
    capacity: 2,
    price_per_night: 250000,
  },
  {
    id: 'doble-202',
    room_number: '202',
    type: 'Doble',
    description: 'Habitación doble acogedora y luminosa, perfecta para descansar y disfrutar en pareja.',
    capacity: 2,
    price_per_night: 180000,
  },
  {
    id: 'familiar-305',
    room_number: '305',
    type: 'Familiar',
    description: 'Espaciosa habitación familiar con capacidad para todos y máximo confort.',
    capacity: 4,
    price_per_night: 320000,
  },
];

const fallbackImages = [
  'https://images.unsplash.com/photo-1618773928121-c32242e63f39?auto=format&fit=crop&w=900&q=85',
  'https://images.unsplash.com/photo-1566665797739-1674de7a421a?auto=format&fit=crop&w=900&q=85',
  'https://images.unsplash.com/photo-1590490360182-c33d57733427?auto=format&fit=crop&w=900&q=85',
];

const discountValues = [20, 15, 25];

const featuredRooms = computed(() => {
  const source = rooms.value.length ? rooms.value : fallbackRooms;
  return source.slice(0, 3).map((room, index) => {
    const originalPrice = Number(room.price_per_night || 0);
    const discount = discountValues[index];
    return {
      ...room,
      discount,
      originalPrice,
      discountedPrice: originalPrice - (originalPrice * discount) / 100,
      image: room.images?.[0] ? getImageUrl(room.images[0]) : fallbackImages[index],
    };
  });
});

function getImageUrl(path) {
  if (!path) return '';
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

onMounted(async () => {
  try {
    const data = await fetchRooms({ status: 'disponible' });
    rooms.value = Array.isArray(data) ? data : data.results || [];
  } catch (error) {
    console.log('No se pudieron cargar las habitaciones destacadas:', error);
  } finally {
    isLoading.value = false;
  }
});
</script>

<template>
  <section class="bg-gradient-to-br from-sky-50 via-slate-50 to-indigo-50 pb-16">
    <div class="relative min-h-[520px] overflow-hidden">
      <img
        src="https://images.unsplash.com/photo-1566073771259-6a8506099945?auto=format&fit=crop&w=1800&q=90"
        alt="Hotel y zona de descanso"
        class="absolute inset-0 h-full w-full object-cover"
      />
      <div class="absolute inset-0 bg-gradient-to-r from-slate-950/85 via-slate-950/55 to-slate-900/10"></div>
      <div class="relative mx-auto flex min-h-[520px] max-w-7xl items-center px-4 sm:px-6 lg:px-8">
        <div class="max-w-2xl py-16 text-white">
          <p class="mb-4 flex items-center gap-3 text-sm font-bold uppercase tracking-[0.22em] text-sky-300">
            <span class="h-px w-10 bg-sky-300"></span>
            Tu mejor descanso
          </p>
          <h1 class="text-4xl font-extrabold leading-tight sm:text-5xl lg:text-6xl">
            Vive una experiencia inolvidable
          </h1>
          <p class="mt-5 max-w-xl text-base leading-7 text-slate-100 sm:text-lg">
            Descubre habitaciones confortables, atención cálida y espacios pensados para cada momento de tu estadía.
          </p>
        </div>
      </div>
    </div>

    <div class="mx-auto max-w-7xl px-4 pt-12 sm:px-6 lg:px-8">
      <div class="mb-8">
        <h1 class="text-3xl font-extrabold text-slate-900 sm:text-4xl">
          Habitaciones en descuento
        </h1>
        <p class="mt-2 text-slate-600">
          Aprovecha nuestras ofertas especiales por tiempo limitado.
        </p>
      </div>

      <div v-if="isLoading" class="grid gap-6 md:grid-cols-2 lg:grid-cols-3">
        <div
          v-for="n in 3"
          :key="n"
          class="h-[440px] animate-pulse rounded-2xl bg-white shadow-sm"
        ></div>
      </div>

      <div v-else class="grid gap-6 md:grid-cols-2 lg:grid-cols-3">
        <article
          v-for="room in featuredRooms"
          :key="room.id"
          class="group overflow-hidden rounded-2xl border border-slate-200/80 bg-white shadow-[0_12px_35px_rgba(15,23,42,0.08)] transition duration-300 hover:-translate-y-1 hover:shadow-[0_18px_45px_rgba(15,23,42,0.14)]"
        >
          <div class="relative h-56 overflow-hidden bg-slate-200">
            <img
              :src="room.image"
              :alt="`Habitación ${room.room_number}`"
              class="h-full w-full object-cover transition duration-500 group-hover:scale-105"
            />
            <span class="absolute left-4 top-4 rounded-lg bg-rose-500 px-3 py-1.5 text-sm font-extrabold text-white shadow-lg">
              -{{ room.discount }}%
            </span>
            <span class="absolute right-4 top-4 rounded-full border border-white/60 bg-slate-950/70 px-3 py-1 text-xs font-bold uppercase tracking-wide text-white backdrop-blur-sm">
              {{ room.type }}
            </span>
          </div>

          <div class="flex min-h-[300px] flex-col p-6">
            <h2 class="text-xl font-extrabold text-slate-900">
              Habitación #{{ room.room_number }}
            </h2>
            <p class="mt-3 line-clamp-2 min-h-12 text-sm leading-6 text-slate-500">
              {{ room.description || 'Habitación cómoda y equipada para una estancia agradable.' }}
            </p>

            <p class="mt-4 flex items-center gap-2 text-sm font-semibold text-slate-500">
              <i class="fa-solid fa-user-group text-sky-600"></i>
              Capacidad: {{ room.capacity }} {{ room.capacity === 1 ? 'persona' : 'personas' }}
            </p>

            <div class="mt-auto pt-6">
              <div class="mb-1 flex items-end gap-3">
                <span class="text-xl font-extrabold text-sky-700">
                  {{ formatCurrency(room.discountedPrice) }}
                </span>
                <span class="pb-0.5 text-sm text-slate-400">por noche</span>
              </div>
              <p class="text-sm text-slate-400">
                Antes
                <span class="ml-1 line-through">
                  {{ formatCurrency(room.originalPrice) }}
                </span>
              </p>

              <router-link
                :to="typeof room.id === 'number' ? `/rooms/${room.id}` : '/rooms'"
                class="mt-5 flex items-center justify-between rounded-lg bg-sky-50 px-4 py-3 text-sm font-bold text-sky-700 transition hover:bg-sky-600 hover:text-white"
              >
                Ver detalles
                <i class="fa-solid fa-arrow-right"></i>
              </router-link>
            </div>
          </div>
        </article>
      </div>

      <div v-if="!isLoading" class="mt-8 flex justify-start">
        <router-link
          to="/rooms"
          class="inline-flex items-center gap-3 rounded-lg bg-sky-600 px-6 py-3 text-sm font-bold text-white shadow-lg shadow-sky-600/20 transition hover:bg-sky-700"
        >
          Ver mas habitaciones
          <i class="fa-solid fa-arrow-right"></i>
        </router-link>
      </div>
    </div>
  </section>
</template>
