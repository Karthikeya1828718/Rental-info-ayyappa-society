# HydStay Live CRM — Google Sheets Rental & PG Inventory Portal

A lightweight, single-file (`index.html`) web application for managing rental flats and PG/coliving properties using **Google Sheets** and **Google Apps Script** as a free, real-time backend database—with zero servers, zero external dependencies, and instant mobile deployment.

---

## ✨ Key Features

- **Live Two-Way Google Sheets Sync:** Reads properties directly from a Google Sheet and writes new listings or status updates back in real time.
- **Vacant & Closed Inventory Tabs:** Automatically separates properties into **✅ Vacant List** and **🔒 Closed / Rented List** with live counters.
- **One-Click Status Toggle:** Tick or untick **Mark as Closed / Rented** on any property card to immediately update the `status` column in Google Sheets without CORS redirect failures.
- **Instant Search & Filtering:** Filter properties in real time by road, landmark, building name, phone number, property type (`1RK`, `1BHK`, `2BHK`, `3BHK`, `PG / Coliving`), and maximum monthly rent.
- **Direct Owner & Watchman Actions:** Displays primary and alternate contact numbers for both owners and watchmen/caretakers with one-tap **📞 Call** (`tel:`) and **💬 WhatsApp** (`wa.me`) buttons.
- **Add Property Form:** Built-in form to log new flats or PGs—including rent, maintenance, deposit, allowed tenants, brokerage payout, walkthrough video link, and key/lift notes—directly into Google Sheets.
- **Smart Header Matching:** Automatically maps Google Sheet columns regardless of capitalization or spacing.

---

## 🛠️ Tech Stack

- **Frontend:** Vanilla HTML5, CSS3 (Responsive Grid & CSS Variables), Vanilla JavaScript (`Fetch API`)
- **Backend & Database:** Google Sheets + Google Apps Script Web App (`doGet` & `doPost`)
- **Hosting:** Works locally in any browser or free on **GitHub Pages** / **Vercel** / **Netlify**

---

## 🚀 Setup & Deployment Guide

### Step 1: Prepare Your Google Sheet
1. Create a new [Google Sheet](https://sheets.google.com).
2. Rename the bottom sheet tab to **`Properties`** (or leave it as the first tab—the script automatically falls back to the first tab).
3. *(Optional)* Add headers in Row 1, or let the Apps Script create them automatically when you add your first property:
   ```text
   timestamp | area | road | building | type | status | furnishing | rent | maintenance | deposit | allowed | watchmanname | watchmanphone1 | watchmanphone2 | ownername | ownerphone1 | ownerphone2 | brokerage | videolink | notes
   ```

### Step 2: Deploy Google Apps Script
1. In your Google Sheet, click **Extensions → Apps Script**.
2. Delete any default code in `Code.gs` and paste the **v4 Apps Script Code** (available inside the **🛠️ v4 Apps Script Code** tab of `index.html`).
3. Click **Save** (`Ctrl + S`).
4. Click **Deploy → New deployment**.
5. Click the gear icon (**⚙️**) next to *Select type* and choose **Web app**.
6. Configure the deployment settings:
   - **Description:** `HydStay CRM v4`
   - **Execute as:** `Me`
   - **Who has access:** `Anyone`
7. Click **Deploy**, authorize permissions if prompted, and copy the **Web app URL** (the link ending in **`/exec`**).

> **Note:** Whenever you edit the Apps Script code later, you must click **Deploy → Manage deployments → Edit (✏️) → Version: New version → Deploy** so your `/exec` URL serves the updated script.

### Step 3: Connect `index.html`
1. Open `index.html` in a code editor (or Notepad / VS Code).
2. Find `SCRIPT_URL` inside the `<script>` tag near the bottom:
   ```javascript
   const SCRIPT_URL = "PASTE_YOUR_WEB_APP_URL_HERE";
   ```
3. Replace `"PASTE_YOUR_WEB_APP_URL_HERE"` with your **`/exec`** Web App URL and save the file.

### Step 4: Host on GitHub Pages (Optional)
1. Upload `index.html` and `README.md` to a GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` (or `master`) and `/ (root)`, and click **Save**.
4. Your live CRM will be accessible from your phone or laptop via your GitHub Pages URL.

---

## 📁 Project Structure

```text
├── index.html   # Complete frontend UI, filters, form, and built-in Apps Script reference
└── README.md    # Project documentation and setup instructions
```

---

## 📄 License

This project is open-source and free to customize for personal or brokerage use.
