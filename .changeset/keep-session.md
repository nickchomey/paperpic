---
"@paperpic/core": minor
"@paperpic/vue": minor
"@paperpic/react": minor
---

Add the `keepSession` option. With `true`, Apply keeps the edit session: Edit resumes the same edits with Undo and Redo intact, while the exported file is still the full-resolution result. The default `false` ends the session as before. The toolbar refreshes after a kept Apply and the view re-fits the base image when the session ends.
