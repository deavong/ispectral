# i-Watch GitHub Pages Deployment Guide

## Prerequisites
- GitHub account (free) - Sign up at https://github.com
- Git installed on your computer (download from https://git-scm.com)
- Your i-Watch project files ready

---

## Step 1: Create GitHub Repository

1. Go to https://github.com and log in
2. Click the **"+"** icon (top right) → **"New repository"**
3. Fill in the details:
   - **Repository name**: `i-watch-research` (or your preferred name)
   - **Description**: "i-Watch Modular Research Platform - Spectroscopy & Instrumentation"
   - **Visibility**: Choose **Public** (required for free GitHub Pages)
   - **Initialize**: Leave unchecked for now
4. Click **"Create repository"**

---

## Step 2: Prepare Your Project Structure

Your project should have this structure:

```
i-watch-research/
├── index.html           # Main HTML file (already created)
├── images/
│   └── logo.png        # Your logo (already created)
├── css/
│   └── style.css       # Your styles (you need to create this)
├── js/
│   └── script.js       # Your JavaScript (you need to create this)
└── README.md           # Project description (optional but recommended)
```

**Important**: Make sure the logo path in `index.html` is `images/logo.png` (not `images/` alone)

---

## Step 3: Initialize Local Git Repository

Open your terminal/command prompt and navigate to your project folder:

```bash
# Navigate to your project directory
cd /path/to/your/i-watch-research

# Initialize git repository
git init

# Add all files
git add .

# Make your first commit
git commit -m "Initial commit: i-Watch research portal"
```

---

## Step 4: Connect to GitHub and Push

```bash
# Add your GitHub repository as remote (replace USERNAME with your GitHub username)
git remote add origin https://github.com/USERNAME/i-watch-research.git

# Rename branch to main (GitHub's default)
git branch -M main

# Push your code to GitHub
git push -u origin main
```

**Note**: You may be prompted to enter your GitHub credentials. Use a Personal Access Token instead of password:
- Go to GitHub → Settings → Developer settings → Personal access tokens → Generate new token
- Select "repo" scope and generate
- Use the token as your password

---

## Step 5: Enable GitHub Pages

1. Go to your repository on GitHub: `https://github.com/USERNAME/i-watch-research`
2. Click **"Settings"** tab (top right)
3. Scroll down to **"Pages"** section (left sidebar)
4. Under **"Source"**:
   - Select branch: **main**
   - Select folder: **/ (root)**
5. Click **"Save"**
6. Wait 1-2 minutes for deployment

Your site will be live at: `https://USERNAME.github.io/i-watch-research/`

---

## Step 6: Set Up Custom Domain (Optional)

If you have a custom domain (e.g., `i-watch.research.ac.za`):

1. In GitHub Pages settings, add your custom domain
2. In your domain registrar (where you bought the domain):
   - Add a CNAME record pointing to: `USERNAME.github.io`
   - Or add A records pointing to GitHub's IPs:
     ```
     185.199.108.153
     185.199.109.153
     185.199.110.153
     185.199.111.153
     ```
3. Wait for DNS propagation (can take 24-48 hours)

---

## Step 7: Create Missing Files

You'll need to create the CSS and JavaScript files referenced in your HTML.

### Create `css/style.css`

This file should contain all your styling. Here's a starter template:

```css
/* CSS Variables */
:root {
  --teal: #00ffc8;
  --blue: #4fa3ff;
  --amber: #ffb830;
  --violet: #b57aff;
  --red: #ff5f7e;
  --bg-dark: #0a0a0f;
  --text-primary: #ffffff;
  --text-secondary: rgba(255,255,255,0.7);
}

/* Reset and Base Styles */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Outfit', sans-serif;
  background-color: var(--bg-dark);
  color: var(--text-primary);
  line-height: 1.6;
}

/* Add your specific styles here */
/* Header, sidebar, content, cards, tables, etc. */
```

### Create `js/script.js`

This file should contain your interactive functionality:

```javascript
// Tab navigation
document.addEventListener('DOMContentLoaded', function() {
  const tabButtons = document.querySelectorAll('.tab-btn');
  const panels = document.querySelectorAll('.panel');
  
  tabButtons.forEach(button => {
    button.addEventListener('click', function() {
      // Remove active class from all buttons and panels
      tabButtons.forEach(btn => btn.classList.remove('active'));
      panels.forEach(panel => panel.classList.remove('active'));
      
      // Add active class to clicked button
      this.classList.add('active');
      
      // Show corresponding panel
      const panelId = 'panel-' + this.dataset.panel;
      document.getElementById(panelId).classList.add('active');
    });
  });
  
  // Add your canvas animation and other JS here
});
```

---

## Step 8: Update and Deploy Changes

Whenever you make changes to your site:

```bash
# Check what files changed
git status

# Add changed files
git add .

# Commit with a message
git commit -m "Description of changes"

# Push to GitHub
git push origin main
```

GitHub Pages will automatically rebuild and deploy your site within 1-2 minutes.

---

## Troubleshooting

### Site not showing up?
- Wait 2-5 minutes after first push
- Check Settings → Pages to ensure it's enabled
- Verify branch is set to "main" and folder to "/ (root)"

### CSS/JS not loading?
- Check file paths are correct (case-sensitive)
- Verify files exist in the repository
- Check browser console for errors (F12)

### Images not displaying?
- Ensure `images/` folder exists
- Check image paths in HTML
- Verify images are pushed to GitHub

### 404 errors?
- Make sure your main file is named `index.html` (lowercase)
- Check all file paths are relative (no `/` at the start)

---

## Best Practices

1. **Commit often**: Make small, meaningful commits
2. **Use branches**: For major changes, create a branch first
3. **Write good commit messages**: Describe what and why
4. **Test locally**: Preview changes before pushing
5. **Keep it organized**: Maintain clear folder structure
6. **Document**: Update README with project info

---

## Additional Resources

- GitHub Pages Documentation: https://docs.github.com/en/pages
- Git Basics: https://git-scm.com/book/en/v2/Getting-Started-Git-Basics
- GitHub Desktop (GUI alternative): https://desktop.github.com
- Visual Studio Code (recommended editor): https://code.visualstudio.com

---

## Quick Reference Commands

```bash
# Clone existing repository
git clone https://github.com/USERNAME/i-watch-research.git

# Check status
git status

# View commit history
git log --oneline

# Create new branch
git checkout -b feature-name

# Switch branches
git checkout main

# Pull latest changes
git pull origin main

# View remote URL
git remote -v
```

---

## Security Note

**Never commit**:
- API keys
- Passwords
- Database credentials
- Personal information

Use `.gitignore` file to exclude sensitive files.

---

Good luck with your deployment! Your i-Watch research portal will be live and accessible worldwide.
