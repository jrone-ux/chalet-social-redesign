# Chalet Social: website redesign

The redesigned chaletsocial.com: seven static HTML pages, waiting for Ryan's sign-off before they replace the WordPress pages.

| Page | Folder | Live address it replaces |
|---|---|---|
| Home | `index.html` | `/` |
| Hugo Glow Weekend | `glow-weekend/` | `/glow-weekend/` |
| Accommodations | `accommodations-2/` | `/accommodations-2/` |
| Amenities | `amenities/` | `/amenities/` |
| About | `about-2/` | `/about-2/` |
| Experiences | `experiences/` | `/experiences/` |
| Contact | `contact/` | `/contact/` |

All photos are in `images/`. Each page carries its own styles and scripts, with no build step and no dependencies apart from the Montserrat font from Google Fonts.

## Preview it

From this folder, run:

```
python -m http.server 8080
```

Then open http://localhost:8080. Open the pages through a server like this one, not by double-clicking the files. The links point to folders, and only a server opens each folder's page.

There is also an online preview on GitHub Pages: https://jrone-ux.github.io/chalet-social-redesign/

The links between pages are relative, so the same files work in that sub-folder preview and at the root of chaletsocial.com.

The Glow Weekend registration form does not work in a preview. It sends to `register.php`, which exists only on the live server.

## Going live

- Serve the pages at the addresses in the table above, from the root of chaletsocial.com.
- Upload the whole `images/` folder.
- Keep the live `glow-weekend/register.php` in place. The registration form posts to it, and it hands guests over to Stripe.
- Ask the host to turn on HTTPS-only and standard security headers, including a content security policy and protection against the pages being embedded in other sites.

## Waiting on before launch

- Ryan's sign-off on the preview.
- The exact March 2027 dates for the Glow Weekend. The page currently says "exact dates coming soon".
- Confirmation of the spelling of `ryanjangott@gmail.com`.
- The Shanty Creek room-block link for the "Where to stay" button, which is greyed out until then.
- The hotel name: Lakeside or Lakeview.
- Which email the Contact page should use (stay@ or jenna@), and the right address. The live Contact page differs from the rest of the site.
- One test registration on the live site, to confirm the Stripe payment and the confirmation emails.
- The changes in Ryan's earlier Loom recorded in Manila, which hasn't been shared yet.
