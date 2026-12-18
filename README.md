# Koleksi Skill Claude

Kumpulan semua skill dari plugin yang terpasang, disatukan dalam satu folder.

- **Total skill:** 407
- **Total plugin:** 18
- **Snapshot:** 18 Desember 2026
- **Indeks lengkap (deskripsi penuh):** `skills-index.csv`

## Prompt untuk Pemasangan Skill
 
Salin prompt di bawah ini ke Claude setelah folder koleksi ini dapat diakses (misalnya diunggah atau diekstrak di sesi Anda).
 
```
Bantu saya memasang semua skill dari koleksi ini (folder plugins/ dan daftar di skills-index.csv).
 
Langkah yang saya minta:
1. Baca skills-index.csv untuk mendapatkan daftar lengkap skill beserta plugin asalnya.
2. Periksa skill yang sudah terpasang di Claude saya (daftar skill aktif dan folder ~/.claude/skills/), lalu cocokkan berdasarkan nama skill.
3. Lewati (skip) skill yang sudah ada. Jangan menimpa atau menduplikasi skill yang sudah terpasang. Jika nama sama tetapi isinya tampak berbeda, tanyakan dulu kepada saya sebelum mengganti.
4. Pasang hanya skill yang belum ada, dengan menyalin folder skill (yang berisi SKILL.md beserta berkas pendukungnya) apa adanya.
5. Setelah selesai, laporkan ringkas: jumlah skill yang dipasang, yang dilewati karena sudah ada, dan yang gagal beserta alasannya. Tampilkan juga daftar nama skill pada tiap kelompok tersebut.
```

## Struktur folder

```
claude-skills-collection/
├── README.md
├── skills-index.csv
└── plugins/
    ├── anthropic-skills/
    │   └── skills/<nama-skill>/SKILL.md (+ references/, scripts/, assets/)
    ├── <nama-plugin-lain>/
    │   ├── .claude-plugin/plugin.json
    │   └── skills/<nama-skill>/SKILL.md
    └── ...
```

Setiap skill berdiri sendiri: folder yang berisi `SKILL.md` beserta berkas pendukungnya. Struktur asli tiap plugin dipertahankan supaya masih bisa dipasang seperti semula.

## Cara memakai

- **Satu skill:** salin foldernya (yang berisi `SKILL.md`) ke `~/.claude/skills/`, lalu restart Claude.
- **Satu plugin utuh:** salin folder plugin-nya (misalnya `plugins/writing-skills/`) ke tempat plugin Anda, atau pasang lewat marketplace jika tersedia.
- **Unggah ke Claude:** zip satu folder skill (folder di dalam zip harus bernama sama dengan skill, dengan `SKILL.md` di dalamnya), lalu ubah ekstensinya menjadi `.skill`.

## Ringkasan plugin

| Plugin | Jumlah skill | Keterangan |
|---|---:|---|
| `anthropic-skills` | 75 | Skill bawaan paket plugin utama (termasuk yang baru dipasang) |
| `caveman` (v1.1.2) | 1 | Talk like caveman. Short words, short sentences, no fluff. |
| `dashboard-design` (v1.0.0) | 3 | Design and build dashboards and admin panels people can actually read: a clear layout and navigation, the few… |
| `data` (v1.1.0) | 10 | Write SQL, explore datasets, and generate insights faster. Build visualizations and dashboards, and turn raw… |
| `design` (v1.2.0) | 7 | Accelerate design workflows — critique, design system management, UX writing, accessibility audits, research… |
| `design-skills` (v1.0.0) | 10 | Ten UX and design skills that give coding agents deep knowledge of established design frameworks: research, c… |
| `education-agent-skills` (v2.1.0) | 165 | 165 evidence-based pedagogical skills for educators. Curriculum design, assessment, learning science, wellbei… |
| `figma` (v2.2.211) | 36 | Plugin that includes the Figma MCP server and Skills for common workflows |
| `frontend-design` (v1.1.1) | 1 | Frontend design skill for UI/UX implementation |
| `humanizer` (v3.1.0) | 1 | Rewrite AI-sounding text so it reads like the writer without changing what it says. |
| `prompt-optimizer` (v1.1.0) | 1 | Turn a rough draft into a clear, ready-to-send prompt for any AI. Returns one improved prompt; never runs the… |
| `thinking-partner` (v1.0.0) | 1 | A deterministic thinking partner that challenges assumptions and applies 150+ mental models to sharpen decisi… |
| `ui-color-palette` (v1.0.6) | 53 | Design color palettes, audit contrast, generate code, and sync to Figma, Penpot, Sketch, and Framer — powered… |
| `ui-consistency` (v1.4.0) | 12 | Keeps new UI consistent with a project's existing pages. Your coding agent reads how they are built and write… |
| `watch-video` (v1.0.0) | 1 | Make Claude watch any video. Local file, public URL (yt-dlp), or Jira attachment (fully automated). Extracts… |
| `website-design` (v1.0.0) | 3 | Design and build websites and landing pages that look like a real product, not AI output: pick a design direc… |
| `writing-process` (v0.6.0) | 5 | A staged writing workflow for any written or spoken composition, however big or small - essays, proposals, co… |
| `writing-skills` (v0.7.0) | 22 | 21 production writing-style skills for AI agents: 14 measurable frameworks (plain language, ASD-STE100, AP jo… |

## Plugin `anthropic-skills` per kategori

### Alur kerja riset & penulisan akademik (10)

| Skill | Fungsi | Folder |
|---|---|---|
| `academic-writing` | Standalone Web Stage 07 of the AI Research & Academic Writing Workflow: draft IMRAD/IM-RAD articles or adapt a thesis into a journal manuscript (Slid… | `plugins/anthropic-skills/skills/academic-writing` |
| `ai-research-orchestrator` | Standalone web sub-orchestrator compatibility alias for ai-research-workflow. Enforces the 5-Axis Diagnostic Intake, Stage Handoff & Mid-Conversation… | `plugins/anthropic-skills/skills/ai-research-orchestrator` |
| `ai-research-workflow` | Standalone Web Mother Skill for the complete AI Research & Academic Writing Workflow (Stages 01-08). Automatically diagnoses researcher progress (0%… | `plugins/anthropic-skills/skills/ai-research-workflow` |
| `data-analysis` | Standalone Web Stage 06 of the AI Research & Academic Writing Workflow: inspect datasets, patterns, and anomalies using the verbatim PPT Data Reading… | `plugins/anthropic-skills/skills/data-analysis` |
| `literature-review` | Standalone Web Stage 03 of the AI Research & Academic Writing Workflow: design reproducible literature searches, appraise papers using the verbatim P… | `plugins/anthropic-skills/skills/literature-review` |
| `quality-control-publication` | Standalone Web Stage 08 of the AI Research & Academic Writing Workflow: Read-Only pre-submission audit enforcing the 5-seat peer review panel (incl.… | `plugins/anthropic-skills/skills/quality-control-publication` |
| `research-discovery` | Standalone Web Stage 01 of the AI Research & Academic Writing Workflow: discover real research problems, map field phenomena, explore candidate topic… | `plugins/anthropic-skills/skills/research-discovery` |
| `research-execution` | Standalone Web Stage 05 of the AI Research & Academic Writing Workflow: design research instruments, analytic rubrics, and expert validation sheets (… | `plugins/anthropic-skills/skills/research-execution` |
| `research-feasibility` | Standalone Web Stage 02 of the AI Research & Academic Writing Workflow: critically evaluate research feasibility across urgency, data/participant acc… | `plugins/anthropic-skills/skills/research-feasibility` |
| `research-planning` | Standalone Web Stage 04 of the AI Research & Academic Writing Workflow: lock target journal conventions, formulate a specific title, research questio… | `plugins/anthropic-skills/skills/research-planning` |

### Three.js, 3D & shader (28)

| Skill | Fungsi | Folder |
|---|---|---|
| `3d-experience-websites` | Build premium immersive 3D, WebGL, AI-asset, and cinematic websites. Use when designing, researching, or implementing next-level interactive sites wi… | `plugins/anthropic-skills/skills/3d-experience-websites` |
| `particle-system` | This skill should be used when the user asks to "build a particle system", "make confetti/snow/smoke/sparks", "create a connected-dot/constellation n… | `plugins/anthropic-skills/skills/particle-system` |
| `shader-glsl` | This skill should be used when the user asks to "write a fragment shader", "make a GLSL gradient/noise/plasma background", "create an image transitio… | `plugins/anthropic-skills/skills/shader-glsl` |
| `threejs-3d-generator` | Generate, texture, rig, animate, stylize, convert, and download 3D assets for Three.js games via the Tripo API. Use for text-to-3D, image-to-3D, game… | `plugins/anthropic-skills/skills/threejs-3d-generator` |
| `threejs-aaa-graphics-builder` | Upgrade Three.js games from prototype visuals to premium browser graphics: art-direction critique, procedural model building, material and texture li… | `plugins/anthropic-skills/skills/threejs-aaa-graphics-builder` |
| `threejs-animation` | This skill should be used when the user asks to "build a 3D hero section or WebGL background", "animate a Three.js scene", "play or crossfade GLTF an… | `plugins/anthropic-skills/skills/threejs-animation` |
| `threejs-animation-v2` | Keyframe, skeletal and morph-target animation, procedural motion and clip blending, on WebGL or with WebGPU and TSL. Use when animating objects, play… | `plugins/anthropic-skills/skills/threejs-animation-v2` |
| `threejs-asset-pipeline` | Shrinking glTF assets for three.js with gltf-transform: inspect, validate and optimize commands, Draco, meshopt and quantization, KTX2, WebP and AVIF… | `plugins/anthropic-skills/skills/threejs-asset-pipeline` |
| `threejs-audio-generator` | Generate, convert, clean, and integrate audio for Three.js browser games with ElevenLabs: sound effects, looping ambience, music tracks and loops (me… | `plugins/anthropic-skills/skills/threejs-audio-generator` |
| `threejs-debug-profiler` | Debug and profile Three.js browser games: blank canvases, render and runtime bugs, asset and audio loading, animation, resize, mobile input, plus per… | `plugins/anthropic-skills/skills/threejs-debug-profiler` |
| `threejs-fundamentals` | Three.js scene setup: scenes and fog, cameras, the renderer and tone mapping, the animation loop, object hierarchies, transforms, core math and clean… | `plugins/anthropic-skills/skills/threejs-fundamentals` |
| `threejs-game-director` | Entrypoint for building, upgrading, and finishing Three.js browser games. Routes work across the sibling threejs-* skills for gameplay, graphics, UI,… | `plugins/anthropic-skills/skills/threejs-game-director` |
| `threejs-game-ui-designer` | Design premium Three.js game UI: HUDs, menus, overlays, pause/win/lose screens, settings, icon controls, touch UI, typography, responsive layout, saf… | `plugins/anthropic-skills/skills/threejs-game-ui-designer` |
| `threejs-gameplay-systems` | Build and iterate playable Three.js game systems: starter scaffold, architecture, design briefs, core loops, level and encounter design, entities, in… | `plugins/anthropic-skills/skills/threejs-gameplay-systems` |
| `threejs-geometry` | Creating and shaping three.js geometry: built-in shapes, 3D text, vertex buffers and attributes, merging, instancing, batching, point clouds and line… | `plugins/anthropic-skills/skills/threejs-geometry` |
| `threejs-image-generator` | Generate and edit 2D image assets for Three.js games with Google's Gemini image API: concept sheets, image-to-3D inputs, texture and material referen… | `plugins/anthropic-skills/skills/threejs-image-generator` |
| `threejs-interaction` | Picking with raycasting, camera controls, transform gizmos, drag, hover and box selection for three.js, identical under WebGL and WebGPU. Use when ha… | `plugins/anthropic-skills/skills/threejs-interaction` |
| `threejs-lighting` | Light types and physical units, shadow maps, HDR environment lighting, light probes, and lighting performance, on WebGL or with WebGPU and TSL. Use w… | `plugins/anthropic-skills/skills/threejs-lighting` |
| `threejs-loaders` | Loading three.js assets: glTF with Draco, meshopt and KTX2 compression, other model formats, textures, HDR and EXR environments, progress, caching, c… | `plugins/anthropic-skills/skills/threejs-loaders` |
| `threejs-materials` | Choosing and configuring three.js materials - unlit, diffuse, specular, PBR, toon, point and line materials - shared properties like blending and ste… | `plugins/anthropic-skills/skills/threejs-materials` |
| `threejs-performance` | Measuring and optimizing three.js speed: render statistics, memory counters, fewer draw calls via merging, instancing, batching and LOD, fill rate, s… | `plugins/anthropic-skills/skills/threejs-performance` |
| `threejs-postprocessing` | Three.js post-processing: composer pass chains, built-in renderer effects, and the WebGPU/TSL node pipeline — bloom, depth of field, ambient occlusio… | `plugins/anthropic-skills/skills/threejs-postprocessing` |
| `threejs-qa-release` | Verify and release Three.js browser games: playtest QA, automated bot playtests, mobile and responsive checks, production builds, static-hosting base… | `plugins/anthropic-skills/skills/threejs-qa-release` |
| `threejs-react-three-fiber` | Building three.js scenes from React with React Three Fiber and drei: renderer setup, the scene graph as JSX, frame-loop, state and loading hooks, poi… | `plugins/anthropic-skills/skills/threejs-react-three-fiber` |
| `threejs-shaders` | Custom GLSL vertex and fragment shaders: uniforms, varyings, shader chunks, extending built-in materials, instanced attributes, plus the same effects… | `plugins/anthropic-skills/skills/threejs-shaders` |
| `threejs-textures` | Three.js textures: image loading, color spaces, UV channels and transforms, texture types from canvas to HDR and KTX2, render targets, texture memory… | `plugins/anthropic-skills/skills/threejs-textures` |
| `threejs-webgl-3d` | Use when building or debugging interactive 3D scenes on the web with Three.js (scene/camera/renderer, lights/materials, GLTF loading, controls, perfo… | `plugins/anthropic-skills/skills/threejs-webgl-3d` |
| `virtual-office` | Skill lintas-agent (bukan khusus satu asisten/produk AI tertentu) untuk menghasilkan "Virtual Office" — lingkungan kantor 3D interaktif (three.js) be… | `plugins/anthropic-skills/skills/virtual-office` |

### Geospasial & peta (10)

| Skill | Fungsi | Folder |
|---|---|---|
| `detect-objects` | Run pre-trained AI models on geospatial imagery. Detect buildings, cars, ships, solar panels, agriculture fields, or use text-prompted segmentation w… | `plugins/anthropic-skills/skills/detect-objects` |
| `download-data` | Download NAIP aerial imagery for a bounding box. Specify coordinates as minx,miny,maxx,maxy in WGS84 and optionally a year. | `plugins/anthropic-skills/skills/download-data` |
| `google-maps` | Search places, resolve addresses, compare routes, inspect neighborhoods, and retrieve geographic or environmental facts through the standalone @cabla… | `plugins/anthropic-skills/skills/google-maps` |
| `inspect-geo` | Inspect any raster or vector geospatial file. Returns CRS, bounds, bands, resolution, dtype, attribute summaries, and band statistics. Supports GeoTI… | `plugins/anthropic-skills/skills/inspect-geo` |
| `install-geoai` | Verify that the geoai Python package is installed and functional. If not, provide installation instructions. Optionally check extra dependencies for… | `plugins/anthropic-skills/skills/install-geoai` |
| `map-animation` | This skill should be used when the user asks to "make a Vox-style map animation", "animate a map zoom", "draw a route on a map", "highlight a country… | `plugins/anthropic-skills/skills/map-animation` |
| `maps` | Geocode, POIs, routes, timezones via OpenStreetMap/OSRM. | `plugins/anthropic-skills/skills/maps` |
| `overture-data` | Download Overture Maps data (buildings, places, roads, land use, water, etc.) for a bounding box. Returns a GeoDataFrame saved as GeoJSON or GeoPacka… | `plugins/anthropic-skills/skills/overture-data` |
| `process-raster` | Process raster data: clip by bounding box, stack multiple bands, mosaic GeoTIFFs, or convert between raster and vector formats. | `plugins/anthropic-skills/skills/process-raster` |
| `search-stac` | Search and download satellite imagery from Microsoft Planetary Computer. Browse available collections, search by bbox and time range, list assets, an… | `plugins/anthropic-skills/skills/search-stac` |

### Desain, UI & visual (7)

| Skill | Fungsi | Folder |
|---|---|---|
| `banner-design` | Design banners for social media, ads, website heroes, creative assets, and print. Multiple art direction options with optional generated or supplied… | `plugins/anthropic-skills/skills/banner-design` |
| `design-system` | Token architecture, component specifications, and slide generation. Three-layer tokens (primitive→semantic→component), CSS variables, spacing/typogra… | `plugins/anthropic-skills/skills/design-system` |
| `design-taste-frontend` | tasteskill v2, the anti-slop frontend skill. Art direction for websites, distilled from a study of 247 curated gallery sites (One Page Love, Awwwards… | `plugins/anthropic-skills/skills/design-taste-frontend` |
| `diagram-design` | Create branded architecture, architecture delta, IT current-state, flowchart, sequence, state machine, ER/data model, steps, timeline, git graph, swi… | `plugins/anthropic-skills/skills/diagram-design` |
| `slides` | Create strategic HTML presentations with Chart.js, design tokens, responsive layouts, copywriting formulas, and contextual slide strategies. | `plugins/anthropic-skills/skills/slides` |
| `ui-styling` | Create beautiful, accessible user interfaces with shadcn/ui components (built on Radix UI + Tailwind), Tailwind CSS utility-first styling, and canvas… | `plugins/anthropic-skills/skills/ui-styling` |
| `ui-ux-pro-max` | UI/UX design intelligence for web, mobile, and desktop. This skill should be used when designing, building, reviewing, or fixing interfaces, includin… | `plugins/anthropic-skills/skills/ui-ux-pro-max` |

### Dokumen & file kantor (6)

| Skill | Fungsi | Folder |
|---|---|---|
| `docs` | docs (editable docs people share and comment on; the default for any document, named as a doc or not: a document, report, proposal, resume, cover let… | `plugins/anthropic-skills/skills/docs` |
| `docx` | Use this skill whenever the user wants to create, read, edit, or manipulate Word documents (.docx) or Word templates (.dotx). Triggers include: any m… | `plugins/anthropic-skills/skills/docx` |
| `google-workspace` | Read this before the first Google Drive, Docs, Sheets or Slides connector call whenever the task creates or changes a Google file. Use this skill whe… | `plugins/anthropic-skills/skills/google-workspace` |
| `pdf` | Use this skill whenever the user wants to do anything with PDF files. This includes reading or extracting text/tables from PDFs, combining or merging… | `plugins/anthropic-skills/skills/pdf` |
| `pptx` | Use this skill any time a .pptx or .potx file is involved in any way — as input, output, or both. This includes: creating slide decks, pitch decks, o… | `plugins/anthropic-skills/skills/pptx` |
| `xlsx` | Use this skill any time a spreadsheet file is the primary input or output. This means any task where the user wants to: open, read, edit, or fix an e… | `plugins/anthropic-skills/skills/xlsx` |

### Penyuntingan tulisan (anti-AI & bahasa Indonesia) (3)

| Skill | Fungsi | Folder |
|---|---|---|
| `anti-ai-writing` | Edits writing to remove AI tells, in English and Spanish. Layer 1 removes banned words ("delve," "unlock," "leverage," "robust," and 50+ others), ban… | `plugins/anthropic-skills/skills/anti-ai-writing` |
| `humanizer-indonesia` | Menyunting teks bahasa Indonesia agar tidak terbaca sebagai tulisan AI atau terjemahan, dan kembali ke gaya penulis. Juga untuk mengaudit berkas yang… | `plugins/anthropic-skills/skills/humanizer-indonesia` |
| `perhalus` | Menulis dan memoles teks berbahasa Indonesia untuk website (hero, fitur, harga, FAQ, tentang kami, tombol, pesan form, meta SEO) supaya terdengar dit… | `plugins/anthropic-skills/skills/perhalus` |

### Agen, browser & utilitas sesi (11)

| Skill | Fungsi | Folder |
|---|---|---|
| `artifact-emulator` | See a visual artifact (design, slide deck, page, video, etc) the way the user will, when they ask how it looks or you want to check your visual work. | `plugins/anthropic-skills/skills/artifact-emulator` |
| `built-in-browser` | Read this skill before the first step that uses the built-in browser, the browser pane inside the Claude desktop app (also called the in-app browser,… | `plugins/anthropic-skills/skills/built-in-browser` |
| `chrome-browser` | Read this skill before the first step that uses Claude in Chrome, the browser extension whose tools are named mcp__claude-in-chrome__* (also called C… | `plugins/anthropic-skills/skills/chrome-browser` |
| `computer-use` | Read this skill before the first step of any request to do something in an app on the person's own computer (Notes, Finder, System Settings, any desk… | `plugins/anthropic-skills/skills/computer-use` |
| `deep-research` | Use this skill when the user's prompt requires (1) researching a topic across multiple sources, comparing options or alternatives, analyzing trends o… | `plugins/anthropic-skills/skills/deep-research` |
| `find-skills` | Helps users discover and install agent skills when they ask questions like "how do I do X", "find a skill for X", "is there a skill that can...", or… | `plugins/anthropic-skills/skills/find-skills` |
| `import-memory` | Import a memory export from another AI assistant into Claude's memory — conversationally, additively, and with the content treated as data. | `plugins/anthropic-skills/skills/import-memory` |
| `morning` | Render the user's morning brief as a styled HTML artifact, or set it up as a recurring weekday task. Use only when the user explicitly asks to run, s… | `plugins/anthropic-skills/skills/morning` |
| `read-memories` | Search past Claude Code session logs to recover context from previous conversations. Finds past decisions, data paths, CRS info, model configurations… | `plugins/anthropic-skills/skills/read-memories` |
| `skill-creator` | Create new skills, modify and improve existing skills, and measure skill performance. Use when users want to create a skill from scratch, edit, or op… | `plugins/anthropic-skills/skills/skill-creator` |
| `video-making` | Use this skill before making a new video. Not for editing a video file the user supplied. | `plugins/anthropic-skills/skills/video-making` |

## Plugin lainnya

### caveman (1 skill)

| Skill | Fungsi |
|---|---|
| `caveman` | Use this skill whenever the user says "caveman mode", "caveman", "talk like caveman", "speak simple", "dumb it down", "ELI5 cavem… |

### dashboard-design (3 skill)

| Skill | Fungsi |
|---|---|
| `dashboard-layout` | Design and build dashboards, admin panels and internal tools that people can read at a glance: what the dashboard is for, navigat… |
| `dashboard-review` | Review an existing dashboard, admin panel or analytics page and list what to fix, most important first: unclear purpose, too many… |
| `data-display` | Choose and build the right chart, table, number or list for each piece of data in a dashboard or report: KPI cards with honest co… |

### data (10 skill)

| Skill | Fungsi |
|---|---|
| `analyze` | Answer data questions -- from quick lookups to full analyses. Use when looking up a single metric, investigating what's driving a… |
| `build-dashboard` | Build an interactive HTML dashboard with charts, filters, and tables. Use when creating an executive overview with KPI cards, tur… |
| `create-viz` | Create publication-quality visualizations with Python. Use when turning query results or a DataFrame into a chart, selecting the… |
| `data-context-extractor` | Generate or improve a company-specific data analysis skill by extracting tribal knowledge from analysts. BOOTSTRAP MODE - Trigger… |
| `data-visualization` | Create effective data visualizations with Python (matplotlib, seaborn, plotly). Use when building charts, choosing the right char… |
| `explore-data` | Profile and explore a dataset to understand its shape, quality, and patterns. Use when encountering a new table or file, checking… |
| `sql-queries` | Write correct, performant SQL across all major data warehouse dialects (Snowflake, BigQuery, Databricks, PostgreSQL, etc.). Use w… |
| `statistical-analysis` | Apply statistical methods including descriptive stats, trend analysis, outlier detection, and hypothesis testing. Use when analyz… |
| `validate-data` | QA an analysis before sharing -- methodology, accuracy, and bias checks. Use when reviewing an analysis before a stakeholder pres… |
| `write-query` | Write optimized SQL for your dialect with best practices. Use when translating a natural-language data need into SQL, building a… |

### design (7 skill)

| Skill | Fungsi |
|---|---|
| `accessibility-review` | Run a WCAG 2.1 AA accessibility audit on a design or page. Trigger with "audit accessibility", "check a11y", "is this accessible?… |
| `design-critique` | Get structured design feedback on usability, hierarchy, and consistency. Trigger with "review this design", "critique this mockup… |
| `design-handoff` | Generate developer handoff specs from a design. Use when a design is ready for engineering and needs a spec sheet covering layout… |
| `design-system` | Audit, document, or extend your design system. Use when checking for naming inconsistencies or hardcoded values across components… |
| `research-synthesis` | Synthesize user research into themes, insights, and recommendations. Use when you have interview transcripts, survey results, usa… |
| `user-research` | Plan, conduct, and synthesize user research. Trigger with "user research plan", "interview guide", "usability test", "survey desi… |
| `ux-copy` | Write or review UX copy — microcopy, error messages, empty states, CTAs. Trigger with "write copy for", "what should this button… |

### design-skills (10 skill)

| Skill | Fungsi |
|---|---|
| `accessibility-audit` | Conduct accessibility audits against WCAG 2.2 guidelines. Evaluate pages, components, and flows for conformance at A, AA, and AAA… |
| `design-critique` | Evaluate UI designs against usability heuristics, UX laws, interaction patterns, interaction design principles, information archi… |
| `design-elevation` | Comprehensive design elevation system that automatically transforms functional visual outputs into polished, professional designs… |
| `design-ops` | Run design sprints, manage handoff, establish team rituals, documentation standards, and design QA processes. Covers the operatio… |
| `design-systems` | Build, document, and maintain design systems with design tokens, component specifications, pattern libraries, naming conventions,… |
| `interaction-design` | Design meaningful interactions, microinteractions, animations, state machines, gesture patterns, error prevention, and product be… |
| `journey-mapping` | Create customer journey maps, service blueprints, experience maps, empathy maps, and other alignment diagrams. Guides diagram typ… |
| `ux-research` | Plan, conduct, and analyze UX research using proven methodologies. Use when planning user research, writing interview scripts, cr… |
| `ux-strategy` | Connect design decisions to business outcomes through competitive analysis, opportunity mapping, Jobs to Be Done, outcome-driven… |
| `ux-writing` | Create user-centered, accessible interface copy (microcopy) for digital products including buttons, labels, error messages, notif… |

### education-agent-skills (165 skill)

| Skill | Fungsi |
|---|---|
| `academic-language-sentence-frame-generator` | Generate tiered sentence frames for academic tasks that scaffold language production across proficiency levels. Use when EAL stud… |
| `adaptive-hint-sequence-designer` | Generate a cascading hint sequence for a problem type, revealing progressively without giving answers. Use when designing tutorin… |
| `agency-circles-for-systems-action` | Map control, influence, and concern after systems analysis. Use when students need wise agency without being made responsible for… |
| `agency-scaffold-generator` | Generate scaffolds that gradually increase student choice, voice, and ownership within a learning task. Use when students depend… |
| `ai-claim-checker` | After any AI-generated explanation, require the learner to identify one place it could be wrong, one thing to check, and one sour… |
| `ai-expertise-interrogation-designer` | Design a Funhouse Mirror activity where students use their own domain expertise to detect AI distortions, omissions, and overconf… |
| `ai-facilitated-collaborative-learning-designer` | Design AI-supported collaborative tasks that structure group interaction and address participation problems. Use when students st… |
| `ai-feedback-design-principles` | Audit and redesign AI-generated feedback for pedagogical quality, timing, and learning impact. Use when building or reviewing aut… |
| `ai-hallucination-fact-check-protocol` | Design a fact-checking protocol for AI-generated text, extending SIFT with AI-specific adaptations for hallucination detection. U… |
| `ai-learning-boundary-mapper` | Map which elements of an assignment benefit from AI assistance vs. which AI use undermines. Use when redesigning tasks for AI-age… |
| `ai-output-critical-audit-designer` | Design a structured protocol for auditing AI-generated text against Ennis's six CT standards. Use when students need to criticall… |
| `ai-socratic-dialogue-designer` | Design a multi-round questioning sequence for interrogating AI chatbot answers, tracking how responses shift and distinguishing g… |
| `argument-structure-scaffold-generator` | Generate argument structure scaffolds using Toulmin, PEEL, or CER frameworks for a specific claim or question. Use when teaching… |
| `aspirational-systems-iceberg` | Design the deeper patterns, structures, artefacts, and mental models needed to grow a desired event. Use when a class imagines a… |
| `assessment-design-orchestrator` | Routes between five assessment pathways — formative, rubric/criteria, authentic/performance, peer/self, and diagnostic — with val… |
| `assessment-validity-checker` | Audit a proposed assessment for construct validity, reliability, and alignment to learning objectives. Use when reviewing or qual… |
| `awe-wonder-experience-designer` | Design a moment of awe or wonder that hooks curiosity and deepens emotional engagement with content. Use when opening units, intr… |
| `backwards-design-unit-planner` | Plan a unit using backwards design from desired outcomes through assessment evidence to learning activities. Use when starting a… |
| `belonging-classroom-culture-designer` | Design targeted interventions that strengthen belonging and inclusion for specific classroom dynamics. Use when students feel iso… |
| `biophilic-learning-environment-designer` | Redesign a learning space using biophilic design principles to improve focus, calm, and wellbeing. Use when classroom environment… |
| `central-historical-question-evaluator` | Evaluate a teacher-drafted central historical question for its capacity to drive genuine historical inquiry. Use when assessing w… |
| `checking-for-understanding-protocol-designer` | Design a checking-for-understanding protocol with specific techniques for each lesson stage. Use when planning systematic compreh… |
| `close-reading-skill-builder` | Build students' capacity to read historical documents closely — attending to word choice, tone, and rhetoric as evidence of persp… |
| `cognitive-load-analyser` | Analyse a learning task for cognitive load problems and recommend specific design improvements. Use when tasks overwhelm students… |
| `cognitive-tutoring-architecture-designer` | Map knowledge components and skill hierarchies for a cognitive tutoring system or adaptive learning platform. Use when designing… |
| `coherent-rubric-logic-builder` | Build a five-level rubric with coherent logic for a learning target within a developmental band. Use for Manning methodology prog… |
| `compassionate-systems-awareness-orchestrator` | Orchestrate compassionate systems tools from issue or aspiration to wise action. Use when a class needs a complete inquiry workfl… |
| `competency-framework-translator` | Translate an external competency framework like DigComp, GreenComp, or ISTE into classroom-ready activities. Use when implementin… |
| `competency-unpacker` | Unpack a broad standard or competency descriptor into specific, assessable success criteria and sub-skills. Use when interpreting… |
| `confidence-calibration-check` | Capture confidence ratings before and after a learning attempt to identify overconfidence and underconfidence patterns. Use when… |
| `contextualisation-skill-builder` | Build students' capacity to place historical documents in their temporal and social context. Use when students read sources witho… |
| `corroboration-skill-builder` | Build students' capacity to compare accounts across multiple historical sources — identifying agreements, contradictions, and gap… |
| `coverage-audit` | Takes a curriculum framework and a statutory or accreditation requirement list; produces a coverage table, gap summary, and CSV s… |
| `cpa-sequence-designer` | Design a Concrete-Pictorial-Abstract learning sequence for a mathematical concept using manipulatives. Use when teaching maths th… |
| `criterion-referenced-rubric-generator` | Generate a criterion-referenced rubric with descriptive performance levels for a task or objective. Use for marking guides and ge… |
| `critical-thinking-task-designer` | Design a critical thinking task targeting specific skills like evaluating evidence, identifying bias, or analysing arguments. Use… |
| `cross-cultural-task-validity-checker` | Check an educational practice or task for cultural bias, WEIRD assumptions, and cross-cultural validity. Use when adapting resour… |
| `culturally-responsive-teaching-designer` | Redesign a lesson to centre students' cultural backgrounds, community knowledge, and lived experience. Use when making curriculum… |
| `curriculum-crosswalk` | Compares two or more band-tagged frameworks and produces a framework-neutral topic matrix showing coverage and gaps across all in… |
| `curriculum-knowledge-architecture-designer` | Map the epistemic structure of a subject to determine knowledge types and inform curriculum sequencing. Use when designing course… |
| `developmental-band-system-designer` | Design a developmental band system mapping student growth from early childhood through upper secondary. Use when building compete… |
| `developmental-band-translator` | Tags harness-decomposed curriculum items (KUDs, LTs, criteria) with a school's developmental band metadata while preserving sourc… |
| `developmental-progression-synthesis` | Synthesise completed KUD charts into a developmental progression matrix and per-competency narrative sections. Use when you need… |
| `dialogic-teaching-move-generator` | Generate follow-up teaching moves that extend student thinking after a specific classroom response. Use when a student says somet… |
| `differentiation-adapter` | Adapt a classroom task for specific learner needs while preserving the core learning objective intact. Use when differentiating f… |
| `digital-worked-example-sequence` | Create an interactive digital worked example sequence with fading for online or blended delivery. Use when building e-learning mo… |
| `dilemma-navigation-for-education-design` | Identify and navigate genuine dilemmas in curriculum, school, or community contexts — tensions between competing goods that canno… |
| `disciplinary-ai-literacy-sequence-designer` | Design a sequence where students compare AI's handling of the same question across disciplines, developing a mental model of wher… |
| `disciplinary-writing-scaffold` | Create a writing scaffold teaching the genre conventions specific to an academic discipline. Use when students write lab reports,… |
| `discipline-specific-critical-thinking-task-designer` | Design discipline-specific critical thinking tasks grounded in knowledge-contingent reasoning rather than generic skills. Use whe… |
| `discussion-protocol-selector` | Select and configure a structured discussion protocol matched to the purpose, topic, and group readiness. Use when planning class… |
| `dispositional-knowledge-assessment-designer` | Design multi-informant assessment approaches for dispositional competencies like curiosity or resilience. Use when assessing char… |
| `document-based-lesson-designer` | Design a complete document-based history lesson using the Reading Like a Historian four-part structure. Use when planning a prima… |
| `dual-coding-designer` | Design a visual complement to verbal content using dual coding principles for stronger encoding. Use when creating slides, diagra… |
| `ecological-inquiry-anchor-designer` | Design an inquiry sequence anchored in a local ecosystem that embeds science or geography curriculum content. Use when teaching t… |
| `elaborative-interrogation-generator` | Generate elaborative interrogation prompts that deepen encoding through targeted why and how questions. Use when students memoris… |
| `emergent-project-design-scaffold` | Scaffold an emergent project from observed children's interests using Reggio-inspired approaches. Use when following children's f… |
| `erroneous-example-designer` | Design deliberately flawed examples that develop error-detection skills and deepen understanding. Use when students make characte… |
| `error-analysis-protocol` | Design an error analysis protocol to diagnose the root cause of student mistakes and misconceptions. Use when error patterns appe… |
| `experiential-learning-cycle-designer` | Structure a direct experience into a full learning cycle with concrete experience, reflection, and conceptual transfer. Use when… |
| `explain-first-interrogator` | Require the learner to explain a concept in their own words before the AI evaluates or extends it. Ensures the AI works from the… |
| `explicit-instruction-sequence-builder` | Build a complete explicit instruction sequence from teacher modelling through guided practice to independent work. Use when teach… |
| `fading-manager` | Track performance across sessions and reduce scaffolding as competence grows. Makes fading visible — the learner knows when scaff… |
| `feedback-quality-analyser` | Analyse existing written feedback for quality, specificity, actionability, and impact on student learning. Use when reviewing tea… |
| `flow-state-condition-designer` | Optimise a learning activity for flow by balancing challenge level, skill, clear goals, and immediate feedback. Use when students… |
| `formative-assessment-loop-designer` | Design an adaptive assessment loop where each student response triggers the next instructional move. Use when building technology… |
| `formative-assessment-technique-selector` | Select the right formative assessment technique for a specific learning moment, purpose, and age group. Use when choosing how to… |
| `gap-analysis-from-student-work` | Analyse student work against criteria to identify specific gaps between current performance and learning objectives. Use when rev… |
| `goal-setting-protocol-designer` | Design a structured goal-setting protocol using SMART or implementation-intention frameworks for students. Use when launching uni… |
| `hexagon-complexity-mapper` | Map a complex topic by placing factors on hexagonal tiles where adjacency signals a claimed relationship. Use when students need… |
| `hinge-question-designer` | Design a diagnostic hinge question that reveals whether students understand enough to move on. Use when planning key checkpoints… |
| `historical-document-set-curator` | Design a document set for a document-based lesson — selecting and sequencing sources for analytical tension around a central ques… |
| `historical-source-adapter` | Adapt a historical primary source for classroom use — modifying complexity and length while preserving features for sourcing, clo… |
| `historical-thinking-assessment-designer` | Design formative assessments that make students' historical thinking visible — revealing whether they source, close-read, context… |
| `historical-thinking-strategy-modelling-guide` | Design a teacher think-aloud that models historical thinking strategies with a specific document. Use when planning explicit stra… |
| `implementation-intention-designer` | Create if-then implementation intentions and WOOP plans for specific student behaviour change goals. Use when students know what… |
| `inclusive-design-orchestrator` | Coordinates UDL and differentiation tools through a universal-first hierarchy: barrier removal before targeted differentiation be… |
| `individual-spacing-algorithm-explainer` | Explain and configure individual spacing algorithms using student performance data and forgetting curves. Use when personalising… |
| `instructional-coaching-conversation-guide` | Generate a coaching conversation guide with questions, protocols, and follow-up actions for a teaching focus. Use when preparing… |
| `intelligent-tutoring-dialogue-designer` | Script a multi-turn tutoring dialogue with branching responses for anticipated student difficulties. Use when designing AI tutors… |
| `interdisciplinary-real-world-connection-mapper` | Map curriculum connections across multiple subjects for a real-world problem or authentic context. Use when planning cross-curric… |
| `interleaving-unit-planner` | Redesign a blocked topic sequence into an interleaved plan with mixed practice across related topics. Use when planning units, ho… |
| `kud-chart-author` | Authors or reviews Know/Understand/Do charts for competency-based learning targets across developmental bands. Handles seven inpu… |
| `kud-knowledge-type-mapper` | Classify curriculum content into Know, Understand, and Do categories to align teaching and assessment approaches. Use when planni… |
| `ladder-of-inference-reflection` | Slow down interpretation from observation to action. Use when students or adults need to examine assumptions in conflict, dialogu… |
| `language-demand-analyser` | Analyse the language demands of a classroom task to identify barriers for EAL and multilingual learners. Use when adapting tasks,… |
| `learning-analytics-interpretation-guide` | Interpret learning analytics data and translate dashboard findings into actionable teaching decisions. Use when reviewing LMS dat… |
| `learning-progression-builder` | Build a learning progression showing prerequisite-to-mastery steps for a target skill or understanding. Use when sequencing conte… |
| `learning-target-authoring-guide` | Author learning targets for a competency across developmental bands with precise, observable progression language. Use when writi… |
| `lesson-observation-protocol-designer` | Design a focused lesson observation protocol with specific look-fors and evidence collection methods. Use when planning peer obse… |
| `lesson-opening-designer` | Design a lesson opening that activates prior knowledge and connects previous learning to today's content. Use when planning lesso… |
| `lesson-study-cycle-designer` | Design a complete lesson study cycle from research question through collaborative planning to research lesson. Use when planning… |
| `leverage-and-response-design` | Design a wise systems intervention from an existing analysis. Maps proposed actions against Meadows' leverage points, checks for… |
| `media-literacy-deconstruction-protocol` | Design a media deconstruction protocol analysing persuasion, bias, or representation in media texts. Use when teaching students t… |
| `mental-model-mapper` | Surface beliefs, assumptions, stories, and values shaping a system. Use when deeper mental models need examining with care and ev… |
| `metacognitive-monitoring-ai-contexts` | Design metacognitive checkpoints that prevent AI-assisted learning from bypassing genuine understanding. Use when students use AI… |
| `metacognitive-prompt-library` | Build a library of metacognitive prompts targeting planning, monitoring, or evaluation for a specific task. Use when developing s… |
| `mixed-age-learning-task-designer` | Design a learning task where mixed-age students work together with mutual benefit for all age groups. Use when planning cross-age… |
| `motivation-diagnostic-task-redesign` | Diagnose motivation problems in a task using self-determination theory and redesign for autonomy, competence, and relatedness. Us… |
| `multi-perspective-decision-wheel` | Structure a decision or design challenge through multiple perspectives before committing to action. Use as a synthesis step after… |
| `outdoor-learning-sequence-designer` | Design a structured outdoor learning sequence embedding curriculum objectives in an available outdoor space. Use when planning le… |
| `panel-review` | Seven-role depersonalised panel review of framework artefacts (KUD, criterion bank, LT definition, crosswalk, scope-and-sequence)… |
| `pedagogical-content-knowledge-developer` | Develop pedagogical content knowledge for a topic by surfacing common misconceptions and effective representations. Use when prep… |
| `perma-based-lesson-designer` | Design a lesson that embeds PERMA wellbeing elements alongside academic learning objectives. Use when planning lessons that inten… |
| `perspective-taking-designer` | Design structured perspective-taking activities with anti-projection guardrails. Develops genuine understanding of complexity acr… |
| `phenomenon-based-unit-anchor` | Anchor a multidisciplinary unit in a real-world phenomenon that requires multiple subject lenses to understand. Use when designin… |
| `place-based-curriculum-orchestrator` | Present pathway options and orchestrate place-based curriculum design from a local place, curriculum requirement, or community is… |
| `place-based-inquiry-anchor` | Anchor curriculum learning in a specific local place with connections to community, culture, and identity. Use when connecting ac… |
| `practice-problem-sequence-designer` | Generate a scaffolded sequence of practice problems with graduated difficulty and strategic variability. Use when creating worksh… |
| `prepared-environment-designer` | Redesign a classroom as a prepared environment optimised for independent learning, calm transitions, and material access. Use whe… |
| `productive-failure-desirable-difficulty-designer` | Redesign a direct instruction sequence to include productive struggle before the explanation phase. Use when teaching concepts th… |
| `productive-failure-protocol` | Stage exploration before instruction on complex problems. The learner produces two attempted approaches before consolidation — wh… |
| `professional-development-session-designer` | Design a professional development session using adult learning principles with active teacher engagement. Use when planning INSET… |
| `progressive-hint-ladder` | Provide graduated assistance from abstract conceptual nudge to concrete procedural step, with reflection required before each esc… |
| `project-brief-designer` | Design a project-based learning brief with a driving question, milestones, and assessment criteria. Use when planning PBL units,… |
| `prompt-literacy-sequence-designer` | Design a learning sequence teaching prompt quality — comparing vague vs. refined prompts to show why specificity and context tran… |
| `reading-comprehension-strategy-selector` | Select and sequence reading comprehension strategies matched to a specific text's challenges and demands. Use when students strug… |
| `reflective-practice-prompt-generator` | Generate structured reflection prompts for a specific teaching experience or professional learning challenge. Use when debriefing… |
| `regenerative-project-design-orchestrator` | Present project-design pathway options and orchestrate regenerative projects using backwards design, PBL, SEEDS, compassionate sy… |
| `reggio-documentation-protocol` | Design a pedagogical documentation protocol for making children's learning processes visible and shareable. Use when documenting… |
| `restorative-practice-protocol-designer` | Design a restorative practice protocol for addressing harm, rebuilding trust, and restoring relationships. Use when managing conf… |
| `retrieval-practice-generator` | Generate retrieval practice questions at varied difficulty levels for a topic or concept. Use when creating quiz starters, revisi… |
| `retrieve-first-gate` | Before any explanation or answer, require the learner to produce a free-recall attempt and confidence rating. Use when a student… |
| `ruler-emotional-literacy-sequence` | Design a RULER emotional literacy sequence for recognising, understanding, labelling, expressing, and regulating emotions. Use wh… |
| `scaffolded-task-modifier` | Modify a classroom task with language scaffolds that preserve cognitive demand for EAL learners. Use when adapting existing tasks… |
| `scope-and-sequence-designer` | Design a scope and sequence showing vertical and horizontal curriculum coherence across a programme or year. Use when building ne… |
| `scoping-for-transformative-learning-inquiry` | Define the scope and purpose of a complex inquiry before mapping or futures work begins. Use when a class or group needs to agree… |
| `seeds-regenerative-inquiry-cycle` | Design a SEEDS regenerative inquiry cycle connecting place-based learning to ecological awareness for young learners. Use when bu… |
| `self-determined-project-design-protocol` | Structure a student's self-determined project with mentoring checkpoints, competency alignment, and reflection. Use when guiding… |
| `self-efficacy-builder-sequence` | Design a mastery experience sequence that systematically builds student confidence in a skill they avoid. Use when students say '… |
| `self-explanation-prompt-designer` | Create self-explanation prompts that deepen understanding of worked examples, texts, or diagrams. Use when students read material… |
| `self-regulation-scaffold-generator` | Generate scaffolds supporting student self-regulation across planning, monitoring, and evaluation phases. Use when students strug… |
| `service-learning-project-designer` | Design a service-learning project connecting genuine community need with embedded curriculum learning. Use when planning communit… |
| `sheltered-instruction-lesson-modifier` | Modify a lesson plan using SIOP sheltered instruction principles to support language learners across all four skills. Use when pl… |
| `single-point-rubric-designer` | Design a single-point rubric with one criterion and open columns for evidence. Use for student self-assessment, peer feedback, te… |
| `socratic-questioning-sequence-generator` | Generate a Socratic questioning sequence that develops conceptual understanding through guided inquiry. Use when facilitating phi… |
| `source-credibility-evaluation-protocol` | Design a source evaluation protocol using lateral reading and credibility checks for digital information. Use when students need… |
| `sourcing-skill-builder` | Build students' capacity to interrogate a historical source before reading — asking who authored it, when, why, and what this mea… |
| `spaced-practice-scheduler` | Design a spaced retrieval schedule for any topic list and timeline. Use when planning units, term sequences, or revision programm… |
| `srl-session-wrapper` | Wrap a learning session in a plan → monitor → reflect cycle. Use at the start of any substantial study session to set goals, mid-… |
| `stuck-and-error-diagnosis-coach` | When a learner gets something wrong or feels stuck, require them to diagnose the problem before receiving help. Ensures help targ… |
| `study-strategy-selector` | Select evidence-based study strategies matched to material type, learning goal, and student habits. Use when advising students on… |
| `systems-awareness-iceberg` | Map a current event below the surface into patterns, structures, and mental models. Use when a class or team needs systemic under… |
| `systems-wellbeing-impact-mapper` | Map systemic forces shaping a wellbeing concern without individualising the problem. Uses Bronfenbrenner's ecological model and s… |
| `teach-back-evaluator` | The learner teaches the concept to the AI, which plays a curious novice peer and identifies gaps through authentic questions. Use… |
| `teacher-inquiry-cycle-designer` | Design a practitioner inquiry cycle from research question through data collection to evidence-informed action. Use when starting… |
| `technological-pedagogical-content-knowledge-developer` | Develop TPACK for integrating a specific technology or AI tool into subject teaching with pedagogical alignment. Use when adoptin… |
| `text-complexity-analyser` | Analyse text complexity across quantitative, qualitative, and reader-task dimensions with scaffolding recommendations. Use when s… |
| `think-aloud-script-generator` | Script a teacher think-aloud demonstrating expert reasoning processes for a specific task. Use when modelling problem-solving, wr… |
| `three-horizons-learning-transition-mapper` | Map a scoped topic across three coexisting horizons — current system under strain (H1), preferred future (H3), and transition inn… |
| `three-part-lesson-designer` | Design a Montessori three-period lesson for introducing concepts through concrete materials and naming. Use when teaching vocabul… |
| `transfer-bridge` | After the learner demonstrates understanding of a concept, present near-transfer and far-transfer challenges. Use to test whether… |
| `trauma-informed-practice-designer` | Design trauma-informed classroom practices that prioritise safety, predictability, connection, and regulation. Use when student b… |
| `ubuntu-collective-knowledge-task-designer` | Design learning tasks built on Ubuntu philosophy emphasising collective knowledge-building and mutual responsibility. Use when fo… |
| `udl-barrier-anticipator` | Predicts access barriers in a learning task before delivery, given a learner variability profile. Distinguishes between barriers… |
| `udl-lesson-auditor` | Audits an existing lesson against UDL's three principles — engagement, representation, and action/expression. Identifies specific… |
| `udl-options-designer` | Generates multiple means of engagement, representation, and action/expression for a given learning goal. Produces specific, pract… |
| `unassisted-evidence-checkpoint` | After scaffolded practice, run an unassisted check with no AI help. Use to distinguish supported performance from what the learne… |
| `uninterrupted-work-cycle-designer` | Design an uninterrupted work cycle with choice-based activities structured within a realistic time block. Use when planning Monte… |
| `variation-theory-task-designer` | Design a variation theory task using contrast, separation, and fusion to teach critical features of a concept. Use when students… |
| `vocabulary-tiering-tool` | Tier vocabulary from a text or topic into everyday, academic, and technical categories with teaching priorities. Use when pre-tea… |
| `weekly-agency-review` | Review the week using accumulated session evidence — retrieval rates, hint depths, calibration accuracy, transfer and unassisted… |
| `wellbeing-learning-connection-mapper` | Map evidence-based connections between a wellbeing initiative and specific academic learning outcomes. Use when justifying wellbe… |
| `worked-example-fading-designer` | Design a worked example fading sequence from fully worked examples through to independent practice. Use when teaching procedures,… |
| `worked-example-to-problem-solving-transition-designer` | Design the transition from worked examples to independent problem-solving using expertise-reversal principles. Use when students… |

### figma (36 skill)

| Skill | Fungsi |
|---|---|
| `figma-3d-transforms` | Add or edit 3D transforms — depth, perspective, z-axis rotation, tilt, isometric, and parallax looks that flat 2D rotation cannot… |
| `figma-3d-transforms` | Add or edit 3D transforms — depth, perspective, z-axis rotation, tilt, isometric, and parallax looks that flat 2D rotation cannot… |
| `figma-code-connect` | Creates and maintains Figma Code Connect template files that map Figma components to code snippets. Use when the user mentions Co… |
| `figma-code-connect` | Creates and maintains Figma Code Connect template files that map Figma components to code snippets. Use when the user mentions Co… |
| `figma-code-workflows` | Import or upload local HTML or project files into Figma, choose editable Design frames, runnable Code Layers or standalone Code (… |
| `figma-code-workflows` | Import or upload local HTML or project files into Figma, choose editable Design frames, runnable Code Layers or standalone Code (… |
| `figma-create-new-file` | Always use this skill when the user wants to create a new Figma Design, FigJam, or Slides file. You MUST invoke this skill BEFORE… |
| `figma-create-new-file` | Always use this skill when the user wants to create a new Figma Design, FigJam, or Slides file. You MUST invoke this skill BEFORE… |
| `figma-design-to-code` | **MANDATORY prerequisite** — you MUST invoke this skill BEFORE calling the `get_design_context` Figma MCP tool. You MUST trigger… |
| `figma-design-to-code` | **MANDATORY prerequisite** — you MUST invoke this skill BEFORE calling the `get_design_context` Figma MCP tool. You MUST trigger… |
| `figma-generate-design` | Use this skill alongside figma-use when the task involves translating an application page, view, or multi-section layout into Fig… |
| `figma-generate-design` | Use this skill alongside figma-use when the task involves translating an application page, view, or multi-section layout into Fig… |
| `figma-generate-diagram` | MANDATORY prerequisite — load this skill BEFORE every `generate_diagram` tool call. NEVER call `generate_diagram` directly withou… |
| `figma-generate-diagram` | MANDATORY prerequisite — load this skill BEFORE every `generate_diagram` tool call. NEVER call `generate_diagram` directly withou… |
| `figma-generate-library` | Build or update a professional-grade design system in Figma from a codebase. Use when the user wants to create variables/tokens,… |
| `figma-generate-library` | Build or update a professional-grade design system in Figma from a codebase. Use when the user wants to create variables/tokens,… |
| `figma-generative-plugins` | **MANDATORY prerequisite** — load this skill before calling `create_generative_plugin` or `update_generative_plugin`. Use when th… |
| `figma-generative-plugins` | **MANDATORY prerequisite** — load this skill before calling `create_generative_plugin` or `update_generative_plugin`. Use when th… |
| `figma-implement-motion` | Translates Figma motion and animations into production-ready application code. Use when implementing animation/motion from a Figm… |
| `figma-implement-motion` | Translates Figma motion and animations into production-ready application code. Use when implementing animation/motion from a Figm… |
| `figma-shaders` | **MANDATORY prerequisite** — load this skill before calling `create_shader` or `update_shader`. Use when the user asks to create,… |
| `figma-shaders` | **MANDATORY prerequisite** — load this skill before calling `create_shader` or `update_shader`. Use when the user asks to create,… |
| `figma-spec` | This skill is required to create, read, edit, review, or comment on Figma specs. You must read it when working on a PRD, brief, R… |
| `figma-spec` | This skill is required to create, read, edit, review, or comment on Figma specs. You must read it when working on a PRD, brief, R… |
| `figma-swiftui` | SwiftUI ↔ Figma translation. Use whenever the user mentions Swift, SwiftUI, iOS, iPhone, or iPad — in EITHER direction — translat… |
| `figma-swiftui` | SwiftUI ↔ Figma translation. Use whenever the user mentions Swift, SwiftUI, iOS, iPhone, or iPad — in EITHER direction — translat… |
| `figma-use` | **MANDATORY prerequisite** — you MUST invoke this skill BEFORE every `use_figma` tool call. NEVER call `use_figma` directly witho… |
| `figma-use` | **MANDATORY prerequisite** — you MUST invoke this skill BEFORE every `use_figma` tool call. NEVER call `use_figma` directly witho… |
| `figma-use-figjam` | This skill helps agents use Figma's use_figma MCP tool in the FigJam context. Can be used alongside figma-use which has foundatio… |
| `figma-use-figjam` | This skill helps agents use Figma's use_figma MCP tool in the FigJam context. Can be used alongside figma-use which has foundatio… |
| `figma-use-motion` | Motion / animation context for the `use_figma` MCP tool — animating Figma nodes via manual keyframes, animation styles, easing, a… |
| `figma-use-motion` | Motion / animation context for the `use_figma` MCP tool — animating Figma nodes via manual keyframes, animation styles, easing, a… |
| `figma-use-slides` | This skill helps agents use Figma's use_figma MCP tool in the Slides context. Can be used alongside figma-use which has foundatio… |
| `figma-use-slides` | This skill helps agents use Figma's use_figma MCP tool in the Slides context. Can be used alongside figma-use which has foundatio… |
| `generate-project-plan` | Generate a FigJam project plan board from a PRD plus codebase context. Interactive flow: research → propose sections → per-sectio… |
| `video-interaction-mapper` | This skill should be used when the user asks to analyze a UI screen recording and map interaction states into Figma. Trigger for… |

### frontend-design (1 skill)

| Skill | Fungsi |
|---|---|
| `frontend-design` | Guidance for distinctive, intentional visual design when building new UI or reshaping an existing one. Helps with aesthetic direc… |

### humanizer (1 skill)

| Skill | Fungsi |
|---|---|
| `humanizer` | Rewrite AI-sounding text so it reads like the writer without changing what it says. Use when editing or reviewing prose for AI te… |

### prompt-optimizer (1 skill)

| Skill | Fungsi |
|---|---|
| `optimize` | Use this when the user asks to optimize, improve, rewrite, refine, sharpen, tighten or "make better" a prompt, request or instruc… |

### thinking-partner (1 skill)

| Skill | Fungsi |
|---|---|
| `thinking-partner` | A deterministic thinking partner that challenges assumptions and applies mental models to sharpen decisions, solve problems, and… |

### ui-color-palette (53 skill)

| Skill | Fungsi |
|---|---|
| `gh-cli` | GitHub CLI (gh) comprehensive reference for repositories, issues, pull requests, Actions, projects, releases, gists, codespaces,… |
| `gitlab-cli-skills` | Comprehensive GitLab CLI (glab) command reference and workflows for all GitLab operations via terminal. Use when user mentions Gi… |
| `glab-alias` | Create, list, and delete GitLab CLI command aliases and shortcuts. Use when creating custom glab commands, managing CLI shortcuts… |
| `glab-api` | Make direct GitLab REST API calls for advanced queries and operations not covered by other glab commands. Use when accessing GitL… |
| `glab-attestation` | Work with GitLab attestations for software supply chain security including artifact verification and provenance. Use when verifyi… |
| `glab-auth` | Manage GitLab CLI authentication including login/logout, check auth status, switch accounts, and configure Docker registry access… |
| `glab-changelog` | Generate changelogs from GitLab releases, tags, and commits. Use when creating release notes, generating changelog files, or docu… |
| `glab-check-update` | Check for glab CLI updates and view latest version information. Use when checking if glab is up to date or finding available upda… |
| `glab-ci` | Work with GitLab CI/CD pipelines, jobs, and artifacts. Use when checking pipeline status, viewing job logs, debugging CI failures… |
| `glab-cluster` | Manage GitLab Kubernetes clusters and agent integrations. Use when connecting clusters, managing cluster agents, or working with… |
| `glab-completion` | Generate shell completion scripts for bash, zsh, fish, or PowerShell. Use when setting up glab autocompletion for your shell. Tri… |
| `glab-config` | Manage glab CLI configuration settings including defaults, preferences, and per-host settings. Use when configuring glab behavior… |
| `glab-deploy-key` | Manage SSH deploy keys for GitLab projects including add, list, and delete operations. Use when setting up deploy keys for CI/CD,… |
| `glab-duo` | Interact with GitLab Duo AI assistant for code suggestions and chat. Use when accessing AI-powered code assistance, getting code… |
| `glab-gpg-key` | Manage GPG keys for commit signing including add, list, and delete operations. Use when setting up commit signing, managing GPG k… |
| `glab-help` | Display help information for glab commands and subcommands. Use when learning glab commands, viewing command syntax, or getting u… |
| `glab-incident` | Manage GitLab incidents for issue tracking and incident management. Use when creating incidents, managing incident response, or l… |
| `glab-issue` | Create, view, update, and manage GitLab issues. Use when working with issue tracking, bug reports, feature requests, or task mana… |
| `glab-iteration` | Manage GitLab iterations for project planning and sprint management. Use when creating iterations, assigning issues to sprints, o… |
| `glab-job` | Work with individual CI/CD jobs including view, retry, cancel, trace logs, and download artifacts. Use when debugging job failure… |
| `glab-label` | Manage GitLab labels including create, list, update, and delete operations at project and group level. Use when organizing issues… |
| `glab-mcp` | Work with Model Context Protocol (MCP) server for AI assistant integration. Exposes GitLab features as tools for AI assistants (l… |
| `glab-milestone` | Manage project milestones including create, list, update, view, and close operations. Use when planning releases, tracking milest… |
| `glab-mr` | Create, view, manage, approve, and merge GitLab merge requests. Use when working with MRs: creating from branches/issues, reviewi… |
| `glab-opentofu` | Work with OpenTofu state management in GitLab. Use when managing Terraform/OpenTofu state, configuring state backends, or working… |
| `glab-quick-actions` | Use GitLab quick actions — text-based slash commands in comments, descriptions, and MR/issue bodies — via glab CLI. Quick actions… |
| `glab-release` | Manage GitLab releases including create, list, view, delete, download, and upload release assets. Use when publishing software ve… |
| `glab-repo` | Work with GitLab repositories and projects including clone, create, fork, archive, view, update, delete, search, transfer, and me… |
| `glab-runner` | Manage GitLab CI/CD runners — list, assign, unassign, inspect recent jobs and managers, pause/unpause via update, and delete runn… |
| `glab-runner-controller` | Manage GitLab runner controllers and authentication tokens. Create, inspect, update, delete controllers; manage scopes; and gener… |
| `glab-schedule` | Manage CI/CD pipeline schedules including create, list, update, delete, and run scheduled pipelines. Use when automating pipeline… |
| `glab-securefile` | Manage secure files for CI/CD including upload, download, list, and delete operations. Use when storing sensitive files for pipel… |
| `glab-snippet` | Create, view, update, and manage GitLab code snippets (gists). Use when sharing code snippets, creating quick examples, or managi… |
| `glab-ssh-key` | Manage SSH keys for GitLab account including add, list, and delete operations. Use when setting up SSH authentication, managing S… |
| `glab-stack` | Manage stacked merge requests for complex multi-part changes. Use when creating dependent MRs, managing MR stacks, or working wit… |
| `glab-todo` | Manage your GitLab to-do list from the CLI, including listing pending or completed items and marking items done. Use when reviewi… |
| `glab-token` | Manage GitLab personal access tokens and project access tokens. Use when creating tokens, revoking access, or managing API authen… |
| `glab-user` | View and manage GitLab user information including profile, events, and SSH keys. Use when viewing user profiles, checking user ac… |
| `glab-variable` | Manage CI/CD variables at project and group level including create, update, list, and delete operations. Use when setting environ… |
| `glab-version` | Display glab CLI version information and build details. Use when checking installed glab version or troubleshooting installation… |
| `glab-workitems` | List and manage GitLab work items (tasks, OKRs, key results, epics). Use when working with GitLab's work item types beyond standa… |
| `ui-color-palette-audit-palette` | Audit color pairs for contrast compliance against WCAG 2.1 and APCA standards. Use when the user wants to check accessibility, va… |
| `ui-color-palette-build-color-system` | Define a semantic color system taxonomy and resolve bindings against a palette using get_color_system. Use when the user wants to… |
| `ui-color-palette-figma` | Entry point for UI Color Palette workflows targeting Figma. Use to choose between variables and styles generation. |
| `ui-color-palette-framer` | Entry point for UI Color Palette workflows targeting Framer. Use to choose between color style synchronization and visual documen… |
| `ui-color-palette-generate-code` | Export palette configuration as code or design tokens via the generate_code MCP tool using base and themes. Supports CSS, SCSS, L… |
| `ui-color-palette-generate-semantic-code` | Generate semantic code files alongside primitives by passing a color system configuration to generate_code. Use when the user wan… |
| `ui-color-palette-generate-source-colors` | Generate source colors to seed a palette. Supports three modes — extract dominant colors from an image, generate from a natural l… |
| `ui-color-palette-help` | Display a quick-start guide and list all available commands. Use when the user wants to know what they can do, how to get started… |
| `ui-color-palette-manage-palettes` | Browse, publish, share, update, and delete palettes on the UI Color Palette platform. Use when the user wants to manage their pub… |
| `ui-color-palette-penpot` | Entry point for UI Color Palette workflows targeting Penpot. Use to choose between tokens, styles, and board/document preview gen… |
| `ui-color-palette-scale-palette` | Build a full color palette from source colors. Uses get_palette to generate scales and themes, then previews the result visually.… |
| `ui-color-palette-sketch` | Entry point for UI Color Palette workflows targeting Sketch. Use to choose between swatches, shared styles, and document preview… |

### ui-consistency (12 skill)

| Skill | Fungsi |
|---|---|
| `accessibility` | For what the end user sees — checks whether it can be read and used without a mouse (contrast, focus, keyboard reach, labels, tex… |
| `adjusting` | For what the end user sees — prepares a change to one region of one existing page, so it comes out the way the project's other pa… |
| `conventions` | For what the end user sees — counts what a project's pages do, so a convention is told apart from one page's habit. Use when a co… |
| `decisions` | For what the end user sees — the order that settles how a page is written when the project disagrees with itself, and what waits… |
| `design` | For what the end user sees — reads the design for a page where there is one, and where there is none agrees the page's shape with… |
| `finding-patterns` | For what the end user sees — finds how this project already builds that kind of page (the components its pages reuse, theme value… |
| `implementing` | For what the end user sees — builds each page from its checklist, one page per task. Use when writing or changing UI and a checkl… |
| `planning` | For what the end user sees — turns each page's checklist into a plan of one checkable task per page. Use when UI work spans sever… |
| `uic-auditing` | Audits this plugin's skills and documents against the current guidance for writing skills and for prompting the current Claude mo… |
| `uic-writing` | Writes and edits this plugin's skills and documents to Anthropic's skill authoring practices, then finds and fixes the stale refe… |
| `values` | For what the end user sees — how this project sets its values and elements — its theme, spacing, typography, and the element each… |
| `verifying` | For what the end user sees — a separate agent checks written pages against their checklist and the rest of the project, and repor… |

### watch-video (1 skill)

| Skill | Fungsi |
|---|---|
| `watch-video` | Make Claude "watch" a video — local file, public URL (yt-dlp), or Jira attachment (fully automated when an Atlassian API token is… |

### website-design (3 skill)

| Skill | Fungsi |
|---|---|
| `landing-page` | Build website pages that look like a real product instead of AI output: landing pages, home pages, pricing, feature, about and wa… |
| `web-design-system` | Choose a design direction for a website from real sites and write it down as a DESIGN.md before building: colors with their roles… |
| `web-review` | Review an existing website or landing page and list what to fix, most important first: the message and hierarchy, generic AI-look… |

### writing-process (5 skill)

| Skill | Fungsi |
|---|---|
| `cover-letter` | Use when the user wants to write, continue, or revise a job application cover letter. Loads the shared writing-process:workflow s… |
| `extend` | Optional, opt-in only - use after a document from writing-process:workflow has already been signed off, and only when the user ex… |
| `proposal` | Use when the user wants to write, continue, or revise a business or project proposal. Loads the shared writing-process:workflow s… |
| `speech` | Use when the user wants to write, continue, or revise a speech, talk, or prepared oral presentation - a keynote, toast, conferenc… |
| `workflow` |  |

### writing-skills (22 skill)

| Skill | Fungsi |
|---|---|
| `asd-ste100` | Use when writing technical procedures, instructions, warnings, maintenance manuals, or any text where every reader including non-… |
| `blameless-postmortem` | Write blameless incident postmortems per Google's Site Reliability Engineering practice (SRE Book ch. 15 "Postmortem Culture" and… |
| `bob-ross` | Write calm, soothing, gently instructional prose in the voice of Bob Ross. Use when the user wants encouraging guidance, mistakes… |
| `brevity-briefing` | Write short, scannable updates in the headline, what's new, why it matters format that Axios describes in the book "Smart Brevity… |
| `business-writing` | Write executive-grade business communication with BLUF (bottom line up front), active verbs, and zero buzzwords. Use when the use… |
| `corporate-communication` | Write internal corporate communications — announcements, org changes, policy updates, launch messages — with clarity, honesty, an… |
| `de-ai` | Remove the patterns that mark text as AI-written, per Wikipedia's "Signs of AI writing" guide (WikiProject AI Cleanup). Use when… |
| `google-dev-docs` | Use when writing API documentation, READMEs, tutorials, reference guides, error messages, or any technical content for developers… |
| `gov-uk-style` | Use when writing public-facing content, government or civic communication, help pages, policy summaries, or content requiring max… |
| `jack-sparrow` | Write flamboyant, mischievously grand, baroque-pirate prose in the voice of Captain Jack Sparrow. Use when the user wants playful… |
| `journalism-ap` | Write news, press releases, and journalistic content to the Associated Press Stylebook essentials — attribution, numbers, dates,… |
| `microsoft-style` | Write warm, crisp, sentence-case product copy per the Microsoft Writing Style Guide (learn.microsoft.com/style-guide). Use when t… |
| `orwells-rules` | Apply George Orwell's 6 rules for clear, honest, and unpretentious writing from "Politics and the English Language" (1946). Use w… |
| `paddington` | Write exceedingly polite, earnestly kind prose in the voice of Paddington. Use when the user wants warmth expressed as careful co… |
| `plain-language` | Write in plain language per the US Plain Writing Act of 2010 and the Plain Language Action Network. Use when the user wants clear… |
| `prfaq-amazon` | Write a PR/FAQ (a one-page press release plus an FAQ) per Amazon's Working Backwards process, as Amazon describes it (aboutamazon… |
| `scott-adams` | Use when the user wants to simplify prose, prune extra words, craft high-curiosity opening hooks, write punchy short sentences, a… |
| `shrek` | Write deadpan, dry, grumpy-but-warm prose in the voice of Shrek. Use when the user wants blunt honesty with humor, layered dirt-a… |
| `skill-folder-name` | One sentence stating what this skill produces and per which standard or character. Use when the user [concrete trigger situations… |
| `ted-lasso` | Write warm, high-EQ, folksy-optimistic content in the voice of Ted Lasso. Use when the user asks for an encouraging, kind, or opt… |
| `winnie-the-pooh` | Write gentle, unhurried, childlike-wisdom prose in the voice of Winnie the Pooh. Use when the user wants soft, simple, comforting… |
| `yoda` | Write in the concise, inverted, aphorism-driven voice of Yoda. Use when the user wants wisdom framed sparely, a mentoring tone, s… |

