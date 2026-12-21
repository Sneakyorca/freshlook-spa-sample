# Freshlook Day Spa: sample website

A one-page pitch sample for Freshlook Day Spa, GRA Ikeja, Lagos.
It's a single `index.html` with built-in CSS and a little vanilla JS. There's no build step and nothing to install: double-click the file to open it in a browser.

## Before showing it to the owner

- **WhatsApp number:** every WhatsApp button (hero, makeup class, booking form, directions, footer, floating button) reads from one constant at the top of the `<script>` near the bottom of `index.html`:
  ```js
  const WHATSAPP_NUMBER = "234XXXXXXXXXX";
  ```
  Replace it with the spa's number in international format, with no `+` or spaces (for example `2348012345678`). Until then, WhatsApp will open but say the number is invalid.
- **Placeholders** have a gold dotted underline so they're easy to spot: prices (`₦X`), durations, class dates, the street address and the opening hours. The hours also carry a "to confirm" tag.
- **Preview banner:** the slim dark bar at the top can be dismissed. The page remembers this in the browser (localStorage). To see it again, clear site data or open the page in a private window. Delete the `<div class="preview">` block for a live site.

## Photos

Every photo is a **free stock photo from Unsplash** (images.unsplash.com, Unsplash licence, not Unsplash+). They're loaded from Unsplash's CDN and should be **replaced with the spa's own photos** before going live. Each `<img>` has alt text describing the photo; update it when you swap images.

| Where | Unsplash photo ID |
|---|---|
| Hero | `photo-1531123897727-8f129e1688ce` |
| Facials | `photo-1570172619644-dfd03ed5d881` |
| Skin care | `photo-1519699047748-de8e457a634e` |
| Body treatments | `photo-1600334129128-685c5582fd35` |
| Men's grooming | `photo-1567894340315-735d7c361db0` |
| Quick refresh | `photo-1590439471364-192aa70c0b53` |
| Half-day escape | `photo-1591343395082-e120087004b4` |
| Couples or bridal | `photo-1556760544-74068565f05c` |
| Makeup classes | `photo-1583241800698-e8ab01830a07` |

## Assumptions

- **Business facts** come from an old directory listing and may be out of date: GRA Ikeja location, and facials, skin care, body treatments, men's grooming and makeup classes.
- **Packages, inclusions and class formats** (Quick refresh / Half-day escape / Couples or bridal; Beginner / Pro) are invented samples to show the layout. Confirm or replace them with the owner.
- **Copy** (tagline, about text, treatment descriptions) is written for the pitch. No staff names, reviews or awards are included.
- **Booking** works by opening WhatsApp with the form details already typed in. Nothing is stored or sent anywhere else, and the visitor still presses send. The time field uses broad slots (morning, afternoon, late afternoon, any time) because exact slots aren't known.
- **Map** is a plain Google Maps embed of "GRA Ikeja, Lagos" (no API key needed). Once the street address is known, change the `q=` value in the iframe `src` and the "Open in Google Maps" link.
- **Social icons** (Instagram, Facebook, TikTok) link to `#` as placeholders.
- **Fonts:** Libre Caslon Display for headings and Jost for body text, both free from Google Fonts.
- **Design:** warm shea-butter neutrals with a deep leaf green as the single accent. Corners are square, with no drop shadows or pill shapes; sections are separated by thin rules and flat colour bands. The one curved shape is the arched hero photo, a nod to a calm doorway. The booking form sits on a full-width green band with underline-style fields.

## Checked

- Phone (390px), tablet (768px) and desktop (1440px): no sideways scrolling, every image loads, no script errors.
- On desktop the booking form and the map sit on the left.
- Mobile menu opens, closes (button, link or Escape) and sits under the sticky header.
- The booking form checks the required fields, then builds a message like this:
  ```
  Hello Freshlook Day Spa, I'd like to book a treatment.

  Name: …
  Phone: …
  Treatment: Facial
  Preferred date: Monday, 21 December 2026
  Preferred time: Morning (9am to 12pm)
  Notes: …
  ```
- The floating WhatsApp button shows on phones only, and hides while the booking form or footer is on screen.

---
Sample design by Abdulmaleek.
