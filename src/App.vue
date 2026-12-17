
<script setup>
import { ref } from 'vue'
import AppHeader from './components/AppHeader.vue'
import MarkdownEditor from './components/MarkdownEditor.vue'
import MarkdownPreview from './components/MarkdownPreview.vue'

const currentPage = ref('home')

const markdown = ref(`# Welcome to RUSSEL!

Start writing something wonderful.

## What can you create?

- Notes
- Documentation
- Ideas
- Personal projects

**Your creativity starts here.**
`)

async function copyMarkdown() {
  try {
    await navigator.clipboard.writeText(markdown.value)
    alert('Markdown copied!')
  } catch {
    alert('Unable to copy. Check your browser permissions.')
  }
}

function downloadMarkdown() {
  const file = new Blob([markdown.value], {
    type: 'text/markdown'
  })

  const url = URL.createObjectURL(file)
  const link = document.createElement('a')

  link.href = url
  link.download = 'russel-document.md'
  link.click()

  URL.revokeObjectURL(url)
}

function clearMarkdown() {
  markdown.value = ''
}

function goToAbout() {
  currentPage.value = 'about'
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

function goHome() {
  currentPage.value = 'home'
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

function goToEditor() {
  currentPage.value = 'editor'
  window.scrollTo({ top: 0, behavior: 'smooth' })
}
</script>

<template>
  <div class="app">
    <AppHeader
      @home="goHome"
      @about="goToAbout"
      @editor="goToEditor"
    />

    <!-- LANDING PAGE -->
    <main v-if="currentPage === 'home'">

      <section class="hero">
        <div class="hero-content">
          <span class="eyebrow">YOUR CREATIVE WORKSPACE</span>

          <h1>
            Write freely.<br />
            Create <span>beautifully.</span>
          </h1>

          <p>
            A beautiful workspace to write, edit and
            preview Markdown in real time.
          </p>

          <button class="primary-button" @click="goToEditor">
            Get Started →
          </button>
        </div>

        <div class="hero-visual">
          <div class="visual-card">
            <div class="visual-top">
              <span>RUSSEL EDITOR</span>
              <span>● LIVE</span>
            </div>

            <div class="visual-writing">
              <h2>Your next big idea.</h2>
              <p>Write something wonderful today.</p>

              <div class="visual-line"></div>
              <div class="visual-line short"></div>
              <div class="visual-line"></div>

              <div class="visual-highlight">
                Your creativity starts here.
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section class="about" id="about">
        <span class="eyebrow">A LITTLE ABOUT RUSSEL</span>

        <h2>Ideas deserve a beautiful space.</h2>

        <p>
          RUSSEL is a simple Markdown workspace designed
          to make writing and formatting easier.
          Write using Markdown and watch your document
          come to life with an instant preview.
        </p>

        <div class="features">
          <div class="feature-card">
            <h3>01. Write</h3>
            <p>Create documents using simple Markdown syntax.</p>
          </div>

          <div class="feature-card">
            <h3>02. Preview</h3>
            <p>See your formatted document update as you type.</p>
          </div>

          <div class="feature-card">
            <h3>03. Export</h3>
            <p>Copy your Markdown or download your document.</p>
          </div>
        </div>
      </section>

      
      <section class="final-cta">
        <h2>Ready to bring your ideas to life?</h2>

        <p>Your next creation starts with a blank page.</p>

        <button class="primary-button" @click="goToEditor">
          Open RUSSEL Editor →
        </button>
      </section>
    </main>

    
    <main v-else-if="currentPage === 'about'" class="about-page">
      <span class="eyebrow">ABOUT THE PROJECT</span>
      <h1>Writing, made simpler.</h1>

      <p>
        RUSSEL brings writing and Markdown previewing
        together in one clean workspace.
      </p>

      <button class="primary-button" @click="goToEditor">
        Try the Editor →
      </button>
    </main>

    
    <main v-else class="editor-page">
      <div class="editor-heading">
        <div>
          <span class="eyebrow">YOUR WORKSPACE</span>
          <h1>Start creating.</h1>
        </div>

        <div class="editor-actions">
          <button @click="copyMarkdown">Copy</button>
          <button @click="downloadMarkdown">Download .md</button>
        </div>
      </div>

      <div class="editor-layout">
        <MarkdownEditor
          v-model="markdown"
          @clear="clearMarkdown"
        />

        <MarkdownPreview :markdown="markdown" />
      </div>
    </main>

    <footer>
      <p>© 2026 RUSSEL. Made for creative minds.</p>
    </footer>
  </div>
</template>

<style>
* {
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  margin: 0;
  font-family: 'Helvetica Neue', Arial, sans-serif;
  background: #f1ebdd;
  color: #263b2b;
}

button {
  font: inherit;
  cursor: pointer;
  font-family: 'Helvetica Neue', Arial, sans-serif;
}

.app {
  min-height: 100vh;
}


.hero {
  min-height: 75vh;
  padding: 80px 10%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 60px;
  overflow: hidden;
}

.hero-content {
  flex: 1;
  animation: fadeUp 0.8s ease both;
}

.eyebrow {
  color: #66845b;
  font-size: 0.8rem;
  font-weight: 700;
  letter-spacing: 2px;
}

.hero h1 {
  font-size: clamp(2.8rem, 5vw, 5rem);
  line-height: 1.1;
  letter-spacing: -3px;
  margin: 20px 0;
}

.hero h1 span {
  color: #66845b;
}

.hero-content p {
  max-width: 440px;
  color: #687362;
  font-size: 1.1rem;
  line-height: 1.8;
}

.primary-button {
  background: #315d3b;
  color: white;
  border: none;
  padding: 15px 28px;
  border-radius: 30px;
  margin-top: 20px;
  transition: 0.3s ease;
}

.primary-button:hover {
  background: #66845b;
  transform: translateY(-4px);
  box-shadow: 0 8px 20px #315d3b30;
}



.hero-visual {
  flex: 1;
  display: flex;
  justify-content: center;
  animation: floatIn 1s ease both;
}

.visual-card {
  width: 100%;
  max-width: 430px;
  background: #fffefa;
  border: 1px solid #ded8ca;
  border-radius: 16px;
  box-shadow: 0 25px 60px #263b2b18;
  animation: float 4s ease-in-out infinite;
}

.visual-top {
  display: flex;
  justify-content: space-between;
  padding: 18px;
  border-bottom: 1px solid #ded8ca;
  color: #66845b;
  font-size: 0.75rem;
  font-weight: bold;
}

.visual-writing {
  padding: 30px;
}

.visual-writing h2 {
  font-size: 1.7rem;
}

.visual-writing p {
  color: #7a8574;
}

.visual-line {
  height: 9px;
  background: #e9efdf;
  border-radius: 10px;
  margin: 18px 0;
}

.visual-line.short {
  width: 60%;
}

.visual-highlight {
  background: #e9efdf;
  color: #315d3b;
  padding: 15px;
  border-radius: 8px;
  margin-top: 30px;
}



.about {
  background: #e8e2d4;
  padding: 90px 10%;
  text-align: center;
}

.about h2 {
  font-size: clamp(2rem, 4vw, 3rem);
  margin: 18px 0;
}

.about > p {
  max-width: 650px;
  margin: 0 auto;
  line-height: 1.8;
  color: #687362;
}

.features {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
  margin-top: 55px;
  text-align: left;
}

.feature-card {
  background: #fffefa;
  border-radius: 12px;
  padding: 25px;
  transition: transform 0.3s ease;
}

.feature-card:hover {
  transform: translateY(-6px);
}

.feature-card h3 {
  color: #315d3b;
}

.feature-card p {
  color: #687362;
  line-height: 1.6;
}



.final-cta {
  padding: 90px 20px;
  text-align: center;
}

.final-cta h2 {
  font-size: clamp(1.8rem, 4vw, 3rem);
}


.editor-page {
  padding: 55px 7%;
  min-height: 80vh;
}

.editor-heading {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 20px;
  margin-bottom: 30px;
}

.editor-heading h1 {
  font-size: 2.5rem;
  margin: 10px 0;
}

.editor-actions {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
}

.editor-actions button {
  background: #315d3b;
  color: white;
  border: none;
  padding: 12px 18px;
  border-radius: 8px;
  transition: 0.3s ease;
}

.editor-actions button:hover {
  background: #66845b;
}

.editor-layout {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}



.about-page {
  min-height: 75vh;
  padding: 100px 10%;
  text-align: center;
}

.about-page h1 {
  font-size: 3.5rem;
}

.about-page p {
  color: #687362;
  line-height: 1.8;
}



footer {
  padding: 25px;
  text-align: center;
  color: #788271;
  border-top: 1px solid #ded8ca;
}


@keyframes fadeUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes floatIn {
  from {
    opacity: 0;
    transform: translateX(40px);
  }

  to {
    opacity: 1;
    transform: translateX(0);
  }
}

@keyframes float {
  0%, 100% {
    transform: translateY(0);
  }

  50% {
    transform: translateY(-12px);
  }
}



@media (max-width: 800px) {
  .hero {
    flex-direction: column;
    text-align: center;
    padding: 65px 7%;
  }

  .hero-content p {
    margin: auto;
  }

  .features {
    grid-template-columns: 1fr;
  }

  .editor-layout {
    grid-template-columns: 1fr;
  }

  .editor-heading {
    flex-direction: column;
    align-items: flex-start;
  }
}

@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    scroll-behavior: auto !important;
    transition-duration: 0.01ms !important;
  }
}
</style>
