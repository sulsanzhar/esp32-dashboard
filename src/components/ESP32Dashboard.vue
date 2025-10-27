<template>
  <div class="dashboard">
    <div class="dashboard-header">
      <div class="esp32-status">
        <div class="esp32-icon">
          <div class="chip" :class="{ online: esp32Online }">
            <div class="chip-pins">
              <div class="pin" v-for="n in 8" :key="n"></div>
            </div>
            <div class="chip-label">ESP32</div>
          </div>
        </div>
        <div class="esp32-info">
          <h1>ESP32 IoT Дашборд</h1>
          <div class="connection-status" :class="{ online: esp32Online }">
            <div class="status-indicator"></div>
            <span>{{ esp32Online ? "Подключен к Wi-Fi" : "Отключен" }}</span>
          </div>
          <div class="wifi-info" v-if="esp32Online">
            <small>SSID: {{ wifiSSID }} | IP: {{ wifiIP }}</small>
          </div>
        </div>
      </div>

      <div class="dashboard-controls">
        <button class="control-btn" @click="toggleConnection">
          {{ esp32Online ? "Отключить" : "Подключить" }}
        </button>
        <button class="control-btn refresh" @click="refreshData">
          <span class="refresh-icon" :class="{ spinning: isRefreshing }"
            >🔄</span
          >
          Обновить
        </button>
      </div>
    </div>

    <div class="sensors-grid">
      <BME280Sensor />
      <MQ135Sensor />
      <BH1750Sensor />
    </div>

    <div class="dashboard-footer">
      <div class="system-info">
        <div class="info-item">
          <span class="info-label">Время работы:</span>
          <span class="info-value">{{ uptime }}</span>
        </div>
        <div class="info-item">
          <span class="info-label">Последнее обновление:</span>
          <span class="info-value">{{ lastSystemUpdate }}</span>
        </div>
        <div class="info-item">
          <span class="info-label">Активных датчиков:</span>
          <span class="info-value">{{ activeSensors }}/3</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from "vue";
import BME280Sensor from "./BME280Sensor.vue";
import MQ135Sensor from "./MQ135Sensor.vue";
import BH1750Sensor from "./BH1750Sensor.vue";

const esp32Online = ref(true);
const wifiSSID = ref("ESP32_Network");
const wifiIP = ref("192.168.1.100");
const isRefreshing = ref(false);
const startTime = ref(Date.now());
const lastSystemUpdate = ref("");

const uptime = computed(() => {
  const now = Date.now();
  const diff = now - startTime.value;
  const hours = Math.floor(diff / (1000 * 60 * 60));
  const minutes = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60));
  const seconds = Math.floor((diff % (1000 * 60)) / 1000);
  return `${hours.toString().padStart(2, "0")}:${minutes
    .toString()
    .padStart(2, "0")}:${seconds.toString().padStart(2, "0")}`;
});

const activeSensors = computed(() => {
  return esp32Online.value ? 3 : 0;
});

const updateTime = () => {
  lastSystemUpdate.value = new Date().toLocaleString("ru-RU");
};

const toggleConnection = () => {
  esp32Online.value = !esp32Online.value;
  updateTime();
};

const refreshData = async () => {
  isRefreshing.value = true;
  updateTime();

  await new Promise((resolve) => setTimeout(resolve, 1000));

  isRefreshing.value = false;
};

let uptimeInterval: number;

onMounted(() => {
  updateTime();

  uptimeInterval = setInterval(() => {
    startTime.value = startTime.value;
  }, 1000);
});

onUnmounted(() => {
  if (uptimeInterval) {
    clearInterval(uptimeInterval);
  }
});
</script>

<style scoped>
.dashboard {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 20px;
  font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
}

.dashboard-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 30px;
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  border-radius: 20px;
  padding: 20px;
  border: 1px solid rgba(255, 255, 255, 0.2);
}

.esp32-status {
  display: flex;
  align-items: center;
  gap: 20px;
}

.esp32-icon {
  position: relative;
}

.chip {
  width: 80px;
  height: 60px;
  background: linear-gradient(145deg, #2c3e50, #34495e);
  border-radius: 8px;
  position: relative;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.3);
}

.chip.online {
  background: linear-gradient(145deg, #27ae60, #2ecc71);
  box-shadow: 0 4px 20px rgba(46, 204, 113, 0.4);
}

.chip-pins {
  position: absolute;
  top: -2px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 2px;
}

.pin {
  width: 3px;
  height: 4px;
  background: #ecf0f1;
  border-radius: 1px;
}

.chip-label {
  position: absolute;
  bottom: 5px;
  left: 50%;
  transform: translateX(-50%);
  font-size: 0.7rem;
  font-weight: bold;
  color: white;
  text-align: center;
}

.esp32-info h1 {
  margin: 0 0 10px 0;
  color: white;
  font-size: 2rem;
  font-weight: 600;
}

.connection-status {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 5px;
}

.status-indicator {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: #e74c3c;
  transition: all 0.3s ease;
}

.connection-status.online .status-indicator {
  background: #27ae60;
  box-shadow: 0 0 10px rgba(39, 174, 96, 0.5);
}

.wifi-info {
  color: rgba(255, 255, 255, 0.8);
  font-size: 0.9rem;
}

.dashboard-controls {
  display: flex;
  gap: 12px;
}

.control-btn {
  padding: 12px 20px;
  border: none;
  border-radius: 25px;
  background: rgba(255, 255, 255, 0.2);
  color: white;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.3);
}

.control-btn:hover {
  background: rgba(255, 255, 255, 0.3);
  transform: translateY(-2px);
}

.refresh {
  display: flex;
  align-items: center;
  gap: 8px;
}

.refresh-icon {
  transition: transform 0.3s ease;
}

.refresh-icon.spinning {
  animation: spin 1s linear infinite;
}

@keyframes spin {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}

.sensors-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 20px;
  margin-bottom: 30px;
}

.dashboard-footer {
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  border-radius: 15px;
  padding: 20px;
  border: 1px solid rgba(255, 255, 255, 0.2);
}

.system-info {
  display: flex;
  justify-content: space-around;
  flex-wrap: wrap;
  gap: 20px;
}

.info-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}

.info-label {
  color: rgba(255, 255, 255, 0.8);
  font-size: 0.9rem;
  margin-bottom: 5px;
}

.info-value {
  color: white;
  font-size: 1.2rem;
  font-weight: 600;
}

@media (max-width: 768px) {
  .dashboard-header {
    flex-direction: column;
    gap: 20px;
    text-align: center;
  }

  .sensors-grid {
    grid-template-columns: 1fr;
  }

  .system-info {
    flex-direction: column;
    gap: 15px;
  }
}
</style>
