---
name: design-taste-frontend
description: Art direction for public websites with tasteskill 2.5.1 and for dashboards, admin, settings and other app screens with the retained v2 app workflow. Use for scoped design, implementation and visual review in the project's existing stack.
---

# Taste — scoped entry

First read the shared [UI task policy](../devflow/references/ui-task-policy.md). Use the same policy for direct invocation and router use; it scopes all longer Taste references and house-style defaults.

## Small fix or existing component

Follow the policy's focused route: inspect the affected component and state, preserve accepted brand/stack, implement the requested correction, and verify the affected interaction, keyboard focus/accessibility and relevant viewport. Do not read the full app/site chapters, draw a new direction, generate images or restyle unrelated components for this route. Read a specific reference section only if needed to solve the actual defect. A purple sidebar or floating label is not itself a reason to replace approved design. Style lint is advisory where it conflicts with accepted aesthetics; actual behavior and accessibility checks remain required.

## New screen in an existing system

Reuse the accepted direction and components. Load relevant sections of [app-screen guidance](references/app-screens.md) for working interfaces or [website guidance](site/GUIDE.md) for public pages.

## New direction or authorized redesign

For a public website, read the [2.5.1 website workflow](site/GUIDE.md). In that guide, resolve `<skill>` to the bundled `site/` directory. Run its tools from the project directory. Use the finish gate explicitly when a browser review is in scope.

For dashboards, admin, tables, inboxes or settings, use [app screens](references/app-screens.md) and the root `scripts/draw.mjs --app`. Use `--keep palette,type` for an existing identity. The [v2 workflow](references/full-workflow.md) and its original paths remain available to projects continuing a v2 direction.

## Review and tools

For audit-only requests, report findings without editing. Inspect actual rendered output when possible; missing browser/native capabilities stay pending. A lint result is not proof of interaction, accessibility, visual quality or owner acceptance.

Resolve `<skill>` to this directory. Run helpers from the project working directory and store outputs in private project artifacts. Node 22+ is required for the complete toolset; browser inspection also needs an available Chrome/Edge/Chromium environment. Load script-specific usage only when using that helper. No full inspector or image workflow is mandatory for a focused fix; use the project's appropriate targeted checks.
