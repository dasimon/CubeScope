<script setup lang="ts">
// Connection dialog: server (Integrated Security only — settled decision),
// then catalog selection. Pre-filled from recent connections.
import { computed, onMounted, ref } from 'vue'
import { useI18n } from 'vue-i18n'
import Dialog from 'primevue/dialog'
import Button from 'primevue/button'
import Select from 'primevue/select'
import InputText from 'primevue/inputtext'
import Checkbox from 'primevue/checkbox'
import Message from 'primevue/message'
import { useToast } from 'primevue/usetoast'
import { actions, isDevServer as isDev, store } from '../store'
import ScopeMark from './ScopeMark.vue'
import { setLocale, type Locale } from '../i18n'

const { t, locale } = useI18n()
const toast = useToast()

function errorToast(e: unknown) {
  toast.add({ severity: 'error', summary: t('toast.error'), detail: e instanceof Error ? e.message : String(e), life: 6000 })
}

const LANGS: { label: string; value: Locale }[] = [
  { label: 'FR', value: 'fr' },
  { label: 'EN', value: 'en' },
]

const server = ref('')

/**
 * Declaring a development server is done HERE, not at deploy time: if the checkbox
 * lived in the deploy dialog, the safeguard would be disarmed with one click under the
 * pressure of the action in progress. The list is persisted on the server side (SQLite).
 */
const isDevServer = computed({
  get: () =>
    store.devServers.some((s) => s.trim().toLowerCase() === server.value.trim().toLowerCase()),
  set: (v: boolean) => {
    if (server.value.trim()) actions.setDevServer(server.value.trim(), v).catch(errorToast)
  },
})
const catalog = ref<string | null>(null)

onMounted(async () => {
  // The dev list does not depend on a connection: load it now so the checkbox is right
  // before connecting, not only after.
  void actions.loadDevServers()
  await actions.loadRecent()
  if (store.recent.length > 0) {
    server.value = store.recent[0].server
    catalog.value = store.recent[0].catalog
  }
})

async function connect() {
  if (!server.value.trim()) return
  const wanted = catalog.value
  if (await actions.connect(server.value.trim())) {
    // Re-selects the last used catalog if it still exists
    try {
      if (wanted && store.catalogs.includes(wanted)) {
        await actions.setCatalog(wanted)
        store.showConnect = false
      } else if (store.catalogs.length === 1) {
        await actions.setCatalog(store.catalogs[0])
        store.showConnect = false
      }
    } catch (e) {
      errorToast(e) // stay in the dialog to choose another catalog
    }
    // Otherwise: stay in the dialog to choose the catalog
    catalog.value = store.catalog
  }
}

async function chooseCatalog() {
  if (!catalog.value) return
  try {
    await actions.setCatalog(catalog.value)
    store.showConnect = false
  } catch (e) {
    errorToast(e)
  }
}

// A server alone repeats one already listed with its catalog: keep the useful entry.
const recents = computed(() =>
  store.recent
    .filter((r) => r.catalog || !store.recent.some((o) => o.catalog && o.server.toLowerCase() === r.server.toLowerCase()))
    .slice(0, 5),
)
function isPicked(r: { server: string; catalog: string | null }): boolean {
  return r.server === server.value.trim() && r.catalog === catalog.value
}

function pickRecent(r: { server: string; catalog: string | null }) {
  server.value = r.server
  catalog.value = r.catalog
}
</script>

<template>
  <Dialog
    v-model:visible="store.showConnect"
    modal
    :closable="store.connected"
    :style="{ width: '32rem' }"
  >
    <template #header>
      <div class="connect-header">
        <span class="p-dialog-title">{{ t('connect.title') }}</span>
        <span class="connect-lang">
          <button
            v-for="l in LANGS"
            :key="l.value"
            type="button"
            :class="{ on: locale === l.value }"
            :aria-pressed="locale === l.value"
            @click="setLocale(l.value)"
          >
            {{ l.label }}
          </button>
        </span>
      </div>
    </template>
    <div class="connect-form">
      <div v-if="recents.length" class="connect-recent">
        <span class="connect-recent-label">{{ t('connect.recent') }}</span>
        <button
          v-for="r in recents"
          :key="r.server + '|' + (r.catalog ?? '')"
          type="button"
          class="recent"
          :class="{ on: isPicked(r) }"
          :aria-pressed="isPicked(r)"
          :disabled="store.connecting"
          @click="pickRecent(r)"
        >
          <ScopeMark :state="isDev(r.server) ? 'cube' : 'prod'" :size="16" />
          <span class="recent-server">{{ r.server }}</span>
          <span class="recent-catalog">{{ r.catalog }}</span>
          <span class="recent-env" :class="isDev(r.server) ? 'dev' : 'prod'">{{
            isDev(r.server) ? t('toolbar.envDev') : t('toolbar.envProd')
          }}</span>
        </button>
      </div>

      <label>
        {{ t('connect.server') }}
        <InputText
          v-model="server"
          :placeholder="t('connect.serverPlaceholder')"
          :disabled="store.connecting"
          autofocus
          @keydown.enter="connect"
        />
      </label>

      <div class="connect-dev">
        <Checkbox v-model="isDevServer" input-id="devServer" binary :disabled="!server.trim()" />
        <label for="devServer">{{ t('connect.devServer') }}</label>
      </div>

      <Message v-if="store.connectError" severity="error">{{ store.connectError }}</Message>

      <Button
        :label="t('connect.connect')"
        icon="pi pi-link"
        :loading="store.connecting"
        :disabled="!server.trim()"
        @click="connect"
      />

      <template v-if="store.connected && store.catalogs.length">
        <label>
          {{ t('connect.catalog') }}
          <Select
            v-model="catalog"
            :options="store.catalogs"
            :placeholder="t('connect.catalogPlaceholder')"
            @keydown.enter="chooseCatalog"
          />
        </label>
        <Button :label="t('connect.open')" icon="pi pi-database" :disabled="!catalog" @click="chooseCatalog" />
      </template>
    </div>
  </Dialog>
</template>

<style scoped>
.connect-form {
  display: flex;
  flex-direction: column;
  gap: 0.9rem;
}
.connect-form label {
  display: flex;
  flex-direction: column;
  gap: 0.35rem;
  font-size: 0.9rem;
}
.connect-dev {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-top: -0.35rem;
}
/* `.connect-form label` lays out ALL the form's labels as a column (field above
   its caption). A checkbox needs the opposite: the text goes beside it, not
   below — without this reset to a row, the checkbox and its label stack up. */
.connect-dev label {
  flex-direction: row;
  font-size: 0.9rem;
  cursor: pointer;
}
.connect-recent {
  display: flex;
  flex-direction: column;
  gap: 1px;
}
.connect-recent-label {
  margin-bottom: 0.3rem;
  font-size: 0.9rem;
}
.recent {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  padding: 0.4rem 0.6rem;
  border: 1px solid transparent;
  border-radius: 4px;
  background: none;
  font: inherit;
  text-align: left;
  color: var(--scope-text);
  cursor: pointer;
}
.recent:hover {
  background: var(--scope-bg-3);
}
.recent.on {
  background: var(--scope-bg-3);
  border-color: var(--scope-line-2);
}
.recent-server {
  font-weight: 560;
}
.recent-catalog {
  flex: 1;
  color: var(--scope-text-2);
}
.recent-env {
  font-size: 11px;
  font-weight: 600;
}
.recent-env.dev {
  color: var(--scope-face-top);
}
.recent-env.prod {
  color: var(--scope-prod);
}
.connect-header {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.connect-lang {
  display: inline-flex;
  gap: 2px;
}
.connect-lang button {
  padding: 2px 8px;
  border: 0;
  border-radius: 3px;
  background: none;
  font: inherit;
  font-size: 12px;
  color: var(--scope-text-2);
  cursor: pointer;
}
.connect-lang button:hover,
.connect-lang button.on {
  background: var(--scope-bg-3);
  color: var(--scope-text);
}
</style>
