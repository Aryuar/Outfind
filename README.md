# OUTFIND - AI Powered Smart Wardrobe & Travel Assistant

## 📱 Project Overview
**OUTFIND** is a mobile application designed to solve the daily struggle of "What should I wear today?". Unlike traditional wardrobe apps, OUTFIND uses **Google Gemini AI** to automatically analyze and categorize user's clothes and suggests outfits based on real-time weather data fetched from **Open-Meteo**.

Additionally, it features a **Travel Packer** module that generates a customized packing list based on the weather forecast of the destination city.

**Target Audience:** People who want to organize their closet digitally, save time in the morning, and pack efficiently for trips.

---

## 🚀 Key Features

### 1. AI-Powered Closet Organizer
- Users can upload photos of their clothes.
- **Gemini 2.5 Flash AI** analyzes the image to automatically detect the **Category** (Top, Bottom, Shoes, Outer) and suitable **Weather Tags** (Cold, Mild, Warm, Rainy).
- Saves manual data entry time.

### 2. Dynamic Weather-Based Outfit Suggestions
- The Home screen fetches real-time weather data for the user's current city.
- Suggests a complete outfit (Top + Bottom + Outer + Shoes) from the user's closet that matches the current temperature and conditions.
- **"Shuffle"** feature allows users to see alternative combinations for the same weather.

### 3. Smart Travel Packing List
- Users enter a destination city and travel dates.
- The app fetches the historical/forecast weather for those specific dates.
- Generates a quantified packing list (e.g., "3x T-shirts, 1x Raincoat") based on the dominant weather conditions of the trip.

---

## 🛠 Tech Stack & Architecture

This project is built using **React Native** with **Expo**.

- **Core Framework:** React Native 0.81 (Expo SDK 54)
- **Language:** TypeScript
- **AI Service:** Google Gemini API (`gemini-2.5-flash-image`)
- **Weather Data:** Open-Meteo API (Geocoding & Forecast)
- **Local Storage:** AsyncStorage (for persisting closet data and cities)
- **Styling:** StyleSheet & Expo Linear Gradient
- **Navigation:** React Navigation (Bottom Tabs)
- **Device Features:** Expo Image Picker (Camera/Gallery), Expo File System

---

## ⚙️ Getting Started

**Requirements:** Node.js, and the [Expo Go](https://expo.dev/go) app on your phone (or an Android/iOS emulator).

1. Clone the repo and install dependencies:

   ```bash
   git clone https://github.com/Aryuar/Outfind.git
   cd Outfind
   npm install
   ```

2. Get a free API key from [Google AI Studio](https://aistudio.google.com/apikey) and create a `.env` file in the project root:

   ```env
   EXPO_PUBLIC_GEMINI_API_KEY=your_api_key_here
   ```

   Open-Meteo does not require an API key.

3. Start the app and scan the QR code with Expo Go:

   ```bash
   npx expo start
   ```

> Note: the app's interface is in Turkish.

---

## 📸 Screenshots

<img width="1691" height="847" alt="image" src="https://github.com/user-attachments/assets/4c5531d5-1c07-4ead-9dff-f526feb3ee18" />
<img width="957" height="2048" alt="image" src="https://github.com/user-attachments/assets/f277caa9-682b-4a08-93a4-356c2f035c8f" />
<img width="957" height="2048" alt="image" src="https://github.com/user-attachments/assets/355b2b1b-7273-4970-ae69-a5ad1d252ae7" />
<img width="957" height="2048" alt="image" src="https://github.com/user-attachments/assets/11fccb6c-ee77-4b32-b8a5-0e4414d1c854" />
<img width="957" height="2048" alt="image" src="https://github.com/user-attachments/assets/f75e5e60-879c-4886-abfd-40189288574e" />
<img width="957" height="2048" alt="image" src="https://github.com/user-attachments/assets/9846d871-af75-4da2-ac88-58999429cb85" />
