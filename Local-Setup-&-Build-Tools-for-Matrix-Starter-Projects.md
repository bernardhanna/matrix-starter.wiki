Nice, that makes sense – close out Page 2 with “OK, you’ve got it building locally, now commit it back to the project repo”.

Here’s the **updated Page 2** with a final section about committing to the repo.

You can paste this straight into your wiki.

---

# Local Setup & Build Tools for Matrix Starter Projects

This page continues from **“Using Matrix Starter for New Projects (Git + Plesk Workflow)”** and assumes:

* You’ve already created a **project repo** based on `matrix-starter`.
* You’ve **cloned** that project locally.
* You’re in the **project root** (theme folder) in your terminal.

---

### 2.3 Install PHP Dependencies

From the **project root** (where `composer.json` lives), install PHP dependencies:

```bash
composer install
```

If `composer` is not found:

* Install it from [[getcomposer.org](https://getcomposer.org/)](https://getcomposer.org/).
* Make sure `composer` is available on your system `PATH`.

---

### 2.4 Install JavaScript Dependencies

Still in the **project root**, install JavaScript dependencies:

```bash
npm install
```

If you see errors, check your Node.js setup:

```bash
node -v
npm -v
```

Use a stable / LTS version of Node.js (via `nvm` or similar) for best results.

---

### 2.5 Configure `.env` (WordPress Path)

Matrix Starter uses a `.env` file so its scripts know where your **WordPress root** is.

1. Copy the example env file:

   ```bash
   cp .env.example .env
   ```

2. Open `.env` in your editor and set `WP_PATH` to the **WordPress root directory**, i.e. the folder that contains `wp-config.php` / `wp-load.php`.

   Example (Local by Flywheel):

   ```bash
   # Path to your WordPress root
   # e.g. Local by Flywheel:
   WP_PATH="/Users/yourname/Local Sites/your-site/app/public"
   ```

**Important notes:**

* If the path contains spaces, keep it wrapped in quotes (`"..."`).
* The tooling only **reads** `.env`; it does **not** modify or delete it.

---

### 2.6 Run the Development Build (Watchers)

For local development with Tailwind CSS, JS bundling, and automatic rebuilding, run:

```bash
npm run dev
```

This will:

* Compile Tailwind CSS
* Bundle JavaScript
* Watch for file changes
* Run a dev server / hot reloading (depending on your setup)

Keep this command running in a terminal while you work on the theme.

---

### 2.7 Build Assets for Production

When you’re ready to generate optimized assets (e.g. before committing or deploying):

```bash
npm run build
```

This creates a production build of the CSS and JS in the theme’s build directory, ready to be deployed (e.g. via Plesk as described in Page 1).

---

### 2.8 Commit and Push Your Changes

Once everything is installed and building correctly, commit your project-specific changes to your **project repo**:

1. Check the current status:

   ```bash
   git status
   ```

2. Stage new and modified files:

   ```bash
   git add .
   ```

3. Commit with a clear message:

   ```bash
   git commit -m "Initial project setup based on Matrix Starter"
   ```

4. Push to the remote project repo (usually `origin` / `main`):

   ```bash
   git push origin main
   ```

   > Use `master` instead of `main` if that’s your default branch.

Your project repo now contains:

* The cloned Matrix Starter–based theme
* Your `.env` and dependency setup
* Built assets (if you chose to commit them, depending on your workflow)

On **Page 1**, you’ll have already wired this repo into Plesk; once you push, Plesk can automatically pull and deploy the latest version of your theme.