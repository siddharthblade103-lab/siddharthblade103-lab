---
name: frontend-design
description: Build polished, accessible web interfaces. Use when creating or restyling pages, components, dashboards, or landing pages with React, Vite, or Tailwind CSS.
---

# Frontend design

- Start from the user's task: one clear primary action per view, readable hierarchy, generous spacing.
- Use a consistent system: type scale, spacing scale, color tokens, and component states (hover, focus, disabled, loading, empty, error).
- Accessibility first: semantic HTML, visible focus, labels for every control, sufficient contrast, keyboard navigation, `prefers-reduced-motion`.
- Responsive by default: test narrow mobile and wide desktop; avoid fixed heights that clip text.
- Performance: ship small bundles, lazy-load heavy media, avoid layout shift, prefer CSS over JS for animation.
- Verify visually with screenshots at multiple widths before calling UI work done.
