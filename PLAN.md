# Denke — Voice Transcription Daemon

A local Linux daemon that captures microphone audio on hotkey press and sends it to a configurable transcription backend.

---

## Architecture Overview

```
┌─────────────┐    ┌──────────────┐    ┌────────────────────┐
│  Hotkey      │───▶│  Audio       │───▶│  Transcription     │
│  Listener    │    │  Capture     │    │  Backend (plugin)   │
│  (uiohook)   │    │  (pw-record) │    │  e.g. OpenAI, etc. │
└─────────────┘    └──────────────┘    └────────────────────┘
       ▲                                        │
       │            ┌──────────────┐            │
       └────────────│  Config      │◀───────────┘
                    │  (TOML+Zod)  │     (reads API keys)
                    └──────────────┘
```

**Runtime:** Bun
**Config format:** TOML (parsed with `smol-toml`, validated with `zod`)
**Audio capture:** `pw-record` / `parecord` / `arecord` via `Bun.spawn()`
**Hotkey listener:** `uiohook-napi`
**Output:** Transcribed text copied to clipboard and/or printed to stdout

---

## Dependencies

```
bun add smol-toml zod uiohook-napi
```

No transcription SDKs — use raw `fetch` + `FormData` for all backends. This keeps things light and avoids SDK compatibility issues with Bun.

---

## File Structure

```
denke/
├── CLAUDE.md
├── PLAN.md
├── package.json
├── tsconfig.json
├── config.example.toml        # Example config, committed
├── src/
│   ├── index.ts               # Entry point — daemon lifecycle
│   ├── config.ts              # TOML loading + Zod schema
│   ├── hotkey.ts              # uiohook setup, press-to-talk state
│   ├── audio.ts               # Mic capture via pw-record/parecord/arecord
│   ├── wav.ts                 # WAV header writer (PCM → WAV buffer)
│   ├── clipboard.ts           # Copy text to clipboard (xclip/wl-copy)
│   └── backends/
│       ├── types.ts           # TranscriptionBackend interface + Zod schemas
│       ├── openai.ts          # OpenAI Whisper backend
│       ├── deepgram.ts        # Deepgram backend
│       └── assemblyai.ts      # AssemblyAI backend
└── tests/
    ├── config.test.ts
    ├── wav.test.ts
    └── backends.test.ts
```

---

## Phase 1: Config System

**Goal:** Load and validate a TOML config file with Zod.

### Steps

1. **Define the Zod schema** in `src/config.ts`:
   - `hotkey` — string like `"Alt+Space"` (default: `"Alt+Space"`)
   - `audio.recorder` — `"auto" | "pw-record" | "parecord" | "arecord"` (default: `"auto"`)
   - `audio.sample_rate` — number (default: `16000`)
   - `transcription.backend` — `"openai" | "deepgram" | "assemblyai"` (required)
   - `transcription.language` — string (default: `"en"`)
   - `output.clipboard` — boolean (default: `true`)
   - `output.stdout` — boolean (default: `true`)
   - `[openai]` section — `api_key: string`
   - `[deepgram]` section — `api_key: string`
   - `[assemblyai]` section — `api_key: string`

2. **Config file resolution:** Look for config at `~/.config/denke/config.toml`. If it doesn't exist, create `~/.config/denke/` and copy `config.example.toml` there with a log message.

3. **Write `config.example.toml`** with all options documented.

4. **Write tests** in `tests/config.test.ts`:
   - Parses valid TOML and returns typed config
   - Rejects missing required fields (e.g. no backend specified)
   - Applies defaults correctly

### Checkpoint
- `bun test tests/config.test.ts` passes
- Can parse the example config without errors

---

## Phase 2: Audio Capture

**Goal:** Record microphone audio as raw PCM via a subprocess, return a buffer.

### Steps

1. **Detect available recorder** in `src/audio.ts`:
   - Use `Bun.$\`which pw-record\`` (etc.) to find the best available tool.
   - Respect the `audio.recorder` config override.

2. **Implement `startRecording()` / `stopRecording()`**:
   - `startRecording()` — spawns the recorder process writing raw PCM (s16le, 16kHz, mono) to stdout. Returns a handle.
   - `stopRecording(handle)` — sends SIGTERM, collects all buffered PCM chunks, returns `Uint8Array`.

3. **Implement WAV encoding** in `src/wav.ts`:
   - Pure function: `pcmToWav(pcm: Uint8Array, sampleRate: number, channels: number, bitDepth: number): Uint8Array`
   - Writes a standard 44-byte WAV header + PCM data. All transcription APIs accept WAV.

4. **Write tests** in `tests/wav.test.ts`:
   - WAV header has correct magic bytes (`RIFF`, `WAVE`)
   - File size fields are correct
   - Round-trip: known PCM input → WAV → verify header fields

### Checkpoint
- `bun test tests/wav.test.ts` passes
- Manual test: run a quick recording, write WAV to `/tmp/test.wav`, play it back with `pw-play` or `aplay`

---

## Phase 3: Transcription Backends

**Goal:** Modular backend system where each backend implements a common interface.

### Steps

1. **Define the interface** in `src/backends/types.ts`:
   ```ts
   export interface TranscriptionBackend {
     name: string;
     transcribe(audio: Uint8Array, language: string): Promise<string>;
   }

   // Zod schema for backend-specific config sections
   export type BackendFactory = (config: Record<string, unknown>) => TranscriptionBackend;
   ```

2. **Implement OpenAI backend** (`src/backends/openai.ts`):
   - POST to `https://api.openai.com/v1/audio/transcriptions`
   - Model: `whisper-1`
   - Auth: `Authorization: Bearer <api_key>`
   - Body: `FormData` with `file` (WAV) and `model`

3. **Implement Deepgram backend** (`src/backends/deepgram.ts`):
   - POST to `https://api.deepgram.com/v1/listen?model=nova-2&language=<lang>`
   - Auth: `Token <api_key>` header
   - Body: raw WAV bytes with `Content-Type: audio/wav`

4. **Implement AssemblyAI backend** (`src/backends/assemblyai.ts`):
   - Upload audio → POST to `https://api.assemblyai.com/v2/upload`
   - Create transcript → POST to `https://api.assemblyai.com/v2/transcript`
   - Poll until complete → GET `https://api.assemblyai.com/v2/transcript/<id>`
   - Auth: `authorization: <api_key>` header

5. **Backend registry** — simple map in `src/backends/types.ts`:
   ```ts
   const backends = { openai, deepgram, assemblyai };
   export function getBackend(name: string, config: Config): TranscriptionBackend;
   ```

6. **Auth flow** — each backend's factory validates that `api_key` exists in the config. If missing, print a clear error: `"Missing [openai].api_key in ~/.config/denke/config.toml"` and exit.

7. **Write tests** in `tests/backends.test.ts`:
   - Factory throws if api_key is missing
   - Factory returns a valid backend object when api_key is present
   - (No live API calls in tests — just construction/validation)

### Checkpoint
- `bun test tests/backends.test.ts` passes
- Each backend can be instantiated with a mock config

---

## Phase 4: Hotkey Listener

**Goal:** Listen for a global hotkey, toggle recording on/off.

### Steps

1. **Implement `src/hotkey.ts`**:
   - Parse the config hotkey string (e.g. `"Alt+Space"`) into modifier flags + keycode
   - Use `uiohook-napi` to register a global keydown/keyup listener
   - Expose an event emitter or callback pattern:
     - `onHotkeyDown` — start recording
     - `onHotkeyUp` — stop recording, trigger transcription
   - This gives "push-to-talk" behavior (hold to record, release to transcribe)

2. **Key mapping** — map common key names to `UiohookKey` codes. Support at minimum:
   - Modifiers: `Ctrl`, `Alt`, `Shift`, `Meta`/`Super`
   - Common keys: `Space`, `A-Z`, `F1-F12`

3. **Manual test:** Run the hotkey listener in isolation, print "down"/"up" on hotkey events.

### Checkpoint
- Hotkey listener starts without errors
- Pressing the configured hotkey prints events to console

---

## Phase 5: Clipboard Output

**Goal:** Copy transcribed text to the system clipboard.

### Steps

1. **Implement `src/clipboard.ts`**:
   - Detect Wayland vs X11 (`$WAYLAND_DISPLAY` vs `$DISPLAY`)
   - Wayland: pipe text to `wl-copy` via `Bun.spawn()`
   - X11: pipe text to `xclip -selection clipboard` via `Bun.spawn()`

2. **Fallback:** If neither tool is found, log a warning and skip clipboard (stdout still works).

### Checkpoint
- Calling `copyToClipboard("test")` puts "test" in the system clipboard

---

## Phase 6: Daemon Entry Point & Integration

**Goal:** Wire everything together in `src/index.ts`.

### Steps

1. **Startup sequence:**
   ```
   1. Load config from ~/.config/denke/config.toml
   2. Validate config with Zod
   3. Detect audio recorder
   4. Initialize transcription backend
   5. Start hotkey listener
   6. Log: "denke running — press <hotkey> to record"
   ```

2. **Recording flow:**
   ```
   1. Hotkey pressed → startRecording()
   2. Log: "Recording..."
   3. Hotkey released → stopRecording() → PCM buffer
   4. Convert PCM → WAV
   5. Send WAV to transcription backend
   6. Log: "Transcribing..."
   7. Receive text
   8. If output.clipboard: copy to clipboard
   9. If output.stdout: print text
   10. Log: "Done — <text>"
   ```

3. **Graceful shutdown:**
   - Handle SIGINT/SIGTERM
   - Stop uiohook listener
   - Kill any active recorder subprocess

4. **CLI entry:**
   - `bun run src/index.ts` — start the daemon
   - Add a `"start"` script to `package.json`

### Checkpoint
- Full end-to-end: press hotkey → speak → release → text appears in clipboard and stdout
- Clean shutdown on Ctrl+C

---

## Phase 7: Polish

1. **Add `--setup` flag** — interactive first-run that asks which backend to use and prompts for the API key, writes `config.toml`.
2. **Error handling** — clear messages for: no mic found, API errors (401, 429, 500), network failures.
3. **Logging** — prefix all log lines with timestamp. Add a `log_level` config option (`debug | info | error`).
4. **README.md** — usage instructions, config reference, supported backends.

---

## Summary of Checkpoints

| Phase | Test Command | What to Verify |
|-------|-------------|----------------|
| 1 | `bun test tests/config.test.ts` | Config loads, validates, defaults work |
| 2 | `bun test tests/wav.test.ts` | WAV encoding correct, manual playback works |
| 3 | `bun test tests/backends.test.ts` | Backends construct, validate keys |
| 4 | Manual | Hotkey events fire |
| 5 | Manual | Text lands in clipboard |
| 6 | Manual end-to-end | Full flow works |
| 7 | — | Polish items done |
