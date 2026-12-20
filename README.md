# PastryShop-Android
Android app for ordering cakes and pastries built with Kotlin, Jetpack Compose, MVVM, Retrofit, Room, and Hilt
<div align="center">

<img src="docs/screenshots/logo.png" alt="Pastry Shop Logo" width="140"/>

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
- [Roadmap](#-roadmap)
- [Documentation](#-project-documentation)
- [License](#-license)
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

| Layer | Technology | Logo |
|---|---|---|
| **Language** | Kotlin | <img src="https://skillicons.dev/icons?i=kotlin" width="28"/> |
| **UI** | Jetpack Compose + Material 3 | <img src="https://skillicons.dev/icons?i=jetpackcompose" width="28"/> |
| **Architecture** | MVVM + Repository | — |
| **Networking** | Retrofit + OkHttp + Gson | <img src="https://skillicons.dev/icons?i=retrofit" width="28"/> |
| **Local DB** | Room | <img src="https://skillicons.dev/icons?i=sqlite" width="28"/> |
| **Key-Value Storage** | DataStore | — |
| **Dependency Injection** | Dagger Hilt | <img src="https://skillicons.dev/icons?i=hilt" width="28"/> |
| **Async** | Coroutines + viewModelScope | <img src="https://skillicons.dev/icons?i=kotlin" width="28"/> |
| **Navigation** | Navigation Compose | — |
| **Build** | Gradle (Kotlin DSL) | <img src="https://skillicons.dev/icons?i=gradle" width="28"/> |
| **IDE** | Android Studio | <img src="https://skillicons.dev/icons?i=androidstudio" width="28"/> |

</div>

---

## 🏗️ Architecture

The project follows **MVVM + Repository** with a unidirectional data flow:

