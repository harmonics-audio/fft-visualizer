---
"@fft-visualizer/core": patch
"@fft-visualizer/react": patch
"@fft-visualizer/vue": patch
---

Published type declarations now use explicit `.js` extensions on relative imports, so exported types resolve under `moduleResolution: "node16"` / `"nodenext"` instead of silently becoming `any` (or failing with TS2834 when `skipLibCheck` is off).
