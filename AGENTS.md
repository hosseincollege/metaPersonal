# MetaPersonal Agent Guide

MetaPersonal is a Persian RTL personal study workspace built with React and Vite. Keep product work scoped to this repository. Lesson content is stored as JavaScript modules under src/lessons; read the applicable lesson-level AGENTS.md before editing it.

Never open a browser automatically when starting the development or preview server. Keep browser navigation explicit; the preview remains available for the Bina Pardazesh domain route.

## Presentation script synchronization

- For the Rahyar university presentation in Principles and Techniques of Negotiation, keep the full spoken script for every slide in exactly three places: the PowerPoint speaker notes, the adjacent presentation text file, and the MetaPersonal lesson section named “4- ارائه محصول رهیار”.
- Keep the wording identical across all three copies. Treat the numbered slide paragraphs in the text file as the reconciliation reference; verify the speaker notes and MetaPersonal entries against it whenever any copy changes.
- Keep visible slide copy concise and audience-facing; the spoken script belongs in notes and in the MetaPersonal presentation section, one entry per slide. In MetaPersonal, leave child slide titles unnumbered so the interface can apply its own sequence numbers.
- Preserve existing slide styling and MetaPersonal lesson navigation. Do not replace existing course content with the product presentation.
- After edits, build MetaPersonal for its server path with npm run build:server, restart the existing frontend service on port 5273 using the established project workflow, and verify the presentation section and all ten scripts on the served site. Do not commit, force-push, or change unrelated project files.
