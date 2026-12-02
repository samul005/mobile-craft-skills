# mobile-craft-skills

A focused collection of **AI coding-agent skills** for building mobile-first, human-crafted web interfaces — without guesswork, generic AI templates, broken phone layouts, or missing states.

Works with **Antigravity**, **Claude Code**, **Cursor**, **Codex**, and any agent supporting the open `skills/<name>/SKILL.md` standard.

---

## Why This Pack Exists

Most AI-generated web UIs fail on real phones:
- They assume unclear requirements instead of asking first.
- They skip loading, empty, error, and offline states.
- They pack too many options onto small screens, pushing the primary action below the fold.
- They look generic ("AI slop") and break at 360px–390px widths.

**`mobile-craft-skills`** chains four complementary skills together into one disciplined workflow:

```mermaid
flowchart LR
    A["1. clarify-first\n(Hard Gate: Ask before guessing)"] --> B["2. frontend-mobile-lld\n(Screen & Component Specs + State Matrix)"]
    A --> C["3. compact-single-screen\n(P0-P3 Triage + Single-Viewport Budget)"]
    B --> D["4. human-mobile-ui\n(Tokens + Primitives + Anti-AI Polish + Browser Check)"]
    C --> D
```

---

## Included Skills

| Skill | Purpose | When It Triggers | Key Output |
|---|---|---|---|
| [`clarify-first`](./skills/clarify-first/SKILL.md) | Enforces a strict ask-before-acting gate | Any ambiguous scope, stack, copy, or design choice | Numbered questions + Confirmed Brief + Decisions log |
| [`frontend-mobile-lld`](./skills/frontend-mobile-lld/SKILL.md) | Low-level UI design & state engineering | Specs, handoffs, forms, complex screens, missing states | Screen/component specs, 11-state matrix, acceptance tests |
| [`compact-single-screen`](./skills/compact-single-screen/SKILL.md) | Single-viewport tool & utility layout | Converters, calculators, generators, "fit on one screen" | P0–P3 triage, 360×640 budget, progressive disclosure |
| [`human-mobile-ui`](./skills/human-mobile-ui/SKILL.md) | Mobile-first tokens & anti-AI polish | Building, restyling, or reviewing any web UI | `tokens.css`, reusable primitives, browser-verified UI |

---

## Installation

### Option 1: Using `skills` CLI (`npx skills`)
Once pushed to GitHub, `npx skills` automatically discovers all 4 skills in `skills/`. Use `-a` / `--agent` to target a specific tool, `-g` for global install, or `--skill` to pick individual skills:

```bash
# Interactive (auto-detects your installed agents)
npx skills add samul005/mobile-craft-skills

# Install for a specific agent
npx skills add samul005/mobile-craft-skills -a antigravity -g
npx skills add samul005/mobile-craft-skills -a codex -g
npx skills add samul005/mobile-craft-skills -a claude-code -g
npx skills add samul005/mobile-craft-skills -a cursor -g

# Install all 4 skills for all detected agents without prompts
npx skills add samul005/mobile-craft-skills --all

# Install only specific skills
npx skills add samul005/mobile-craft-skills --skill clarify-first human-mobile-ui
```

### Option 2: Antigravity
Copy the `skills/` folders into your global or project skills directory:

- **Global (all workspaces):** `~/.gemini/config/skills/`
- **Project-local:** `<your-project>/.gemini/skills/`

```powershell
# PowerShell example (global Antigravity skills)
Copy-Item -Recurse .\skills\* "$env:USERPROFILE\.gemini\config\skills\"
```

### Option 3: Manual (Any Agent)
Copy `skills/*` into your agent's skills directory (e.g., `~/.claude/skills/` or `.agents/skills/`).

---

## Example Prompts

- **Start without guessing (`clarify-first`):**
  > "Build a mobile-first invoice generator for freelancers. Ask me anything unclear before planning."
- **Single-screen tool (`compact-single-screen` + `human-mobile-ui`):**
  > "Design an image compressor web tool that fits on a 360×640 phone screen with no scrolling."
- **Full low-level spec (`frontend-mobile-lld`):**
  > "Write an LLD screen spec and full state matrix for our mobile checkout flow before we code it."

---

## Standards & References

All numeric rules in these skills (44–48px touch targets, 16px input font size, `svh`/`dvh` viewport units, Core Web Vitals, WCAG 2.2 AA/AAA reflow and gesture alternatives) are grounded in WCAG 2.2, Apple HIG, Material Design, MDN, and Nielsen Norman Group guidelines.

---

## Contributing & License

Contributions are welcome! See [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines.
Licensed under the [MIT License](./LICENSE).
