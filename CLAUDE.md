# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Homskillet Discography** is a technical sandbox for exploring audio-visual and game development concepts, powered by NSF (NES Sound Format) files created by the musician Homskillet. This is a fork of the general-purpose chip-player-js by mmontag, being transformed into an interactive audio-visual laboratory and experimentation platform.

### Core Philosophy: Exploration and Interactivity

**This project is as much about learning and experimentation as it is about listening to music.** The goal is to create an engaging technical playground where visitors can:

- Explore how audio visualization techniques work
- Tweak parameters and see real-time effects
- Understand the connection between audio data and visual representation
- Experiment with audio processing controls (tempo, stereo width, bass boost, etc.)
- Learn about WebAssembly, Web Audio API, and game music emulation

**When implementing features, always consider:**

1. **Expose configuration where appropriate** - If you're adding a new visual effect, algorithm parameter, or audio processing feature, consider exposing controls so visitors can experiment with it. Make the invisible visible.

2. **Add audio-reactivity opportunities** - Look for places where existing or new visual elements could respond to audio data (frequency bands, amplitude, beats, etc.). The visualizer isn't the only place that can react to music.

3. **Make experimentation inviting** - Use clear labels, helpful tooltips, and logical groupings. The goal is to make technical concepts accessible and explorable, not intimidating.

4. **Document the "why" and "how"** - When exposing controls, consider adding brief explanations of what the parameter does or what technique is being demonstrated.

5. **Keep help text earned** - Skip help that only repeats a control's label. Use `explanation` (always shown) for what a visitor would not guess, and `info` (behind the "i" button in `src/components/ControlHelp.tsx`) for details. Never rely on hover-only tooltips; they don't work on touch.

### Project Goals

This project is being developed in three phases:

1. **Strip down to minimum** - Remove all components of the general-purpose player that aren't needed (MIDI, XMP, VGM players, Firebase auth, favorites, search, local file uploads, etc.). Simplify to just NSF playback via game-music-emu.

2. **Add custom features** - Build new features to transform this into an interactive audio-visual laboratory with custom branding, theming, and presentation. Focus on exposing interesting technical concepts in an accessible way.

3. **Deploy to GitHub Pages** - Deploy as a fully static site (AWS is not needed for this small discography).

### Technical Foundation

The application uses C/C++ audio libraries (game-music-emu) compiled to WebAssembly with Emscripten, combined with a React frontend. Audio playback is handled via Web Audio API.

## Key Commands

### Development

- `bun start` - Start Vite dev server on localhost:3000
- `bun run server` - Start Node.js API server on port 8080 (DEV mode)
- `bun test` - Run Vitest in watch mode (auto-reruns tests on file changes)
- `bun run test:run` - Run all tests once and exit
- `bun run test:ui` - Open Vitest UI for interactive test exploration
- `bun run coverage` - Generate test coverage report
- `bun run analyze-tracks [track ...]` - Measure each voice's real levels (peak, RMS, p95, % silent, window peaks, smoothed level) through the app's own renderer; `--json file` writes a level profile, `--timeline` adds RMS per second, `--png dir` draws the spectrum waterfall with color stats

**Note:** During active development, assume the dev server is already running. Do not attempt to start it automatically.

- `bun run build-chip-core:docker` - Build chip-core using Docker (no Emscripten setup needed)
- `bun run build-catalog` - Build music catalog index from public/music/ folder
- `bun run build-lite` - Build frontend only (skip catalog/chip-core)
- `bun run build` - Full build (catalog + chip-core + frontend)

### Deployment

- `bun run deploy` - Full build and deploy to GitHub Pages
- `bun run deploy-lite` - Build frontend and deploy (skip chip-core rebuild)

### Additional Scripts

- `bun run fixvgm` - Fix VGM files utility (legacy, being removed)

## Architecture

### Audio Pipeline

The audio engine lives in `src/audio/`. In production it renders in an AudioWorklet:

```
 AudioWorklet (audio thread)                      Main thread
┌────────────────────────────────┐  commands  ┌──────────────────────────────┐
│ chipProcessor -> ProcessorCore │<───────────┤ ChipEngine (AudioEngine)     │
│  ChipRenderer: GME multi-      │  events,   │  EnginePlayer -> Sequencer   │
│  channel emu (8 voice pairs),  ├───────────>│  TapReader (taps + position) │
│  per-voice gain/pan/reverb     │  taps      └──────────────────────────────┘
│  send, Freeverb, SubBass,      │
│  declick, end fade, seeks      │
└───────────────┬────────────────┘
                v
   AudioWorkletNode ──> volume GainNode ──> destination
```

Without AudioWorklet, the same `ProcessorCore` runs on the main thread inside a ScriptProcessorNode. In stub mode it runs there on `chip-core-stub.js` with the volume forced to 0. Seeks render into a scratch buffer with `gme_play`; never call `gme_seek_scaled` in multi-channel mode (inexact in one shot, hangs in small steps at tempo above 1).

Visuals never talk to the engine. `TapAudioDataSource` (`src/audio/data/`) turns the taps into a `VoiceFrame` lined up with what is audible: per-voice waveforms and levels, per-voice FFT spectra and the mix constant-Q spectrum (from the main-thread chip-core), the spectra computed only when read. One `FrameLoop` drives every animated consumer (stage spectrogram, audio pulse, time slider, sparks) with a frame-rate-independent `dtMs`, stops when paused or hidden, and caps at 30 fps on low-power devices. Register per-frame work with `useFrameLoop` (or `frameLoop.add` in a class); never start another `requestAnimationFrame` loop and never put per-frame values in React state. The contract is `src/audio/data/contract.ts`.

### Player State Machine

Players follow a state machine pattern with 3 states and 5 transitions:

```
                        ╭– (seek) –╮
                        ^          v
 ┌─ ─ ─ ─ ─┐         ┌─────────────────┐            ┌─────────┐
 │ stopped │–(open)–>│     playing     │––(stop)–––>│ stopped │
 └ ─ ─ ─ ─ ┘         └─────────────────┘            └─────────┘
                       | ┌────────┐ ^
               (pause) ╰>│ paused │–╯ (unpause)
                         └────────┘
```

### Component Structure

- **src/components/** - React UI components (mostly TypeScript)
  - App.tsx - Audio wiring, Sequencer, playback commands
  - AppShell.tsx - Layout, panels, URL sync, keyboard
  - Stage.tsx - Full-window visualizer (in Scopes, click a trace to mute or unmute it, shift-click to hear only it; not in Overlaid; see the note in mixer/voiceMix.ts)
  - TitleScreen, TopBar, Dock, NowPlayingSpotlight
  - DownloadDialog.tsx - Opened by the Dock's download icon: MP3 or WAV, My mix or Original, length (m:ss), rendered through src/audio/export/; or NSF, which saves the song's own file (Original only, no length)
  - QuickSearch.tsx - Opened by `/`, Cmd/Ctrl+K or the Search button in the Albums drawer: type a few words, Enter plays the best match within its album (ranking in src/catalog/search.ts)
  - ShareDialog.tsx - Opened by the Dock's share icon: a ?play= link that can carry the mix, the visualizer and a start time (format in src/shell/shareLink.ts)
  - PanelHost with AlbumsPanel (AlbumList, Tracklist), MixerPanel, StagePanel (the "Visualizer" panel), InterfacePanel (accent, pulse, film grain, CRT screen, time slider ripples, sparks), AboutPanel; the two settings panels share controls in src/components/stage/
  - mixer/ - Mixer panel parts: ChannelStrips and ChannelStrip (live scope, level meter, mute, solo, and Vol/Pan/Verb from channelLevels.ts, reset per song), MixerSlider and mixerControls (speed, bass, stereo with their explanations)
  - TimeSlider.tsx, DockSlider.tsx - Audio controls (DockSlider is the player bar's speed and volume)
  - SliderRipples.tsx - Beat ripples on the time slider: a mid-band level jump starts a wave at the playhead that travels back down the played bar (math in src/visuals/ripples.ts); drawn on a canvas only while a ripple is alive, off under reduced motion
- **src/catalog/** - Catalog merge and metadata
- **src/shell/** - Pure UI logic
- **src/hooks/** - `useIdleFade`, `useKeyboardShortcuts`, `useMediaQuery`, `usePerfMode`, `useFrameLoop`, `useVoices`, `usePulseTarget`, `useChannelColors`
- **src/styles/shell.css** - Stage shell styles
- **src/styles/stage.css** - Visualizer and Interface panel styles
- **src/config/stageSettings.ts** - Every Visualizer and Interface panel setting and default (`VISUALIZER_DEFAULTS` and `INTERFACE_DEFAULTS`, written by each panel's reset); visualizer styles (Spectrum, colored by a loudness gradient; Scopes, in channel colors); scope layouts, trace colorings and presets (the default is Raw values on the Rings layout); `scopeSettingsOf` guards stored scope values
- **src/config/spectrumGradients.ts** - The 23 loudness gradients for the spectrum
- **src/visuals/ScopeRenderer.ts** - The Scopes style: stacked, overlaid, ring or phase-portrait traces drawn in glow, line and core passes, with trails and a CSS-blurred bloom copy; geometry and effect math in scopeMath.ts
- **src/styles/mixer.css** - Mixer panel styles (channel colors come from `--ch-N` with an accent fallback)
- **src/analysis/** - Headless track analysis for `scripts/analyze-tracks.ts`: TapRender (ChipRenderer + TapRing one 60 fps frame at a time), analyzeTrack (per-voice level profile, schema LEVEL_PROFILE_VERSION), renderSpectrumSheet (the waterfall drawn by the real painter), encodePng
- **src/audio/** - Audio engine (TypeScript)
  - engine/createAudioEngine.ts - Picks AudioWorklet, ScriptProcessor or stub; `?engine=worklet|script|stub` and `?taps=pooled|shared` override it
  - engine/ChipEngine.ts - The `AudioEngine` implementation (load, pause, seek, tempo, mute/solo, taps)
  - render/ChipRenderer.ts - GME multi-channel rendering and mixing, shared by every engine kind
  - worklet/chipProcessor.ts - AudioWorklet entry point
  - taps/ - Per-voice analysis taps (pooled transfer buffers, or a SharedArrayBuffer ring when crossOriginIsolated)
  - data/ - The visual data contract (contract.ts), TapAudioDataSource, FrameLoop, PulseChannel, spectra
  - export/ - Track downloads: exportPlan (lengths, sizes, mix summary, file names), renderExport (a fresh ChipRenderer into an Encoder for an exact wall-clock length, end fade in the last 4 s at any speed), encoders (WAV, MP3 via @breezystack/lamejs, ID3), exportWorker and exportTrack (renders in a module Web Worker; only the worker imports encoders.ts, so LAME stays out of the main bundle)
- **src/players/** - Player.ts (state machine base class) and EnginePlayer.ts (drives the AudioEngine)
- **src/Sequencer.ts** - Playlist management, shuffle/repeat modes
- **src/visuals/** - SpectrogramRenderer (stage analyzer and waterfall), channelColors (channel color store and --ch-N variables), sparks physics, spectrumPainters (the gradient painter)
- **src/config/channelPalettes.ts** - Channel palettes: one color per voice, Metallic Wing by default
- **src/contexts/AudioDataContext.tsx** - AudioDataSource, FrameLoop and PulseChannel for React
- **src/chip-core.js** - JavaScript interface to Emscripten-compiled WebAssembly module (auto-generated)

### Emscripten Build System

The C/C++ audio engines are compiled to WebAssembly:

- **scripts/build-chip-core.js** - Main build script that links all static libraries
- **public/chip-core.wasm** - Output WebAssembly module (committed to repo)
- **src/chip-core.js** - Generated JavaScript interface (committed to repo)

Primary dependency:

- **game-music-emu** - Not stored in this repo. The Dockerfile clones [mmontag/game-music-emu](https://github.com/mmontag/game-music-emu) at a pinned commit (`GME_COMMIT`), which provides the NSF/NSFE player core

Legacy dependencies (being removed):

- libxmp, fluidlite, libvgm, psflib, lazyusf2, libADLMIDI, mdxmini, farbrausch-v2m

The build process uses Docker with Emscripten SDK 3.1.39. Run `bun run build-chip-core:docker` to build the WebAssembly module.

### Stub Mode (Development Without WebAssembly)

The application includes a **stub mode** that allows UI development without chip-core:

- **src/chip-core-stub.js** - Mock implementation of the game-music-emu API
- **src/stub-data/mock-directories.ts** - Mock catalog data for development
- **Automatic fallback** - If chip-core.wasm fails to load, the engine runs the stub on a silent ScriptProcessor; it produces fake per-voice waveforms so the visualizer moves. `?engine=stub` forces it.
- **Use cases**: UI/UX work, remote development, testing without audio dependencies
- See `.claude/stub-mode.md` for detailed documentation

To enable stub mode, simply remove or rename `public/chip-core.wasm`. The app will detect the missing WASM and use mock implementations. All UI features work normally, but no actual audio is played.

### Configuration

- **src/config/index.ts** - API endpoints, catalog paths, supported formats
  - Local dev: localhost:3000 (Vite dev server)
  - Production: Static files served from build/ directory via GitHub Pages
  - The Vite dev server includes special CORS headers (`Cross-Origin-Opener-Policy`, `Cross-Origin-Embedder-Policy`) required for WebAssembly SharedArrayBuffer support

### Music Catalog

The catalog system indexes music files for browsing and playback:

- **scripts/build-catalog.js** - Scans public/music/ and generates catalog indexes
- **public/catalog.json** - Flat list of all music file paths (for playlist generation)
- **public/directories.json** - Nested directory structure with metadata (size, type, index)
- **public/music/metadata.json** - Optional owner metadata: tagline, about, album titles, descriptions, art, track order, titles, blurbs. `build-catalog` warns about entries that reference missing files
- Music files live in **public/music/** organized by album/project folders (committed to repo)
- Only GME formats are indexed: NSF, NSFE, AY, GBS, SPC
- Run `bun run build-catalog` after adding/removing music files to regenerate indexes

### Routing

No router. The app reads `?play=<album>/<file>` (and optional `t=` in ms) on load, keeps `?play=` in sync with the current track, and maps legacy `/<Album>` paths to the Albums drawer. Share links add `speed`, `bass`, `stereo`, `mute`, `solo`, `vol`, `pan`, `verb` and `viz` (src/shell/shareLink.ts); they apply when the shared track plays and are then dropped from the address bar.

## Working with GitHub Issues

This project uses GitHub Issues for task tracking, integrated with the git worktree workflow.

### Issue Structure

**Labels:**

- **Category**: `category:bug`, `category:enhancement`, `category:maintainability`, `category:simplification`, `category:deployment`
- **Area**: `area:visualizer`, `area:player`, `area:browser`, `area:settings`, `area:build`
- **Status**: `status:planning` (not ready to work on), `status:ready` (ready to start), `status:active` (auto-managed by scripts when worktree created)

**Title Format**: Simple description (no prefix needed)

- Example: `Slider sparks can change color over lifespan through gradient`
- GitHub issue numbers (#70, #94, etc.) are the primary identifiers

### Workflow

**List issues:**

```bash
gh issue list                              # All open issues
gh issue list --label "area:visualizer"    # By area
gh issue list --label "category:bug"       # By category
gh issue list --state all                  # Include closed issues
```

**Create issue:**

```bash
/feature:record    # Interactive issue creation with AI-powered label detection and slug generation
```

The `/feature:record` command uses AI to:

- Detect appropriate category (bug, enhancement, maintainability, etc.)
- Predict relevant area tags (visualizer, player, browser, etc.)
- Generate a URL-friendly slug for worktree/branch naming
- Store the slug in the GitHub issue body under "## Worktree Slug"

**Worktree workflow:**

Note: The feature scripts use colons in their filenames (`feature:init.sh`, `feature:finish.sh`) which is intentional for the worktree workflow naming convention.

```bash
# Initialize worktree from issue
./scripts/feature:init.sh 77           # Start work on specific issue #77
./scripts/feature:init.sh              # Interactive - shows available issues

# Work on feature (edit files, commit, push, create PR, merge)

# Clean up after merge
./scripts/feature:finish.sh 77         # Close issue and clean up worktree
./scripts/feature:finish.sh            # Auto-detect from current directory or show list

# Abandon work (keep issue open, remove worktree)
./scripts/feature:finish.sh 77 --abandon
```

**Recommended git aliases:**

Add these to your `.git/config` file under an `[alias]` section:

```ini
[alias]
	start = !./scripts/feature:init.sh
	finish = !./scripts/feature:finish.sh
	abandon = !./scripts/feature:finish.sh "$@" --abandon
```

Then use them:

```bash
git start          # Interactive or auto-detect
git start 73       # Start specific issue

git finish         # Auto-detect or interactive
git finish 73      # Finish specific issue

git abandon        # Auto-detect or interactive
git abandon 73     # Abandon specific issue
```

Note: Setting these via command line may cause shell escaping issues with the `!` character. Editing `.git/config` directly is more reliable.

**List worktrees:**

```bash
/feature:list              # List active worktrees with GitHub issue info
git worktree list          # List all worktrees (built-in git command)
```

### Best Practices

1. **Always use feature scripts** - They automatically manage issue labels and worktree state
2. **Create issues with /feature:record** - Ensures proper labeling and slug generation
3. **Add comments to issues** - Document decisions, research findings, blockers using `gh issue comment`
4. **Link related issues** - Use #77 syntax in issue descriptions to reference other issues
5. **Update issue body** - Add implementation notes as you discover them using `gh issue edit`
6. **Check for duplicates** - Search existing issues before creating new ones using `gh issue list --search`
7. **Merge before finishing** - Use `./scripts/feature:finish.sh` after your PR is merged. Use `--abandon` flag if you want to clean up without closing the issue

### GitHub Issues Skill

The `.claude/skills/github-issues/` skill provides guidance for all GitHub Issues operations. It's automatically invoked when working with issues and includes:

- `SKILL.md` - Core operations and label system
- `WORKFLOWS.md` - Detailed workflow patterns
- `CLI-REFERENCE.md` - gh command reference and examples

## Working with TODO.md (DEPRECATED)

**TODO.md has been migrated to GitHub Issues as of 2026-01-02.**

See "Working with GitHub Issues" section above for current workflow.

**Why GitHub Issues?**

- Better collaboration (comments, mentions, reactions)
- Integrated with PRs and commits
- Rich formatting and media support
- API access for automation
- Historical tracking and search
- Project boards for visualization
- No git conflicts when multiple agents/worktrees add tasks

**Migration:** All TODO items converted to GitHub issues (issues #70-94). The feature workflow commands (`/feature:record`, `/feature:init`, `/feature:finish`, `/feature:list`) work exactly the same from a user perspective but now use GitHub Issues under the hood.

## Working with tmp directory

- Occasionally I will place files in `.claude/tmp` to provide context for our conversation.
- If I mention an image or screenshot, and I do not attach one directly to the prompt and you do not know what I'm talking about, check `./claude/tmp/screenshots` first.

## Development Workflow

1. **Modifying JavaScript/React/TypeScript code**:
   - Run `bun start` for hot-reloading dev server
   - TypeScript files compile automatically via Vite
   - Run `bun test` to verify unit tests still pass

2. **Adding music files**:
   - Add NSF files to `public/music/AlbumName/`
   - Run `bun run build-catalog` to regenerate indexes
   - Refresh browser to see new files in catalog

3. **Modifying C/C++ audio engines** (rare):
   - To change the emulator, update `GME_REPO` / `GME_COMMIT` in the Dockerfile
   - Run `bun run build-chip-core:docker` to rebuild WebAssembly module
   - Restart `bun start` to load new chip-core.wasm

4. **Writing tests**:
   - Create test files in `src/__tests__/` with `.test.ts` or `.test.tsx` extension
   - Use Vitest and React Testing Library
   - Run `bun test` for watch mode (recommended during development)
   - Run `bun run test:run` for single test run
   - Run `bun run test:ui` for interactive test UI

## Design & Styling Guidelines

### Color Palette

The project uses a custom "Metallic Wing Green" color palette defined in `src/index.css` (lines 14-34). **Always use CSS variables from this palette for all UI elements.**

#### Available Color Variables:

**Accent Colors:**

- `--accent` (#9bfe38) - Light green, main accent (playing songs, hover feedback, title)
- `--accent-dark` (#66cb01) - Dark green, darker accent for active/pressed states

**Functional Colors:**

- `--clickable` (#c3c3c3) - Light gray for interactive elements
- `--active` (var(--accent-dark)) - Active/pressed states
- `--button` (#202020) - Button backgrounds
- `--selected` (var(--accent)) - Selected items
- `--focus` (#202020) - Focus indication
- `--background` (#101010) - Main background
- `--shadow` (#000000) - Shadows

**Grayscale Neutrals:**

- `--neutral0` (#101010) - Black
- `--neutral1` (#202020) - Dark gray
- `--neutral2` (#7f7f7f) - Medium gray (body text)
- `--neutral3` (#c3c3c3) - Light gray (emphasized text)
- `--neutral4` (#fefefe) - Metallic Wing White (headings, high contrast)

**Channel colors** (one per chip voice, set from the active channel palette):

- `--ch-0` through `--ch-7` - `--ch-N` is the color of voice index N (`VoiceInfo.index`) in the visualizer, Mixer and any other per-channel display
- Palettes live in `src/config/channelPalettes.ts` (`channelPaletteById`, persisted as `settings.channelPalette`); the `:root` defaults in `src/index.css` are the Metallic Wing palette
- Canvas and JS code read them with `useChannelColors()` (`src/hooks/useChannelColors.ts`) or `channelColors.get()` / `subscribe()` (`src/visuals/channelColors.ts`), never by polling `getComputedStyle`
- A channel's color never changes with mute or solo; dim using `VoiceInfo.audible`

#### Important Rules:

1. **Always use CSS variables first** - Use `var(--neutral4)` instead of hardcoded colors like `#fefefe` or `rgba(255, 255, 255, 1)`
2. **Never use pure white** - Use `var(--neutral4)` instead of `#ffffff` or `rgb(255, 255, 255)`
3. **If unclear which color to use** - Stop and use the `AskUserQuestion` tool to ask which palette variable should be used
4. **If user requests a color not in the palette** - Stop and use the `AskUserQuestion` tool to confirm whether to:
   - Add a new variable to the palette
   - Use the requested color directly (for special cases like gradients)
   - Map to an existing palette color
5. **Per-channel colors come from `--ch-N`** (or `useChannelColors()` in canvas code). Never hardcode a channel's hex value in a component. A new channel palette must pass `src/__tests__/channelPalettes.test.ts`.

#### Examples:

✅ **Good:**

```css
border: 1px solid var(--neutral4);
color: var(--accent);
background: var(--background);
```

❌ **Bad:**

```css
border: 1px solid #fefefe;
color: #9bfe38;
background: rgb(16, 16, 16);
```

## Building chip-core WebAssembly Module

The chip-core module (game-music-emu compiled to WebAssembly) is required for audio playback. The project uses Docker for building chip-core, eliminating the need for local Emscripten setup:

```bash
# First time: Build the Docker image (~10 minutes)
docker compose build chip-core

# Build chip-core (outputs to src/ and public/)
bun run build-chip-core:docker

# Continue with normal development
bun start
```

The Docker container builds chip-core and copies the artifacts to your local machine. You continue using your local tools for everything else.

## Important Notes

- **Compiled Artifacts**: `chip-core.js` and `chip-core.wasm` are committed to the repo for convenience. Most contributors won't need to rebuild them.
- **TypeScript Migration**: The codebase is ~85% TypeScript. Most React components and utilities are migrated. The visualizer is TypeScript too (src/visuals/).
- **Music Files**: All music is stored in `public/music/` and committed to the repo. To add new tracks:
  1. Add NSF files to `public/music/AlbumName/`
  2. Run `bun run build-catalog` to regenerate catalog indexes
  3. Commit both music files and updated catalog JSON files
- **Sample Rate**: Limited to 48kHz max (MAX_SAMPLE_RATE) due to player compatibility.
- **Testing**: Vitest configured for TypeScript unit tests. Run `bun test` for watch mode or `bun run test:run` for single run. Test files go in `src/__tests__/`.
- **Deployment**: Configured for GitHub Pages static hosting. Use `bun run deploy` for full build and deploy.

## Project Status

See GitHub Issues for the complete task list and active work items: `gh issue list` or https://github.com/jeffdt/homskillet-discography/issues

**Phase 1 (Stripping Down)**: Mostly complete

- ✅ Removed Firebase authentication, favorites, login UI
- ✅ Removed tabbed navigation (Search, Local file uploads)
- ✅ Removed file drop functionality
- ✅ TypeScript migration (~85% complete)
- 🚧 Simplify to game-music-emu only (remove libxmp, FluidLite, non-GME formats)
- 🚧 Update branding and styling

**Phase 2 (Custom Features)**: In progress

- See GitHub Issues with `category:enhancement` and `category:simplification` labels

**Phase 3 (Deployment)**: Configured but not deployed yet

- GitHub Pages deployment scripts ready (`bun run deploy`)

## Target Format Support

**Primary focus:** NSF and NSFE (NES Sound Format) - the formats used for Homskillet's music

**Potentially supported via GME:** AY, GBS, SPC (if desired for future expansion)

**Being removed:** All non-GME formats (IT, MOD, S3M, XM, MID, MIDI, VGM, VGZ, V2M, MDX, MINIUSF)
