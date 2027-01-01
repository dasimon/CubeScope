<script setup lang="ts">
// Perfmon stats of the last query (deltas of cumulative counters, pushed by SignalR).
// Server-GLOBAL counters (accepted for the MVP): concurrent activity pollutes the deltas.
import { onMounted } from 'vue'
import { useI18n } from 'vue-i18n'
import DataTable from 'primevue/datatable'
import Column from 'primevue/column'
import Message from 'primevue/message'
import Button from 'primevue/button'
import { actions, store } from '../store'

const { t, locale } = useI18n()
onMounted(() => void actions.loadStatsStatus())
</script>

<template>
  <div class="stats-panel">
    <Message v-if="store.statsStatus?.status === 'Unavailable'" severity="warn" class="stats-msg">
      {{ t('stats.unavailable', { detail: store.statsStatus.detail }) }}
      <Button :label="t('common.retry')" link size="small" @click="actions.loadStatsStatus()" />
    </Message>
    <template v-else-if="store.stats.length">
      <div class="stats-header">
        {{ t('stats.header', { ms: store.statsQueryDurationMs }) }}
      </div>
      <DataTable :value="store.stats" scrollable scroll-height="flex" size="small" class="stats-table">
        <Column field="category" :header="t('stats.category')" class="col-fit stats-category" />
        <Column field="counter" :header="t('stats.counter')" />
        <Column field="delta" :header="t('stats.delta')" class="col-end stats-delta">
          <template #body="{ data }">{{ data.delta.toLocaleString(locale) }}</template>
        </Column>
      </DataTable>
    </template>
    <div v-else class="stats-empty">
      <span v-if="store.statsStatus?.status === 'Ready'">{{ t('stats.ready') }}</span>
      <span v-else>{{ t('stats.waiting') }}</span>
    </div>
  </div>
</template>

<style scoped>
.stats-panel {
  height: 100%;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}
.stats-msg {
  margin: 0.75rem;
}
.stats-header {
  padding: 0.4rem 0.75rem;
  font-size: 0.8rem;
  color: var(--p-text-muted-color);
}
.stats-table {
  flex: 1;
  font-variant-numeric: tabular-nums;
}
.stats-table :deep(.p-datatable-table) {
  max-width: 100%;
  align-self: flex-start; /* the scroll container is a flex column: it stretches */
  width: auto;
  min-width: 0;
}
:deep(td.stats-category) {
  color: var(--p-text-muted-color);
}
:deep(.stats-delta) {
  min-width: 8rem;
  font-weight: 600;
}
.stats-empty {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--p-text-muted-color);
}
</style>
