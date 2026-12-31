# CAN documentation

Campus food delivery platform where students order from several campus canteens in one checkout and fellow students deliver as couriers. Three apps work together: a customer app, a courier app and an admin & owner portal, synced in real time through Supabase.

## Contents

- [Try it](#try-it)
- [Features](#features)
- [Platforms and technology](#platforms-and-technology)
- [Source code](#source-code)

## Try it

- Open the [live demo](https://can-pink-mu.vercel.app) in a browser.
- Watch the [promo video](../images/promo.mp4).
- See the screenshots in the [README](../README.md).

## Features

- Multi-canteen cart: order from several canteens in one checkout with one delivery fee
- Tiered delivery fee (1-5, 6-10, 11-20 items) and a 2% platform fee
- Dynamic QRIS payment screen
- Live order tracking with progress stepper and OpenStreetMap route
- Courier app with timed order offers, per-canteen shopping list and wallet balance
- Student ID (KTM) verification for students and couriers before first login
- Admin & owner portal: live delivery monitor, menu management, courier data and CSV finance reports
- Supabase Auth login and Supabase Realtime sync across all three apps

## Platforms and technology

| | |
|---|---|
| Version | 1.0.0 |
| Category | Food & Drink |
| Platforms | Android, iOS, Web |
| Built with | React Native, Expo, TypeScript, React, Vite, Supabase, Leaflet, Vercel |

## Source code

This repository is the public showcase. The source code is kept in a private repository and is available on request for hiring and client reviews.

Changes are listed in the [changelog](../CHANGELOG.md).
