# Deploying intelliCore Prototype to GitHub

I have initialized a local Git repository for you. To pubish this to GitHub, follow these steps:

## 1. Create a Repository on GitHub
1.  Go to [github.com/new](https://github.com/new).
2.  Name it `intellicore-prototype`.
3.  Click **Create repository**.

## 2. Push Your Code
Run these commands in your terminal (inside `C:\Users\VikasKumar\Desktop\intelli`):

```powershell
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/intellicore-prototype.git
git push -u origin main
```

*(Replace `YOUR-USERNAME` with your actual GitHub username)*

## 3. Enable GitHub Pages
1.  Go to the repository **Settings** > **Pages**.
2.  Select **Source**: `Deploy from a branch`.
3.  Select **Branch**: `main` / `/(root)`.
4.  Click **Save**.
