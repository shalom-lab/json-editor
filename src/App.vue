<script setup lang="ts">
import { computed, onBeforeUnmount, reactive, ref } from 'vue'
import JsonEditor from './components/JsonEditor.vue'

type JsonValue =
  | null
  | boolean
  | number
  | string
  | Record<string, unknown>
  | unknown[]

type TemplateFile = {
  name: string
  data: JsonValue
}

type TemplateListItem = TemplateFile & {
  id: string
  source: 'builtin' | 'imported'
}

type PanelKey = 'sidebar' | 'editor' | 'preview'

const templateModules = import.meta.glob('../temp/*.json', {
  eager: true,
  import: 'default',
}) as Record<string, JsonValue>

const builtinTemplates: TemplateListItem[] = Object.entries(templateModules)
  .map(([path, data]) => {
    const name = path.split('/').pop()?.replace('.json', '') ?? path
    return {
      id: `builtin:${name}`,
      name,
      data,
      source: 'builtin' as const,
    }
  })
  .sort((a, b) => a.name.localeCompare(b.name))

const importedTemplates = ref<TemplateListItem[]>([])

const selectedTemplateId = ref<string | null>(builtinTemplates[0]?.id ?? null)
const selectedTemplateLabel = ref<string | null>(builtinTemplates[0]?.name ?? null)
const selectionOrigin = ref<'builtin' | 'imported' | 'custom'>(
  builtinTemplates[0] ? 'builtin' : 'custom'
)
const currentJson = ref<JsonValue>(cloneJson(builtinTemplates[0]?.data))
const currentFilename = ref(
  selectedTemplateLabel.value ? ensureJsonExtension(selectedTemplateLabel.value) : 'untitled.json'
)
const lastSaved = ref<Date | null>(null)
const editorMode = ref<'tree' | 'code'>('tree')
const panelVisibility = reactive<Record<PanelKey, boolean>>({
  sidebar: true,
  editor: true,
  preview: true,
})
const previewWidth = ref(320)
const minPreviewWidth = 240
const maxPreviewWidth = 720
const resizerWidth = 8
const isResizing = ref(false)
let resizeStartX = 0
let resizeStartWidth = 0

function cloneJson(value?: JsonValue): JsonValue {
  return JSON.parse(JSON.stringify(value ?? {}))
}

function ensureJsonExtension(filename: string) {
  return filename.toLowerCase().endsWith('.json') ? filename : `${filename}.json`
}

const sidebarSections = computed(() => [
  {
    title: '内置模板',
    items: builtinTemplates,
  },
  {
    title: '导入文件',
    items: importedTemplates.value,
  },
])

const gridTemplateColumns = computed(() => {
  const columns: string[] = []
  if (panelVisibility.sidebar) columns.push('260px')

  const hasEditor = panelVisibility.editor
  const hasPreview = panelVisibility.preview

  if (hasEditor && hasPreview) {
    columns.push('minmax(0, 1fr)')
    columns.push(`${resizerWidth}px`)
    columns.push(`${previewWidth.value}px`)
  } else if (hasEditor) {
    columns.push('1fr')
  } else if (hasPreview) {
    columns.push(`${previewWidth.value}px`)
  }

  return columns.length ? columns.join(' ') : '1fr'
})

const selectTemplate = (template: TemplateListItem) => {
  selectedTemplateId.value = template.id
  selectedTemplateLabel.value = template.name
  selectionOrigin.value = template.source
  currentJson.value = cloneJson(template.data)
  currentFilename.value =
    template.source === 'builtin'
      ? ensureJsonExtension(template.name)
      : ensureJsonExtension(template.name)
  lastSaved.value = null
}

const createNew = () => {
  selectedTemplateId.value = null
  selectedTemplateLabel.value = null
  selectionOrigin.value = 'custom'
  currentJson.value = {}
  currentFilename.value = `new-${Date.now()}.json`
  lastSaved.value = null
}

const downloadJson = () => {
  const content = JSON.stringify(currentJson.value ?? {}, null, 2)
  const blob = new Blob([content], { type: 'application/json' })
  const url = URL.createObjectURL(blob)
  const a = document.createElement('a')
  a.href = url
  a.download = currentFilename.value
  a.click()
  URL.revokeObjectURL(url)
  lastSaved.value = new Date()
}

const handleUpload = async (event: Event) => {
  const target = event.target as HTMLInputElement
  const file = target.files?.[0]
  if (!file) return
  try {
    const text = await file.text()
    const parsed = JSON.parse(text) as JsonValue
    currentJson.value = parsed
    currentFilename.value = ensureJsonExtension(file.name)
    const templateItem: TemplateListItem = {
      id: `imported:${file.name}`,
      name: file.name,
      data: parsed,
      source: 'imported',
    }
    const existingIndex = importedTemplates.value.findIndex(
      (item) => item.id === templateItem.id
    )
    if (existingIndex >= 0) {
      importedTemplates.value.splice(existingIndex, 1, templateItem)
    } else {
      importedTemplates.value.unshift(templateItem)
    }
    selectTemplate(templateItem)
    lastSaved.value = null
  } catch (error) {
    alert('无法解析该 JSON 文件，请确认格式是否正确。')
    console.error(error)
  } finally {
    target.value = ''
  }
}

const prettyJson = computed(() =>
  JSON.stringify(currentJson.value ?? {}, null, 2)
)

const templatesCount = computed(() => builtinTemplates.length)

const selectionStatus = computed(() => {
  if (selectionOrigin.value === 'builtin' && selectedTemplateLabel.value) {
    return `基于模板：${selectedTemplateLabel.value}`
  }
  if (selectionOrigin.value === 'imported' && selectedTemplateLabel.value) {
    return `基于导入：${selectedTemplateLabel.value}`
  }
  return '自定义 JSON'
})

const togglePanel = (panel: PanelKey) => {
  panelVisibility[panel] = !panelVisibility[panel]
}

const panelButtonLabel: Record<PanelKey, string> = {
  sidebar: '模板栏',
  editor: '编辑器',
  preview: '预览栏',
}

const panelButtons = Object.entries(panelButtonLabel) as Array<[PanelKey, string]>

const startResize = (event: MouseEvent) => {
  if (!panelVisibility.editor || !panelVisibility.preview) return
  event.preventDefault()
  isResizing.value = true
  resizeStartX = event.clientX
  resizeStartWidth = previewWidth.value
  window.addEventListener('mousemove', handleResize)
  window.addEventListener('mouseup', stopResize)
}

const handleResize = (event: MouseEvent) => {
  if (!isResizing.value) return
  const delta = event.clientX - resizeStartX
  const nextWidth = Math.min(
    maxPreviewWidth,
    Math.max(minPreviewWidth, resizeStartWidth - delta)
  )
  previewWidth.value = nextWidth
}

const stopResize = () => {
  if (!isResizing.value) return
  isResizing.value = false
  window.removeEventListener('mousemove', handleResize)
  window.removeEventListener('mouseup', stopResize)
}

onBeforeUnmount(() => {
  stopResize()
})
</script>

<template>
  <div class="page">
    <div class="app-toolbar">
      <div class="toolbar__group">
        <button
          v-for="[panel, label] in panelButtons"
          :key="panel"
          class="toolbar-btn"
          :class="{ active: panelVisibility[panel] }"
          @click="togglePanel(panel)"
        >
          {{ panelVisibility[panel] ? '隐藏' : '显示' }} {{ label }}
        </button>
      </div>
      <a
        class="toolbar__link"
        href="https://github.com/shalom-lab/json-editor"
        target="_blank"
        rel="noreferrer"
      >
        GitHub: shalom-lab/json-editor
      </a>
    </div>

    <div class="app-shell" :style="{ gridTemplateColumns: gridTemplateColumns }">
      <aside v-if="panelVisibility.sidebar" class="sidebar">
      <header class="sidebar__header">
  <div>
          <p class="sidebar__title">模板</p>
          <p class="sidebar__subtitle">默认展示 temp/ 下的 {{ templatesCount }} 份 JSON</p>
        </div>
        <button class="btn btn--ghost" @click="createNew">+</button>
      </header>

      <section
        v-for="section in sidebarSections"
        :key="section.title"
        class="sidebar__section"
      >
        <p class="sidebar__section-title">
          {{ section.title }}
          <span v-if="section.title === '内置模板'">({{ templatesCount }})</span>
        </p>
        <ul
          class="template-list"
          :class="{ 'template-list--empty': !section.items.length }"
        >
          <li
            v-if="!section.items.length"
            class="template-list__empty"
          >
            暂无{{ section.title }}
          </li>
          <li
            v-for="template in section.items"
            :key="template.id"
            :class="['template-list__item', { active: template.id === selectedTemplateId }]"
            @click="selectTemplate(template)"
          >
            {{ template.name }}
          </li>
        </ul>
      </section>

      <div class="sidebar__actions">
        <label class="upload-btn">
          导入 JSON
          <input type="file" accept="application/json" @change="handleUpload" />
        </label>
        <button class="btn btn--primary" @click="downloadJson">下载当前 JSON</button>
      </div>
    </aside>

    <main v-if="panelVisibility.editor" class="editor-panel">
      <div class="editor-panel__header">
        <div class="editor-panel__meta">
          <label class="field-label" for="filename">文件名</label>
          <input
            id="filename"
            class="field-input"
            v-model="currentFilename"
            spellcheck="false"
          />
        </div>
        <p class="editor-panel__status">
          {{ selectionStatus }}
        </p>
        <p class="editor-panel__status">
          {{ lastSaved ? `最近下载：${lastSaved.toLocaleTimeString()}` : '尚未下载' }}
        </p>
        <div class="editor-panel__modes">
          <button
            class="mode-toggle"
            :class="{ active: editorMode === 'tree' }"
            @click="editorMode = 'tree'"
          >
            树形模式
          </button>
          <button
            class="mode-toggle"
            :class="{ active: editorMode === 'code' }"
            @click="editorMode = 'code'"
          >
            代码模式
          </button>
        </div>
      </div>

      <div class="editor-panel__body">
        <JsonEditor v-model="currentJson" :mode="editorMode" />
      </div>
    </main>

    <div
      v-if="panelVisibility.editor && panelVisibility.preview"
      class="panel-resizer"
      @mousedown="startResize"
    />

    <section v-if="panelVisibility.preview" class="preview-panel">
      <div class="preview-panel__header">
        <p>JSON 预览</p>
        <small>实时同步当前内容</small>
      </div>
      <textarea class="preview-panel__code" :value="prettyJson" spellcheck="false" readonly />
    </section>

    <div
      v-if="!panelVisibility.sidebar && !panelVisibility.editor && !panelVisibility.preview"
      class="app-shell__empty"
    >
      所有栏目已隐藏，请重新开启任意栏目。
    </div>
  </div>
  </div>
</template>

<style scoped>
.page {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background: var(--surface);
}

.app-toolbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0.75rem 1.25rem;
  gap: 1rem;
  flex-wrap: wrap;
  border-bottom: 1px solid var(--border);
  background: var(--surface-muted);
}

.toolbar__group {
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.toolbar-btn {
  border: 1px solid var(--border);
  background: var(--surface);
  color: var(--text-primary);
  border-radius: 999px;
  padding: 0.35rem 0.9rem;
  font-size: 0.85rem;
  cursor: pointer;
}

.toolbar-btn.active {
  border-color: var(--primary);
  background: var(--primary);
  color: #fff;
}

.toolbar__link {
  color: var(--primary);
  text-decoration: none;
  font-weight: 600;
}

.toolbar__link:hover {
  text-decoration: underline;
}

.app-shell {
  display: grid;
  grid-template-columns: 260px 1fr 320px;
  flex: 1;
  min-height: 0;
  background: var(--surface);
  color: var(--text-primary);
}

.panel-resizer {
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: col-resize;
  background: var(--surface);
  border-left: 1px solid var(--border);
  border-right: 1px solid var(--border);
}

.panel-resizer::before {
  content: '';
  width: 2px;
  height: 40%;
  border-radius: 2px;
  background: var(--border-strong);
}

.panel-resizer:hover::before {
  background: var(--primary);
}

.app-shell__empty {
  grid-column: 1 / -1;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--text-muted);
  font-size: 0.95rem;
  border: 2px dashed var(--border);
  border-radius: 0.75rem;
  margin: 1rem;
  padding: 2rem;
}

.sidebar {
  background: var(--surface-muted);
  border-right: 1px solid var(--border);
  padding: 1rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.sidebar__header {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.sidebar__title {
  font-weight: 600;
  margin: 0;
}

.sidebar__subtitle {
  margin: 0.25rem 0 0;
  color: var(--text-muted);
  font-size: 0.85rem;
}

.sidebar__section {
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
}

.sidebar__section-title {
  margin: 0;
  font-size: 0.9rem;
  font-weight: 600;
  color: var(--text-muted);
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.template-list {
  list-style: none;
  margin: 0;
  padding: 0;
  flex: 1;
  overflow-y: auto;
  border: 1px solid var(--border);
  border-radius: 0.5rem;
}

.template-list__item {
  padding: 0.65rem 0.75rem;
  cursor: pointer;
  border-bottom: 1px solid var(--border);
}

.template-list--empty {
  min-height: 48px;
}

.template-list__empty {
  padding: 0.65rem 0.75rem;
  text-align: center;
  color: var(--text-muted);
}

.template-list__item:last-child {
  border-bottom: none;
}

.template-list__item.active {
  background: var(--primary-muted);
  color: var(--primary);
  font-weight: 600;
}

.sidebar__actions {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.upload-btn {
  display: inline-flex;
  justify-content: center;
  align-items: center;
  gap: 0.35rem;
  padding: 0.5rem 0.75rem;
  border: 1px dashed var(--border-strong);
  border-radius: 0.5rem;
  cursor: pointer;
  font-size: 0.95rem;
  font-weight: 500;
}

.upload-btn input {
  display: none;
}

.btn {
  padding: 0.5rem 0.75rem;
  border-radius: 0.5rem;
  border: none;
  cursor: pointer;
  font-weight: 600;
}

.btn--ghost {
  background: transparent;
  border: 1px solid var(--border);
}

.btn--primary {
  background: var(--primary);
  color: #fff;
}

.editor-panel {
  display: flex;
  flex-direction: column;
  padding: 1rem;
  gap: 1rem;
  min-width: 0;
}

.editor-panel__header {
  display: flex;
  align-items: center;
  gap: 1rem;
  flex-wrap: wrap;
}

.editor-panel__meta {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.field-label {
  font-size: 0.8rem;
  color: var(--text-muted);
}

.field-input {
  border: 1px solid var(--border);
  border-radius: 0.5rem;
  padding: 0.4rem 0.6rem;
  min-width: 220px;
  background: var(--surface-muted);
  color: inherit;
}

.editor-panel__status {
  margin: 0;
  color: var(--text-muted);
  font-size: 0.85rem;
}

.editor-panel__modes {
  margin-left: auto;
  display: inline-flex;
  border: 1px solid var(--border);
  border-radius: 0.75rem;
  overflow: hidden;
}

.mode-toggle {
  background: transparent;
  border: none;
  padding: 0.35rem 0.9rem;
  font-size: 0.85rem;
  color: var(--text-muted);
}

.mode-toggle.active {
  background: var(--primary);
  color: #fff;
}

.editor-panel__body {
  flex: 1;
  border: 1px solid var(--border);
  border-radius: 0.75rem;
  overflow: hidden;
}

.preview-panel {
  border-left: 1px solid var(--border);
  padding: 1rem;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  background: var(--surface);
  min-width: 0;
}

.preview-panel__header {
  display: flex;
  flex-direction: column;
  gap: 0.2rem;
}

.preview-panel__header p {
  margin: 0;
  font-weight: 600;
}

.preview-panel__header small {
  color: var(--text-muted);
}

.preview-panel__code {
  flex: 1;
  width: 100%;
  resize: none;
  border-radius: 0.75rem;
  border: 1px solid var(--border);
  background: var(--surface-muted);
  color: var(--text-primary);
  font-family: 'JetBrains Mono', Consolas, Menlo, monospace;
  font-size: 0.85rem;
  padding: 0.75rem;
}

@media (max-width: 1200px) {
  .app-shell {
    grid-template-columns: 220px 1fr;
  }

  .preview-panel {
    display: none;
  }
}

@media (max-width: 900px) {
  .app-shell {
    grid-template-columns: 1fr;
    grid-template-rows: auto auto auto;
  }

  .sidebar {
    flex-direction: column;
  }
}
</style>
