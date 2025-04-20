# 🛠️ Project Setup
This page will guide you through setting up the Google Docs-Style Portfolio Website on your local machine and preparing it for deployment on GitHub Pages.

## 📁 1. Clone the Repository
To get started, clone the project repository to your local environment:

```bash
git clone https://github.com/enansari/homepage-CS50.git
cd homepage-CS50
```

## 📦 2. Folder Structure
Here’s an overview of the folder structure:

```bash
google-docs-portfolio/
│
├── index.html              # About Me page
├── page2.html              # more about me
├── page3.html              # CS50x Course page
├── page4.html              # Contact + Snake Game page
│
│── styles.css              # Main stylesheet
│
│── script.js               # Main JavaScript logic
│
├── my-image.jpg
│
└── README.md               # Project overview

```

## 🧩 3. Tools Used
You don't need any build tools — this is a fully static project. But here’s what’s used:

* ✅ HTML5 – semantic structure for all pages
* 🎨 CSS (with Bootstrap) – for layout, responsiveness, and design
* 🧠 Vanilla JavaScript – for page interactivity, game logic, and dynamic behaviors
* 🌐 Formspree.io – for form handling without a custom backend
* 🕹️ Canvas API – for the Snake game

## 🖼️ 4. Add Your Images
Make sure to place your profile picture in root project directory. Use clear file names such as:
* me.jpg – for your profile photo

## 🚀 5. Run Locally
You can open the files directly in your browser by double-clicking index.html, or use a local web server like:
```bash
npx serve .
```

Or install live-server globally:
```bash
npm install -g live-server
live-server
```

## 🔗 6. Deploy to GitHub Pages
Once your changes are complete:

1. Commit and push your code to GitHub.
2. Go to Repository > Settings > Pages
3. Set the source to your main branch and root (/) folder.
4. Save and your site will be live at:
```bash
https://your-username.github.io/your-repo/
```

