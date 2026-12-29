# ATAF Properties website

The one-page site for atafproperties.com. `index.html` is the page; `photos/` holds the pictures.
Everything here is public: no investor documents, wire details or private notes.

## Add a facility
1. Put its photo in `photos/`, named like `fulton-ny.jpg` (JPG, about 720 pixels wide).
2. In `index.html`, copy one facility line in the list and change the file name, the description and the town.
3. Update the counts in the top paragraph (facilities, units, states).

## Past projects
Before and after photos are in `photos/projects/` (760 x 507). In `index.html`, copy a `pair` block in the "Past projects"
section. Homes with finished photos only go in the "More homes we renovated" grid at the end. Show the town only, never the street address in the page text. Each home has a `deal` line: bought and sold date and price (from the Master tab of the property sheet) and its Zillow link.

## Remove a facility
Delete its line and its photo, then update the counts.

`object-position` on a line sets which part of the photo shows. The line with `class="big"` is double width: use it on one
facility when the total is odd, and on none when it is even.

**No photo yet?** Use `<li class="plain"><span>Town, ST</span></li>`.
Only use photos we own: no Google Earth or Google Maps pictures.

Logo and icons: `logo.png`, `favicon.png`, `apple-touch-icon.png`, made from the April 2026 logo (lion and storage unit) in the company shared drive, folder Logo.
