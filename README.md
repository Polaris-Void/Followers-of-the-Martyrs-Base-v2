English | [فارسی](README.FA.md)

# Followers of the Martyrs Base — Member Registration & Management (Version 2)

A lightweight, single-file static web app for member registration and management of a cultural base, shipped with demo data. The whole application — markup, styles, logic and storage — lives in one `index.html` file.

---

## ✨ Features

- **📄 Single-File App:** one `index.html` file, no build step, no dependencies and no server.
- **🗂️ Client-Side Storage:** members, join requests, messages and content are kept in the browser's `localStorage`.
- **👥 Member Registration & Sign-In:** registration form, sign-in, member profile and password change.
- **🛠️ Admin Panel:** manage members, join requests, messages, news, events, polls and memories.
- **🏛️ Redesigned Landing Page:** programs, activity reports, memories, events, news, channel, join form with tracking code, voices, FAQ and contact sections.
- **📅 Persian (Jalali) Dates:** dates are rendered in the Persian calendar with Persian digits.
- **🌐 Persian RTL Interface:** right-to-left layout with a Persian font stack.

---

## 🔗 Version 1 and Version 2

This repository is **version 2**, the updated version of **[Followers-of-the-Martyrs-Base](https://github.com/Polaris-Void/Followers-of-the-Martyrs-Base)** (version 1). Version 2 keeps the same client-side model and admin panel and adds the redesigned landing page sections listed above. Use this version for new work; version 1 is kept for reference.

---

## 🚀 How to Use

1. Download or clone this repository.
2. Open `index.html` in a modern browser (a double-click is enough).
3. Sign in with the demo administrator account listed below to explore the admin panel.
4. All changes are stored in the `localStorage` of the browser profile you use.

---

## ⚠️ Demo / Security Note

- Authentication is **entirely client-side** and based on `localStorage`. There is no server-side verification, so anyone with access to the browser profile — or to the file itself — can read or change the stored data.
- The default administrator account is **`admin`** with the password **`rahrovan1404`**, and **all sample users share the same password**.
- This is **demonstrative, not secure**. Before any real use, remove or replace the default credentials, replace the sample data, and establish real account management (server-side authentication and authorization).
- The sample content in this repository is demo data and must be replaced before real use.

---

## 💻 System Requirements

- A modern web browser (Chrome, Edge, Firefox or Brave).
- No installation, no dependencies and no internet connection required.
