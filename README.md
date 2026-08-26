# Cripto App 

Aplikasi mobile yang menampilkan data cryptocurrency (rank, name, symbol, dan price_usd) dari API publik [Coinlore](https://api.coinlore.net/api/tickers/). Dibangun menggunakan **Ionic Framework + Vue 3 + Capacitor + Vite**.

## Teknologi yang Digunakan

| Teknologi | Fungsi |
|---|---|
| **Ionic Vue** | UI framework untuk membangun tampilan mobile-native |
| **Vue 3** (Composition API + `<script setup>`) | Reactive framework untuk logika komponen |
| **Vite** | Build tool & dev server |
| **Capacitor** | Membungkus aplikasi web menjadi aplikasi native Android/iOS |
| **Axios** | HTTP client untuk mengambil data dari API |
| **TypeScript** | Type-safety pada seluruh kode |

## Struktur Project & Penjelasan File

```
cripto-app-tugas3/
├── src/
│   ├── main.ts              # Entry point aplikasi
│   ├── App.vue              # Root component
│   ├── router/
│   │   └── index.ts         # Konfigurasi routing (Vue Router)
│   └── views/
│       └── HomePage.vue     # Halaman utama: fetch & tampilkan data crypto
├── public/                  # Aset statis
├── tests/                   # Unit test & e2e test (Cypress)
├── capacitor.config.ts      # Konfigurasi build native (Capacitor)
├── vite.config.ts           # Konfigurasi Vite
├── package.json             # Daftar dependency project
└── index.html               # HTML shell aplikasi
```

### 1. `src/main.ts`
File entry point yang menginisialisasi aplikasi Vue, mendaftarkan plugin **IonicVue**, memuat seluruh CSS bawaan Ionic (core, normalize, typography, dark mode, dll), lalu me-mount aplikasi ke elemen `#app` setelah router siap.

```ts
import { createApp } from 'vue'
import App from './App.vue'
import router from './router';

import { IonicVue } from '@ionic/vue';

/* Core CSS required for Ionic components to work properly */
import '@ionic/vue/css/core.css';

/* Basic CSS for apps built with Ionic */
import '@ionic/vue/css/normalize.css';
import '@ionic/vue/css/structure.css';
import '@ionic/vue/css/typography.css';

/* Optional CSS utils that can be commented out */
import '@ionic/vue/css/padding.css';
import '@ionic/vue/css/float-elements.css';
import '@ionic/vue/css/text-alignment.css';
import '@ionic/vue/css/text-transformation.css';
import '@ionic/vue/css/flex-utils.css';
import '@ionic/vue/css/display.css';

/* Theme variables */
import './theme/variables.css';

const app = createApp(App)
  .use(IonicVue)
  .use(router);

router.isReady().then(() => {
  app.mount('#app');
});
```

### 2. `src/App.vue`
Root component aplikasi. Hanya membungkus `<ion-router-outlet />` di dalam `<ion-app>` sehingga setiap halaman yang dirender melalui router akan tampil di sini.

```vue
<template>
  <ion-app>
    <ion-router-outlet />
  </ion-app>
</template>

<script setup lang="ts">
import { IonApp, IonRouterOutlet } from "@ionic/vue";
</script>
```

### 3. `src/router/index.ts`
Mengatur routing aplikasi. Path `/` akan di-redirect ke `/home`, yang merender komponen `HomePage.vue`.

```ts
import { createRouter, createWebHistory } from '@ionic/vue-router';
import { RouteRecordRaw } from 'vue-router';
import HomePage from '../views/HomePage.vue'

const routes: Array<RouteRecordRaw> = [
  {
    path: '/',
    redirect: '/home'
  },
  {
    path: '/home',
    name: 'Home',
    component: HomePage
  }
]

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes
})

export default router
```

### 4. `src/views/HomePage.vue` (Inti Tugas)
Ini adalah komponen utama yang memenuhi soal tugas: mengambil data dari API Coinlore dan menampilkan kolom **rank, name, symbol,** dan **price_usd**.

**Bagian logika (`<script setup>`):**
- Mendefinisikan interface `Ticker` (rank, name, symbol, price_usd) dan `ApiResponse` sesuai struktur respons API.
- State reactive: `cryptoData` (array data), `isLoading` (status loading), `error` (pesan error).
- Fungsi `fetchCryptoData()` melakukan `GET` request ke `https://api.coinlore.net/api/tickers/` menggunakan Axios, memfilter 10 coin dengan rank teratas, memformat `price_usd` menjadi 4 angka desimal, lalu menyimpannya ke `cryptoData`.
- `onMounted()` memanggil `fetchCryptoData()` secara otomatis saat halaman pertama kali dimuat.
- Tombol **Refresh** pada toolbar memanggil ulang `fetchCryptoData()` untuk memuat data terbaru.

**Bagian tampilan (`<template>`):**
- `ion-header` + `ion-toolbar` menampilkan judul "💰 DATA CRYPTOCURRENCY" dan tombol Refresh.
- `ion-list` menampilkan data dalam bentuk list item, dengan setiap baris menampilkan **Rank** dan **Name** di kiri, serta **Symbol** dan **Price (USD)** di kanan — sesuai mockup tampilan pada soal.
- Menangani 3 kondisi tampilan: loading (`Memuat data...`), error (`Gagal memuat data`), dan kosong (`Belum ada data yang tersedia`).

```vue
<template>
  <ion-page>
    <ion-header :translucent="true" class="custom-header">
      <ion-toolbar class="custom-toolbar">
        <ion-title> 💰 DATA CRYPTOCURRENCY</ion-title>
        <ion-buttons slot="end">
          <ion-button @click="fetchCryptoData">Refresh</ion-button>
        </ion-buttons>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true">
      <div id="container">
        <div v-if="isLoading" class="status-message">
          <p>Memuat data...</p>
        </div>

        <div v-else-if="error" class="status-message error-message">
          <p>Gagar memuat data: {{ error }}</p>
        </div>

        <ion-list v-else-if="cryptoData.length" class="crypto-list">
          <ion-item-divider>
            <ion-label>Rank | Name</ion-label>
            <ion-label slot="end" class="header-end">Symbol | USD</ion-label>
          </ion-item-divider>

          <ion-item v-for="item in cryptoData" :key="item.id">
            <ion-label>
              <div class="rank-name-container">
                <span class="rank-box">{{ item.rank }}</span>
                <span class="coin-name">{{ item.name }}</span>
              </div>
            </ion-label>

            <ion-label slot="end" class="price-symbol-container">
              <span class="symbol-text">{{ item.symbol }}</span>
              <span class="price-text">${{ item.price_usd }}</span>
            </ion-label>
          </ion-item>
        </ion-list>

        <div v-else class="status-message">
          <p>Belum ada data yang tersedia.</p>
        </div>
      </div>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { ref, onMounted } from "vue";
import axios from "axios";
import {
  IonContent,
  IonHeader,
  IonPage,
  IonTitle,
  IonToolbar,
  IonList,
  IonItem,
  IonLabel,
  IonItemDivider,
  IonButtons,
  IonButton,
} from "@ionic/vue";

// --- DEFINISI TYPE (INTERFACE) ---
interface Ticker {
  id: string;
  symbol: string;
  name: string;
  rank: number;
  price_usd: string;
}

interface ApiResponse {
  data: Ticker[];
  info: any;
}

// --- STATE REACTIVE ---
const API_URL = "https://api.coinlore.net/api/tickers/";
const cryptoData = ref<Ticker[]>([]);
const isLoading = ref(true);
const error = ref<string | null>(null);

// --- FUNGSI PENGAMBIL DATA (CORE LOGIC) ---
async function fetchCryptoData() {
  isLoading.value = true;
  error.value = null;

  try {
    const response = await axios.get<ApiResponse>(API_URL);
    const tickers = response.data.data;

    const formattedData: Ticker[] = tickers
      .filter((t) => t.rank <= 10) // Ambil 10 teratas
      .map((ticker) => ({
        id: ticker.id,
        rank: ticker.rank,
        name: ticker.name,
        symbol: ticker.symbol,
        price_usd: parseFloat(ticker.price_usd).toFixed(4),
      }));

    cryptoData.value = formattedData;
  } catch (err: any) {
    if (err.response) {
      error.value = `Gagal Koneksi (${err.response.status || "No Status"})`;
      console.error("Axios Error:", err.message);
    } else {
      error.value = "Terjadi kesalahan koneksi jaringan atau tak terduga.";
      console.error("Unknown Error:", err);
    }
    cryptoData.value = [];
  } finally {
    isLoading.value = false;
  }
}

// --- LIFECYCLE HOOKS ---
onMounted(() => {
  fetchCryptoData();
});
</script>

<style scoped>
#container {
  padding: 30px;
  position: static;
  transform: none;
  text-align: left;
}

ion-list {
  background: none;
  padding: 0;
}

ion-item {
  --padding-start: 10px;
  --inner-padding-end: 10px;
  --border-width: 0 0 1px 0;
  --border-color: #000000;
}

ion-item-divider {
  font-weight: bold;
  color: #ffffff;
}

.rank-name-container {
  display: flex;
  align-items: center;
  gap: 10px;
}

.rank-box {
  background: rgb(125, 125, 17);
  color: rgb(255, 253, 253);
  padding: 4px 8px;
  border-radius: 4px;
  font-weight: bold;
  min-width: 30px;
  text-align: center;
}

.coin-name {
  font-weight: bold;
  font-size: 1.1em;
}

.price-symbol-container {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
}

.symbol-text {
  font-weight: bold;
  font-size: 1.1em;
  color: var(--ion-color-primary);
}

.price-text {
  font-size: 0.95em;
  color: var(--ion-color-success, #2dd36f);
  font-weight: 500;
}

.header-end {
  text-align: right;
  min-width: 150px;
}

.status-message {
  padding: 20px;
  text-align: center;
}

.error-message {
  color: var(--ion-color-danger);
}

.custom-toolbar {
  --background: rgb(125, 125, 17) !important;
  --color: rgb(255, 255, 255);
  font-weight: bold;
}

.custom-header {
  padding: 40px;
  box-shadow: none;
}
</style>
```

## Alur Kerja Aplikasi

1. Aplikasi dimuat → `main.ts` menginisialisasi Vue + Ionic → router mengarahkan ke `/home`.
2. `HomePage.vue` ter-mount → `onMounted()` otomatis memanggil `fetchCryptoData()`.
3. Axios melakukan `GET` ke `https://api.coinlore.net/api/tickers/`.
4. Data hasil respons difilter (10 rank teratas) dan diformat, lalu disimpan di state `cryptoData`.
5. Template me-render data dalam `ion-list`, menampilkan **rank, name, symbol,** dan **price_usd** untuk setiap coin.
6. Pengguna dapat menekan tombol **Refresh** untuk menarik data terbaru dari API kapan saja.

## Cara Menjalankan

```bash
# instal dependency
npm install

# jalankan di browser (development)
npm run dev

# build untuk production
npm run build

# jalankan di device/emulator Android (via Capacitor)
npx cap sync android
npx cap open android
```

## Referensi API

- Endpoint: `https://api.coinlore.net/api/tickers/`
- Field yang digunakan: `rank`, `name`, `symbol`, `price_usd`
