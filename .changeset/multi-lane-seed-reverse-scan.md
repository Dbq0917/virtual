---
'@tanstack/virtual-core': patch
---

Fix O(n²) jank when measuring cards in a long multi-lane (masonry) list.
Each resize-driven rebuild seeded its per-lane ends by walking the whole
retained prefix from index 0; it now scans the prefix backward only until
every lane's terminal item is found (O(lanes) in a masonry layout), leaving
the items above the measured card untouched while still repositioning every
item after it across all lanes.
