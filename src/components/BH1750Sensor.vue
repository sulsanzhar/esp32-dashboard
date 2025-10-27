<template>
  <div class="sensor-card bh1750">
    <div class="sensor-header">
      <h3>BH1750</h3>
      <div class="sensor-status" :class="{ online: isOnline }">
        {{ isOnline ? "Подключен" : "Отключен" }}
      </div>
    </div>

    <div class="sensor-data">
      <div class="data-item">
        <div class="data-label">
          <span class="icon">💡</span>
          Освещённость
        </div>
        <div class="data-value">{{ illuminance }} lux</div>
      </div>

      <div class="data-item">
        <div class="data-label">
          <span class="icon">🌅</span>
          Уровень освещения
        </div>
        <div class="data-value" :class="lightLevelClass">
          {{ lightLevelText }}
        </div>
      </div>
    </div>

    <div class="light-indicator">
      <div class="light-visualization">
        <div class="light-bulb" :class="lightLevelClass">
          <div class="light-glow" :style="{ opacity: lightIntensity }"></div>
        </div>
        <div class="light-level-bar">
          <div
            class="level-fill"
            :style="{ width: lightPercentage + '%' }"
          ></div>
        </div>
      </div>

      <div class="light-description">
        <p>{{ lightDescription }}</p>
      </div>
    </div>

    <div class="sensor-footer">
      <small>Обновлено: {{ lastUpdate }}</small>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from "vue";

const illuminance = ref(450);
const isOnline = ref(true);
const lastUpdate = ref("");

const lightPercentage = computed(() => {
  return Math.min(100, Math.max(0, (illuminance.value / 10000) * 100));
});

const lightIntensity = computed(() => {
  return Math.min(1, illuminance.value / 2000);
});

const lightLevelClass = computed(() => {
  if (illuminance.value < 10) return "very-dark";
  if (illuminance.value < 50) return "dark";
  if (illuminance.value < 200) return "dim";
  if (illuminance.value < 500) return "normal";
  if (illuminance.value < 1000) return "bright";
  return "very-bright";
});

const lightLevelText = computed(() => {
  if (illuminance.value < 10) return "Очень темно";
  if (illuminance.value < 50) return "Темно";
  if (illuminance.value < 200) return "Тускло";
  if (illuminance.value < 500) return "Нормально";
  if (illuminance.value < 1000) return "Ярко";
  return "Очень ярко";
});

const lightDescription = computed(() => {
  if (illuminance.value < 10)
    return "Ночное время, требуется искусственное освещение";
  if (illuminance.value < 50)
    return "Сумерки, рекомендуется дополнительное освещение";
  if (illuminance.value < 200) return "Пасмурная погода, комфортное освещение";
  if (illuminance.value < 500) return "Хорошее естественное освещение";
  if (illuminance.value < 1000) return "Яркий солнечный день";
  return "Очень яркое освещение, возможен дискомфорт";
});

const updateTime = () => {
  lastUpdate.value = new Date().toLocaleTimeString("ru-RU");
};

const generateMockData = () => {
  const hour = new Date().getHours();
  let baseIlluminance = 0;

  if (hour >= 6 && hour < 8) {
    baseIlluminance = 50 + (hour - 6) * 100;
  } else if (hour >= 8 && hour < 18) {
    baseIlluminance = 200 + Math.sin(((hour - 8) * Math.PI) / 10) * 800;
  } else if (hour >= 18 && hour < 20) {
    baseIlluminance = 200 - (hour - 18) * 100;
  } else {
    baseIlluminance = 5 + Math.random() * 10;
  }

  illuminance.value = Math.floor(baseIlluminance + (Math.random() - 0.5) * 100);
  illuminance.value = Math.max(0, illuminance.value);
  updateTime();
};

let interval: number;

onMounted(() => {
  updateTime();
  generateMockData();
  interval = setInterval(generateMockData, 2000);
});

onUnmounted(() => {
  if (interval) {
    clearInterval(interval);
  }
});
</script>

<style scoped>
.sensor-card {
  background: linear-gradient(135deg, #feca57 0%, #ff9ff3 100%);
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

.data-value.very-dark {
  color: #2c3e50;
}

.data-value.dark {
  color: #34495e;
}

.data-value.dim {
  color: #f39c12;
}

.data-value.normal {
  color: #f1c40f;
}

.data-value.bright {
  color: #e67e22;
}

.data-value.very-bright {
  color: #e74c3c;
}

.light-indicator {
  margin: 20px 0;
}

.light-visualization {
  display: flex;
  align-items: center;
  gap: 20px;
  margin-bottom: 16px;
}

.light-bulb {
  width: 60px;
  height: 60px;
  border-radius: 50%;
  background: radial-gradient(
    circle,
    rgba(255, 255, 255, 0.8) 0%,
    rgba(255, 255, 255, 0.3) 70%,
    transparent 100%
  );
  position: relative;
  transition: all 0.3s ease;
}

.light-glow {
  position: absolute;
  top: -10px;
  left: -10px;
  right: -10px;
  bottom: -10px;
  border-radius: 50%;
  background: radial-gradient(
    circle,
    rgba(255, 255, 255, 0.3) 0%,
    transparent 70%
  );
  filter: blur(10px);
}

.light-level-bar {
  flex: 1;
  height: 12px;
  background: rgba(255, 255, 255, 0.2);
  border-radius: 6px;
  overflow: hidden;
}

.level-fill {
  height: 100%;
  background: linear-gradient(
    90deg,
    #2c3e50,
    #34495e,
    #f39c12,
    #f1c40f,
    #e67e22,
    #e74c3c
  );
  transition: width 0.5s ease;
}

.light-description {
  text-align: center;
  font-size: 0.9rem;
  opacity: 0.9;
  line-height: 1.4;
}

.sensor-footer {
  margin-top: 16px;
  text-align: center;
  opacity: 0.7;
  font-size: 0.8rem;
}
</style>
