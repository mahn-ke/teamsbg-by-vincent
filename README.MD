# Immich Random Album Image Server

A minimal Node.js Express server that fetches a random image from an Immich album, smart-crops it to the requested aspect ratio, and serves it at [teamsbg.by.vincent.mahn.ke](https://teamsbg.by.vincent.mahn.ke).

Uses code of https://github.com/mahn-ke/wallpapers-by-vincent/ with a different album and subdomain.

Break rules are managed on the admin page [teamsbg.by.vincent.mahn.ke/admin](https://teamsbg.by.vincent.mahn.ke/admin) (Keycloak, admins only), which also shows a calendar of the upcoming images and the client URLs. Weekends repeat Friday's image, and the weekend images that went unseen since 2025-12-16 are replayed first, one per workday; the holidays from 2026-12-17 to 2027-01-03 repeat 2026-12-16's image. These rules were imported once from the former env vars `WORKDAYS_ONLY_SINCE=2026-11-23`, `WEEKEND_CATCHUP_FROM=2025-12-16` and `WORKDAY_PAUSES=2026-12-17..2027-01-03` (set them again to re-import into an empty database). See the wallpapers-by-vincent README for details.
