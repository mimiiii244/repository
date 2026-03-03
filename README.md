# Amy Hu — Personal Website

A professional personal website for Amy Hu, Econometrics Student.

Built with pure HTML, CSS, and JavaScript. Designed for deployment on **GitHub Pages**.

## 🚀 Deploying to GitHub Pages

1. **Create a GitHub repository** named `<your-username>.github.io` (for a user site) or any name (for a project site).

2. **Push this folder** to GitHub:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: personal website"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```

3. **Enable GitHub Pages**:
   - Go to your repo → **Settings** → **Pages**
   - Under *Source*, select **Deploy from a branch**
   - Choose `main` branch and `/ (root)` folder
   - Click **Save**

4. Your site will be live at `https://<your-username>.github.io/<repo-name>/` within a few minutes! 🎉

## 📁 Project Structure

```
personal-website/
├── index.html        # Main HTML page
├── css/
│   └── style.css     # Styling & animations
├── js/
│   └── main.js       # Interactivity
├── .nojekyll         # GitHub Pages config
└── README.md         # This file
```

## ✏️ Customising

- Edit **index.html** to update your content (bio, projects, contact info)
- Edit **css/style.css** to tweak colours, fonts, and layout
- Colour accents are defined as CSS variables at the top of `style.css`

---
*Built with [Antigravity](https://antigravity.ai) AI coding assistant.*
