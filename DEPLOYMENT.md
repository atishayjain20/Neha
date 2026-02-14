# Deploying to GitHub Pages

This guide will help you deploy the Valentine's Day website to GitHub Pages.

## Prerequisites
- A GitHub account
- Git installed on your computer

## Steps

### 1. Create a New Repository
1. Go to [GitHub](https://github.com) and log in
2. Click the "+" icon in the top right and select "New repository"
3. Name your repository (e.g., `valentine-for-neha`)
4. Make it **Public** (required for free GitHub Pages)
5. Do NOT initialize with README, .gitignore, or license
6. Click "Create repository"

### 2. Push Your Code to GitHub

Open a terminal in the project directory and run:

```bash
cd /home/auriga/.gemini/antigravity/scratch/valentine-for-neha

# Initialize git repository
git init

# Add all files
git add .

# Commit the files
git commit -m "Initial commit: Valentine's Day website for Neha"

# Add your GitHub repository as remote (replace YOUR-USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR-USERNAME/valentine-for-neha.git

# Push to GitHub
git branch -M main
git push -u origin main
```

### 3. Enable GitHub Pages

1. Go to your repository on GitHub
2. Click "Settings" tab
3. Scroll down to "Pages" in the left sidebar
4. Under "Source", select "main" branch
5. Keep the folder as "/ (root)"
6. Click "Save"

### 4. Access Your Website

After a few minutes, your website will be live at:
```
https://YOUR-USERNAME.github.io/valentine-for-neha/
```

You can share this link with Neha! 💕

## Tips

- **Custom Domain**: You can add a custom domain in the Pages settings if you have one
- **HTTPS**: GitHub Pages automatically provides HTTPS
- **Updates**: To update the site, just commit and push changes to the main branch

## Troubleshooting

If the site doesn't load:
- Wait a few minutes (it can take up to 10 minutes for the first deployment)
- Check that the repository is public
- Verify that GitHub Pages is enabled in Settings > Pages
- Make sure the branch is set to "main"

Happy Valentine's Day! 🌹💖
