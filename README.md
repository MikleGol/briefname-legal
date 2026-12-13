# BriefName website

Public support, privacy and landing pages for BriefName, served with GitHub Pages from `docs/`.
No cookies, analytics, external scripts or fonts.

The home page has three states (`states/`): before release, released, unavailable. `tools/update.py`, run hourly by
GitHub Actions, shows the one that matches reality: it reads the growth engine's release status and asks Apple's public
lookup before a purchase button appears. Pages, job and script are generated (`growth-engine landing build`): change
them there, not here. `privacy.html`, `support.html` and `style.css` are maintained here.
