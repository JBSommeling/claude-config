# Third-party skills

## emilkowalski/skills

The following skills are vendored (with the local modifications listed below) from https://github.com/emilkowalski/skills at commit `e8a175de22ae1e49370fc144c1f3bb9aeedf988d`, licensed under MIT (Copyright (c) 2026 Emil Kowalski):

`animate`, `animate-expo`, `review-animations`, `break-ui`

### Local modifications

- Dropped skills removed: `emil-design-eng`, `apple-design`, `mobile-native`, `improve-animations`.
- `review-animations`: frontmatter `disable-model-invocation` removed; description and Initial Response changed; a React Native section added; `STANDARDS-RN.md` is a local addition (derived from `animate-expo`, not part of upstream).
- `animate` and `break-ui`: descriptions and text edited to drop references to skills not vendored here.

### Upstream license

MIT License

Copyright (c) 2026 Emil Kowalski

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## addyosmani/clarity

The following skill is vendored from https://github.com/addyosmani/clarity at commit `e27ceeff60368cf6966b4ea00a5b9b36418ee9a0`, licensed under MIT (Copyright (c) 2026 Addy Osmani):

`clarity`

### Local modifications

- Only the runtime files were kept: `SKILL.md`, `LICENSE`, `references/*.md`, and `scripts/strip_markdown.py` and `scripts/prose_stats.py`.
- Dropped from upstream: the site, samples, evals, commands, and `scripts/validate_package.py`.
- No file content was modified.

### Upstream license

MIT License

Copyright (c) 2026 Addy Osmani

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## mattpocock/skills

The following skills are vendored (with the local modifications listed below) from https://github.com/mattpocock/skills at commit `fe3b143d813e0d9f0b22531e4e4c5f239745d643`, licensed under MIT (Copyright (c) 2026 Matt Pocock):

`to-tickets`, `wayfinder`, `to-questionnaire`

These were vendored earlier from an older upstream commit (not recorded) and modified locally: `grill-with-docs`, `improve-codebase-architecture`, `tdd`, `diagnose` (upstream since renamed `diagnosing-bugs`), `zoom-out` and `write-a-skill` (both since removed upstream).

### Local modifications

- The tracker setup skill is replaced by `to-tickets/TRACKERS.md` (GitHub, Azure Boards, local files; tracker picked from the git remote).
- Triage labels dropped.
- `grilling` and `domain-modeling` calls point to `grill-with-docs`.
- Research tickets are resolved by a reader subagent, with no research branch.
- Prototype tickets need no prototype skill.
- `wayfinder` gained a "Reaching the destination" section.
- `to-tickets` gained an "After publishing" section.
- `to-questionnaire` writes to `~/Desktop`.

### Upstream license

MIT License

Copyright (c) 2026 Matt Pocock

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
