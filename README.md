# Travesía artwork

Public artwork for the Travesía Learning Quest app: islands, backdrops, collectible cards and season looks.
No student or school data is stored here.

© 2026 Toni Palao. All rights reserved.

## Modular island kit (staged locally, not yet published)
- anchors.json (version 2): native 512x512 geometry for the 6 island bases, 11 landmarks, props, connectors and the 4 season looks (spring, autumn, winter, festive), plus the overview parameters and the 11 themes. Landmarks may carry anchorOffset (native island px added to the base's landmarkAnchor) and preferredBase. The MonLernu app reads a generated copy (tools/sync_art_kit.js in the app repo).
- islands/, landmarks/, props/, skies/, connectors/, seasons/, backdrops/: WebP pieces named body_*, lm_*, pr_*, sky_*, conn_*, se_*, bd_*.
- cards/: the 30-card global creature pool: #01-#30 fronts, #01-#30 silhouettes, shared back and starter_characters.json (the catalog of all 30: Bronze 17, Silver 9, Gold 4). No text is baked into the pictures.
