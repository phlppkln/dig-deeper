# Dig Deeper

> A Miro application for collaborative, data-driven insight generation — built as a Master's Thesis at TU Wien (2023).


## About

Dig Deeper explores how the **infinite canvas** and **collaborative interactive articles** can be combined to foster group insight generation. It is built as a Miro application using the Miro Web SDK, React, and D3.js.

The app is designed around two distinct roles:
- **Facilitators** — set up the session and guide participants through the activity
- **Respondents** — contribute answers and explore the emerging dataset

The Miro board acts as a *visual database*: sticky notes, frames, and their spatial relationships are raw data entities. Panels and modals embedded via the Miro Web SDK serve as the analytics layer, enabling a bi-directional data flow between board content and D3-powered visualizations.

## How It Works

### Phase 1 — Set Up
The facilitator creates **two-dimensional input planes** — Miro frames with labelled axes representing a question. A naming convention links each frame to the application, which reads the axis labels and uses them as question context. Multiple planes can be arranged side by side on the open canvas, each exploring a different dimension of the same topic.

### Phase 2 — Respond
Respondents place sticky notes anywhere on the input plane. Spatial position encodes nuance — a note near the top-left carries a different meaning than one in the centre. The canvas itself becomes the answer format: no dropdowns, no sliders, just placement.

### Phase 3 — Analyze
Once responses are collected, the facilitator triggers a **D3-powered heatmap** inside a Miro modal. Sticky note positions are aggregated into a density map — the group's collective perspective made visible at a glance. A granularity slider lets the facilitator move between a broad overview and fine-grained cluster detail.

#### Data Flow Pipeline
1. **Data on the Miro board** — frames define input planes, sticky notes carry canvas `x/y` coordinates and answer text. The board is the database.
2. **Build scales** — the app reads each frame's boundaries and constructs a linear scale for each axis, mapping raw canvas coordinates to a normalised 0–1 range.
3. **Assign sticky notes to scales** — each note's raw canvas position is projected onto its parent frame's scales, placing it meaningfully between the axis extremes.
4. **Build dataset and render heatmap** — the mapped positions feed the D3 heatmap renderer, which aggregates them into density cells.


## How-To-Develop

> **Note:** A Chromium-based browser is recommended for local development. Safari enforces HTTPS and blocks `localhost` over HTTP.

### Prerequisites

- Node.js
- A Miro developer account and app configured at [developers.miro.com](https://developers.miro.com)

### Start locally

```bash
npm i
npm start
```

Your local server will be available at:

```
http://localhost:3000
```

Paste this URL under **App URL** in your [Miro app settings](https://developers.miro.com/docs/build-your-first-hello-world-app#step-3-configure-your-app-in-miro), then open a Miro board — the app will appear in the app toolbar or **Apps** panel.

### Build for production

```bash
npm run build
```

This generates a static output inside [`dist/`](./dist) that can be hosted on any static hosting service.

### Folder structure

```
├── src
│   ├── assets
│   │   └── style.css
│   ├── help-modal
│   │   ├── components
│   │   ├── views
│   │   └── HelpModalMain.tsx       // entry point for the help modal
│   ├── helper-scripts              // debugging and data analysis utilities
│   ├── interfaces                  // reusable TypeScript interfaces
│   ├── panel
│   │   ├── components
│   │   ├── views
│   │   └── PanelMain.tsx           // entry point for the panel
│   ├── vis-modal
│   │   ├── components
│   │   ├── views
│   │   └── VisModalMain.tsx        // entry point for the visualization modal
│   └── index.ts                    // app entry point
└── index.html                      // specify this path as the App URL in Miro app settings
```

## Resources

- [Download the thesis (TU Wien Repository)](https://repositum.tuwien.at/handle/20.500.12708/188311)
- [Miro Developer Documentation](https://developers.miro.com)
- Built with [`create-miro-app`](https://www.npmjs.com/package/create-miro-app) · [Vite](https://vitejs.dev/) · [Mirotone](https://mirotone.xyz)
