<script setup lang="ts">
// Metadata explorer: measures (by folder) + dimensions → hierarchies → levels,
// and under each hierarchy a "Members" folder that goes down to the leaves (SSMS-style).
// Double-click or drag to the editor: inserts the UniqueName. Drag to the Builder panel: adds the item.
import { computed, ref, watch } from 'vue'
import { useI18n } from 'vue-i18n'
import Tree from 'primevue/tree'
import Select from 'primevue/select'
import Button from 'primevue/button'
import { useToast } from 'primevue/usetoast'
import type { TreeNode } from 'primevue/treenode'
import { api, type MeasureMeta, type MemberNode } from '../api'
import { actions, store } from '../store'
import { ITEM_MIME, type DragItem } from '../builder'

const { t } = useI18n()
const toast = useToast()


// Levels already loaded, by node key. Kept apart from the tree itself because `nodes` is a
// computed: recomputing it (cube change, refresh) would overwrite children stored in the
// nodes, whereas here they survive.
const loaded = ref(new Map<string, { nodes: MemberNode[]; hasMore: boolean }>())
const pending = ref(new Set<string>())
const failed = ref(new Set<string>())
// Open branches, and their state before a filter opened others (see onFilter).
const expandedKeys = ref<Record<string, boolean>>({})
let beforeFilter: Record<string, boolean> | null = null

// Expanded members belong to the cube they were read from: forget them when the server,
// catalog or cube changes (same unique names can exist on the other side).
watch(
  () => store.contextRevision,
  () => {
    loaded.value = new Map()
    pending.value = new Set()
    failed.value = new Set()
    expandedKeys.value = {}
    beforeFilter = null
  },
)

async function onSelectCube(cube: string, refresh = false) {
  try {
    await actions.selectCube(cube, refresh)
  } catch (e) {
    toast.add({ severity: 'error', summary: t('toast.error'), detail: e instanceof Error ? e.message : String(e), life: 6000 })
  }
}

/** Recursively builds the already-loaded subtree under a key. */
function buildMembers(key: string, parentCount: number, hierarchy: string): TreeNode[] {
  const cran = loaded.value.get(key)
  if (!cran) return []

  const enfants: TreeNode[] = cran.nodes.map((m) => ({
    key: `m:${m.uniqueName}`,
    label: m.caption,
    icon: 'pi pi-circle-fill',
    data: m.uniqueName,
    title: m.uniqueName,
    dragItem: { kind: 'member', uniqueName: m.uniqueName, hierarchyUniqueName: hierarchy, caption: m.caption } satisfies DragItem,
    // childrenCount === 0: true leaf, no arrow. -1: unknown, keep it expandable
    // rather than wrongly declaring it a leaf and making it silent.
    leaf: m.childrenCount === 0,
    loading: pending.value.has(`m:${m.uniqueName}`),
    children: buildMembers(`m:${m.uniqueName}`, m.childrenCount, hierarchy),
  }))

  if (cran.hasMore) {
    // The exact number comes from the parent's cardinality, which the server already gave;
    // so it did not have to count again. Unknown (-1) → say so without a number.
    const reste = parentCount - cran.nodes.length
    enfants.push({
      key: `${key}:more`,
      label: reste > 0 ? t('explorer.more', { n: reste }) : t('explorer.moreUnknown'),
      icon: 'pi pi-ellipsis-h',
      selectable: false,
      leaf: true,
    })
  }
  return enfants
}

async function onNodeExpand(node: TreeNode): Promise<void> {
  const key = node.key as string
  if (!store.cube) return
  if (loaded.value.has(key) || pending.value.has(key)) return
  // Neither the "Members" folder nor a member: measures, dimensions, levels stay static.
  const estHierarchie = key.startsWith('mb:')
  if (!estHierarchie && !key.startsWith('m:')) return

  const parent = key.slice(key.indexOf(':') + 1)
  // The answer is dropped if the context changed while it was in flight (the maps were reset).
  const revision = store.contextRevision
  pending.value = new Set(pending.value).add(key)
  failed.value.delete(key)
  try {
    const cran = await api.children(store.cube, parent, estHierarchie)
    if (revision === store.contextRevision) loaded.value = new Map(loaded.value).set(key, cran)
  } catch {
    // An unreadable level (permissions, member gone since the metadata was loaded) must not
    // leave a node spinning forever: mark it, and the user can collapse it.
    if (revision === store.contextRevision) failed.value = new Set(failed.value).add(key)
  } finally {
    if (revision === store.contextRevision) {
      const p = new Set(pending.value)
      p.delete(key)
      pending.value = p
    }
  }
}

interface Folder {
  path: string
  folders: Map<string, Folder>
  measures: MeasureMeta[]
}

/** A display folder is a path: `\\` nests, `;` lists several folders for one measure (SSAS
 *  convention, same as SSMS and Excel). Empty segments (`A\\B`) are typing slips: skipped. */
function folderTree(list: { folder: string; measures: MeasureMeta[] }[]): Folder {
  const root: Folder = { path: '', folders: new Map(), measures: [] }
  for (const f of list)
    for (const path of f.folder.split(';')) {
      let at = root
      for (const name of path.split('\\').map((s) => s.trim()).filter(Boolean)) {
        let next = at.folders.get(name)
        if (!next) at.folders.set(name, (next = { path: `${at.path}\\${name}`, folders: new Map(), measures: [] }))
        at = next
      }
      at.measures.push(...f.measures)
    }
  return root
}

/** Folders first, then the measures placed directly here. */
function folderNodes(folder: Folder): { nodes: TreeNode[]; count: number } {
  let count = folder.measures.length
  const nodes: TreeNode[] = []
  for (const [name, sub] of [...folder.folders].sort(([a], [b]) => a.localeCompare(b))) {
    const inner = folderNodes(sub)
    count += inner.count
    nodes.push({
      key: `f:${sub.path}`,
      label: name,
      icon: 'pi pi-folder',
      count: inner.count,
      selectable: false,
      children: inner.nodes,
    })
  }
  for (const m of folder.measures)
    nodes.push({
      // The path is part of the key: a measure listed in two folders gives two nodes.
      key: `${folder.path}:${m.uniqueName}`,
      label: m.name,
      icon: 'pi pi-calculator',
      data: m.uniqueName,
      title: m.description || undefined,
      dragItem: { kind: 'measure', uniqueName: m.uniqueName, hierarchyUniqueName: '[Measures]', caption: m.name } satisfies DragItem,
      leaf: true,
    })
  return { nodes, count }
}

const nodes = computed<TreeNode[]>(() => {
  const meta = store.cubeMeta
  if (!meta) return []

  const measuresNode: TreeNode = {
    key: 'measures',
    label: t('explorer.measures'),
    icon: 'pi pi-calculator',
    count: meta.measureFolders.reduce((n, f) => n + f.measures.length, 0),
    selectable: false,
    children: folderNodes(folderTree(meta.measureFolders)).nodes,
  }

  const dimensionNodes: TreeNode[] = meta.dimensions.map((d) => ({
    key: d.uniqueName,
    label: d.name,
    icon: 'pi pi-table',
    data: d.uniqueName,
    children: d.hierarchies.map((h) => ({
      key: h.uniqueName,
      label: h.name,
      icon: 'pi pi-sitemap',
      data: h.uniqueName,
      dragItem: { kind: 'hierarchy', uniqueName: h.uniqueName, hierarchyUniqueName: h.uniqueName, caption: h.name } satisfies DragItem,
      children: [
        // The "Members" folder is ADDED to the levels, it does not replace them: that is the
        // SSMS layout, and the levels remain useful for inserting into the editor.
        {
          key: `mb:${h.uniqueName}`,
          label: failed.value.has(`mb:${h.uniqueName}`)
            ? t('explorer.membersError')
            : t('explorer.members'),
          icon: 'pi pi-folder',
          selectable: false,
          leaf: false,
          loading: pending.value.has(`mb:${h.uniqueName}`),
          // -1: at the first level there is no parent cardinality to announce.
          children: buildMembers(`mb:${h.uniqueName}`, -1, h.uniqueName),
        },
        ...h.levels.map((l) => ({
          key: l.uniqueName,
          label: l.name,
          icon: 'pi pi-minus',
          data: l.uniqueName,
          dragItem: { kind: 'level', uniqueName: l.uniqueName, hierarchyUniqueName: h.uniqueName, caption: l.name } satisfies DragItem,
          leaf: true,
        })),
      ],
    })),
  }))

  return [
    measuresNode,
    { key: 'dimensions', label: t('explorer.dimensions'), icon: 'pi pi-database', count: dimensionNodes.length, selectable: false, children: dimensionNodes },
  ]
})

// --- Filter: PrimeVue hides what does not match but leaves the branches closed, so a match
// three folders deep stays invisible. Open the branches leading to a match while filtering,
// then give back the tree as it was. ---
// Past this many matches (one or two letters), opening everything helps nobody.
const MAX_REVEALED = 300

function fold(s: string): string {
  return s.normalize('NFD').replace(/\p{M}/gu, '').toLowerCase()
}

function onFilter(e: { value: string }) {
  const wanted = fold((e.value ?? '').trim())
  if (!wanted) {
    if (beforeFilter) expandedKeys.value = beforeFilter
    beforeFilter = null
    return
  }
  beforeFilter ??= expandedKeys.value
  const open: Record<string, boolean> = {}
  let matches = 0
  const visit = (node: TreeNode): boolean => {
    let inside = false
    for (const child of node.children ?? []) if (visit(child)) inside = true
    if (inside) open[node.key as string] = true
    const self = fold(node.label ?? '').includes(wanted)
    if (self) matches++
    return self || inside
  }
  nodes.value.forEach(visit)
  expandedKeys.value = matches <= MAX_REVEALED ? open : beforeFilter
}

function onNodeDblClick(node: TreeNode) {
  if (typeof node.data === 'string') actions.requestInsert(node.data)
}

/**
 * Dragging carries the UniqueName as plain text: the editor drops it where it is released,
 * whereas double-click inserts at the current cursor. Both gestures remain useful.
 * Measures, hierarchies, levels and members also carry a typed payload for the Builder panel
 * (dimensions do not: a dimension is not a builder item).
 */
function onDragStart(e: DragEvent, node: TreeNode) {
  if (typeof node.data !== 'string' || !e.dataTransfer) return
  // PrimeVue 4.5 Tree: each node's content div handles dragstart and, when the tree has no
  // node drag-drop of its own (draggableNodes off), calls preventDefault — which CANCELS any
  // drag starting inside a node, ours included (observed: dragstart then nothing, no dragend).
  // Stop it here, before it bubbles up to that handler.
  e.stopPropagation()
  e.dataTransfer.setData('text/plain', node.data)
  if (node.dragItem) e.dataTransfer.setData(ITEM_MIME, JSON.stringify(node.dragItem))
  e.dataTransfer.effectAllowed = 'copy'
}
</script>

<template>
  <div class="explorer">
    <div class="explorer-bar">
      <Select
        v-if="store.cubes.length > 1"
        :model-value="store.cube"
        :options="store.cubes"
        size="small"
        class="explorer-cube"
        :disabled="store.running"
        @update:model-value="(c: string) => onSelectCube(c)"
      />
      <span v-else class="explorer-cube-name">{{ store.cube ?? '—' }}</span>
      <Button
        icon="pi pi-refresh"
        text
        size="small"
        :title="t('explorer.refresh')"
        :loading="store.metaLoading"
        @click="store.cube && onSelectCube(store.cube, true)"
      />
    </div>
    <p v-if="!store.cubeMeta" class="explorer-empty">
      {{ store.metaLoading ? t('explorer.loading') : t('explorer.notConnected') }}
    </p>
    <Tree
      v-else
      v-model:expanded-keys="expandedKeys"
      :value="nodes"
      :filter="true"
      filter-mode="lenient"
      :filter-placeholder="t('common.filter')"
      class="explorer-tree"
      :pt="{ nodeLabel: { style: 'user-select: none' } }"
      @node-expand="onNodeExpand"
      @filter="onFilter"
    >
      <template #default="{ node }">
        <span
          :title="node.title || (typeof node.data === 'string' ? node.data : '')"
          :draggable="typeof node.data === 'string'"
          @dblclick="onNodeDblClick(node)"
          @dragstart="onDragStart($event, node)"
          @dragend.stop
        >
          {{ node.label }}<span v-if="node.count != null" class="node-count">{{ node.count }}</span>
        </span>
      </template>
    </Tree>
    <div v-if="store.cubeMeta" class="explorer-hint">{{ t('explorer.dblclick') }}</div>
  </div>
</template>

<style scoped>
.explorer {
  height: 100%;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}
.explorer-bar {
  display: flex;
  align-items: center;
  gap: 0.25rem;
  padding: 0.3rem 0.5rem;
}
.explorer-cube {
  flex: 1;
}
.explorer-cube-name {
  flex: 1;
  font-weight: 600;
  font-size: 0.9rem;
  padding-left: 0.25rem;
}
.explorer-tree {
  flex: 1;
  overflow: auto;
  font-size: 0.88rem;
}
.explorer-empty {
  flex: 1;
  margin: 0;
  padding: 0.5rem 0.75rem;
  color: var(--p-text-muted-color);
}
.node-count {
  margin-left: 0.45rem;
  font-size: 0.8em;
  font-variant-numeric: tabular-nums;
  color: var(--scope-text-3);
}
.explorer-hint {
  padding: 0.25rem 0.5rem;
  font-size: 0.75rem;
  color: var(--p-text-muted-color);
  border-top: 1px solid var(--scope-line);
}
</style>
