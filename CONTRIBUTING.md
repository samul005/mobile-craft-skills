# Contributing to `mobile-craft-skills`

Thanks for helping improve these skills!

## Guidelines

1. **Keep `SKILL.md` focused and scannable.** Put detailed templates, checklists, and examples in `references/` or `assets/` inside the skill folder.
2. **Verify every hard number.** Any rule involving pixel sizes, timing, or accessibility (e.g., touch targets, reflow widths, contrast, Core Web Vitals) must cite an official source (WCAG 2.2, Apple HIG, Material Design, MDN, NN/g).
3. **Keep skills tool-agnostic.** Avoid tying instructions to a single IDE or proprietary CLI unless shown as one example among others.
4. **Validate before opening a PR:**
   - Ensure `SKILL.md` YAML frontmatter has `name` (matching the folder name) and `description`.
   - Ensure all relative links to `references/` and `assets/` exist.
   - Ensure no local machine paths or OS artifacts (`.DS_Store`, `Thumbs.db`) are included.
