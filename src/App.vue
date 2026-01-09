<script setup>
import { ref, onMounted, onBeforeUnmount } from "vue"

import { schema as basicSchema } from "prosemirror-schema-basic"
import { EditorState, Plugin } from "prosemirror-state"
import { EditorView, Decoration, DecorationSet } from "prosemirror-view"
import { history } from "prosemirror-history"
import { keymap } from "prosemirror-keymap"
import { baseKeymap, toggleMark } from "prosemirror-commands"

const editorEl = ref(null)
let view = null

// --- Toolbar commands ---
function toggleBold() {
  toggleMark(basicSchema.marks.strong)(view.state, view.dispatch)
  view.focus()
}

function toggleItalic() {
  toggleMark(basicSchema.marks.em)(view.state, view.dispatch)
  view.focus()
}

// --- Keyboard shortcuts ---
const editorKeymap = keymap({
  "Mod-b": toggleMark(basicSchema.marks.strong),
  "Mod-i": toggleMark(basicSchema.marks.em)
})

// --- Placeholder plugin ---
function placeholderPlugin(text) {
  return new Plugin({
    props: {
      decorations(state) {
        const isEmpty =
          state.doc.childCount === 1 &&
          state.doc.firstChild.isTextblock &&
          state.doc.firstChild.content.size === 0

        if (!isEmpty) return null

        const placeholder = document.createElement("span")
        placeholder.className = "pm-placeholder"
        placeholder.textContent = text

        return DecorationSet.create(state.doc, [
          Decoration.widget(1, placeholder)
        ])
      }
    }
  })
}


onMounted(() => {
  const state = EditorState.create({
    schema: basicSchema,
    plugins: [
      history(),
      editorKeymap,
      keymap(baseKeymap),
      placeholderPlugin("Start typing...")
    ]
  })

  view = new EditorView(editorEl.value, { state })
})

onBeforeUnmount(() => {
  view?.destroy()
})
</script>

<template>
  <div class="toolbar">
    <button @click="toggleBold"><b>B</b></button>
    <button @click="toggleItalic"><i>I</i></button>
  </div>

  <div ref="editorEl" class="editor"></div>
</template>

<style scoped>
.editor {
  position: relative;
  border: 1px solid #ccc;
  padding: 8px;
  min-height: 150px;
}

.pm-placeholder {
  color: #999;
  pointer-events: none;
  position: absolute;
}

/* Placeholder styling */
.pm-placeholder::before {
  content: attr(data-placeholder);
  color: #999;
  pointer-events: none;
  height: 0;
  float: left;
}
</style>
