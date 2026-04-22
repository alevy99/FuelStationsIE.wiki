# ⛽ Fuel Stations in Ireland Finder App

## 📌 Overview

This project is a web/mobile application that uses the **Overpass API** (OpenStreetMap data) to retrieve and display a list of fuel stations.

The application allows users to search for fuel stations either by selecting a county or by using their current location with a configurable search radius.

If the Overpass API is unavailable, the application automatically falls back to a stored JSON dataset (`jsonBlob`) to ensure continued functionality.

---

## 🔍 Search Features

Users can search for fuel stations in two ways:

### 1. Search by County
- Select a county from a dropdown list
- The app queries fuel stations within the selected administrative region

### 2. Search by Current Location
- Uses the user's current geographic position
- A radius (in kilometers) can be selected to define the search area
- Returns all fuel stations within the selected radius

---

## 📊 Data Source & Fallback

- Primary data source: Overpass API (OpenStreetMap)
- Fallback source: Using JSON blob (`jsonBlob`)

If the API request fails or the server is unavailable, the application automatically switches to the fallback dataset to ensure a smooth user experience.

---

## ⛽ Station List

Search results are displayed as a list of fuel stations.

Each station item is clickable and navigates to a detailed station view page.

---

## 📄 Station Details Page

Each fuel station contains detailed information (when available), including:

### 🏷️ Basic Information
- Station name
- Operator

### 📍 Location
- Address
- Coordinates  
  - Clicking coordinates opens the location in Google Maps

---

## ⛽ Fuel Availability
- Diesel availability
- Petrol (gasoline) availability

---

## ⏰ Opening Hours
- Operating hours (if provided by data source)

---

## 💳 Payment Methods
- Accepted payment options

---

## 🛠️ Additional Services
May include:
- Compressed air availability
- Wheelchair accessibility
- Self-service availability

---

## 🌐 Website
- Station website link (if available)
- Opens in a new browser tab when clicked

---

## 🧠 Summary

This application provides a fast and flexible way to discover fuel stations using live OpenStreetMap data with a robust offline fallback mechanism, ensuring reliability even when external services are unavailable.
