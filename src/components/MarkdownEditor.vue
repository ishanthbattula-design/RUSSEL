
<script setup>
defineProps({
  modelValue: {
    type: String,
    default: ''
  }
})

defineEmits(['update:modelValue', 'clear'])
</script>

<template>
  <section class="editor-panel">
    <div class="panel-header">
      <h2>Markdown Editor</h2>

      <button @click="$emit('clear')">
        Clear
      </button>
    </div>

    <textarea
      :value="modelValue"
      @input="$emit('update:modelValue', $event.target.value)"
      placeholder="# Start writing...

Type your Markdown here!

**Make text bold**
*Make text italic*

- Create a list
- Add more ideas

## Your next heading"
      spellcheck="false"
    ></textarea>

    <p class="editor-footer">
      {{ modelValue.length }} characters
    </p>
  </section>
</template>

<style scoped>
.editor-panel {
  background: #fffefa;
  border: 1px solid #ded8ca;
  border-radius: 14px;
  overflow: hidden;
  min-width: 0;
}

.panel-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 18px;
  border-bottom: 1px solid #ded8ca;
}

.panel-header h2 {
  color: #263b2b;
  font-size: 1rem;
}

.panel-header button {
  background: #e9efdf;
  color: #315d3b;
  border: none;
  padding: 8px 14px;
  border-radius: 8px;
  cursor: pointer;
}

textarea {
  width: 100%;
  min-height: 420px;
  resize: vertical;
  padding: 20px;
  border: none;
  outline: none;
  background: transparent;
  color: #263b2b;
  font-family: monospace;
  font-size: 14px;
  line-height: 1.8;
}

.editor-footer {
  padding: 10px 18px;
  color: #788271;
  font-size: 0.8rem;
}
</style>
