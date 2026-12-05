# KANA//SYNC

A self-contained katakana practice game. Open `index.html` in a browser, or serve this directory with a local static web server. No dependencies or build step are required.

Progress is saved in this browser on this device. Normal and hard mode share episode progress; records show NORMAL, HARD, or MIXED according to the modes used during that run. Older in-progress saves with unknown mode history are labeled MIXED. Invalid saved runs are reset while valid recognition data is retained.

## GitHub Pages

Publish this repository to GitHub, then select **Settings → Pages → Deploy from a branch → main → /(root)**. The repository root contains `index.html`, `favicon.svg`, and `.nojekyll`; no deployment workflow is required. Keep asset paths relative so the site works under the repository URL.

GitHub origin and Pages settings must be configured separately. Local browser progress does not transfer automatically to the published site.
