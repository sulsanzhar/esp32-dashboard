<template>
  <div class="sensor-card mq135">
    <div class="sensor-header">
      <h3>MQ-135</h3>
      <div class="sensor-status" :class="{ online: isOnline }">
        {{ isOnline ? "Подключен" : "Отключен" }}
      </div>
    </div>

    <div class="sensor-data">
      <div class="data-item">
        <div class="data-label">
          <span class="icon">🌬️</span>
          Качество воздуха
        </div>
        <div class="data-value" :class="airQualityClass">
          {{ airQualityText }}
        </div>
      </div>

      <div class="data-item">
        <div class="data-label">
          <span class="icon">📈</span>
          CO₂ (ppm)
        </div>
        <div class="data-value">{{ co2 }} ppm</div>
      </div>

      <div class="data-item">
        <div class="data-label">
          <span class="icon">⚠️</span>
          Загрязняющие вещества
        </div>
        <div class="data-value">{{ pollutants }} ppm</div>
      </div>
    </div>

    <div class="air-quality-indicator">
      <div class="indicator-bar">
        <div
          class="indicator-fill"
          :style="{ width: airQualityPercentage + '%' }"
        ></div>
      </div>
      <div class="indicator-labels">
        <span>Отлично</span>
        <span>Хорошо</span>
        <span>Удовлетворительно</span>
        <span>Плохо</span>
        <span>Опасно</span>
      </div>
    </div>

    <div class="sensor-footer">
      <small>Обновлено: {{ lastUpdate }}</small>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from "vue";

const co2 = ref(420);
const pollutants = ref(0.8);
const isOnline = ref(true);
const lastUpdate = ref("");

const airQualityPercentage = computed(() => {
  return Math.min(100, Math.max(0, ((co2.value - 400) / 1600) * 100));
});

const airQualityClass = computed(() => {
  if (co2.value < 500) return "excellent";
  if (co2.value < 800) return "good";
  if (co2.value < 1200) return "moderate";
  if (co2.value < 1600) return "poor";
  return "dangerous";
});

const airQualityText = computed(() => {
  if (co2.value < 500) return "Отлично";
  if (co2.value < 800) return "Хорошо";
  if (co2.value < 1200) return "Удовлетворительно";
  if (co2.value < 1600) return "Плохо";
  return "Опасно";
});

const updateTime = () => {
  lastUpdate.value = new Date().toLocaleTimeString("ru-RU");
};

const generateMockData = () => {
  co2.value = Math.floor(400 + Math.random() * 1000);
  pollutants.value = Number((0.1 + Math.random() * 2).toFixed(1));
  updateTime();
};

let interval: number;

onMounted(() => {
  updateTime();
  generateMockData();
  interval = setInterval(generateMockData, 3000);
});

onUnmounted(() => {
  if (interval) {
    clearInterval(interval);
  }
});
</script>

<style scoped>
.sensor-card {
  background: linear-gradient(135deg, #ff6b6b 0%, #ee5a24 100%);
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
  margin-bottom: 20px;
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

.data-value.excellent {
  color: #4caf50;
}

.data-value.good {
  color: #8bc34a;
}

.data-value.moderate {
  color: #ffeb3b;
}

.data-value.poor {
  color: #ff9800;
}

.data-value.dangerous {
  color: #f44336;
}

.air-quality-indicator {
  margin: 20px 0;
}

.indicator-bar {
  height: 8px;
  background: rgba(255, 255, 255, 0.2);
  border-radius: 4px;
  overflow: hidden;
  margin-bottom: 8px;
}

.indicator-fill {
  height: 100%;
  background: linear-gradient(
    90deg,
    #4caf50,
    #8bc34a,
    #ffeb3b,
    #ff9800,
    #f44336
  );
  transition: width 0.5s ease;
}

.indicator-labels {
  display: flex;
  justify-content: space-between;
  font-size: 0.7rem;
  opacity: 0.8;
}

.sensor-footer {
  margin-top: 16px;
  text-align: center;
  opacity: 0.7;
  font-size: 0.8rem;
}
</style>
