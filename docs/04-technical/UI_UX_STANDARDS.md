# UI/UX and Visual Quality Standards

## Purpose

Build a deliberate, coherent product interface—not a generic generated dashboard. These standards apply to every screen, component, and interaction in TemuHari Media Cloud. Visual polish must support the actual media-management workflow rather than decorate it.

## Product-specific design direction

- Treat this as a focused internal media-management workspace for a small team, not a marketing website, analytics product, or generic SaaS admin template.
- Prioritize finding, previewing, uploading, organizing, and safely managing audio/video assets.
- Make the media library the visual center of the application. Give uploads, filters, metadata, collections, protection, Trash, and activity clear roles in the information hierarchy.
- Use a restrained visual system. Choose a clear typographic scale, spacing scale, neutral surfaces, and one purposeful accent color. Define tokens and reuse them; do not choose colors ad hoc per page.
- Prefer useful density over oversized empty cards. Media thumbnails, filenames, type, duration, size, tags, and relevant actions should be scannable without making the interface cramped.
- Use real product language and concise Indonesian user-facing copy unless the product owner chooses another language. Avoid generic filler copy and placeholder marketing statements.

## Anti-patterns to avoid

Do not:
- Apply the same dashboard template to every page regardless of its purpose.
- Add gradients, glow, glassmorphism, decorative blobs, excessive shadows, giant rounded cards, or accent-colored borders without a documented design reason.
- Put every piece of information inside a card. Use page structure, headings, separators, tables, lists, and whitespace where they communicate better.
- Use emoji as a substitute for interface icons. Use the project's icon library consistently and pair unfamiliar icons with labels or accessible names.
- Add decorative charts, fake metrics, arbitrary percentages, fake activity, or data that the backend does not provide.
- Use placeholder content, lorem ipsum, fake filenames, or fabricated user identities in production UI.
- Make every button visually primary. Establish one clear primary action per context and keep secondary/destructive actions visually distinct.
- Hide essential actions behind hover-only interactions. Hover may reveal secondary actions on pointer devices, but touch and keyboard users must have an equivalent path.
- Use arbitrary animation, parallax, bouncing, or long transitions. Motion must communicate state or support orientation.
- introduce custom controls when native semantic elements or existing shadcn/ui components meet the need.
- Use a new visual style on each screen or override component styles with one-off values without a reason.

## Layout and hierarchy

- Start each page with a clear title and, where useful, a short explanation or contextual action.
- Group controls by task: search, filters, sorting, view options, and bulk actions should have predictable placement.
- Keep primary workflows visible: upload should be easy to find; library search and filtering should not compete with unrelated settings.
- Use consistent alignment, content widths, spacing, and responsive breakpoints across related screens.
- Use tables for metadata-heavy administrative lists when comparison matters; use media cards/grid for visual browsing. Do not force every dataset into cards.
- Avoid excessive nesting. A dialog should be used for a focused task, not as a substitute for a full page or complex workflow.
- Preserve context after actions where practical: filters, search terms, selected collection, and scroll position should not reset unexpectedly.

## Media-library UX requirements

- Distinguish audio and video clearly using accessible type labels/icons and useful metadata; do not rely on color alone.
- Provide meaningful empty, loading, error, and populated states for the library, search, filters, collections, Trash, and upload queue.
- Empty states should explain why the area is empty and offer a relevant next action where permission allows it.
- Show upload progress and per-file status. Support partial success without implying the whole batch failed or succeeded when it did not.
- Clearly communicate validation failures in context: identify the file, explain the reason, and provide a corrective hint when possible.
- Make destructive actions explicit. Confirm permanent deletion; explain recoverability for soft deletion. Do not make a destructive action look like an ordinary primary action.
- Show protection status and explain its effect accurately: protected assets are still publicly accessible by URL; protection restricts Media User deletion only.
- Copy-URL actions should provide accessible confirmation and handle clipboard failure with a usable fallback.
- Metadata editing should distinguish required from optional fields and preserve values when validation fails.
- Respect permissions in the UI, but never treat hidden controls as authorization; Laravel remains authoritative.

## Typography, color, and components

- Establish a small, documented type scale and use it consistently for page titles, section headings, labels, body text, metadata, and helper text.
- Maintain readable contrast for text, icons, borders, focus indicators, and disabled states.
- Use semantic status colors consistently (success, warning, danger, informational); do not communicate status by color alone.
- Use shared design tokens for color, spacing, radius, elevation, and typography. Avoid unexplained one-off values.
- Customize shadcn/ui components to fit the product system. Do not leave the interface looking like untouched component-library defaults, but do not rewrite components unnecessarily.
- Use a consistent icon set and size system. Icons must have accessible names when they convey actions or meaning.

## Responsive behavior

- Design mobile-first, then enhance for tablet and desktop.
- Define how navigation, filters, toolbars, media grids, metadata panels, and tables adapt at narrow widths.
- Avoid horizontal page overflow. For genuinely wide tables, provide a deliberate responsive pattern rather than shrinking text until unreadable.
- Ensure touch targets are comfortably usable and important actions are not hover-dependent.
- Test at narrow mobile, typical mobile, tablet, and desktop widths; do not assume a desktop screenshot proves responsiveness.

## Accessibility and interaction

- Use semantic landmarks, headings in logical order, labels, buttons, links, form controls, and status announcements.
- Ensure all workflows are keyboard-operable with visible focus states and logical focus order.
- Dialogs must manage focus, support Escape where appropriate, and return focus to the invoking control.
- Associate validation errors and helper text with their fields. Do not communicate errors using color alone.
- Provide accessible names for icon-only controls and meaningful alternative text for informative imagery; decorative imagery should be ignored by assistive technology.
- Respect reduced-motion preferences. Motion should be brief and purposeful.
- Prevent accidental destructive actions and make disabled/loading states understandable.

## Content and localization

- Use concise, specific, human-written interface copy. Prefer verbs that describe the action.
- Keep terminology consistent with the product docs: Media, Collection, Tag, Usage, Protected, Trash, Restore, and Permanent Delete. Choose and consistently apply Indonesian equivalents if the interface language is Indonesian.
- Format file sizes, durations, dates, and numbers consistently. Do not invent metadata when a value is unavailable; show a clear unavailable state instead.
- Error messages should explain what happened and what the user can do next without exposing stack traces, filesystem paths, SQL, or secrets.

## Visual QA before marking UI work complete

For every meaningful UI change:
1. Run the relevant build, lint, type checks, and tests available in the repository.
2. Inspect the actual rendered page at desktop and mobile widths; do not rely only on source code or a generated description.
3. Check loading, empty, error, success, disabled, permission-denied, and destructive states relevant to the change.
4. Test keyboard navigation, focus visibility, form labels, and dialog behavior.
5. Verify realistic content lengths, long filenames, missing metadata, and large media collections where relevant.
6. Check browser console and network errors; do not dismiss warnings caused by the change.
7. Remove temporary placeholder content, debug UI, unused controls, and accidental visual inconsistencies.

If browser preview or visual testing is unavailable, state that limitation explicitly. Do not claim visual QA was completed when it was not.

## Definition of visually complete

A UI task is complete when it is visually consistent with the product, responsive, accessible for the implemented workflow, uses real data/states, handles failure paths, and has been inspected in a running interface—or its unverified visual aspects are clearly reported as limitations.
