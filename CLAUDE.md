# Notes for Claude: Chalet Social redesign

Read README.md first for the page list, preview steps and launch notes. This file covers how the site is built, the decisions already made, and where Ryan's requests stand.

## The project

A redesign of chaletsocial.com for Ryan Angott. Chalet Social is a log cabin rental on Schuss Mountain, at Shanty Creek in Bellaire, Michigan, hosted by Jenna and Ryan. The site also promotes Ryan's event, the Hugo Glow Weekend. Rena and Jayron are on Ryan's team. The person working on this repo is Jrone.

Ryan's requests come from his Loom, "Website Updates for Glow Weekend Deadline". The video and its transcript are in `..\Ryan video\` next to this folder. The live site's photos, sorted by page and room, are in `..\Site Images\`, with `Image map.csv` listing where each one is used.

## How the pages are built

- Seven static pages. Each `index.html` holds its own `<style>` and `<script>`, with no build step and no framework. A change to a shared element, such as the header, footer or icons, has to be made in every page.
- Links between pages are relative (`about-2/` from the homepage, `../about-2/` from a subpage), so the same files work on GitHub Pages under `/chalet-social-redesign/` and at the root of chaletsocial.com. Keep new links relative.
- Icons are an inline SVG sprite at the top of each page (`<symbol id="i-...">`, Lucide-style strokes), used as `<svg><use href="#i-bed"/></svg>`. Add a new symbol to every page that needs it.
- Photos go in `images/`, web-sized: about 1600px wide for full-width photos and 1000–1200px elsewhere, saved as JPEG at quality 82–84.
- Clicking a photo opens a `<dialog class="lb">` viewer with next and previous buttons. Photos of one group share a `data-group`.

## Design rules

- **Font:** Montserrat only, from Google Fonts. The user disliked the serif ("Times New Roman" look), so don't bring a serif back.
- **Colors (CSS variables on `:root`):** `--night #1f2414` (dark sections), `--forest #2f3522`, `--olive #4a5230`, `--gold #e0bd86` (accent on dark), `--gold-ink #9a6c33` (gold text on light), `--cream #fcf8f1` (page background), `--linen #f1e8d8`, `--mist #e4e0d2`, `--ink #2b2a24` (text), `--muted #5a5548`.
- **Shapes:** rounded corners (`--r-lg 28px`, `--r 20px`, `--r-sm 14px`), content width `--max 1240px`, side margin `--gut`.
- **Page pattern:** a hero with a curved bottom edge, then a dark facts bar overlapping it, white or dark rounded cards, and the dark footer. The footer has no list of page links; the user asked for it to be removed.
- **Motion:** each hero plays one "lights come on" load animation (`.lit`). The Glow Weekend page has a sparkler trail. Respect `prefers-reduced-motion`.
- Every page must work on a phone (390px), an iPad (768 and 1024px) and desktop with nothing running off the side.

## Known pitfalls

A rule like `.card span{display:block}` also hits the round icon (`<span class="ic">`) and pushes the icon into the corner of its circle. Write such rules as `.card div>span{...}`. This bug has come up four times.

On iPhone Safari, a grid item that gets its height only from `aspect-ratio` (all its content absolutely positioned) collapses to nothing when the grid uses `align-items:stretch`: Safari sizes it to the row's height, which is 0, then works out the width from that. Chrome doesn't, so checking in Chrome won't catch it. The bedroom photos on the Accommodations page did this. Give such boxes `width:100%` and `align-items:start` (or `align-self:start`), plus a padding-top fallback for browsers without `aspect-ratio`, as `.mwrap` does.

## Decisions already made

- The cabin has **4 bedrooms plus an open loft** (the room with the railing over the great room). It sleeps 16+.
- No AI-generated photos. On the old site, files whose names start with `ChatGPT-Image` are AI-made, and the September patio and backyard photos came from the same batch. Ryan flagged those outdoor photos too.
- Check-in 3 PM and check-out 11 AM. The live site's "3PM" check-out was an error.
- Emails: Glow Weekend matters go to Ryan at ryanjayangott@gmail.com (spelling confirmed). Cabin bookings go to jenna@chaletsocial.com.
- The Contact form opens the visitor's own email app (`mailto:`). It doesn't send by itself.
- The Glow Weekend registration form posts to the live `register.php`, which hands guests to Stripe. It only sends pass quantities, never a price. Reply links are accepted only if they go to stripe.com, and the reply is shown with `textContent`, never `innerHTML`. Keep it that way.

## Ryan's requests from the Loom (all done)

Removed the falling snow; opened the homepage on the glowing sunset photo; used the winter "people walking out" photo for the Glow Weekend; wrote "DJ entertainment on our deck" and "Pizza and breadsticks for all"; added the glow race asterisk ("pending approval from Schuss Mountain"); renamed "Private Banquet" to "Banquet Party" (buffet dinner for all guests at the Shanty Creek hotel, with a DJ); added the Fireworks Sponsor ($2,500, 1 available) and the Banquet / DJ Sponsor; used Ryan's email on the Glow page; added a "Where to stay" room-block section; and redesigned every page so none falls back to the old WordPress look.

## Still open

See "Waiting on before launch" in README.md: the exact March 2027 dates (Ryan said "March 11th", which is a Thursday), the room-block link, Lakeside or Lakeview hotel, stay@ or jenna@ and the Contact address, a live test registration (it sends real emails, so get the user's OK first), the Manila Loom, and higher-resolution hosts and shuttle photos.

## Working here

- Preview with `python -m http.server 8080` in this folder.
- After a change, check it in a browser at phone, iPad and desktop widths before calling it done.
- Commit and push only when the user asks, and end commit messages with the co-author line the session gives.
- The user works with screenshots and short messages. Keep replies plain and brief.
