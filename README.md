# Mido Tools Store

Static one-page storefront. Everything lives in `index.html` — no build step, no dependencies.

## What it does
- Responsive layout that works from small phones (320px) up to desktop.
- Arabic RTL interface (Cairo font, navy and orange palette).
- Product cards with a details popup, quantity stepper and cart.
- Cart is saved in the browser, so a refresh does not lose it.
- Checkout validates name and phone, then sends the order to the shop's WhatsApp.

## Deploy
Hosted on Vercel from the `main` branch. Any commit to `main` publishes automatically.

## Editing
Products, prices and the WhatsApp number are defined near the top of the script in `index.html`.
