
<script setup>
import { computed } from 'vue'
import { marked } from 'marked'
import DOMPurify from 'dompurify'

const props = defineProps({
  markdown: {
    type: String,
    default: ''
  }
})

const previewHTML = computed(() => {
  const html = marked.parse(props.markdown)
  return DOMPurify.sanitize(html)
})
</script>

<template>
  <section class="preview-panel">
    <div class="panel-header">
      <h2>Live Preview</h2>
      <span>● Live</span>
    </div>

    <article
      class="preview-content"
      v-html="previewHTML"
    ></article>
  </section>
</template>

<style scoped>
.preview-panel {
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

.panel-header span {
  color: #66845b;
  font-size: 0.85rem;
}

.preview-content {
  padding: 20px;
  color: #263b2b;
  min-height: 420px;
  line-height: 1.8;
  overflow-wrap: anywhere;
}

.preview-content :deep(h1),
.preview-content :deep(h2),
.preview-content :deep(h3) {
  color: #263b2b;
}

.preview-content :deep(pre) {
  background: #263b2b;
  color: #f1ebdd;
  padding: 15px;
  border-radius: 8px;
  overflow-x: auto;
}

.preview-content :deep(code) {
  background: #e9efdf;
  padding: 2px 5px;
  border-radius: 4px;
}

.preview-content :deep(blockquote) {
  border-left: 4px solid #66845b;
  padding-left: 15px;
  margin-left: 0;
  color: #64705c;
}
</style>
