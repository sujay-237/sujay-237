Sujay Lokhande — GitHub Profile README asset package

Files
-----
README.md
banner.svg
banner-light.svg
lanyard.svg
stats.svg
langs.svg
trophies.svg
github-snake-preview.svg
character-transparent.png
face-transparent.png
.github/workflows/generate-snake.yml

Notes
-----
- All local SVG image references in README.md use ?v=1 cache-busting.
- github-snake-preview.svg is an intentional local fallback so the README never shows a broken image before the GitHub Actions snake workflow has run.
- The workflow generates the real GitHub contribution snake in the output branch.
- Local stats/skill/trophy cards do not call third-party rate-limited card APIs.
