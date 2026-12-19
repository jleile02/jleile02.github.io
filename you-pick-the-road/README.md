# You Pick the Road: phone version

The printed book (first printing, December 2026) has 163 QR codes that open this site.
They must keep working for as long as the book exists.

## Never change these
- The GitHub account name `jleile02`. Renaming it breaks every printed QR code, because GitHub does not redirect old github.io addresses.
- The repository `jleile02.github.io` and the folder `you-pick-the-road`. Do not rename, move, delete, or make the repository private.
- GitHub Pages must stay turned on for this repository.

## The page number rule
Every printed QR code ends in `#page-N` (N from 1 to 484). `edition1_qr.json` lists each one and the trip or tool it must open.
- Pages 1 to 484 keep their meaning forever. A trip can be reworded or improved, but page 469 always opens the Coast to Coast planner.
- New trips, new roads, or a bigger phone version get new page numbers starting at 485 (or a new address style such as `#trip-name`). Never renumber the first 484.
- Before publishing any update, run `python3 qrcontract.py path/to/story.json`. It must report 0 broken.

## A custom domain later
Adding a custom domain in this repository's Pages settings is safe: GitHub then redirects jleile02.github.io addresses to the new domain, and the `#page-N` part carries over.
