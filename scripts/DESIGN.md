# AI Project Planner Design System

## Design Read

Membaca produk ini sebagai workspace perencanaan software untuk developer solo, small team, dan coding agent, dengan bahasa visual editorial-teknis yang tenang, terstruktur, dan dapat diaudit. Dial: ENERGY 2 / RHYTHM 2 / MOTION 1.

## Product identity

AI Project Planner mengubah ide mentah menjadi artefak kerja: project, plan, klarifikasi, PRD, feature, task, context codebase, dan koneksi MCP. Tampilan harus terasa seperti meja kerja untuk mengambil keputusan, bukan halaman promosi AI.

Core character: **jelas, dapat dilacak, siap dieksekusi**.

Do not use fabricated testimonials, statistics, customer logos, performance claims, or decorative product illustrations. Use real user data, real PRD content, and honest empty states.

## Visual language

- **Base:** warm paper light theme and ink dark theme. Light is default because PRD reading and editing need long-form readability.
- **Core colors:** ink `#18212B`, paper `#F7F5F0`, slate `#5D6873`.
- **Accent:** signal amber `#C56A24`, used only for primary action, active workflow state, and warnings.
- **Semantic colors:** green for completed, red for failed, blue only for informational status. Never use semantic color as the only status signal.
- Avoid full-page gradients, glow, background grids, decorative blobs, and glassmorphism. Product needs focus and document readability.

## Typography

- Judul & Heading: `Fraunces` via `next/font/google`. Variabel serif dengan karakter tajam dan elegan untuk heading besar, modal title, dan judul dokumen PRD.
- Nama App & Brand: `Space Grotesk` (Weight: Bold). Sans display bersudut unik untuk nama aplikasi dan logo mark.
- Teks Biasa & Form Body: `Public Sans` via `next/font/google`. UI sans-serif tajam dan jernih pada ukuran 14-16px dengan line-height 1.5-1.7.
- Kode, Path, API Route, & CLI Prompt: `JetBrains Mono` via `next/font/google`. Monospace teknis dengan legibilitas tinggi untuk code snippet, JSON schema, dan log terminal.

## Layout

- Desktop plan builder: two columns, chat context on left and PRD document on right. Keep preview wider because PRD is primary artifact.
- Dashboard: project list with one clear create action, recent work first. Do not add sections without real data.
- Project page: project identity first, then plans, then codebase context.
- Plan page narrative: status and model selector, conversation, generated artifact, version history, then feature/task execution.
- Settings: provider tokens and linked codebases only.
- Use cards for bounded work objects: project, plan, feature, task, token. Do not turn every text block into a card.
- Use whitespace to separate workflow stages. Use a thin border for structure; reserve shadow for dialogs and elevated action surfaces.
- Radius: 8px for controls and cards, 12px for dialogs, no universal pill styling.

## Responsive behavior

- Mobile becomes one column: controls first, chat second, PRD preview third.
- Tables become stacked labeled rows or horizontal scroll inside a bounded region.
- Task board becomes a vertical status list or horizontally scrollable board with visible status headings.
- Minimum touch target: 44px.
- No page-level horizontal overflow.

## Components and states

Every data view defines loading, empty, error, and populated states.

- Project empty: explain what project stores and show `Buat project`.
- Plan empty: explain idea input and show `Buat plan`.
- Chat loading: textual status plus stable reserved space.
- Chat error: preserve existing messages and offer retry.
- PRD empty: show that generation has not started, never skeleton content pretending to be PRD.
- Task blocked: show dependency titles, not color alone.
- Codebase basic mode: show metadata and file summaries, never imply full source was uploaded.

Interactive rules:

- Navigation uses real links.
- Actions use buttons with visible labels or accessible names.
- Focus ring must remain visible.
- Hover, active, disabled, and error states must differ by more than color.
- Respect `prefers-reduced-motion`; motion is limited to hover and short state transitions.

## Information hierarchy

1. Current workflow state.
2. User's next action.
3. Current artifact or task.
4. Supporting context.
5. Secondary metadata.

Primary actions use specific labels:

- `Buat project`
- `Buat plan`
- `Jawab dan lanjutkan`
- `Generate PRD`
- `Simpan revisi`
- `Generate features`
- `Pecah menjadi tasks`
- `Ambil task berikutnya`
- `Salin prompt task`
- `Export Markdown`

Avoid generic labels such as `Get Started`, `Learn More`, `Try Now`, and `Explore`.

## Icon policy

Use icons only when they clarify an existing action or state. Prefer text when meaning could be ambiguous. Relevant examples: document for PRD, list for features, checklist for tasks, branch/file for codebase, key for token. Do not use sparkle, robot, orb, star, or magic icons as product claims.

## Motion

MOTION 1. Use hover and focus transitions, progress state while streaming, and a short status transition after save. No parallax, floating objects, auto-playing decoration, or looping animation. All non-essential motion stops for reduced-motion users.

## Content rules

- Product copy uses Indonesian, retaining technical identifiers in English.
- State facts only when backed by current database or runtime evidence.
- Label assumptions explicitly inside generated PRD.
- Never invent requirements, metrics, user names, testimonials, or architecture details. AI output must separate requirements, assumptions, and constraints.
- Do not use em dash in UI copy.

## Decision record

- Warm paper plus ink: supports long PRD reading without defaulting to generic white SaaS UI.
- Amber accent: marks action and workflow attention without making every component loud.
- Two-column plan builder: mirrors actual product relationship between conversation input and document output.
- Sentence-case system typography: prioritizes reading speed and avoids decorative developer-tool styling.
- Minimal motion: streaming and save feedback need state change, not decoration.
- Data-driven empty states: prevents fake product content and makes unfinished workflows understandable.
