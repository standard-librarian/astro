---
'astro': patch
---

Fixes `experimental.incrementalBuild` restoring pages that link a stylesheet the new build no longer emits, when the CSS is generated after Vite's transform step (for example by UnoCSS)
