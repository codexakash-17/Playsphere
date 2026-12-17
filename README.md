# PlaySphere — Turf Booking Platform

PlaySphere connects sports players in Chennai with turf owners: live slot availability, UPI checkout and one shared calendar for online and walk-in bookings.

**This is a clickable front-end prototype for demos.** All prices, slots, bookings and revenue figures are sample data. Real Chennai venues are listed from public directories and are not PlaySphere partners.

## What you can try

- **Player site** — search, filters, list and map view, turf details, live slot booking with a 60-second payment hold, UPI checkout, booking receipt with QR code, My Bookings (cancel, refund status, rebook), profile.
- **Owner dashboard** — open with the *Owner* button at the top. KPIs and charts, turf management, weekly slot calendar (add offline bookings, block slots, set prices and off-peak discounts), bookings, revenue, subscription plans.
- **Admin console** — open with the *Admin* button. Owner verification, turf approval, featured listings, booking monitoring, revenue settings and reports.

Demo logins are pre-filled. Player OTP: `1234`.

Bookings are saved in the visitor's own browser only (no backend yet). To reset the demo, clear the site's data in the browser.

## Install as an app (Android and iPhone)

PlaySphere is an installable web app (PWA): it gets a home-screen icon, opens full screen and works offline.

- **Android app (APK):** download https://codexakash-17.github.io/playsphere/download/PlaySphere.apk on the phone, open it and tap Install (allow "Install unknown apps" for your browser if asked). The app bundles the site and works offline.
- **Android (from browser):** open the site in Chrome → tap **Install** (top bar), or ⋮ menu → **Install app** → Install.
- **iPhone / iPad:** open the site in Safari → **Share** → **Add to Home Screen** → Add.

Live site: https://codexakash-17.github.io/playsphere/

## Run it

It is a single file. Open `index.html` in a browser, or host it with GitHub Pages:
Settings → Pages → Source: *Deploy from a branch* → Branch: `main`, folder `/ (root)` → Save.

## Next steps for the real product

Backend (Supabase or Firebase), Razorpay / Cashfree UPI integration, SMS OTP and reminders, a domain, and agreements with partner turf owners.
