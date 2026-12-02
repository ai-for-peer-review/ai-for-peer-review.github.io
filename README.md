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

The install button points to the pilot server's install page zip
(`https://99-79-145-193.sslip.io/install/<slug>/ReviewerToo-ICLR2027-pilot.zip`). Once the Chrome
Web Store listing is live, it becomes "Add to Chrome" with the listing's address, and the
load-unpacked steps move under it.

To publish a change: clone the public repository, copy this folder over it (`rsync -a --delete
--exclude .git site/ <clone>/`), commit and push. GitHub Pages serves it a minute later.
