# Fuel Watch Ireland — User Guide

> **Fuel Watch Ireland** is a community-powered mobile app for finding fuel stations across Ireland, checking real-time prices and availability, and contributing updates for other drivers.
>
> Station location data is sourced from [OpenStreetMap](https://www.openstreetmap.org/). Prices and availability are reported by users like you.

---

## Table of Contents

- [Home Screen](#home-screen)
- [Finding Stations by County](#finding-stations-by-county)
- [Finding Stations Near You](#finding-stations-near-you)
- [Station List](#station-list)
- [Station Detail](#station-detail)
- [Submitting a Report](#submitting-a-report)
- [About](#about)

---

## Home Screen

When you open the app, the **Home** screen is shown.

<img alt="Empty Home Screen" src="https://github.com/alevy99/FuelStationsIE/blob/03654493392bfca0ed7c9a9b07fb82d6ac77f88e/img/home_empty.png" height="600">


At the top right there is an **ⓘ** button that opens the [About](#about) page.

Below the toolbar you will find two ways to find stations:

- **Select County** — pick one or more counties from a dropdown list
- **Radius slider + Near Me** — find stations around your current GPS position

No stations are loaded until you use one of these controls on the very first app run. If you chose any counties on app previous run, then they will be loaded and according stations will be shown.

---

## Finding Stations by County

Tap the **Select County** field. A popover appears listing all 26 counties of Ireland in alphabetical order.

<img alt="County Selector" src="https://github.com/alevy99/FuelStationsIE/blob/03654493392bfca0ed7c9a9b07fb82d6ac77f88e/img/county_selector.png" height="600">

Tap as many counties as you like — selected counties are highlighted with a checkmark. Tap outside the popover (or press **Done**) to confirm. The app immediately fetches stations for your selection and saves it, so next time you open the app your counties are restored automatically.

> A loading spinner appears while data is being fetched. For multiple counties this may take a few seconds.

---

## Finding Stations Near You

Use the **Radius** slider to set how far from your location to search (1–50 km), then tap **Near Me**.

<img alt="Near Me button and radius selector" src="https://github.com/alevy99/FuelStationsIE/blob/03654493392bfca0ed7c9a9b07fb82d6ac77f88e/img/nearMe.png" height="600">

The app will request permission to access your GPS location (if not already granted), then load all stations within the selected radius.

> The county selector and Near Me work independently — tapping Near Me always searches by GPS regardless of which counties are selected.

---

## Station List

After loading, matched stations appear as cards in the list.

<img alt="Stations list" src="https://github.com/alevy99/FuelStationsIE/blob/03654493392bfca0ed7c9a9b07fb82d6ac77f88e/img/home.png" height="600">

Each card shows:

| Element | Description |
|---|---|
| **Logo** | Brand logo (Circle K, Texaco, Emo, etc.). Falls back to ⛽ if unavailable. |
| **Name** | Station or brand name |
| **Address** | Street and town, if available in OpenStreetMap |
| **+ Update** | Button in the top-right corner — opens the [Report](#submitting-a-report) page directly without opening the station detail |
| **DIESEL / UNLEADED columns** | Availability status (🟢 In stock / 🔴 Out of stock) and price per litre if reported |
| **Limit badges** | ⚠ spend cap (€) and/or litre cap (L) warned by the community |
| **Report count** | How many user reports have been submitted for this station |

Tap anywhere on the card (except **+ Update**) to open the [Station Detail](#station-detail) page.

> **Note:** Fuel prices and availability are community-reported. Cards without any reported data show only the station name, logo, and address.

---

## Station Detail

Tapping a station card opens the **Station Detail** page.

<img alt="Station detail" src="https://github.com/alevy99/FuelStationsIE/blob/03654493392bfca0ed7c9a9b07fb82d6ac77f88e/img/details.png" height="600">

At the top you see:

- Large **brand logo** (or ⛽ fallback)
- **Station name** and operator name (shown below if different from the brand)
- **Unleaded / Diesel badges** — fuel types confirmed in OpenStreetMap
- **+ Update** button in the toolbar header — opens the [Report](#submitting-a-report) page

### Community Price Block

Below the hero section, a card displays the latest community-reported data:

| Field | Description |
|---|---|
| **Availability** | 🟢 In stock · 🔴 Out of stock (empty if unknown) |
| **Price per litre** | e.g. €1.900/L for Diesel, €1.800/L for Unleaded |
| **Limit badges** | ⚠ €X limit and/or XL limit if reported |
| **Report count** | Total number of user reports submitted |
| **Updated** | Date and time of the most recent report (e.g. *24 Apr, 16:16*) |

If no reports have been submitted yet, a message reads: *"No prices reported yet — be the first to report prices at this station."*

### Station Info

Below the price block, the following rows appear when data is available in OpenStreetMap:

| Row | What it shows |
|---|---|
| 📍 **Address** | Street and city |
| 📍 **Coordinates** | Precise lat/lon — tap to open the location in Google Maps |
| 🕐 **Opening Hours** | e.g. `24/7` or `Mo–Su 07:00–22:00` |
| 💳 **Payment** | Cash · Credit cards · Debit cards |
| 🔧 **Services** | Air pump · Wheelchair access · Self-service / Attended |
| 🌐 **Website** | Tappable link to the station or brand website |

Only rows with available data are displayed — missing fields are simply not shown.

---

## Submitting a Report

Tap **+ Update** on any station card in the list, or tap **+ Update** in the toolbar on the Station Detail page.

The **Report Station Status** screen opens. The station name is shown in the toolbar so you always know which station you are reporting for.

<img alt="Report page src="https://github.com/alevy99/FuelStationsIE/blob/03654493392bfca0ed7c9a9b07fb82d6ac77f88e/img/report.png" height="600">

All fields are optional — fill in whatever you know and leave the rest blank.

### Fuel Availability

For **Diesel** and **Unleaded / Petrol** separately, tap one of three buttons:

| Button | Meaning |
|---|---|
| ✓ **In Stock** | Fuel is available right now |
| ? **Unknown** | You are not sure (default state) |
| ✕ **Out** | Fuel is currently unavailable |

### Purchase Limits

If the station has imposed purchase limits, enter them here:

- **Litre cap** — maximum litres allowed per fill (e.g. 20)
- **Spend cap** — maximum spend allowed per fill in euros (e.g. 50)

Leave both blank if there are no limits.

### Prices *(optional)*

Enter the price per litre you saw on the pump display:

- **Diesel /L** — e.g. `1.899`
- **Unleaded /L** — e.g. `1.799`

Prices must be between **€1.30** and **€3.00**. If a value is outside this range, a red border appears on the input and an error message is shown. The **Submit Report** button is disabled until the value is corrected or cleared.

### Submitting

Tap the orange **Submit Report** button at the bottom of the screen. The report is sent to the server and the station card and detail page will update to reflect your submission.

> The **Submit Report** button is disabled while the request is in progress to prevent duplicate submissions. The app navigates back automatically on success.

---

## About

Tap the **ⓘ** icon in the top-right corner of the Home screen to open the **About** page.

<img alt="About page src="https://github.com/alevy99/FuelStationsIE/blob/03654493392bfca0ed7c9a9b07fb82d6ac77f88e/img/about.png" height="600">

This page explains what the app does, how it works, and lists a contact email address for bug reports or suggestions. It also notes that station location data is provided by OpenStreetMap contributors.

---

## Tips

- **Your county selection is saved** — the app restores your last selection every time you open it.
- **Near Me ignores county selection** — the radius search always uses your GPS location regardless of which counties are selected.
- **Results are capped at 40 stations** per search. Use Near Me with a smaller radius to get more relevant results in dense areas.
- **Missing fuel type badges?** The Unleaded/Diesel badges reflect OpenStreetMap data, not community reports. Their absence doesn't necessarily mean the station doesn't carry that fuel.
- **Abandoned or unnamed stations are filtered out** automatically and will not appear in the list.
- **If the Overpass API is unavailable**, the app falls back to a local cached dataset so you can still browse stations.