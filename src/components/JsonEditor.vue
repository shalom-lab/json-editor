<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref, watch } from 'vue'
import JSONEditor, { type JSONEditorMode, type JSONEditorOptions } from 'jsoneditor'
import 'jsoneditor/dist/jsoneditor.css'

type JsonValue =
  | null
  | boolean
  | number
  | string
  | Record<string, unknown>
  | unknown[]

const props = defineProps<{
  modelValue: JsonValue
  mode?: JSONEditorMode
}>()

const emit = defineEmits<{
  'update:modelValue': [JsonValue]
}>()

const container = ref<HTMLDivElement | null>(null)
let editor: JSONEditor | null = null
let isUpdatingFromOutside = false

const serialized = (value: JsonValue) => JSON.stringify(value ?? {}, null, 2)

const safeValue = () => (props.modelValue === undefined ? {} : props.modelValue)

const handleEditorChange = () => {
  if (!editor) return
  try {
    const nextValue = editor.get()
    isUpdatingFromOutside = true
    emit('update:modelValue', nextValue as JsonValue)
  } catch {
    // ignore until JSON becomes valid again
  } finally {
    isUpdatingFromOutside = false
  }
}

onMounted(() => {
  if (!container.value) return

  const options: JSONEditorOptions = {
    mode: props.mode ?? 'tree',
    mainMenuBar: false,
    navigationBar: true,
    statusBar: true,
    onChange: handleEditorChange,
  }

  editor = new JSONEditor(container.value, options)
  editor.set(safeValue())
  editor.expandAll()
})

watch(
  () => props.modelValue,
  (value) => {
    if (!editor || isUpdatingFromOutside) return
    try {
      const current = editor.get()
      if (serialized(current as JsonValue) === serialized(value as JsonValue)) {
        return
      }
    } catch {
      // ignore comparison issues
    }
    editor.set(value ?? {})
    editor.expandAll()
  },
  { deep: true }
)

watch(
  () => props.mode,
  (mode) => {
    if (editor && mode) {
      editor.setMode(mode)
      editor.expandAll()
    }
  }
)

onBeforeUnmount(() => {
  editor?.destroy()
  editor = null
})
</script>

<template>
  <div class="json-editor" ref="container" />
</template>

<style scoped>
.json-editor {
  width: 100%;
  height: 100%;
  min-height: 400px;
}
</style>

