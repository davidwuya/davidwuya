---
title: "ReelList Scanner"
description: "Offline iOS app that reads part numbers off component reel labels and builds CSV packing lists"
date: "November 2026"
appStoreURL: "https://apps.apple.com/us/app/reellist-scanner/id6824699970"
---

ReelList Scanner turns a pile of electronic component reels and bags into a clean list of manufacturer part numbers (MPNs). Point an iPhone at a label, capture it, confirm the suggested part number, and move on to the next package. Each list exports as a CSV with one row per unique MPN, ready to send to a vendor.

## How it works

The app reads both the label's 2D barcode and its printed text on the device using Apple's Vision framework. Standard ECIA/ISO 15434 Data Matrix barcodes on distributor labels (DigiKey, Mouser and others) are parsed directly, and printed fields like "MFR P/N" are picked up by OCR. A deterministic resolver ranks the candidates and shows where each suggestion came from, so you can check the characters before anything is added.

## Design decisions

- **Every part number is confirmed.** Nothing enters a list until you approve it, and suggestions are never autocompleted or shortened.
- **Fully offline and private.** No account, no network access, no analytics. Photos are never saved.
- **Narrow on purpose.** It records part numbers only: no quantities, inventory tracking or catalog lookups.

## Stack

SwiftUI, AVFoundation and VisionKit for capture, Vision for OCR and barcode decoding, and SwiftData for local lists. Recognition, resolution and persistence live in separate Swift packages with fixture-based tests, and there are no third-party dependencies.
