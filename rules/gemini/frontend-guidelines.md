---
trigger: glob
globs: "**/*.vue, **/*.tsx, **/*.jsx, **/*.html, **/*.css, **/*.scss"
---

# Frontend Development Guidelines

- **Reuse Existing Stack**: Inspect and reuse the project's UI framework, component library, shared components, and built-in capabilities (sorting, filtering, pagination, validation, dialogs, notifications) before building custom UI. Add no extra UI libraries; build a custom component only when existing ones cannot satisfy the requirement, and explain why before replacing an established solution.
- **Visual Consistency & Single Entry Point**: Match established theme, spacing, typography, and interaction patterns. Do not introduce competing visual styles, duplicate components, or redundant controls/entry points for the same action without a concrete requirement.
- **Clean User-Facing Copy**: Add UI text only when required or genuinely necessary to operate the feature, matching tone and information density. Keep technical rationale and debugging details in code comments or docs—never in the UI. Avoid unsolicited helper text, secondary labels, tooltips, or banners while preserving essential control labels, accessibility text, validation errors, operational constraints, and destructive-action warnings.
