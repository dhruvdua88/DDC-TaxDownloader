# DDC TaxDownloader — Staff Guide

This guide is for **everyone** — no technical knowledge needed. It covers
installing the app, adding clients, and downloading 26AS / AIS / TIS.

---

## 1. Install the app

### On Windows

1. Open the download page: **https://dhruvdua88.github.io/DDC-TaxDownloader/**
2. Click **Download for Windows**. You get a file called
   `DDC-TaxDownloader-Windows.exe`.
3. Double-click the file. If Windows shows a blue **"Windows protected your
   PC"** screen, click **More info → Run anyway** (this appears because the
   app is internally made, not from the Microsoft Store — it is safe).
4. The app opens. Done — there is nothing else to install.

> The very first download of documents will take a minute longer — the app
> sets up its internal browser once. Just wait for the log to say it's ready.

### On Mac

1. Open the download page: **https://dhruvdua88.github.io/DDC-TaxDownloader/**
2. Click **Download for Mac**. You get `DDC-TaxDownloader-macOS.dmg`.
3. Double-click the `.dmg`, then **drag the app onto the Applications folder**
   shown in the window.
4. Open **Applications**, **right-click** (or hold Control and click) on
   **DDC-TaxDownloader**, choose **Open**, then click **Open** again.
   - If the Mac still refuses: open **System Settings → Privacy & Security**,
     scroll down, and click **Open Anyway** next to the app's name. This is
     needed **only the first time**.

### Both computers also need

- **Google Chrome** installed (for AIS and TIS downloads).
  Get it from <https://www.google.com/chrome/> if it's not already there.

---

## 2. Add clients

You can add clients one at a time, or many at once from Excel.

### One at a time

1. Open the app → **Assessee Master** tab.
2. Click **Add Assessee**.
3. Fill in: client name, **PAN**, and the client's **Income-tax portal
   password**.
4. Save. The password is stored **encrypted on this computer only** — it is
   never uploaded anywhere.

### Many at once (Excel import)

1. In the **Assessee Master** tab, click **Bulk Import → Download Template**.
2. Fill the Excel template — one row per client (name, PAN, portal password).
3. Click **Bulk Import → Import**, choose your filled file.
4. The app shows how many were added or skipped.

---

## 3. Download documents

### Form 26AS

1. Go to the **26AS** tab.
2. Tick the clients you want (or **Select All**).
3. Choose the **Assessment Year**.
4. Choose where to save (the output folder).
5. Click **Download**. The app logs into the portal one client at a time —
   you can watch progress in the log at the bottom.

### AIS / TIS

AIS works in two steps on the portal, and so does the app:

1. **Request** tab → tick clients → click **Request AIS**. This asks the
   portal to prepare the files (the portal needs a few minutes).
2. **Download** tab → tick the same clients → click **Download**. The app
   fetches the prepared AIS and TIS PDFs.

### Where do the files go?

In the output folder you chose, the app makes **one folder per client**
(named by PAN + name) and saves the PDFs inside, **passwords already
removed** so they open directly.

---

## 4. If something goes wrong

| Problem | Fix |
|---|---|
| "Windows protected your PC" | Click **More info → Run anyway** |
| Mac says app "can't be opened" | Right-click → Open → Open. Or System Settings → Privacy & Security → **Open Anyway** |
| AIS/TIS button does nothing | Install **Google Chrome**, then restart the app |
| A client fails to log in | Check the portal password in Assessee Master — the portal may also be asking that client to reset an expired password |
| Portal is slow / errors | The income-tax portal has busy hours; try again after some time |
| Anything else | Copy the text from the black log panel at the bottom of the app and send it to Dhruv |

---

## 5. Is this safe?

- Client passwords are stored **AES-encrypted** in a local file on your
  computer. Nothing is sent anywhere except to the official
  **incometax.gov.in** portal — exactly like logging in yourself.
- The app is open source: anyone can read every line of what it does at
  <https://github.com/dhruvdua88/DDC-TaxDownloader>.
- Credit: built on [AayDocCapio](https://github.com/dkbholusaria/AayDocCapio)
  by Deepak Bhholusaria.
