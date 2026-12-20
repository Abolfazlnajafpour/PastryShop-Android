# PastryShop-Android
Android app for ordering cakes and pastries built with Kotlin, Jetpack Compose, MVVM, Retrofit, Room, and Hilt
<div align="center">
   
# 🍰 Pastry Shop

### Android Cake & Pastry Ordering App

**A modern Android application for ordering cakes and pastries — including fully customizable cake orders.**

[![Kotlin](https://img.shields.io/badge/Kotlin-1.9+-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Android](https://img.shields.io/badge/Android-API%20<MIN_API>+-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com/)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)](https://developer.android.com/jetpack/compose)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

[![GitHub stars](https://img.shields.io/github/stars/<username>/<repo-name>?style=social)](https://github.com/<username>/<repo-name>/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/<username>/<repo-name>?style=social)](https://github.com/<username>/<repo-name>/network/members)
[![GitHub last commit](https://img.shields.io/github/last-commit/<username>/<repo-name>?style=flat-square)](https://github.com/<username>/<repo-name>/commits)

</div>

---

## 📖 Table of Contents

- [About the Project](#-about-the-project)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Project Structure](#-project-structure)
- [Screenshots](#-screenshots)
- [Getting Started](#-getting-started)
- [Limitations](#-current-version-limitations)
- [Documentation](#-project-documentation)
- [Author](#-author)

---

## 📱 About the Project

**Pastry Shop** is an Android application built as a bachelor's project at **Shahrekord University**. It provides a complete online ordering experience for cakes and pastries, with a special focus on **custom cake orders** where users can specify weight, flavor, design, number of tiers, delivery time, notes, and a custom image.

The project is designed with a clean, layered architecture (MVVM + Repository) to be **educational, maintainable, and extensible**.

> **Student:** Abolfazl Najafpour  
> **Student ID:** 4011406157  
> **Supervisor:** Dr. Abbas Hori  
> **University:** Shahrekord University — Faculty of Engineering — Department of Computer Engineering

---

## ✨ Features

| Category | Features |
|---|---|
| 🔐 **Authentication** | Login with mobile number + SMS verification code, persistent login state, logout |
| 🛍️ **Catalog** | Product listing, categories, new arrivals, popular items, special offers |
| 📄 **Product Details** | Images, description, ingredients, ratings, reviews, add to cart / favorites |
| 🛒 **Shopping Cart** | Add, update quantity, remove items, total price and discounts (stored in Room) |
| ❤️ **Favorites** | Save and manage favorite products locally |
| ⭐ **Reviews** | Submit ratings and text reviews via API |
| 📍 **Address & Delivery** | Save/select addresses, choose courier or in-person pickup |
| 🎂 **Custom Cake** | Weight, flavor, design, tiers, delivery time, notes, custom image |
| 🔔 **Notifications** | Receive and display notifications from the server |
| 📦 **Order Tracking** | Awaiting payment → Under review → Preparing → Delivered |
| 👤 **Profile** | Account info, addresses, favorites, notifications, logout |

---

## 🛠️ Tech Stack

<div align="center">

| Layer | Technology |
|---|---|
| **Language** | Kotlin |
| **UI** | Jetpack Compose + Material 3 | 
| **Architecture** | MVVM + Repository | — |
| **Networking** | Retrofit + OkHttp + Gson |
| **Local DB** | Room | 
| **Key-Value Storage** | DataStore | — |
| **Dependency Injection** | Dagger Hilt |
| **Async** | Coroutines + viewModelScope |
| **Navigation** | Navigation Compose | 
| **Build** | Gradle (Kotlin DSL) | 
| **IDE** | Android Studio | 

</div>

---

## 🏗️ Architecture


│ UI Layer │
│ Jetpack Compose + Material 3 │



│
▼



│ ViewModel Layer │
│ HomeViewModel · ShopViewModel · ProductDetail... │


│
▼


│ Repository Layer │
│ HomeRepository · ShopRepository · ProductDetail... │



│ 
▼



│ Remote Source │ │ Local Source │
│ Retrofit + OkHttp + API │ │ Room + DataStore │


---

## 📸 Screenshots

<div align="center">

| Home | | Product Details |
|:---:|:---:|:---:|
| <img src="https://github.com/user-attachments/assets/c671462f-22b6-49ad-8a9d-5b6c706012f3" width="260" alt="Home"/> | &nbsp;&nbsp;&nbsp;&nbsp; | <img src="https://github.com/user-attachments/assets/ac40229b-e864-48dc-bd6b-3fa122dcd231" width="260" alt="Product Details"/> |

| Custom Cake | | Shopping Cart |
|:---:|:---:|:---:|
| <img src="https://github.com/user-attachments/assets/e879b93e-f9e8-4421-9748-5764281d33ad" width="260" alt="Custom Cake"/> | &nbsp;&nbsp;&nbsp;&nbsp; | <img src="https://github.com/user-attachments/assets/80134d89-688b-45b4-a308-af083e13ebd2" width="260" alt="Shopping Cart"/> |

| Address & Delivery | | Profile |
|:---:|:---:|:---:|
| <img src="https://github.com/user-attachments/assets/2c37f3f2-4853-4cb0-8116-aa83852374d7" width="260" alt="Address & Delivery"/> | &nbsp;&nbsp;&nbsp;&nbsp; | <img src="https://github.com/user-attachments/assets/4134c7f3-92db-4bb1-ae6f-a94f896bc30c" width="260" alt="Profile"/> |

</div>

## 🚀 Getting Started

### Prerequisites

- **Android Studio** Hedgehog (2023.1.1) or newer
- **JDK 17**
- **Android SDK** with minimum API level **<MIN_API>**
- An emulator or physical Android device

## ⚠️ Current Version Limitations

This version was built primarily for **educational purposes**. The following features are intentionally not implemented yet:

| Limitation | Details |
|---|---|
| ❌ **No real payment** | No payment gateway or bank integration; the "awaiting payment" status is displayed only. |
| ❌ **No order cancellation** | Users cannot cancel a placed order in this version. |
| ❌ **No search / filter / sort** | Product search, filtering, and sorting are not available. |
| ❌ **No review replies** | Users can submit reviews and ratings, but replying to reviews is not supported. |
| ⚠️ **Backend dependency** | The app requires a running backend API for products, authentication, addresses, notifications, and orders. |

> These items are planned as future improvements — see the [Roadmap](#-roadmap) section.


## 👤 Author

<div align="center">

**Abolfazl Najafpour**

Shahrekord University — Faculty of Engineering — Department of Computer Engineering

[![GitHub](https://img.shields.io/badge/GitHub-<username>-181717?style=for-the-badge&logo=github)](https://github.com/<username>)
[![Email](https://img.shields.io/badge/Email-<your.email>@example.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:<your.email>@example.com)

**Supervisor:** Dr. Abbas Hori  
**Student ID:** 4011406157

</div>

---

<div align="center">

**⭐ If you found this project useful, please consider giving it a star!**

Made with ❤️ and Kotlin

</div>

