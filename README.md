# knowledge-graphs

Static 3D Knowledge Graphs portal by **Thinkronicity** (`Digiguy`), built with **Cognee**, **Google Colab**, and **Gemini Neon**.

## Structure
- `index.html` — Dark charcoal landing page with a rotating/wiggling 3D knowledge-graph background, semi-transparent cards, lower description drawer (nodes, edges, groups, shards), and narrow footer.
- `graphs.json` — Metadata registry for all graph cards.
- `youtube-mymusic/index.html` — Folder for the static YouTube MyMusic Cognee HTML export.

## Adding a New Graph
1. Create a folder (e.g., `my-graph/`) and place your exported static HTML inside as `index.html`.
2. Add an entry to `graphs.json` with `title`, `subtitle`, `path`, `nodes`, `edges`, `groups`, `groupLabels`, and `summary`.
3. Enable **GitHub Pages** once under **Settings → Pages → Deploy from branch (`main` / `/root`)**.
