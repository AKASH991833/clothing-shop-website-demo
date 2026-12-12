# Clothing Shop Website — Demo

**Live site: https://akash991833.github.io/clothing-shop-website-demo/**

A complete one-page website for a saree and clothing shop, built to be shown to a shopkeeper on a phone and closed on the spot. Sample shop ("Vastraa Studio"), sample prices, sample address. No real business is represented.

![Mobile](screenshot-mobile.png)
![Desktop](screenshot-desktop.png)

## What is in it

- **Hero** with shop promise, two calls to action and trust points.
- **Collection grid** of 6 items. Every item has its own **"Ask on WhatsApp"** button that opens a chat with the item name, fabric and price already written in the message.
- **Why-us strip**: stitching, rental, photos on WhatsApp.
- **Gallery** of fabric samples.
- **Visit section**: Google Maps embed (no API key needed), timings table, phone number, call and WhatsApp buttons, "Open in Google Maps" link.
- **Mobile bottom bar** with Call and WhatsApp, always reachable with one thumb.
- **Demo strip** at the top so nobody mistakes it for a live shop.

## Design

- Pure white background, navy text, one accent colour (deep rose), no gold, no stock photos.
- Product and gallery images are drawn as SVG fabric swatches, so there are no image files to load and nothing breaks. They are replaced by the shop's own photos on a real build.
- Mobile first: tested at 390 px (phone), 768 px (tablet) and 1280 px (desktop).
- Single file, no framework, no external CSS or JS. Loads in one request.

## How to change the content

Everything is in `index.html`:

- Products: the `products` array in the script at the bottom (name, fabric, price, tag, colours).
- Gallery: the `gal` array next to it.
- Shop name, address, timings, phone: search for `Vastraa Studio` and `919918331262`.
- WhatsApp number: change `PHONE` at the top of the script (country code, no `+`).

## Stack

Plain HTML, CSS and JavaScript. No build step. Hosted free on GitHub Pages.

## Demo note

This is a sales demo, not a live business site. The shop name, prices, timings and address are placeholders and are replaced with the client's own details on delivery.
