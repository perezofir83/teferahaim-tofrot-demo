# Chut Mekasher (working name): clickable demo

A clickable demo of a directory for seamstresses and tailors in Israel. It shows every planned screen:

1. Home: search by job type and city, a thread map of Israel.
2. City × category page (the main SEO page).
3. Tailor profile: work photos, 5 rating criteria, verified reviews, WhatsApp with a contact code.
4. New tailor with no reviews.
5. Request board, offers on a request, and a new request with a photo.
6. Purim inspiration: six shape-based costume kits with fabric links.
7. Price guide built from customer answers.
8. Review form (opens only with a contact code).
9. Tailor sign-up with a live profile preview.
10. About and transparency: what the site stores and for how long.

All names, reviews and prices are sample data. Fabric photos and links come from teferahaim.co.il (the sponsor).

The page is static: one `index.html` plus `fabrics-sample.json`. No server, no tracking, no data leaves the browser. It has `noindex`.

Run locally:

```bash
python3 -m http.server 8765
```
