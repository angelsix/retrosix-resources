# RetroSix Resources

Open-source hardware resources: RePCB designs, KiCad and Altium Designer projects, KiCad symbol libraries, board scans, GBDK tutorial examples, and the PC Engine GT PCB viewer. MIT License.

## Top-level folders

- **GBA Cartridge RePCB (AGB-E05-01)/** — Game Boy Advance cartridge RePCB (KiCad project, manufacturing release files, resources)
- **Game Boy/** — `GB RePCB` (KiCad project)
- **Game Boy Advance/** — Board scans and `GBA CleanLight` (Altium Designer project and release files)
- **Game Boy Advance SP/** — Board scans
- **Game Boy Color/** — Board scans
- **Game Development/** — Game Boy `GBDK` C tutorial examples (`GB/Examples/`) and bundled `gbdk-mac` / tile assets (`GB/Resources/`)
- **Game Gear/** — Board scans
- **KiCad/** — Custom symbol library (`RetroSix Library.kicad_sym`)
- **PC Engine GT/** — `PCE PCB Viewer` (Node.js/Express interactive PCB viewer, port 8080)
- **SNES/** — Board scans and `SNES PicoCIC` (Altium Designer hardware project and PIC firmware)
- **Scripts/** — Repository maintenance scripts (`clean-build-artifacts.sh`, `common.sh`)

## Build, test and deployment

- **PCE PCB Viewer:** `cd "PC Engine GT/PCE PCB Viewer" && (test -d node_modules || npm ci) && node server.js` → `http://127.0.0.1:8080`
- **PCE PCB Viewer tests:** `cd "PC Engine GT/PCE PCB Viewer" && (test -d node_modules || npm ci) && npm test` (Node's built-in `node:test`, no extra test dependencies)
- **PCE PCB Viewer deployment:** `PC Engine GT/PCE PCB Viewer/Deployment/deploy.manifest.json` — defines a `production` profile and a `demo-live` profile (a stamped, test-mode demo copy that `sitehost demo` stands up on a test machine; see `PC Engine GT/PCE PCB Viewer/Deployment/Demo/README.md`)
- **KiCad library:** Import `KiCad/RetroSix Library.kicad_sym` via KiCad Preferences → Manage Symbol Libraries

## Agent documentation

- `AgentDocumentation/Glossary.md` — Repository ubiquitous language
- `AgentDocumentation/Decisions/` — Architecture and repository policy decisions
- `AgentDocumentation/DemoRun.md` — Verified live runbook for starting, capturing, and stopping the PCE PCB Viewer
- `AgentDocumentation/GuardChecks.json` — Guard checks, house rules, and push gate configuration
