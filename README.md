# GSoftly Ecommerce — Live Server Deployment Guide

**Hostinger Shared Hosting · Subdomain Setup to Installation Wizard**
*Version 1.0.0 · December 2026*

---

## Table of Contents

1. [Create the Subdomain](#1-create-the-subdomain)
2. [Set the Correct Document Root](#2-set-the-correct-document-root)
3. [Prepare Files Locally](#3-prepare-files-locally)
4. [Create MySQL Database on Hostinger](#4-create-mysql-database-on-hostinger)
5. [Upload and Extract Files](#5-upload-and-extract-files)
6. [Configure .env for Production](#6-configure-env-for-production)
7. [Set Folder Permissions](#7-set-folder-permissions)
8. [Run the Installation Wizard](#8-run-the-installation-wizard)
9. [Post-Installation](#9-post-installation)

---

## 1. Create the Subdomain

1. Log in to [hpanel.hostinger.com](https://hpanel.hostinger.com)
2. Select your website (e.g. `gsoftly.com`)
3. Go to **Domains** in the left sidebar
4. Click **+ Add subdomain**
5. Enter the subdomain name: `ecommerce`
6. In the **Document root** field, change it from the default `public_html/ecommerce` to:

```
public_html/ecommerce/public
```

7. Click **Create**

> **📝 Important:** Setting the document root to `/public/` during creation saves you from having to delete and recreate it later. If you forget and it shows `public_html/ecommerce`, delete the subdomain and recreate it with the correct path.

---

## 2. Verify the Subdomain is Connected

1. Go to **Domains** in the sidebar
2. Confirm `ecommerce.gsoftly.com` shows:
   - **Status:** ✅ Connected
   - **Opens:** `/public_html/ecommerce/public`

> **📝 Note:** After creating the subdomain it may briefly show "Domain isn't pointing." This is normal — DNS propagation takes a few minutes to a few hours. Wait and refresh. The ALIAS record in DNS Management is auto-created by Hostinger — do not edit it.

---

## 3. Prepare Files Locally

Before creating your ZIP, **delete these files** from your local project root (`C:\xampp\htdocs\GSoftly-Eccomerce\`):

| File / Folder | Reason to Remove |
|---|---|
| `.env copy- backup` | Contains local DB credentials — sensitive |
| `database.zip` | Old backup file — not needed |
| `Ecommerce_raw file.zip` | Old zip — not needed |
| `Logo.zip` | Old zip — not needed |
| `testamt.php` | Test file — security risk on live server |
| `SOFTWARE_AUDIT.md` | Internal document — should not be public |

Also clean `storage/app/public/` — these are test images from local development. You can empty the subfolders (banners, products, brands, etc.) but keep the `.htaccess` file inside.

**Keep everything else**, including:
- `vendor/` (all Composer dependencies)
- `public/` (web entry point)
- `app/`, `routes/`, `config/`, `database/`, `resources/`, `storage/`
- `.env` (you will edit it on the server)
- `artisan`, `composer.json`, `composer.lock`

Then **ZIP the entire project folder**.

---

## 4. Create MySQL Database on Hostinger

1. In Hostinger sidebar → **Databases** → **MySQL Databases**
2. Click **Create a new MySQL database**
3. Fill in:
   - **Database name** — e.g. `gsoftly_store`
   - **Username** — e.g. `gsoftly_user`
   - **Password** — a strong password
4. Click **Create**
5. Note down all three values — you will need them for `.env`

> **📝 Note:** Hostinger prepends your account ID to the database name and username (e.g. `u617997263_gsoftly_store`). Use the full prefixed names in your `.env`.

---

## 5. Upload and Extract Files

1. In Hostinger sidebar → **Files** → **File Manager**
2. Navigate to `/public_html/ecommerce/`
3. Delete the existing `default.php` placeholder file
4. Click the **Upload** button (↑ icon) and upload your ZIP file
5. Once uploaded, right-click the ZIP → **Extract**
6. Verify the extracted files land **directly** in `/public_html/ecommerce/` — you should see:

```
/public_html/ecommerce/
    app/
    bootstrap/
    config/
    database/
    public/          ← Hostinger serves this as web root
    resources/
    routes/
    storage/
    vendor/
    .env
    artisan
    composer.json
```

> **⚠ Watch out:** If the ZIP extracts into a subfolder like `/public_html/ecommerce/GSoftly-Eccomerce/`, move all contents up one level so they sit directly in `/public_html/ecommerce/`.

---

## 6. Configure .env for Production

1. In File Manager, find `.env` inside `/public_html/ecommerce/`
2. Right-click it → **Edit**
3. Update the following values:

```env
APP_NAME="GSoftly Ecommerce"
APP_ENV=production
APP_DEBUG=false
APP_URL=https://ecommerce.gsoftly.com

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=u617997263_gsoftly_store
DB_USERNAME=u617997263_gsoftly_user
DB_PASSWORD=your_database_password

SESSION_DRIVER=file
CACHE_STORE=file
QUEUE_CONNECTION=sync
```

4. Save the file

> **📝 Note:** `DB_HOST` on Hostinger shared hosting is `127.0.0.1`. Use the full prefixed database name and username from Step 4. Set `APP_DEBUG=false` on live — never leave it `true` in production.

---

## 7. Set Folder Permissions

In File Manager:

1. Right-click the `storage/` folder → **Permissions** → set to `775`
2. Right-click `bootstrap/cache/` → **Permissions** → set to `775`
3. Right-click the project root `/public_html/ecommerce/` → **Permissions** → set to `755` (needs to be writable for `installed.lock`)

> **⚠ Permissions:** If the Requirements step in the wizard shows storage as not writable, the above fixes it. The project root also needs write access so the wizard can create the `installed.lock` file at the end.

---

## 8. Run the Installation Wizard

Open your browser and navigate to:

```
https://ecommerce.gsoftly.com/install
```

Walk through all 6 steps:

### Step 1 — Requirements Check
All items must show a green checkmark. If any fail, check that PHP extensions are enabled on the hosting plan.

### Step 2 — Database Connection
Enter your live database credentials:

| Field | Value |
|---|---|
| Database Host | `127.0.0.1` |
| Port | `3306` |
| Database Name | your Hostinger database name |
| Username | your Hostinger database username |
| Password | your database password |

Click **Test Connection** first, then **Next**.

### Step 3 — Store Setup
Enter your real store information:
- Store Name
- Store Email
- Currency
- Timezone

### Step 4 — Admin Account
Create the super-admin account. Write down the email and password.

### Step 5 — License Activation
Enter your product key:
```
GSFT-XXXX-XXXX-XXXX
```

> **📝 Note:** Use your real purchase key from Gumroad / Lemon Squeezy for the live server.

### Step 6 — Done
Click **Activate & Finish**. The wizard will:
- Run all database migrations
- Seed roles and permissions
- Create the admin account
- Write `installed.lock` to lock the wizard
- Auto-login and redirect to the Super Admin Dashboard

---

## 9. Post-Installation

After landing in the dashboard, go to **Admin → Settings** and fill in:

| Setting | Description |
|---|---|
| Store Phone | Shown in site header and footer |
| Store Address | Shown in footer contact info |
| WhatsApp Number | WhatsApp chat button on storefront |
| bKash Number | Mobile payment at checkout |
| Nagad Number | Mobile payment at checkout |
| Bank Details 1 & 2 | Bank transfer at checkout |
| Brand Colors | Primary / secondary / background colour |
| Logo | Upload your store logo |
| Social Media Links | Footer social icons |

---

## Reinstall / Reset (if needed)

To wipe and redo the installation:

1. In File Manager, delete `/public_html/ecommerce/installed.lock`
2. Go to **Databases** → drop all tables from your database (or delete and recreate the database)
3. Visit `https://ecommerce.gsoftly.com/install` again

> **📝 Note:** The `.env` file does not need to be reset. The wizard overwrites `APP_NAME`, `MAIL_FROM_ADDRESS`, and `APP_TIMEZONE` automatically.

---

## Troubleshooting

| Problem | Solution |
|---|---|
| "Domain isn't pointing" after creating subdomain | Wait 15 min – 2 hours for DNS propagation. Check document root is set to `public_html/ecommerce/public`. |
| ALIAS record Type field empty when editing | Known Hostinger UI bug for ALIAS records. Do not edit it — it is auto-managed by Hostinger. |
| 500 error on /install | Check `storage/logs/laravel.log` via File Manager. Usually a missing PHP extension or wrong DB credentials. |
| "Session expired" mid-wizard | Confirm `SESSION_DRIVER=file` in `.env` — the DB driver cannot work before the database is set up. |
| Database connection fails | Use `127.0.0.1` not `localhost`. Verify DB name and username include the Hostinger account prefix. |
| storage/ not writable | Set permissions to `775` on `storage/` and `bootstrap/cache/` via File Manager. |
| Files extracted into subfolder | Move all contents from the subfolder up one level into `/public_html/ecommerce/` directly. |
| White screen after install | Run `php artisan optimize:clear` via Hostinger Terminal or SSH. |

---

*GSoftly Ecommerce · Live Deployment Guide · v1.0.0 · December 2026*
