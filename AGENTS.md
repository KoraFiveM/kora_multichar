# kora_multichar agent guide

`kora_multichar` is the Kora cinematic character select, spawn select and scene studio resource; it provides `qb-multicharacter` and `qb-spawn`. Layout: `fxmanifest.lua`, `config.lua` (config), `shared/` (`scene.lua` scene schema, `scenes.lua` bundled scenes, config registration), `server/server.lua` (modes, buckets, scene registry, commands), `client/` (`client.lua`, `spawn.lua`, `scene.lua` runtime, `creator.lua` scene studio), `client/fft_hooks.lua` (optional FFT hooks), `web/` (React NUI, compiled to `web/build`), `.workspace/test/` (offline Lua smoke tests) and `.workspace/qa/` (kora_qa feature files). Release notes live in `.workspace/patchnotes.md` and `.workspace/CHANGELOG.md`; the version check is `server/kora_versioncheck.lua`.

## Documentation

User-facing documentation lives in `.workspace/docs/` (Markdown, published via the Kora Docusaurus site, kora_docs_next). The layout is: `index.md` (hub and documentation map), `installation.md`, `how-to-use.md`, `commands.md`, `api/` (`index.md` plus `scene-registry.md` for the `RegisterScene`/`UnregisterScene` exports) and topic pages (`configuration.md`, `scenes.md`, `spawn-and-arrival.md`, `events.md`, `ui.md`, `compatibility.md`, `troubleshooting.md`). Read `docs/index.md` first for an overview of features, configuration, commands, exports, events and database usage.

When you add, change, or remove a feature, config option, command, export, event, item, permission, or database table/column, update the matching page in `.workspace/docs/` in the same change. Keep docs accurate to the code; do not document behaviour that does not exist.

Docs rules: plain Markdown with `title`/`sidebar_position` front matter (no `id`/`slug`), relative links only between docs pages, assets inside `docs/`, fenced code blocks with a language, and no raw `<`, `>`, `{`, `}` outside code (pages are parsed as MDX). The release version comes from `fxmanifest.lua`'s `version` field.

## Shared contribution standards

Read [CONTRIBUTING.md](.github/CONTRIBUTING.md) before editing. Humans and agents follow
the same Kora standards and self-contained local Lua checks. Preserve the domain
constraints above and in module guides; record policy conflicts explicitly.

Copyright © 2026 Kora Framework (new contribution guidance).
