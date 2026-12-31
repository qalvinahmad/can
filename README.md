<p align="center">
  <img src="images/icon.png" width="96" alt="CAN icon" />
</p>

<h1 align="center">CAN — Campus Food Delivery</h1>

<p align="center">
  Order from several campus canteens in one checkout. Fellow students deliver it to your classroom.
</p>

<p align="center">
  <a href="https://can-pink-mu.vercel.app">Live demo</a> ·
  React Native · Expo · React · Supabase
</p>

<p align="center">
  <img src="images/promo.gif" width="300" alt="Ordering from two canteens, paying with QRIS and tracking the courier" />
</p>

## About

CAN is a food delivery platform built for a single university campus. Students browse the menus of
every canteen on campus, put items from different canteens in one cart, pay with a dynamic QRIS code,
and follow the order while a student courier buys the food and brings it to their classroom.

The product is three apps that share one Supabase backend and update each other in real time:

| App | Who uses it | Platform |
| --- | --- | --- |
| **CAN** | Students who order | Android, iOS, web (Expo) |
| **CAN Driver** | Students who work as couriers | Android, iOS, web (Expo) |
| **CAN Admin** | Campus admin and canteen owner | Web (React + Vite) |

The interface is in Indonesian.

## Features

**Customer app**
- One cart across several canteens, one delivery fee
- Tiered delivery fee (1–5, 6–10, 11–20 items) and a 2% platform fee, shown before payment
- Dynamic QRIS payment sheet
- Live order tracking: payment, courier assigned, buying, on delivery, delivered, with an
  OpenStreetMap route
- Student ID (KTM) sign-up reviewed by an admin before the first login

**Courier app**
- Timed order offers with the courier's earning shown up front
- Shopping list grouped per canteen and a live route to the customer
- Wallet balance and daily delivery history
- Courier accounts are reviewed and can be suspended by the admin

**Admin & owner portal**
- Today's orders, platform revenue and deliveries in progress
- Student and courier verification queue
- Live order monitor, menu management per canteen, courier earnings
- Finance report with CSV export

## Screenshots

| Menu from every canteen | Multi-canteen cart | QRIS payment | Courier app |
| --- | --- | --- | --- |
| <img src="images/previews/preview-1.png" width="200" /> | <img src="images/previews/preview-2.png" width="200" /> | <img src="images/previews/preview-3.png" width="200" /> | <img src="images/previews/preview-4.png" width="200" /> |

**Admin dashboard**

<img src="images/previews/preview-5.png" alt="Admin dashboard" />

**Menu management**

<img src="images/previews/preview-6.png" alt="Menu management" />

<sub>Screenshots use sample canteens, menus, users and orders created for this showcase. Food photos
from Unsplash.</sub>

## Tech stack

- **Mobile:** React Native 0.88, Expo SDK 58, Expo Router, Reanimated, React Native Web
- **Admin:** React 19, TypeScript, Vite 8, Leaflet
- **Backend:** Supabase (Postgres, Auth, Realtime)
- **Maps:** OpenStreetMap
- **Delivery:** Vercel, GitHub Actions CI

## Documentation

- [Documentation](docs/README.md): features, platforms and how to try it
- [Changelog](CHANGELOG.md): what changed and when

## Source code

The source code is kept in private repositories. This repository is a public showcase.

<p align="center"><img src="assets/source/private-repo.png" width="760" alt="Private repository on GitHub" /><br><sub>The private repository on GitHub.</sub></p>

## Author

**Alvin Ahmad** — [github.com/qalvinahmad](https://github.com/qalvinahmad)
