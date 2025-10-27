<template>
  <div class="sensor-card bme280">
    <div class="sensor-header">
      <h3>BME280</h3>
      <div class="sensor-status" :class="{ online: isOnline }">
        {{ isOnline ? "Подключен" : "Отключен" }}
      </div>
    </div>

    <div class="sensor-data">
      <div class="data-item">
        <div class="data-label">
          <span class="icon">🌡️</span>
          Температура
        </div>
        <div class="data-value">{{ temperature }}°C</div>
      </div>

      <div class="data-item">
        <div class="data-label">
          <span class="icon">💧</span>
          Влажность
        </div>
        <div class="data-value">{{ humidity }}%</div>
      </div>

      <div class="data-item">
        <div class="data-label">
          <span class="icon">📊</span>
          Давление
        </div>
        <div class="data-value">{{ pressure }} hPa</div>
      </div>
    </div>

    <div class="sensor-footer">
      <small>Обновлено: {{ lastUpdate }}</small>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from "vue";

const temperature = ref(22.5);
const humidity = ref(45.2);
const pressure = ref(1013.25);
const isOnline = ref(true);
const lastUpdate = ref("");

const updateTime = () => {
  lastUpdate.value = new Date().toLocaleTimeString("ru-RU");
};

const generateMockData = () => {
  temperature.value = Number((20 + Math.random() * 10).toFixed(1));
  humidity.value = Number((30 + Math.random() * 40).toFixed(1));
  pressure.value = Number((1000 + Math.random() * 50).toFixed(2));
  updateTime();
};

let interval: number;

onMounted(() => {
  updateTime();
  generateMockData();
  interval = setInterval(generateMockData, 5000);
});

onUnmounted(() => {
  if (interval) {
    clearInterval(interval);
  }
});
</script>

<style scoped>
.sensor-card {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 16px;
  padding: 20px;
  color: white;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.2);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.sensor-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 12px 40px rgba(0, 0, 0, 0.15);
}

.sensor-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.sensor-header h3 {
  margin: 0;
  font-size: 1.5rem;
  font-weight: 600;
}

.sensor-status {
  padding: 4px 12px;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: 500;
  background: rgba(255, 255, 255, 0.2);
  transition: all 0.3s ease;
}

.sensor-status.online {
  background: rgba(76, 175, 80, 0.8);
  box-shadow: 0 0 10px rgba(76, 175, 80, 0.3);
}

.sensor-data {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.data-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 0;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.data-item:last-child {
  border-bottom: none;
}

.data-label {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 0.9rem;
  opacity: 0.9;
}

.icon {
  font-size: 1.2rem;
}

.data-value {
  font-size: 1.4rem;
  font-weight: 700;
  text-align: right;
}

.sensor-footer {
  margin-top: 16px;
  text-align: center;
  opacity: 0.7;
  font-size: 0.8rem;
}
</style>
