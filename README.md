# PastryShop-Android
Android app for ordering cakes and pastries built with Kotlin, Jetpack Compose, MVVM, Retrofit, Room, and Hilt
# 🍰 Pastry Shop — Android Cake & Pastry Ordering App

Bachelor's Project — Shahrekord University, Faculty of Engineering, Department of Computer Engineering

**Student:** Abolfazl Najafpour  
**Student ID:** 4011406157  
**Supervisor:** Dr. Abbas Hori

---

## 📱 About the Project

An Android application for ordering cakes and pastries online. In addition to displaying ready-made products, it supports **custom cake ordering** (weight, flavor, design, number of tiers, delivery time, notes, and a custom image).

### Key Features

- 🔐 Login with mobile number and SMS verification code
- 🛍️ Product and category browsing
- 📄 Product detail page with ingredients, ratings, and reviews
- 🛒 Shopping cart with quantity management and removal
- ❤️ Favorites (stored locally)
- ⭐ Review and rating submission
- 📍 Address management and delivery method (courier / in-person pickup)
- 🎂 Custom cake ordering
- 🔔 Notifications received from the server
- 📦 Order status tracking (awaiting payment, under review, preparing, delivered)
- 👤 User profile and logout

---

## 🏗️ Architecture & Tech Stack

| Layer | Technology / Approach |
|---|---|
| Language | Kotlin |
| UI | Jetpack Compose + Material 3 |
| Architecture | MVVM + Repository |
| Networking | Retrofit + OkHttp + Gson |
| Local storage | Room |
| Simple local data | DataStore |
| Dependency injection | Dagger Hilt |
| Async operations | Coroutines + viewModelScope |
| Navigation | Navigation Compose |

## Data Flow
