# Immich Random Album Image Server

A minimal Node.js Express server that fetches a random image from an Immich album, smart-crops it to the requested aspect ratio, and serves it at [teamsbg.by.vincent.mahn.ke](https://teamsbg.by.vincent.mahn.ke).

Uses code of https://github.com/mahn-ke/wallpapers-by-vincent/ with a different album and subdomain.

New images are only shown on workdays; weekends repeat Friday's image (`WORKDAYS_ONLY_SINCE`). The weekend images that went unseen between `WEEKEND_CATCHUP_FROM` and `WORKDAYS_ONLY_SINCE` are replayed first, one per workday. The holidays from 2026-12-17 to 2027-01-03 are a pause (`WORKDAY_PAUSES`): they repeat 2026-12-16's image, and on 2027-01-04 the schedule continues where it stopped. See the wallpapers-by-vincent README for details.
