
# Using Matrix Starter for New Projects (Git + Plesk Workflow)

This document explains how to:

1. Create a **new project theme** from `matrix-starter`.
2. Keep `matrix-starter` wired in as `upstream` so you can pull updates later.
3. Deploy the project theme via **Plesk Git** into a WordPress install.

---

## 1. Repositories Used

* **Matrix Starter (this repo)**
  `https://github.com/bernardhanna/matrix-starter`

* **Project theme repo (one per site)**
  Example:
  `https://github.com/bernardhanna/kes`
  or any other repo you create per client/site.

The idea is:

* `matrix-starter` stays clean and generic.
* Each project has its own repo that *started* from `matrix-starter`.
* You can still pull updates from `matrix-starter` when needed.

---

## 2. Prerequisites

* Git installed locally.
* GitHub access (or whatever VCS you use).
* Access to Plesk for the target site (e.g. `project.s1.matrix-test.com`).
* Plesk **Git** extension enabled.

---

## 3. Create a New Project from Matrix Starter

### 3.1 Clone Matrix Starter Locally

Pick a local folder name that matches the project:

```bash
cd ~/public/wp-content/theme   # or wherever you keep projects

git clone https://github.com/bernardhanna/matrix-starter.git 
cd matrix-starter
```

At this point:

* The code is from `matrix-starter`.
* The remote `origin` still points at `matrix-starter` (we’ll change that in a moment).

Check:

```bash
git remote -v
```

You should see:

```text
origin  https://github.com/bernardhanna/matrix-starter.git (fetch)
origin  https://github.com/bernardhanna/matrix-starter.git (push)
```

---

### 3.2 Create a New Project Repo on GitHub

In GitHub:

1. Click **New repository**.
2. Name it something like `kes`, `client-x-theme`, etc.
3. Leave it **empty** (no README, no `.gitignore`, no license).
4. Create the repo.

You’ll get a URL like:

* `https://github.com/bernardhanna/kes.git` (HTTPS)
  or
* `git@github.com:bernardhanna/kes.git` (SSH)

---

### 3.3 Rewire Remotes: `upstream` = Matrix Starter, `origin` = Project

In your local `project-theme` directory:

1. Rename the current `origin` (which currently points to `matrix-starter`) → `upstream`:

   ```bash
   git remote rename origin upstream
   ```

2. Add your **project** repo as the new `origin`:

   ```bash
   # HTTPS example
   git remote add origin https://github.com/bernardhanna/kes.git

   # or, SSH example
   # git remote add origin git@github.com:bernardhanna/kes.git
   ```

3. Confirm:

   ```bash
   git remote -v
   ```

   You should now see:

   ```text
   origin   https://github.com/bernardhanna/kes.git (fetch)
   origin   https://github.com/bernardhanna/kes.git (push)
   upstream https://github.com/bernardhanna/matrix-starter.git (fetch)
   upstream https://github.com/bernardhanna/matrix-starter.git (push)
   ```

From now on:

* `origin` = project repo (where you push your work for that site).
* `upstream` = `matrix-starter` (where you can pull generic updates from).

---

### 3.4 Push the Project Theme to Its Repo

Make sure everything is committed:

```bash
git status
# if needed:
git add .
git commit -m "Initial project theme based on Matrix Starter"
```

Then push (assuming the default branch is `main`; use `master` if that’s what you have):

```bash
git push -u origin main
```

Your project theme is now:

* Its **own repo** (`bernardhanna/kes` in the example)
* Still connected to `matrix-starter` as `upstream`

---

## 4. Updating From Matrix Starter Later (Optional)

If you update `matrix-starter` and want to pull those improvements into a project:

1. In the project theme folder:

   ```bash
   git fetch upstream
   ```

2. Merge the `matrix-starter` branch into your project branch:

   ```bash
   git merge upstream/main   # or upstream/master
   ```

3. Resolve conflicts (if any), test locally.

4. Push the updated project:

   ```bash
   git push origin main
   ```

---

## 5. Deploying a Matrix Starter–Based Theme via Plesk

The typical setup:

* WordPress lives under the document root, e.g.:
  `/var/www/vhosts/matrix-test.com/project.s1.matrix-test.com/httpdocs`
* The theme lives at:
  `wp-content/themes/<theme-folder>`

You can keep the folder name as `matrix-starter` or rename it to the project slug (e.g. `kes`), as long as your Git deployment path matches.

### 5.1 Open Git in Plesk

1. Log into **Plesk**.
2. Go to **Websites & Domains**.
3. Select the site, e.g. `project.s1.matrix-test.com`.
4. Click **Git**.

---

### 5.2 Add the Project Repo

1. Click **Add Repository**.

2. Choose **“Remote Git hosting”**.

3. Use the **project repo URL**, e.g.:

   ```text
   https://github.com/bernardhanna/kes.git
   ```

   or

   ```text
   git@github.com:bernardhanna/kes.git
   ```

4. Set the **branch** to deploy (e.g. `main`).

5. Choose deployment mode:

   * **Automatically deploy on push** (recommended)
   * Or manual deploy if you want more control

Plesk may display a **webhook URL** – keep it handy if GitHub needs it.

---

### 5.3 Set the Deployment Path

In the Git settings in Plesk:

* The site **document root** is usually:

```text
/project.s1.matrix-test.com/httpdocs/wp-content/themes/matrix-starter
```

  or, if you renamed the theme folder:

  ```text
 /project.s1.matrix-test.com/wp-content/themes/kes
  ```

Plesk will then deploy your project theme repo into:

```text
/project.s1.matrix-test.com/httpdocs/wp-content/themes/<theme-folder>
```

---

### 5.4 Configure Webhook (if using auto-deploy)

## Where to find the Payload URL in Plesk

On the Plesk side:

1. Log into **Plesk**.
2. Go to **Websites & Domains**.
3. Click the domain/subdomain:
   `paul-tobin.s1.matrix-test.com`
4. Click **Git**.
5. Click the repo you set up (the little card with branch + path).
6. In the repo settings screen, look for something labelled like:

   * **“Webhook URL”**
   * **“URL to trigger pulling from the repository”**
   * **“Use this URL in your remote Git hosting for webhooks”**

## SET UP WEBHOOK IN GITHUB

1. In GitHub, go to your **project repo** (e.g. `bernardhanna/kes`).
2. Go to **Settings → Webhooks → Add webhook**.
3. Set:

   * **Payload URL**: the URL from Plesk EG:https://upbeat-hugle.164-92-198-42.plesk.page:8443/modules/git/public/web-hook.php?uuid=779c6b01-4c62-6e1b-b3a8-02d9c42ab62d 
   * **Content type**: `application/json`.
   * **Events**: “Just the push event”.
4. Save.

Now every `git push origin main` will trigger Plesk to pull and deploy.

---

## 6. Developer Workflow (Summary)

For each site using Matrix Starter:

1. Clone `matrix-starter` → new local folder.

2. Create a new project repo and set:

   * `upstream` → `matrix-starter`
   * `origin` → project repo

3. Push the project code.

4. Wire the project repo into Plesk and deploy into `wp-content/themes/<theme-folder>`.

5. Day-to-day:

   ```bash
   # make changes
   git add .
   git commit -m "Describe change"

   # deploy
   git push origin main
   # Plesk auto-deploys (if webhooks configured)
   ```

6. Optionally pull updates from `matrix-starter` via `upstream` when needed.

---

