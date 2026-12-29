# Changelog

All notable changes to `genui-studio` will be documented in this file.

## Unreleased

### Added
- WebMCP tools: agents can build widgets on the board with `generate_widget`, `list_widgets`, `get_widget`, `set_widget_data`, `delete_widget`, `get_authoring_guide`, `create_widget` and `update_widget`. Embedded, the tools are exposed to the host page (iframe needs `allow="tools"`)
- `getStudioTools()` and `onStudioToolsChange()` in `@swis/genui-studio/embed`

### Changed
- An agent run stops after 8 tool rounds
- Agent edits to a widget are now part of the undo history

### Security
- Update `@swis/genui-widgets` to 1.2.2 (security release)
- Update transitive dependencies with known vulnerabilities (`@vue/server-renderer`, `form-data`, `nanoid`, `postcss`, `source-map-js`)

### Fixed
- Release workflow: commit `package-lock.json` and install with `npm ci`, so CI builds the same dependency versions as local builds

## 1.4.0

### Added
- Embed mode (`?embed=1`): host pages can load, edit and read back widgets over `postMessage`
- `@swis/genui-studio/embed` host client
- Configurable LLM providers (`baseURL`, `apiKey`, `headers`) and model list
- English and Dutch interface, with a language switch in the top bar. The agent replies in the interface language
- Embed options: `locale`, `colorScheme` (host-controlled light/dark mode, which hides the studio's toggle) and `themeCard`

### Changed
- The build uses relative paths, so `dist/` can be served from any path
- The CLI serves the studio at `/`. `/genui-studio/` still works
