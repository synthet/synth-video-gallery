<img src="assets/icon-256.png" width="96" height="96" alt="Synth Video Gallery icon">

# Synth Video Gallery

A standalone desktop gallery for a local video library: it scans a folder of videos into a SQLite catalogue and lets you browse them. Built with Electron, React and Vite, with a small Express server that the app and an optional MCP server talk to.

Part of the [Synth Photo](https://github.com/synthet/synth-photo) family of apps.

## Quick start

Requirements: Node.js with npm, on Windows (the packaged build targets Windows).

```bash
git clone https://github.com/synthet/synth-video-gallery.git
cd synth-video-gallery
npm install
cp config.json.example config.json   # then set "libraryRoot" to your video folder
npm run dev
```

`npm run dev` starts the API server, the Vite dev server and the Electron window together. On Windows, `scripts\run.bat` does the same.

## Other commands

| Command | What it does |
|---|---|
| `npm run dev:web` | Server and Vite only, in the browser (no Electron) |
| `npm run build` | Type-check and build the renderer and Electron main process |
| `npm run dist` | Build a Windows installer with electron-builder |
| `npm run start:browser` | Build, then serve the app from the built server |
| `npm run mcp:install`, `npm run mcp:build` | Install and build the MCP server in `mcp-server/` |

## Configuration

`config.json` (copied from `config.json.example`) holds `libraryRoot`, the folder the gallery scans. The API server listens on port 3002 unless `PORT` is set.

## Project layout

- `src/`: React renderer
- `electron/`: Electron main process, database and scanner
- `server/`: Express API used by the app and the MCP server
- `mcp-server/`: MCP server for AI agents (see [AGENTS.md](AGENTS.md))
- `docs/`: design notes and lessons learned
- `scripts/`: launcher and maintenance scripts

## Contributing

Open an issue before larger changes. The backlog workflow is in [docs/BACKLOG.md](docs/BACKLOG.md); security reports follow the [synthet security policy](https://github.com/synthet/.github/blob/main/SECURITY.md).

## License

GNU AGPL-3.0. See [LICENSE](LICENSE).
