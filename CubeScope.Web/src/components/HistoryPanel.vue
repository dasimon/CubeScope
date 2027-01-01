<script setup lang="ts">
// Query history (SQLite on the server side). Local text filter (over the loaded entries),
// double-click or pencil button: reloads the MDX into the editor; copy button: clipboard.
import { computed, ref } from 'vue'
import { useI18n } from 'vue-i18n'
import DataTable from 'primevue/datatable'
import Column from 'primevue/column'
import InputText from 'primevue/inputtext'
import Button from 'primevue/button'
import { useToast } from 'primevue/usetoast'
import type { HistoryEntry } from '../api'
import { actions, store } from '../store'

const { t } = useI18n()
const toast = useToast()
const filter = ref('')

const filtered = computed(() => {
  const f = filter.value.trim().toLowerCase()
  if (!f) return store.history
  return store.history.filter(
    (h) =>
      h.mdx.toLowerCase().includes(f) ||
      (h.catalog ?? '').toLowerCase().includes(f) ||
      (h.error ?? '').toLowerCase().includes(f),
  )
})

function onRowDblClick(e: { data: HistoryEntry }) {
  actions.loadFromHistory(e.data)
}

async function copyMdx(entry: HistoryEntry) {
  try {
    await navigator.clipboard.writeText(entry.mdx)
    toast.add({ severity: 'success', summary: t('history.mdxCopied'), life: 3000 })
  } catch (e) {
    toast.add({ severity: 'error', summary: t('results.copyFailed'), detail: e instanceof Error ? e.message : String(e), life: 6000 })
  }
}

function shortMdx(mdx: string): string {
  return mdx.replace(/\s+/g, ' ').trim().slice(0, 400)
}

function localTime(utc: string): string {
  return new Date(utc).toLocaleString()
}
</script>

<template>
  <div class="history-panel">
    <div class="history-bar">
      <InputText v-model="filter" :placeholder="t('history.filterPlaceholder')" size="small" class="history-filter" />
      <Button icon="pi pi-refresh" text size="small" :title="t('common.reload')" @click="actions.loadHistory()" />
    </div>
    <DataTable
      :value="filtered"
      scrollable
      scroll-height="flex"
      size="small"
      class="history-table"
      data-key="id"
      @row-dblclick="onRowDblClick"
    >
      <Column header="" style="width: 2rem">
        <template #body="{ data }">
          <i
            :class="data.success ? 'pi pi-check-circle history-ok' : 'pi pi-times-circle history-ko'"
            :title="data.error ?? ''"
          />
        </template>
      </Column>
      <Column :header="t('history.executed')" class="col-fit">
        <template #body="{ data }">{{ localTime(data.executedUtc) }}</template>
      </Column>
      <Column field="catalog" :header="t('history.catalog')" class="col-fit" />
      <Column header="MDX" class="col-fill">
        <template #body="{ data }">
          <span class="history-mdx" :title="data.mdx">{{ shortMdx(data.mdx) }}</span>
        </template>
      </Column>
      <Column field="durationMs" :header="t('history.ms')" class="col-end" />
      <Column field="cellCount" :header="t('history.cells')" class="col-end" />
      <Column header="" class="col-fit">
        <template #body="{ data }">
          <Button
            icon="pi pi-pencil"
            text
            size="small"
            :title="t('history.loadInEditor')"
            @click="actions.loadFromHistory(data)"
          />
          <Button icon="pi pi-copy" text size="small" :title="t('history.copyMdx')" @click="copyMdx(data)" />
        </template>
      </Column>
    </DataTable>
  </div>
</template>

<style scoped>
.history-panel {
  height: 100%;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}
.history-bar {
  display: flex;
  align-items: center;
  gap: 0.25rem;
  padding: 0.3rem 0.5rem;
}
.history-filter {
  flex: 1;
  max-width: 24rem;
}
.history-table {
  flex: 1;
}
.history-ok {
  color: var(--p-green-400);
}
.history-ko {
  color: var(--p-red-400);
}
.history-mdx {
  font-family: var(--font-mono);
  font-size: 0.85em;
}
</style>
