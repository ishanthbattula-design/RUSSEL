# RUSSEL

**A modern Markdown writing and preview workspace.**

RUSSEL is a lightweight Markdown editor built to provide a straightforward and comfortable writing experience. It combines a clean editing interface with a live preview, allowing users to write and review Markdown content in one place.

The project focuses on simplicity, usability and thoughtful interface design, with an emphasis on smooth interactions and a consistent visual experience.

## Features

- **Live Markdown Preview:** View formatted Markdown content as you write.
- **Markdown Editing:** Write and edit documents in a dedicated editor.
- **Copy to Clipboard:** Copy written Markdown content directly from the workspace.
- **File Export:** Download documents in `.md` format.
- **Editor Controls:** Clear the current workspace when starting a new document.
- **Responsive Interface:** A layout designed to work across different screen sizes.
- **Animated UI:** Subtle transitions and animations that contribute to the overall experience.

## Technologies

| Technology | Purpose |
|---|---|
| Vue 3 | Frontend framework |
| Vite | Development environment and build tooling |
| JavaScript | Application logic |
| HTML5 | Application structure |
| CSS3 | Styling, layout and animations |
| Marked | Markdown parsing |
| DOMPurify | HTML sanitisation |

## Project Structure

```text
RUSSEL/
├── public/
├── src/
│   ├── components/
│   │   ├── AppHeader.vue
│   │   ├── MarkdownEditor.vue
│   │   └── MarkdownPreview.vue
│   ├── App.vue
│   └── main.js
├── index.html
├── package.json
├── package-lock.json
└── README.md
```

## Installation

To run RUSSEL locally, follow the steps below.

### 1. Clone the repository

```bash
git clone https://github.com/ishanthbattula-design/RUSSEL.git
```

### 2. Navigate to the project directory

```bash
cd RUSSEL
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start the development server

```bash
npm run dev
```

Vite will provide a local development address, usually:

```text
http://localhost:5173
```

Open this address in your browser to access the application.

## Production Build

To generate an optimised production build, run:

```bash
npm run build
```

To preview the production build locally:

```bash
npm run preview
```

The generated production files will be available in the `dist` directory.

## Design Approach

RUSSEL follows a minimal visual design built around natural beige and green tones.

The interface prioritises readability, clear organisation and ease of use. Animations and transitions are used to improve the overall experience without distracting from the primary purpose of the application: writing.

## Future Development

Potential improvements include:

- Support for multiple documents.
- Automatic document saving.
- Additional editor customisation options.
- Expanded Markdown formatting tools.
- Support for additional export formats.

## Author

**Ishanth Battula**

GitHub: [ishanthbattula-design](https://github.com/ishanthbattula-design)

## License

No open-source licence has currently been specified for this project.

---

RUSSEL is an independent web development project focused on creating a practical and accessible Markdown writing experience.
