# AGENTS.md

## Cursor Cloud specific instructions

### Current repository state (read first)

As of this writing, this repository is **documentation-only**. The `main` branch
contains just `README.md` and `LICENSE`. There is **no application source code,
no dependency manifest, and no build/lint/test/run tooling** committed yet:

- No `pubspec.yaml` / Dart / Flutter project
- No `package.json`, `requirements.txt`, `go.mod`, `Cargo.toml`, etc.
- No `Dockerfile`, `docker-compose`, `Makefile`, or setup scripts
- No `.env` / `.env.example` or CI config

The `README.md` describes a *planned* product ("BrainWise", a Google Cloud Rapid
Agent Hackathon project) with an intended stack of **FlutterFlow + custom Dart**
(frontend), **Google Cloud Run** (middleware), **Google Cloud Agent Builder +
Gemini** (orchestration/LLM), and **MongoDB Atlas** (database/vector store) via
the **Model Context Protocol (MCP)**. None of this is implemented in the repo yet.

The remote branch `cursor/separate-mascot-assets-7efa` contains only static SVG
mascot assets (no runnable code either).

### What this means for setup / running

- There is nothing to install, build, lint, test, or run today. Any "environment
  setup" is a no-op until real project code lands.
- The update script is intentionally a no-op for now. **When application code is
  added**, update it to install that project's dependencies (for example a
  Flutter project would use `flutter pub get`; a Node project would use the
  package manager matching its lockfile).
- Do **not** install the documented stack (Flutter SDK, gcloud, MongoDB, etc.)
  speculatively — install tooling only once the corresponding project files
  (e.g. `pubspec.yaml`) actually exist in the repo.
