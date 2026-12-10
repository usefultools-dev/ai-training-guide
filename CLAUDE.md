# ai-training-guide

## Website design standard (mandatory, every site)
- Every website must be interesting, colorful and extremely engaging. Never boring, never plain or gray-on-white.
- Use a bold, vibrant palette, color blocks or gradients, and lively motion where it helps.
- Every page gets appropriate imagery, including photos of real people that fit the content. Free, commercially licensed sources only (Unsplash, Pexels, Pixabay); credit where required; never pay for assets.
- Keep it accessible and fast: AA contrast, alt text on every image, compressed lazy-loaded images (WebP/AVIF), Lighthouse mobile 95+.
- Existing sites must be updated to meet this standard.

## Cloudinary status (checked 2026-12-10)
- NOT USED by any usefultools-dev project. Account deactivated 2026-12-10 (free plan over its limit); all assets permanently deleted 2027-01-09. Restoring needs a paid plan: don't (budget $0).
- If a task here seems to need Cloudinary (image/video hosting, public media URLs, transforms), don't add it. Use instead:
  1. GitHub Pages hosting, the working pattern in CreativeCultureIGPage `src/publishing/hosting.py` (HOSTING=pages; originals in a private orphan `media` branch via `src/ops/media_store.py`; per-run copies on media-runner gh-pages). Sharp/PIL/ffmpeg replace Cloudinary transforms.
  2. Cloudflare R2 (free 10 GB), once the user provides a token with R2 edit rights (the current Cloudflare token can't reach R2).
- Any old `res.cloudinary.com` URL is dead: map it to its file name in that repo's `media` branch (`media_store.base()`).
- Cross-project service map: usefultools-dev/Fixpack `docs/service-maps/all-projects.md`.

<!-- ai-skills-sop -->
## AI skills SOP (owner directive 2026-12-10)
- At the start of every session read `docs/sop/AI_SKILLS_SOP.md`. Use the matching skill in `.claude/skills/` for the task.
- The owner's rules and this repo's master prompt always win over a skill.
