# Basement Breakouts website

Static site: `index.html` plus `img/` (flyers, photos, logos) and `vid/` (show clips, each 25 seconds or less).
No build step. Deployed on Vercel from this repo; every push to `main` updates the live site.

## Common edits (all in `index.html`)
- **Add a show:** add one object to the `EVENTS` list (date, title, venue, lineup, flyer, tickets link). Upcoming vs. past sorts itself by date.
- **Artist info:** edit `ARTIST_TABLE` (genre, website, Spotify, Instagram) or `ARTISTS` (bios).
- **New flyer/photos:** put the files in `img/` and point the event at them.
