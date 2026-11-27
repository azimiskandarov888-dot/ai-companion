# CLAUDE.md

## What this project is
**«Боб»** — an iOS voice companion for lonely people of any age. The person talks; he answers out loud, in Russian, as a friend with his own life, history and character. Backend: Python + FastAPI (`backend/`). App: SwiftUI (`ios/`). The full picture, measured numbers and settled reasoning live in `docs/HANDOVER.md` — where it disagrees with other docs, it wins.

## Where everything lives
```
CLAUDE.md               this file: what the project is, the rules, the map
docs/progress.md        where we are: done, next, a dated log line per session
docs/decisions.md       what's settled, with the date and why
docs/known-issues.md    gotchas and their fixes
docs/HANDOVER.md        the full state of the project (source of truth)
docs/*.md               who Bob is, his soul, voice research, boundaries, audits
PLAN.md                 the family's original plan
backend/                Python + FastAPI server (app/, tests/, static/, run.sh)
ios/                    SwiftUI iPhone app (BobCompanion/, project.yml, DESIGN.md)
tools/                  helper scripts (voice, world build, asset cutting)
assets/                 art sources (raw/, cut/, manifest.json)
.claude/checklists/     what "right" means for backend, ios, world
```
