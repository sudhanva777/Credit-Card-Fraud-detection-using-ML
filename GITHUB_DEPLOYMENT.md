# GitHub Deployment Guide

Follow these steps to deploy your Credit Card Fraud Detection project to GitHub:

## Step 1: Initialize Git Repository (if not already done)

Open PowerShell or Command Prompt in your project directory and run:

```bash
cd "D:\MINI PROJECT\DV"
git init
```

## Step 2: Add Files to Git

```bash
git add README.md
git add requirements.txt
git add .gitignore
git add Credit_Card_Fraud_Detection.ipynb
```

Or add all files at once:
```bash
git add .
```

## Step 3: Commit Your Changes

```bash
git commit -m "Initial commit: Credit Card Fraud Detection project"
```

## Step 4: Create a GitHub Repository

1. Go to [GitHub.com](https://github.com) and sign in
2. Click the "+" icon in the top right corner
3. Select "New repository"
4. Name your repository (e.g., "Credit-Card-Fraud-Detection")
5. Choose public or private
6. **DO NOT** initialize with README, .gitignore, or license (we already have these)
7. Click "Create repository"

## Step 5: Connect Local Repository to GitHub

After creating the repository, GitHub will show you commands. Use these:

```bash
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git
git branch -M main
git push -u origin main
```

Replace `YOUR_USERNAME` and `YOUR_REPOSITORY_NAME` with your actual GitHub username and repository name.

## Step 6: Push Your Code

```bash
git push -u origin main
```

You may be prompted for your GitHub username and password (or personal access token).

## Alternative: Using GitHub Desktop

1. Download and install [GitHub Desktop](https://desktop.github.com/)
2. Open GitHub Desktop
3. File → Add Local Repository
4. Select your project folder: `D:\MINI PROJECT\DV`
5. Click "Publish repository" button
6. Enter repository name and description
7. Click "Publish repository"

## Notes

- The `.gitignore` file will prevent large data files from being uploaded
- Make sure your `creditcard.csv` file is NOT in the repository (it's in .gitignore)
- If you need to update files later:
  ```bash
  git add .
  git commit -m "Your commit message"
  git push
  ```

## Troubleshooting

If you encounter authentication issues:
- Use a Personal Access Token instead of password
- Generate one at: GitHub Settings → Developer settings → Personal access tokens

