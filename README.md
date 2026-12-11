# DhostiDaawat – Cloud Kitchen Website

Static website, deployed to GitHub Pages with GitHub Actions.

## Project structure

```
dhostidaawat/
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```

## Step 1: Create the repository on GitHub

1. Sign in at github.com.
2. Click the **+** (top right) → **New repository**.
3. Repository name: `dhostidaawat` (this becomes part of your site URL).
4. Choose **Public** (free GitHub Pages needs a public repo).
5. Leave "Add a README" **unchecked**.
6. Click **Create repository**.

## Step 2: Put the project into the repository

### Option A: From your computer with Git (recommended)

Install Git from https://git-scm.com if you don't have it. Open a terminal in the project folder, then run:

```
git init
git add .
git commit -m "First version of DhostiDaawat website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/dhostidaawat.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username. When asked to sign in, use your GitHub username and a Personal Access Token as the password (GitHub → Settings → Developer settings → Personal access tokens).

### Option B: Upload in the browser

1. Open the new repository → **uploading an existing file**.
2. Drag in `index.html` and `README.md`, then commit.
3. Click **Add file → Create new file**. In the name box type `.github/workflows/deploy.yml` (typing the slashes creates the folders).
4. Paste the contents of `deploy.yml`, then commit.

## Step 3: Turn on GitHub Pages with Actions

1. In the repository, open **Settings → Pages**.
2. Under **Build and deployment → Source**, choose **GitHub Actions**.

## Step 4: Watch the deployment

1. Open the **Actions** tab. The workflow "Deploy to GitHub Pages" runs on every push to `main`.
2. Wait for the green tick (about a minute).
3. Your site is live at:

```
https://YOUR-USERNAME.github.io/dhostidaawat/
```

## Updating the site later

Edit `index.html` (prices, phone, address), then:

```
git add .
git commit -m "Update menu prices"
git push
```

The site redeploys automatically.

## Troubleshooting

- **404 on the site URL:** check Settings → Pages → Source is "GitHub Actions" and the Actions run finished green.
- **Workflow doesn't start:** make sure the file is exactly at `.github/workflows/deploy.yml` and the branch is `main`.
- **Private repository:** GitHub Pages on free accounts needs the repository to be Public.
