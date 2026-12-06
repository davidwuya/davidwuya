---
title: "Waypoints"
description: "Local-first iPhone travel itinerary that drafts bookings from shared emails, screenshots and PDFs on-device"
date: "November 2026"
appStoreURL: "https://apps.apple.com/us/app/waypoints-travel-itinerary/id6820371880"
---

Waypoints puts every part of a trip (flights, trains, lodging, activities, restaurants and notes) into one chronological itinerary grouped by day. Open a trip and see what's next, when and where it is, and the confirmation code you'll need when you get there.

## From confirmation to itinerary

Share a confirmation email, screenshot, PDF or link to Waypoints from any app through its Share Extension. The app reads it on the iPhone with Apple's on-device Foundation Models and drafts the itinerary item: times, places and confirmation codes. You review each draft, pick the trip and confirm. Nothing reaches the itinerary until you approve it, and duplicate bookings are flagged.

## Time zones done right

Flights show departure and arrival in each airport's local time. Places picked from Apple Maps take on their time zone automatically, and a bundled catalog of more than 4,000 airports works offline. Trips are modeled in the destination's local calendar, so a red-eye lands on the right day.

## Design decisions

- **Itinerary first.** Places and reservations support itinerary items rather than becoming separate workflows.
- **Deterministic core.** AI only drafts items; trip and itinerary logic stays in ordinary application code.
- **Private by design.** No account, trips stored only on the device with SwiftData, and imports never uploaded.

## Stack

SwiftUI, SwiftData, MapKit, a Share Extension, and Apple Foundation Models for on-device extraction, with no third-party dependencies.
