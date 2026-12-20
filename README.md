# Travesía artwork

Public artwork for the Travesía Learning Quest app: islands, backdrops, collectible cards and season looks.
No student or school data is stored here.

© 2026 Toni Palao. All rights reserved.

## Modular island kit (staged locally, not yet published)
- anchors.json (version 2): native 512x512 geometry for the island bases, landmarks, props, connectors and spring pieces, plus the overview parameters and the 7 themes. The MonLernu app reads a generated copy (tools/sync_art_kit.js in the app repo).
- islands/, landmarks/, props/, skies/, connectors/, seasons/, backdrops/: WebP pieces named body_*, lm_*, pr_*, sky_*, conn_*, se_*, bd_*.
- cards/: 12 starter character cards (front, silhouette, shared back, starter_characters.json). No text is baked into the pictures.
