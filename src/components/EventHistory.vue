<template>
  <div class="event-history card">
    <div class="header">
      <h3>📜 事件历史</h3>
      <button
        v-if="history.length > 0"
        class="btn-sm ghost"
        @click="expandedId = expandedId ? null : (sortedHistory[0]?.id || null)"
      >
        {{ expandedId ? '全部收起' : '展开最新' }}
      </button>
    </div>

    <div v-if="history.length === 0" class="empty">
      <div class="empty-icon">🎯</div>
      <div class="empty-text">暂无事件记录</div>
      <div class="empty-sub">随着游戏进行，随机事件将在此记录</div>
    </div>

    <div v-else>
      <div class="toolbar">
        <div class="filters">
          <select v-model="filterPriority" class="select-sm">
            <option value="all">全部优先级</option>
            <option v-for="(label, key) in priorityLabels" :key="key" :value="key">
              {{ priorityIcons[key] }} {{ label }}
            </option>
          </select>

          <select v-model="filterType" class="select-sm">
            <option value="all">全部类型</option>
            <option v-for="(cfg, key) in eventTypes" :key="key" :value="key">
              {{ cfg.label }}
            </option>
          </select>

          <select v-model="sortOrder" class="select-sm">
            <option value="desc">时间倒序</option>
            <option value="asc">时间正序</option>
            <option value="priority">按优先级</option>
          </select>
        </div>

        <div class="stats">
          共 <strong>{{ sortedHistory.length }}</strong> 条
        </div>
      </div>

      <div class="summary-bar">
        <div
          v-for="(cfg, key) in priorityLabels"
          :key="key"
          class="summary-chip"
          :style="{ borderColor: priorityColors[key] }"
        >
          <span class="dot" :style="{ background: priorityColors[key] }"></span>
          {{ cfg }}: {{ countByPriority[key] || 0 }}
        </div>
      </div>

      <div class="list">
        <div
          v-for="entry in sortedHistory"
          :key="entry.id"
          class="entry"
          :class="{ expanded: expandedId === entry.id }"
        >
          <div class="entry-head" @click="toggleExpand(entry.id)">
            <div class="left">
              <span
                class="priority-dot"
                :style="{ background: priorityColors[entry.priority] }"
              ></span>
              <span class="entry-day">D{{ entry.day }}</span>
              <span class="entry-title">{{ priorityIcons[entry.priority] }} {{ entry.label }}</span>
            </div>
            <div class="right">
              <span
                v-if="entry.targetName"
                class="target-chip"
                :title="'涉及：' + entry.targetName"
              >
                👤 {{ entry.targetName }}
              </span>
              <span
                v-if="entry.resolution?.note"
                class="resolution-chip"
              >
                {{ entry.resolution.note }}
              </span>
              <span class="chev">{{ expandedId === entry.id ? '▾' : '▸' }}</span>
            </div>
          </div>

          <div v-if="expandedId === entry.id" class="entry-body">
            <p class="entry-desc">{{ entry.description }}</p>

            <div v-if="entry.impactDescription" class="impact-row">
              <span class="label">预期影响：</span>
              <span class="value">{{ entry.impactDescription }}</span>
            </div>

            <div class="impact-section">
              <div class="section-title">📊 实际影响复盘</div>

              <div class="impact-grid">
                <div
                  class="impact-cell"
                  :class="{ 'has-value': entry.impact?.moneyDelta !== 0 }"
                >
                  <div class="cell-label">💰 资金</div>
                  <div class="cell-value" :class="deltaClass(entry.impact?.moneyDelta)">
                    {{ formatDelta(entry.impact?.moneyDelta, '¥') }}
                  </div>
                </div>

                <div
                  class="impact-cell"
                  :class="{ 'has-value': entry.impact?.fansDelta !== 0 }"
                >
                  <div class="cell-label">⭐ 粉丝</div>
                  <div class="cell-value" :class="deltaClass(entry.impact?.fansDelta)">
                    {{ formatDelta(entry.impact?.fansDelta) }}
                  </div>
                </div>
              </div>

              <div v-if="Object.keys(entry.impact?.traineeImpacts || {}).length > 0" class="trainee-impacts">
                <div class="sub-title">👥 练习生影响</div>
                <div
                  v-for="(ti, tid) in entry.impact.traineeImpacts"
                  :key="tid"
                  class="trainee-row"
                >
                  <div class="trainee-name">
                    <strong>{{ ti.name }}</strong>
                    <span v-if="ti.statusChanged" class="status-change">
                      （{{ ti.statusChanged }}）
                    </span>
                  </div>
                  <div class="trainee-deltas">
                    <span
                      v-if="ti.stressDelta"
                      class="delta-tag stress"
                      :class="deltaClass(ti.stressDelta)"
                    >
                      压力{{ formatDelta(ti.stressDelta) }}
                    </span>
                    <span
                      v-if="ti.fatigueDelta"
                      class="delta-tag fatigue"
                      :class="deltaClass(ti.fatigueDelta)"
                    >
                      疲劳{{ formatDelta(ti.fatigueDelta) }}
                    </span>
                    <span
                      v-if="ti.illnessDaysDelta"
                      class="delta-tag illness"
                    >
                      休养+{{ ti.illnessDaysDelta }}天
                    </span>
                    <span
                      v-if="ti.fansDelta"
                      class="delta-tag fans"
                      :class="deltaClass(ti.fansDelta)"
                    >
                      粉丝{{ formatDelta(ti.fansDelta) }}
                    </span>
                    <span
                      v-for="(v, s) in ti.statDeltas"
                      :key="s"
                      class="delta-tag stat"
                      :class="deltaClass(v)"
                    >
                      {{ statLabels[s] }}{{ formatDelta(v) }}
                    </span>
                  </div>
                </div>
              </div>

              <div v-if="hasExtraImpact(entry.impact)" class="extra-impacts">
                <div v-if="entry.impact?.poachingCost" class="extra-row">
                  💸 挽留花费：<strong class="delta-negative">-¥{{ entry.impact.poachingCost.toLocaleString() }}</strong>
                </div>
                <div v-if="entry.impact?.traineeLost" class="extra-row">
                  🚪 失去练习生：<strong>{{ entry.impact.traineeLost }}</strong>
                </div>
                <div v-if="entry.impact?.boostedStat" class="extra-row">
                  ✨ 属性爆发：<strong>{{ statLabels[entry.impact.boostedStat] }} +{{ entry.impact.boostedAmount }}</strong>
                </div>
                <div v-if="entry.impact?.illnessDuration" class="extra-row">
                  🏥 休养时长：<strong>{{ entry.impact.illnessDuration }} 天</strong>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { GAME_CONFIG } from '../config/gameConfig'

const props = defineProps({
  history: {
    type: Array,
    default: () => [],
  },
})

const expandedId = ref(null)
const filterPriority = ref('all')
const filterType = ref('all')
const sortOrder = ref('desc')

const priorityLabels = GAME_CONFIG.events.priorityLabels
const priorityColors = GAME_CONFIG.events.priorityColors
const priorityOrder = GAME_CONFIG.events.priorityOrder
const eventTypes = GAME_CONFIG.events.types
const statLabels = GAME_CONFIG.statLabels

const priorityIcons = {
  critical: '🚨',
  high: '⚠️',
  medium: '📢',
  low: '✨',
}

function toggleExpand(id) {
  expandedId.value = expandedId.value === id ? null : id
}

function formatDelta(v, prefix = '') {
  if (v == null || v === 0) return '—'
  const sign = v > 0 ? '+' : ''
  const num = Math.abs(v).toLocaleString()
  return `${prefix}${sign}${v < 0 ? '-' : ''}${num}`
}

function deltaClass(v) {
  if (v == null || v === 0) return ''
  return v > 0 ? 'delta-positive' : 'delta-negative'
}

function hasExtraImpact(impact) {
  if (!impact) return false
  return !!(
    impact.poachingCost ||
    impact.traineeLost ||
    impact.boostedStat ||
    impact.illnessDuration
  )
}

const countByPriority = computed(() => {
  const counts = {}
  for (const e of props.history) {
    counts[e.priority] = (counts[e.priority] || 0) + 1
  }
  return counts
})

const filteredHistory = computed(() => {
  return props.history.filter((e) => {
    if (filterPriority.value !== 'all' && e.priority !== filterPriority.value) return false
    if (filterType.value !== 'all' && e.type !== filterType.value) return false
    return true
  })
})

const sortedHistory = computed(() => {
  const arr = [...filteredHistory.value]
  if (sortOrder.value === 'asc') {
    arr.sort((a, b) => a.day - b.day)
  } else if (sortOrder.value === 'priority') {
    arr.sort((a, b) => {
      const pa = priorityOrder[a.priority] || 0
      const pb = priorityOrder[b.priority] || 0
      if (pb !== pa) return pb - pa
      return b.day - a.day
    })
  } else {
    arr.sort((a, b) => b.day - a.day)
  }
  return arr
})
</script>

<style scoped>
.event-history h3 {
  margin: 0;
}

.header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 0.75rem;
}

.btn-sm {
  padding: 0.35rem 0.75rem;
  font-size: 0.8rem;
  border-radius: 6px;
  border: 1px solid var(--border);
  background: transparent;
  color: var(--text-secondary);
  cursor: pointer;
}
.btn-sm:hover {
  background: var(--bg-soft);
}

.empty {
  text-align: center;
  padding: 2.5rem 1rem;
  color: var(--text-muted);
}
.empty-icon {
  font-size: 2rem;
  margin-bottom: 0.5rem;
}
.empty-text {
  font-weight: 600;
  color: var(--text-secondary);
  margin-bottom: 0.25rem;
}
.empty-sub {
  font-size: 0.8rem;
}

.toolbar {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 0.5rem;
  margin-bottom: 0.6rem;
}

.filters {
  display: flex;
  gap: 0.4rem;
  flex-wrap: wrap;
}

.select-sm {
  padding: 0.3rem 0.55rem;
  font-size: 0.8rem;
  border-radius: 6px;
  border: 1px solid var(--border);
  background: var(--bg-card);
  color: var(--text-primary);
  outline: none;
}
.select-sm:focus {
  border-color: var(--accent);
}

.stats {
  font-size: 0.8rem;
  color: var(--text-muted);
}

.summary-bar {
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
  margin-bottom: 0.75rem;
  padding-bottom: 0.6rem;
  border-bottom: 1px solid var(--border);
}

.summary-chip {
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  font-size: 0.75rem;
  padding: 0.2rem 0.55rem;
  border-radius: 999px;
  border: 1px solid;
  color: var(--text-secondary);
}
.summary-chip .dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
}

.list {
  max-height: 420px;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.entry {
  border: 1px solid var(--border);
  border-radius: 8px;
  overflow: hidden;
  transition: border-color 0.15s;
}
.entry.expanded {
  border-color: var(--accent);
}

.entry-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.5rem;
  padding: 0.6rem 0.8rem;
  cursor: pointer;
  background: var(--bg-soft);
  user-select: none;
}
.entry-head:hover {
  background: var(--bg-hover);
}

.entry-head .left,
.entry-head .right {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.entry-head .right {
  flex-shrink: 0;
}

.priority-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  flex-shrink: 0;
}

.entry-day {
  font-size: 0.72rem;
  color: var(--text-muted);
  background: var(--bg-card);
  padding: 0.1rem 0.45rem;
  border-radius: 4px;
  font-family: 'SF Mono', monospace;
}

.entry-title {
  font-weight: 600;
  font-size: 0.9rem;
}

.target-chip,
.resolution-chip {
  font-size: 0.72rem;
  padding: 0.12rem 0.5rem;
  border-radius: 4px;
  background: var(--bg-card);
  color: var(--text-secondary);
  border: 1px solid var(--border);
}
.resolution-chip {
  background: var(--accent);
  color: #fff;
  border-color: var(--accent);
  opacity: 0.9;
}

.chev {
  color: var(--text-muted);
  font-size: 0.75rem;
  width: 14px;
  text-align: center;
}

.entry-body {
  padding: 0.9rem 1rem;
  border-top: 1px solid var(--border);
  background: var(--bg-card);
}

.entry-desc {
  margin: 0 0 0.6rem;
  font-size: 0.88rem;
  line-height: 1.55;
  color: var(--text-secondary);
}

.impact-row {
  background: var(--bg-soft);
  border-left: 3px solid var(--accent);
  padding: 0.5rem 0.75rem;
  border-radius: 0 6px 6px 0;
  font-size: 0.82rem;
  margin-bottom: 0.8rem;
}
.impact-row .label {
  color: var(--text-muted);
  font-weight: 600;
}
.impact-row .value {
  color: var(--text-primary);
}

.section-title {
  font-weight: 600;
  font-size: 0.85rem;
  margin-bottom: 0.55rem;
  color: var(--text-primary);
}
.sub-title {
  font-size: 0.8rem;
  font-weight: 600;
  margin: 0.7rem 0 0.4rem;
  color: var(--text-secondary);
}

.impact-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 0.5rem;
}

.impact-cell {
  background: var(--bg-soft);
  border-radius: 6px;
  padding: 0.5rem 0.7rem;
  opacity: 0.55;
  transition: opacity 0.15s;
}
.impact-cell.has-value {
  opacity: 1;
}

.cell-label {
  font-size: 0.72rem;
  color: var(--text-muted);
  margin-bottom: 0.2rem;
}
.cell-value {
  font-weight: 700;
  font-size: 1rem;
}

.delta-positive { color: #22c55e; }
.delta-negative { color: #ef4444; }

.trainee-impacts {
  margin-top: 0.3rem;
}

.trainee-row {
  background: var(--bg-soft);
  border-radius: 6px;
  padding: 0.45rem 0.7rem;
  margin-bottom: 0.35rem;
}

.trainee-name {
  font-size: 0.82rem;
  margin-bottom: 0.3rem;
}
.status-change {
  font-weight: 400;
  color: var(--accent);
  font-size: 0.78rem;
}

.trainee-deltas {
  display: flex;
  flex-wrap: wrap;
  gap: 0.3rem;
}

.delta-tag {
  font-size: 0.7rem;
  padding: 0.1rem 0.45rem;
  border-radius: 4px;
  background: var(--bg-card);
  border: 1px solid var(--border);
}
.delta-tag.stress { color: #f97316; border-color: #fdba74; }
.delta-tag.fatigue { color: #8b5cf6; border-color: #c4b5fd; }
.delta-tag.illness { color: #ef4444; border-color: #fca5a5; background: #fef2f2; }
.delta-tag.fans { color: #3b82f6; border-color: #93c5fd; }
.delta-tag.stat { color: #10b981; border-color: #6ee7b7; }

.extra-impacts {
  margin-top: 0.7rem;
  padding-top: 0.6rem;
  border-top: 1px dashed var(--border);
}
.extra-row {
  font-size: 0.82rem;
  padding: 0.25rem 0;
  color: var(--text-secondary);
}
</style>
