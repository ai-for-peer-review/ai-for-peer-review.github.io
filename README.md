# ReviewerToo's landing page

The page Jacob's invitation links to (`<website>`): what ReviewerToo does for an area chair, the
one-minute demo, how to install it, what it reads and who sees it. It is a static page, published
with GitHub Pages from the public repository `ai-for-peer-review/ai-for-peer-review.github.io`, at
https://ai-for-peer-review.github.io/. This folder is its source; the public repository holds a
copy of it and nothing else.

- `index.html`: the page, with its styles inline. `noindex`: it is for invited area chairs.
- `reviewertoo-demo.mp4` and `demo-poster.jpg`: the one-minute demo, on the Lottery Ticket
  Hypothesis (`node e2e/demo.mjs --ac --data e2e/artifacts/demo/ac-demo-data`, see `e2e/demo.mjs`),
  and a still of its first card.
- `og.png`: the link preview (the store's marquee tile); `icon.svg`, `icon-128.png`: the icon.

The install buttons (both "Install on Chrome (recommended)": the hero's, with "Watch the demo video"
on its own line at the end of the paragraph above it, and the Install section's) go to the
Unlisted Chrome Web Store listing (approved 2026-12-03):
https://chromewebstore.google.com/detail/reviewertoo-for-openrevie/nidcdjpmbmelcjbcecghihdbfbfffbbb.
The Chrome Web Store is the only way to install it from this page: the load-unpacked zip steps
were removed on 2026-12-03 (the zip itself is still on the pilot server, unlinked:
`https://99-79-145-193.sslip.io/install/<slug>/ReviewerToo-ICLR2027-pilot.zip`). A copy from the
zip has its own extension ID, so the Install section still tells anyone who installed it to
remove it first (its verdicts and notes stay in it).

Beside each Chrome button, "Add to Firefox" (outlined, so Chrome stays the recommended one) links
to `firefox/reviewertoo-<version>.xpi` on this site: a self-distributed ("On your own") version
of the Firefox add-on, signed by Mozilla, added while the listed version waits for review
(2026-12-04). It has the listed version's add-on ID (`reviewertoo@reviewertoo.org`), so Firefox
treats both as one add-on. Firefox installs it in three clicks: Add to Firefox, Continue to
Installation, Add. GitHub Pages serves `.xpi` as `application/x-xpinstall`, which is what lets
Firefox offer the install. The package's `update_url` is `firefox/updates.json` here: to ship a
new self-distributed version, sign it on Firefox Add-ons ("On your own"), add the `.xpi` to
`firefox/`, add it to `updates.json`, and point both buttons at it. Installed copies pick it up
within a day.

To publish a change: clone the public repository, copy this folder over it (`rsync -a --delete
--exclude .git site/ <clone>/`), commit and push. GitHub Pages serves it a minute later.

The address area chairs get (the demo's end card, the invitation) is
https://demfier.github.io/iclr2027-tools/, served from the `gh-pages` branch of the private
repository `Demfier/iclr2027-tools` (the branch holds only the page; the repository stays private,
the page is public like every Pages site). That copy also loads `edit.js`, a temporary editor that
turns on only at `?edit`: every text becomes editable where it stands, the changes stay in the
editor's browser, and "Copy changes" gives them as "was / now" pairs. The organization's page
above is a mirror. Publish a change to both (for the demfier copy, keep `edit.js` and its
`<script>` tag).
