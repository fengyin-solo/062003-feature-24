<template>
  <div class="modal-overlay">
    <div class="modal card" :style="{ borderTopColor: priorityColor }">
      <div class="header">
        <h3>
          <span v-if="priorityIcon">{{ priorityIcon }}</span>
          {{ event.label }}
        </h3>
        <span
          class="priority-tag"
          :style="{ background: priorityColor, color: '#fff' }"
        >
          {{ priorityLabel }}
        </span>
      </div>

      <div class="day-badge">第 {{ event.day }} 天</div>

      <p class="desc">{{ event.description }}</p>

      <p v-if="event.target" class="target">涉及：{{ event.target.name }}</p>

      <div v-if="event.impactDescription" class="impact-box">
        <div class="impact-title">📌 影响说明</div>
        <div class="impact-text">{{ event.impactDescription }}</div>
      </div>

      <div v-if="event.type === 'poaching'" class="choices">
        <button class="btn primary" @click="$emit('resolve', true)">
          花重金挽留 (¥8,000~15,000)
        </button>
        <button class="btn danger" @click="$emit('resolve', false)">
          顺其自然
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'
import { GAME_CONFIG } from '../config/gameConfig'

const props = defineProps({
  event: Object,
})
defineEmits(['resolve'])

const priorityLabel = computed(() => {
  return GAME_CONFIG.events.priorityLabels[props.event?.priority] || '普通'
})

const priorityColor = computed(() => {
  return GAME_CONFIG.events.priorityColors[props.event?.priority] || '#3b82f6'
})

const priorityIcon = computed(() => {
  const map = {
    critical: '🚨',
    high: '⚠️',
    medium: '📢',
    low: '✨',
  }
  return map[props.event?.priority] || '📢'
})
</script>

<style scoped>
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.55);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 120;
  padding: 1rem;
  animation: fadeIn 0.2s ease;
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

.modal {
  max-width: 440px;
  width: 100%;
  padding: 1.5rem;
  border-top: 4px solid var(--accent);
  animation: slideUp 0.25s ease;
}

@keyframes slideUp {
  from { transform: translateY(20px); opacity: 0; }
  to { transform: translateY(0); opacity: 1; }
}

.header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.75rem;
  margin-bottom: 0.5rem;
}

.header h3 {
  margin: 0;
  display: flex;
  align-items: center;
  gap: 0.35rem;
  flex: 1;
  font-size: 1.2rem;
}

.priority-tag {
  flex-shrink: 0;
  font-size: 0.72rem;
  font-weight: 600;
  padding: 0.25rem 0.6rem;
  border-radius: 999px;
  letter-spacing: 0.5px;
}

.day-badge {
  display: inline-block;
  font-size: 0.75rem;
  color: var(--text-muted);
  background: var(--bg-soft);
  padding: 0.15rem 0.55rem;
  border-radius: 4px;
  margin-bottom: 0.75rem;
}

.desc {
  color: var(--text-secondary);
  margin: 0.5rem 0 0.75rem;
  line-height: 1.6;
}

.target {
  font-weight: 600;
  margin-bottom: 1rem;
  color: var(--text-primary);
}

.impact-box {
  background: var(--bg-soft);
  border-radius: 8px;
  padding: 0.85rem 1rem;
  margin-bottom: 1.25rem;
  border-left: 3px solid var(--accent);
}

.impact-title {
  font-size: 0.8rem;
  font-weight: 600;
  margin-bottom: 0.35rem;
  color: var(--text-primary);
}

.impact-text {
  font-size: 0.88rem;
  color: var(--text-secondary);
  line-height: 1.5;
}

.choices {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}
</style>
