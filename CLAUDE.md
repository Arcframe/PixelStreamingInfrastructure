# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

The Pixel Streaming Infrastructure: the reference web servers and browser frontend for Unreal Engine's Pixel Streaming. An Unreal application (the "streamer") streams audio/video over WebRTC to browser "players"; the components here negotiate those connections and serve the player web app. They are designed to be modular and interoperable with any WebRTC implementation that speaks the signalling protocol.

This is an npm **workspaces monorepo**. There is a single `package-lock.json` at the root; sub-packages have no lockfiles and common dependencies are hoisted to the root `node_modules`. Always run `npm install` from the repo root. Use Node `v22.14.0` (see `NODE_VERSION`).

## Versioning model — read before touching package names

Each release branch targets a specific Unreal Engine version (`master`, `UE5.5`, `UE5.6`, `UE5.7`). The UE version is **baked into the package names**, e.g. `@epicgames-ps/lib-pixelstreamingcommon-ue5.7`. Internal cross-package dependencies reference these suffixed names, so when you import another workspace package you must use the version-suffixed name matching the current branch. Do not invent or change these suffixes casually; the per-branch rename process is documented in `RELEASE_BRANCHING.md`.

## Components and how they fit together

```
Common  ──►  Signalling  ──►  SignallingWebServer (Wilbur)
   │
   └──►  Frontend/library  ──►  Frontend/ui-library  ──►  Frontend/implementations/{typescript,react}
SFU (standalone, depends on Common indirectly via the protocol)
```

- **`Common/`** (`lib-pixelstreamingcommon`) — The shared protocol layer used by both server and frontend. The signalling message schema is defined in `protobuf/signalling_messages.proto` and **code-generated** into `src/Messages/`. Key pieces: `src/Protocol/SignallingProtocol.ts` (send/receive over a transport), `src/Transport/` (the `ITransport` abstraction plus WebSocket implementations for browser and Node), `src/Messages/` (generated + registry/helpers). If you change the wire protocol, edit the `.proto` and regenerate — do not hand-edit generated message files.
- **`Signalling/`** (`lib-pixelstreamingsignalling`) — The signalling server *library*. The core is `SignallingServer.ts`, which brokers three peer roles, each with its own connection class and registry: **Streamer** (`StreamerConnection`/`StreamerRegistry`), **Player** (`PlayerConnection`/`PlayerRegistry`), and **SFU** (`SFUConnection`). It listens on separate ports per role and relays SDP/ICE negotiation messages between them.
- **`SignallingWebServer/`** (`@epicgames-ps/wilbur`) — "Wilbur," the runnable reference server. Wraps the `Signalling` library, adds an Express HTTP server (REST paths in `src/paths/`), serves the frontend from `www/`, and exposes a large CLI/`config.json` surface (see `npm start -- --help`). This is the binary end users actually run.
- **`SFU/`** — Selective Forwarding Unit built on `mediasoup`, for scaling one streamer to many viewers / simulcast. It is plain JS run via `platform_scripts`, not part of the TypeScript build (`build`/`lint` scripts are empty).
- **`Frontend/library/`** (`lib-pixelstreamingfrontend`) — The browser-side WebRTC + protocol engine: peer connection, data channel, input handling, AFK, freeze frames, WebXR, and the `Config` system. No DOM/UI. **This is the only package with a real test suite** (`jest`, see below).
- **`Frontend/ui-library/`** (`lib-pixelstreamingfrontend-ui`) — DOM/UI widgets (built with `jss`) layered on top of the frontend library.
- **`Frontend/implementations/typescript`** and **`react`** — Shippable player apps bundled with **webpack** (these output via webpack, not `tsc`). The typescript one is the default frontend served by Wilbur.
- **`Extras/`** — Supporting workspaces: `SS_Test` (signalling-protocol conformance tester), `FrontendTests`, `MinimalStreamTester`, `JSStreamer`, `mediasoup-sdp-bridge`, and `eslint/plugin-check-copyright` (the custom lint rule below).

## Common commands

Run from the repo root unless noted. `--ws` runs the script across all workspaces.

```bash
npm install                  # install everything from root (required for the monorepo to resolve symlinks)
npm run build                # build all workspaces (npm run build --ws)
npm run lint                 # lint all workspaces
npm run clean                # clean all workspaces

# Build the full dependency chain in the correct order (use after a clean / when in doubt):
npm run build:all:cjs        # CommonJS targets
npm run build:all:esm        # ES module targets
```

TypeScript libraries (`Common`, `Signalling`, both Frontend libs) build **dual CJS + ESM** outputs via separate tsconfigs (`tsconfig.cjs.json` / `tsconfig.esm.json`), driven by `npm run build:cjs` / `build:esm`. `Common` additionally has `build:proto` (regenerate protobuf messages) and `build:docs`.

### Running the server (end-to-end)

The platform scripts install, build, and launch Wilbur + the default frontend:

```bash
./SignallingWebServer/platform_scripts/bash/start.sh      # Linux/Mac
.\SignallingWebServer\platform_scripts\cmd\start.bat      # Windows  (add --dev to build dev configs)
```

For live development with auto-rebuild across the whole chain, from `SignallingWebServer/`:

```bash
npm run develop    # builds all CJS, then watches Common, Signalling, both Frontend libs, the TS impl, and Wilbur concurrently
```

To run Wilbur directly after building: `cd SignallingWebServer && npm start -- [args]` (or `node dist/index.js --help`). Frontend impls can be served standalone with `npm run serve` (webpack-dev-server) from their directory.

### Tests

Only `Frontend/library` has tests. They use `jest` + `ts-jest` in a `jsdom` environment with WebRTC/WebSocket/MediaStream mocks in `src/__test__/`.

```bash
cd Frontend/library
npm test                                   # full suite with coverage
npx jest path/to/File.test.ts              # a single test file
npx jest -t "partial test name"            # tests matching a name
```

Other packages' `test` scripts are intentionally stubbed (`exit 1`).

## Conventions enforced by tooling

- **ESLint** (`eslint.config.mjs`) uses `typescript-eslint` *type-checked* rules + `prettier` and a **custom `copyright` rule**: every source file must begin with `// Copyright Epic Games, Inc. All Rights Reserved.`. Missing or wrong headers fail lint.
- **Prettier** (`.prettierrc.json`): 4-space indent, single quotes, semicolons, `printWidth` 110, no trailing commas. A `pre-commit` hook runs `lint-staged`, which currently only `prettier --write`s `*.json`.
- **Changesets are required for any change to a published NPM package.** Run `npm run changeset` at the root, follow the prompts, and commit the generated file with your PR. See `CONTRIBUTING.md`.

## Coding style (from CONTRIBUTING.md)

TypeScript over JavaScript; US English spelling; all public functions/API documented with comments. Prefer early returns, functions under ~20 lines, max three levels of nesting, verbosity over syntactic sugar, and a **minimal exported public API surface**. New features should ship with unit tests and documentation.

## Contribution flow

Branch off `master` (or the relevant `UEx.x` release branch). **Commits must be signed/verified** to be mergeable. Cross-branch fixes use `auto-backport` + `auto-backport-to-UEX.X` labels (config in `.backportrc.json`). Release/branch-cut mechanics live in `RELEASING.md` and `RELEASE_BRANCHING.md`.
