# LUXAURA Research Journal feed

Published posts for https://luxaurarp.com/journal. The site reads `feed.json`
from this repository at page load, so new posts appear without redeploying.

- `posts`: array of Post objects (same shape as `artifacts/luxaura/src/data/journal.ts`
  in the site repo). A post here replaces a bundled post with the same `slug`.
- `tracker` (optional): replaces the Road to Approval tracker rows.

Only approved, published content belongs here. Drafts are kept elsewhere.
