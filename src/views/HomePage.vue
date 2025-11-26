<template>
  <ion-page>
    <ion-header :translucent="true">
      <ion-toolbar>
        <ion-title>Weather Jakarta</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true">
      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">Weather Jakarta</ion-title>
        </ion-toolbar>
      </ion-header>

      <div class="app-container ion-padding">
        <!-- Tombol Refresh -->
        <ion-button expand="block" class="refresh-btn" @click="fetchWeather" :disabled="isLoading">
          {{ isLoading ? 'Refreshing...' : 'REFRESH' }}
        </ion-button>

        <!-- Info waktu update -->
        <p v-if="lastUpdated" class="last-updated">
          Last updated: {{ lastUpdated }}
        </p>

        <!-- Tabel cuaca -->
        <ion-grid class="weather-table" v-if="weatherData.length">
          <!-- Header tabel -->
          <ion-row class="table-header">
            <ion-col size="6" class="text-left">Time</ion-col>
            <ion-col size="3" class="text-right">Temp (°C)</ion-col>
            <ion-col size="3" class="text-right">Temp (°F)</ion-col>
          </ion-row>

          <!-- Baris data -->
          <ion-row v-for="(item, index) in weatherData" :key="index" class="table-row">
            <ion-col size="6" class="text-left">
              {{ formatTime(item.time) }}
            </ion-col>
            <ion-col size="3" class="text-right">
              {{ formatTemp(item.tempC) }}
            </ion-col>
            <ion-col size="3" class="text-right">
              {{ formatTemp(item.tempF) }}
            </ion-col>
          </ion-row>
        </ion-grid>

        <p v-else class="empty-text">
          Tidak ada data cuaca. Silakan tekan tombol REFRESH.
        </p>
      </div>
    </ion-content>
  </ion-page>
</template>

<script lang="ts">
import {
  IonButton,
  IonContent,
  IonHeader,
  IonPage,
  IonTitle,
  IonToolbar,
  IonGrid,
  IonRow,
  IonCol,
} from '@ionic/vue';
import { defineComponent } from 'vue';

type WeatherItem = {
  time: string;
  tempC: number;
  tempF: number;
};

export default defineComponent({
  // eslint-disable-next-line vue/multi-word-component-names
  name: 'Home',
  components: {
    IonButton,
    IonContent,
    IonHeader,
    IonPage,
    IonTitle,
    IonToolbar,
    IonGrid,
    IonRow,
    IonCol,
  },
  data() {
    return {
      weatherData: [] as WeatherItem[],
      isLoading: false,
      lastUpdated: '' as string,
    };
  },
  mounted() {
    this.fetchWeather();
  },
  methods: {
    fetchWeather() {
      this.isLoading = true;

      const url =
        'https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m';

      this.axios
        .get(url)
        .then((response: any) => {
          const hourly = response.data.hourly;
          const times: string[] = hourly.time;
          const tempsC: number[] = hourly.temperature_2m;

          // Gabungkan ke objek { time, tempC, tempF }
          this.weatherData = times.map((t, idx) => {
            const c = tempsC[idx];
            const f = c * 9 / 5 + 32; // konversi ke Fahrenheit
            return {
              time: t,
              tempC: c,
              tempF: f,
            };
          });

          this.lastUpdated = new Date().toLocaleTimeString();
        })
        .catch((error: any) => {
          console.error('Gagal mengambil data cuaca:', error);
        })
        .finally(() => {
          this.isLoading = false;
        });
    },
    formatTime(time: string) {
      // time API: "2025-06-01T01:00"
      const d = new Date(time);
      if (isNaN(d.getTime())) return time;

      return d.toLocaleString('id-ID', {
        day: '2-digit',
        month: '2-digit',
        year: 'numeric',
        hour: '2-digit',
        minute: '2-digit',
      });
    },
    formatTemp(temp: number) {
      return `${temp.toFixed(1)} °`;
    },
  },
});
</script>

<style scoped>
ion-content {
  --background: #ffffff;
  /* latar belakang putih */
}

ion-header {
  --background: #ffffff;
  color: #000000;
}

.app-container {
  width: 100%;
  max-width: 420px;
  margin: 0 auto;
}

.refresh-btn {
  margin-bottom: 12px;
}

.last-updated {
  text-align: center;
  font-size: 12px;
  margin-bottom: 8px;
  color: #888;
}

/* Tabel cuaca */
.weather-table {
  border-radius: 4px;
  overflow: hidden;
  border: 1px solid #e0e0e0;
  background-color: #ffffff;
  color: #000000;
  /* ⬅️ teks tabel hitam */
}

.table-header {
  font-weight: 700;
  background-color: #f0f0f0;
  border-bottom: 1px solid #e0e0e0;
  color: #000000;
  /* ⬅️ header hitam */
}

.table-row {
  border-bottom: 1px solid #f0f0f0;
  background-color: #ffffff;
  /* ⬅️ baris putih */
  color: #000000;
}

.table-row:last-child {
  border-bottom: none;
}

ion-row,
ion-col {
  color: #000000;
}

/* Text utilities */
.text-left {
  text-align: left;
}

.text-right {
  text-align: right;
}

.empty-text {
  text-align: center;
  font-size: 14px;
  margin-top: 16px;
  color: #999;
}

/* Responsif: tampilan sedikit lebih lebar di layar yang lebih besar */
@media (min-width: 576px) {
  .app-container {
    max-width: 540px;
  }
}

@media (min-width: 768px) {
  .app-container {
    max-width: 720px;
  }
}

@media (min-width: 992px) {
  .app-container {
    max-width: 900px;
  }
}
</style>
