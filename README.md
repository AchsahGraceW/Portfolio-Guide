# 🚀 Portfolio-Guide

A beginner-friendly, step-by-step guide to building your first portfolio website and putting it live on the internet using **VS Code, Git, GitHub, and Vercel**.

> **No prior experience needed.** Every command is explained, and every step tells you what you should see when it works.

---

## 🎯 What You'll Build

By the end of this guide you will have:

- ✅ A portfolio website made with HTML, CSS, and JavaScript
- ✅ Your code stored safely on GitHub
- ✅ A live public link (`https://your-project.vercel.app`) you can share on your resume and LinkedIn
- ✅ An automatic deployment pipeline: push code → your site updates itself

**How it all fits together:**

```text
 VS Code            Git              GitHub             Vercel
 (write code) ──► (save changes) ──► (store code) ──► (publish website)
                                                          │
                                                          ▼
                                                  🌍 Live on the internet
```

---

## 📋 Table of Contents

1. [Before You Start](#-before-you-start-install-tools--create-accounts)
2. [Step 1: Create Your Folder & GitHub Repository](#-step-1-create-your-folder--github-repository)
3. [Step 2: Create the 3 Starter Files](#-step-2-create-the-3-starter-files)
4. [Step 3: Preview Locally with Live Server](#-step-3-preview-locally-with-live-server)
5. [Step 4: Push Your Code to GitHub](#-step-4-push-your-code-to-github)
6. [Step 5: Deploy Live on Vercel](#-step-5-deploy-live-on-vercel)
7. [Step 6: Upgrade Your Portfolio & Watch Auto-Deploy](#-step-6-upgrade-your-portfolio--watch-auto-deploy)
8. [Troubleshooting](#-troubleshooting)
9. [Mini Glossary](#-mini-glossary)

---

## 🛠️ Before You Start: Install Tools & Create Accounts

You need **3 free tools** and **2 free accounts**. Set these up before Step 1.

### 1. Install the Tools

| Tool | What it does | Download |
|------|--------------|----------|
| **VS Code** | The code editor where you write HTML, CSS, and JavaScript | [Download](https://code.visualstudio.com/download) |
| **Live Server** (VS Code extension) | Previews your website in the browser and auto-refreshes when you save | [Marketplace page](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) |
| **Git** | Tracks your code changes and uploads them to GitHub | [Download](https://git-scm.com/downloads) |

**Installing Live Server inside VS Code:**
1. Press `Ctrl + Shift + X` (Windows/Linux) or `Cmd + Shift + X` (Mac) to open Extensions.
2. Search for **Live Server** (author: *Ritwick Dey*).
3. Click **Install**.

> 💡 **Windows tip:** While installing Git, just keep clicking **Next** and leave every default option selected.

### 2. Create the Accounts

| Account | What it's for | Sign up |
|---------|---------------|---------|
| **GitHub** | Stores your project code online | [Sign up](https://github.com/signup) |
| **Vercel** | Hosts your website on the internet for free | [Sign up](https://vercel.com/signup) |

> 💡 **Tip:** On Vercel, choose **Continue with GitHub**. This connects both accounts automatically and saves you a step later.

### ✅ Quick Check: Is Git Installed?

Open the VS Code terminal: **Terminal > New Terminal** (or press `` Ctrl + ` `` — that's the backtick key, just above `Tab`; on Mac use `` Ctrl + ` `` too).

Run:

```bash
git --version
```

**Expected result:** a version number such as `git version 2.47.0`.
If you see *"command not found"*, restart VS Code and try again.

---

## 📁 Step 1: Create Your Folder & GitHub Repository

You'll create the project folder on your computer **and** a matching home for it on GitHub.

### 1.1 Create the `myportfolio` Folder in VS Code

1. Open VS Code and click **File > Open Folder...**
2. Go to your Desktop (or any folder you like), click **New Folder**, name it **`myportfolio`**, then click **Select Folder**.
3. If VS Code asks *"Do you trust the authors of the files in this folder?"*, click **Yes, I trust the authors**.

### 1.2 Create a Matching GitHub Repository

> A **repository** (or "repo") is simply a project folder stored on GitHub.

1. Go to [github.com/new](https://github.com/new).
2. Set **Repository name** to **`myportfolio`** (use the exact same name as your folder).
3. Check **Add a README file**.
4. Click **Create repository**.

**Expected result:** a new GitHub page for `myportfolio` showing one file, `README.md`.

---

## 📝 Step 2: Create the 3 Starter Files

In VS Code's left sidebar (the **Explorer**, under `MYPORTFOLIO`), click the **New File** icon and create these three files:

```text
myportfolio/
├── index.html    ← the structure and content of your page
├── style.css     ← the colors, fonts, and layout
└── script.js     ← the interactive behavior
```

Copy the starter code below into each file, then save with `Ctrl + S` (Windows/Linux) or `Cmd + S` (Mac).

### `index.html`

```html
<!-- 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Alex Morgan | Student Portfolio</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
        <nav class="navbar">
            <h2>Alex<span>.</span></h2>
            <ul>
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#skills">Skills</a></li>
                <li><a href="#projects">Projects</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>

    <section id="home" class="hero">
        <div>
            <p class="tagline">COMPUTER SCIENCE STUDENT</p>
            <h1>Hello, I'm <span>Alex Morgan</span></h1>
            <h3>Aspiring Software Developer</h3>
            <p>I love building websites, solving problems and exploring new technologies.</p>
            <a href="#projects" class="btn">Explore My Work</a>
        </div>
        <div class="profile">👩‍💻</div>
    </section>

    <section id="about">
        <h2>About Me</h2>
        <p>I am a Computer Science student passionate about software development,
        web technologies and artificial intelligence. I enjoy participating
        in hackathons and developing real-world projects.</p>
    </section>

    <section id="skills">
        <h2>My Skills</h2>
        <div class="skills">
            <span>HTML</span>
            <span>CSS</span>
            <span>JavaScript</span>
            <span>Python</span>
            <span>Java</span>
            <span>React</span>
            <span>MySQL</span>
        </div>
    </section>

    <section id="projects">
        <h2>My Projects</h2>
        <div class="project-container">
            <div class="project-card">
                <h3>Campus Connect</h3>
                <p>A student community and event management platform.</p>
            </div>
            <div class="project-card">
                <h3>Study Planner</h3>
                <p>A web application to manage academic tasks and schedules.</p>
            </div>
            <div class="project-card">
                <h3>Sentiment Analysis</h3>
                <p>A machine learning project for text sentiment classification.</p>
            </div>
        </div>
    </section>

    <section id="contact">
        <h2>Contact Me</h2>
        <p>Email: alex@example.com</p>
        <p>LinkedIn: linkedin.com/in/alexmorgan</p>
        <button id="contactBtn">Say Hello</button>
    </section>

    <footer>
        <p>© 2026 Alex Morgan | Student Portfolio</p>
    </footer>

    <script src="script.js"></script>
</body>
</html>
 -->
```

### `style.css`

```css
/* 
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
    scroll-behavior: smooth;
}

body {
    background: #f8f9ff;
    color: #20243a;
}

.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 20px 8%;
    background: white;
}

.navbar h2 span,
.hero h1 span {
    color: #635bdb;
}

.navbar ul {
    display: flex;
    list-style: none;
    gap: 25px;
}

.navbar a {
    text-decoration: none;
    color: #333;
}

.navbar a:hover {
    color: #635bdb;
}

.hero {
    min-height: 450px;
    padding: 80px 10%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: #eeeeff;
}

.hero h1 {
    font-size: 42px;
    margin: 15px 0;
}

.hero p {
    margin: 15px 0;
}

.tagline {
    color: #635bdb;
    font-weight: bold;
}

.profile {
    font-size: 100px;
    background: white;
    padding: 45px;
    border-radius: 30px;
}

.btn, button {
    display: inline-block;
    background: #635bdb;
    color: white;
    padding: 12px 22px;
    border: none;
    border-radius: 8px;
    text-decoration: none;
    cursor: pointer;
}

section:not(.hero) {
    padding: 65px 10%;
    text-align: center;
}

section h2 {
    margin-bottom: 25px;
}

#about p {
    max-width: 750px;
    margin: auto;
    line-height: 1.8;
}

.skills {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 15px;
}

.skills span {
    background: #e6e4ff;
    padding: 12px 22px;
    border-radius: 20px;
}

.project-container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}

.project-card {
    background: white;
    padding: 30px;
    border-radius: 12px;
    box-shadow: 0 4px 15px #00000010;
}

.project-card p {
    margin-top: 15px;
    line-height: 1.6;
}

#contact {
    background: #eeeeff;
    line-height: 2;
}

#contact button {
    margin-top: 15px;
}

footer {
    text-align: center;
    padding: 20px;
    background: #20243a;
    color: white;
}

@media (max-width: 700px) {
    .navbar {
        flex-direction: column;
        gap: 15px;
    }

    .navbar ul {
        flex-wrap: wrap;
        justify-content: center;
        gap: 12px;
    }

    .hero {
        flex-direction: column-reverse;
        text-align: center;
        gap: 30px;
    }

    .hero h1 {
        font-size: 32px;
    }

    .project-container {
        grid-template-columns: 1fr;
    }
}
 */
```

### `script.js`

```javascript
// 
const contactButton = document.getElementById("contactBtn");

contactButton.addEventListener("click", function () {
    alert("Thank you for visiting my portfolio! Let's connect.");
});

// Highlight navigation link when clicked
const navLinks = document.querySelectorAll(".navbar a");

navLinks.forEach(link => {
    link.addEventListener("click", function () {
        navLinks.forEach(item => item.classList.remove("active"));
        this.classList.add("active");
    });
});

```

> ⚠️ **Don't forget to save every file.** An unsaved file shows a white dot next to its name in the editor tab.

---

## 💻 Step 3: Preview Locally with Live Server

"Localhost" means your website is running **only on your own computer** so you can test it before sharing it.

1. Open **`index.html`** in the editor so its tab is active.
2. Click **Go Live** in the bottom-right corner of the VS Code status bar.
3. Your browser opens automatically at `http://127.0.0.1:5500/index.html`.

**Expected result:** your page appears with its styles and any interactivity working.

> 💡 Edit a file, save it, and watch the browser refresh by itself. To stop the server, click **Port: 5500** in the status bar.

---

## 🚀 Step 4: Push Your Code to GitHub

Open the VS Code terminal (`` Ctrl + ` ``) and make sure it is inside the `myportfolio` folder. Then run the commands below **in order**.

### 4.1 Set Your Git Identity (First Time Only)

Git labels every change with a name and email. Use the same email as your GitHub account.

```bash
git config --global user.name "YOUR_GITHUB_USERNAME"
git config --global user.email "YOUR_GITHUB_EMAIL"
```

### 4.2 Initialize, Commit & Connect to GitHub

Replace `YOUR_GITHUB_USERNAME` with your real GitHub username.

```bash
git init
git add index.html style.css script.js
git commit -m "Initial commit: add starter portfolio files"
git branch -M main
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/myportfolio.git
```

**What each command does:**

| Command | Meaning |
|---------|---------|
| `git init` | Turns your folder into a Git project |
| `git add ...` | Chooses which files to include in your next save-point |
| `git commit -m "..."` | Creates the save-point (a "commit") with a short message |
| `git branch -M main` | Names your main line of work `main` |
| `git remote add origin ...` | Links your local folder to your GitHub repo |

### 4.3 Merge the GitHub README & Push

Your GitHub repo already contains a `README.md` that your computer doesn't have yet. Pull it in first, then push.

```bash
git pull origin main --allow-unrelated-histories --no-edit
git push -u origin main
```

> 🔐 **First push?** A window may pop up asking you to sign in to GitHub. Choose **Sign in with your browser** and approve it.

**Expected result:** refresh your GitHub repo page and you'll see `index.html`, `style.css`, `script.js`, and `README.md`. 🎉

---

## 🌐 Step 5: Deploy Live on Vercel

1. Go to [vercel.com](https://vercel.com) and log in with **Continue with GitHub**.
2. Click **Add New... > Project**.
3. Authorize GitHub if prompted, find **`myportfolio`** in the list, and click **Import**.
4. Keep the default settings (**Framework Preset:** `Other`, **Root Directory:** `./`) and click **Deploy**.
5. Wait about 20 seconds, then click your **`.vercel.app`** link.

**Expected result:** your portfolio is now live on the internet. Share that link with anyone! 🌍

---

## ✨ Step 6: Upgrade Your Portfolio & Watch Auto-Deploy

Now you'll experience **CI/CD** (*Continuous Integration / Continuous Deployment*): every time you push code to GitHub, Vercel automatically rebuilds and publishes your site. No manual uploading needed.

### 6.1 Replace the Code in `index.html`

1. Click inside `index.html` and select everything (`Ctrl + A` / `Cmd + A`).
2. Paste the updated code below.
3. Save the file (`Ctrl + S` / `Cmd + S`).

```html
<!-- <!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Alex Morgan | Student Portfolio</title>
<!-- ✏️ STEP 1: Change the title above to your name -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Anton&family=Onest:wght@400;500;600&display=swap" rel="stylesheet">
<style>
/* ===== COLORS: change --accent to any color you like (try #7c5cff or #00c2a8) ===== */
:root{--bg:#08080a;--fg:#f3f1ea;--surface:#111114;--muted:#807f78;--line:rgba(243,241,234,.1);--line2:rgba(243,241,234,.22);
--accent:#ff3b1d;--gutter:2.5rem;--section:9rem;--display:"Anton",sans-serif;--sans:"Onest",sans-serif;
--ease:cubic-bezier(.16,1,.3,1)}
*{margin:0;padding:0;box-sizing:border-box}
html{font-size:16px;background:var(--bg)}
@media(max-width:1920px){html{font-size:.833333vw}}
@media(max-width:1440px){html{font-size:1.111111vw}}
@media(max-width:1024px){html{font-size:1.5625vw}}
@media(max-width:640px){html{font-size:4.444444vw}:root{--gutter:16px}}
body{background:var(--bg);color:var(--fg);font-family:var(--sans);-webkit-font-smoothing:antialiased;overflow-x:hidden}
::selection{background:var(--accent);color:var(--bg)}
a{color:inherit;text-decoration:none}ul{list-style:none}button{font:inherit;color:inherit;background:none;border:0;cursor:pointer}
img{display:block;max-width:100%}
.d{font-family:var(--display);text-transform:uppercase;letter-spacing:-.01em}
.eyebrow{display:flex;align-items:center;gap:.75rem;font-size:.8125rem;font-weight:500;text-transform:uppercase;letter-spacing:.22em;color:var(--muted)}
.eyebrow:before{content:"";width:.5rem;height:.5rem;border-radius:9999px;background:var(--accent)}
section{padding:var(--section) var(--gutter)}
h2.d{font-size:3.25rem;line-height:1}
@media(min-width:640px){h2.big{font-size:5rem;line-height:.95}}
.lead{font-size:1.375rem;line-height:1.45;color:var(--muted)}
/* reveal helpers */
.rv{opacity:0;transform:translateY(40px);transition:opacity .6s var(--ease),transform .6s var(--ease);transition-delay:var(--d,0ms)}
.rv.in{opacity:1;transform:none}
.ln{display:block;overflow:hidden}.ln>span{display:block;transform:translateY(110%);opacity:0;transition:transform .9s var(--ease),opacity .9s var(--ease);transition-delay:var(--d,0ms)}
.in .ln>span,.ln.in>span{transform:none;opacity:1}
/* preloader */
#pre{position:fixed;inset:0;z-index:100;background:var(--bg);display:flex;flex-direction:column;justify-content:flex-end;align-items:flex-start;gap:.75rem;padding:var(--gutter);transition:transform .65s cubic-bezier(.22,1,.36,1)}
@media(min-width:640px){#pre{flex-direction:row;align-items:flex-end;justify-content:space-between}}
#pre.fade>*{opacity:0}#pre>*{transition:opacity .3s}
#pre.wipe{transform:translateY(-100%)}#pre.gone{display:none}
#pre b{font-weight:400;font-size:1.75rem;line-height:1}
#cnt{font-size:7.5rem;line-height:1;font-variant-numeric:tabular-nums}#cnt i{font-style:normal;color:var(--accent)}
/* nav */
header{position:fixed;inset:0 0 auto;z-index:50;pointer-events:none}
nav{pointer-events:auto;display:flex;align-items:center;justify-content:space-between;padding:1.5rem var(--gutter)}
.logo{display:flex;align-items:center;gap:.75rem}
.mono{display:grid;place-items:center;width:2.5rem;height:2.5rem;border-radius:9999px;border:1px solid var(--line2);font-weight:600;font-size:.9rem;background:rgba(8,8,10,.5);backdrop-filter:blur(6px)}
.logo span{display:none;font-size:.8125rem;font-weight:500;text-transform:uppercase;letter-spacing:.22em;color:var(--muted)}
.links{display:none;gap:2.5rem}
.links a{position:relative;font-size:.8125rem;font-weight:500;text-transform:uppercase;letter-spacing:.18em;color:var(--muted);transition:color .3s}
.links a:after{content:"";position:absolute;left:0;bottom:-.25rem;height:1px;width:0;background:var(--accent);transition:width .3s}
.links a:hover{color:var(--fg)}.links a:hover:after{width:100%}
@media(min-width:640px){.logo span{display:block}}
@media(min-width:768px){.links{display:flex}.burger{display:none}}
.burger{width:2.5rem;height:2.5rem;display:grid;place-content:center;gap:.375rem;position:relative;z-index:60}
.burger i{display:block;width:1.5rem;height:.125rem;background:var(--fg);transition:.3s}
.burger.open i:nth-child(1){transform:translateY(.5rem) rotate(45deg)}.burger.open i:nth-child(2){opacity:0}.burger.open i:nth-child(3){transform:translateY(-.5rem) rotate(-45deg)}
#menu{position:fixed;inset:0;z-index:55;background:var(--bg);display:flex;flex-direction:column;justify-content:center;gap:1rem;padding:0 var(--gutter);opacity:0;pointer-events:none;transition:opacity .45s}
#menu.open{opacity:1;pointer-events:auto}
#menu a{font-size:3.25rem;line-height:1;transform:translateY(48px);opacity:0;transition:.42s var(--ease);transition-delay:calc(var(--i)*70ms + 120ms)}
#menu.open a{transform:none;opacity:1}
/* hero */
#top{position:relative;display:flex;flex-direction:column;min-height:100svh;overflow:hidden;padding:0}
.toprow{position:relative;z-index:30;display:flex;flex-direction:column;gap:2rem;padding:7rem var(--gutter) 0}
@media(min-width:640px){.toprow{flex-direction:row;justify-content:space-between;align-items:flex-start;padding-top:8rem}}
.roles{font-size:1.75rem;line-height:1.05}@media(min-width:640px){.roles{font-size:3.25rem}}
.hdesc{max-width:26rem;font-size:1.0625rem;line-height:1.6;color:var(--muted);opacity:0;transform:translateY(16px);transition:.52s var(--ease) 2900ms}
@media(min-width:640px){.hdesc{text-align:right}}
.go .hdesc{opacity:1;transform:none}
.roles .ln>span{transition-duration:.76s}
.go .roles .ln>span{transform:none;opacity:1}
.portrait{position:absolute;z-index:20;bottom:0;left:50%;transform:translateX(-50%);height:86vh;width:80vw;pointer-events:none;display:flex;align-items:flex-end;justify-content:center}
@media(min-width:640px){.portrait{width:48vw}}@media(min-width:1024px){.portrait{width:36vw}}
.portrait img{pointer-events:auto;width:100%;height:100%;object-fit:cover;object-position:center bottom;filter:url(#liq)}
.fallback{display:none;width:60%;aspect-ratio:1;border-radius:50% 50% 0 0;background:radial-gradient(130% 130% at 30% 15%,#17171b,var(--bg));place-items:center;font-size:12rem;color:var(--accent)}
.fade{position:absolute;inset:auto 0 0;z-index:20;height:26vh;background:linear-gradient(to bottom,transparent,var(--bg));pointer-events:none}
h1.name{position:absolute;z-index:10;inset:auto 0 0;transform:translateY(6%);display:flex;flex-direction:column;align-items:center;font-size:13rem;line-height:.78;color:var(--accent);font-weight:400}
@media(min-width:640px){h1.name{font-size:28rem}}
h1.name .l{display:block;white-space:nowrap;overflow:hidden;padding-top:.05em}
h1.name .c{display:inline-block;transform:translateY(100%);opacity:0;transition:transform .9s var(--ease),opacity .9s var(--ease);transition-delay:calc(var(--o,0ms) + var(--k)*52ms)}
.go h1.name .c{transform:none;opacity:1}
.cue{position:absolute;z-index:30;bottom:2rem;left:var(--gutter);display:flex;align-items:center;gap:.75rem;font-size:.8125rem;text-transform:uppercase;letter-spacing:.22em;color:var(--muted);opacity:0;transition:opacity .8s 3400ms}
.cue:before{content:"";width:2.5rem;height:1px;background:var(--accent)}.go .cue{opacity:1}
/* marquee */
.mq{padding:2rem 0;overflow:hidden;border-block:1px solid var(--line)}
.track{display:flex;width:max-content;animation:mq 22s linear infinite}
.track span{font-size:3.25rem;white-space:nowrap;display:flex;align-items:center}
.track span:after{content:"";margin-inline:2rem;width:.625rem;height:.625rem;border-radius:9999px;background:var(--accent)}
@keyframes mq{to{transform:translateX(-50%)}}
/* about */
.grid2{display:grid;gap:3rem var(--gutter)}
@media(min-width:1024px){.grid2{grid-template-columns:1fr 1fr}}
.about h2{margin-top:1.5rem;max-width:16ch}.about .lead{margin-top:2rem;max-width:46ch}
.pr li{display:grid;grid-template-columns:auto 1fr;column-gap:1.5rem;border-top:1px solid var(--line);padding:2rem 0}
.pr li:last-child{border-bottom:1px solid var(--line)}
.pr .n{font-size:1.75rem;font-weight:600;color:var(--accent);font-variant-numeric:tabular-nums}
.pr h3{font-size:1.75rem;font-weight:600;letter-spacing:-.01em;line-height:1.15}
.pr p{margin-top:.75rem;max-width:44ch;font-size:1.0625rem;line-height:1.6;color:var(--muted)}
/* projects */
.head{display:flex;flex-direction:column;gap:1rem}
@media(min-width:640px){.head{flex-direction:row;align-items:flex-end;justify-content:space-between}}
.head h2{margin-top:1.5rem;max-width:14ch}
.small{font-size:.8125rem;text-transform:uppercase;letter-spacing:.22em;color:var(--muted)}
.pg{margin-top:4rem;display:grid;gap:4rem var(--gutter)}
@media(min-width:768px){.pg{grid-template-columns:1fr 1fr}.pg li:nth-child(even){margin-top:6rem}}
.thumb{aspect-ratio:16/11;border-radius:.125rem;position:relative;overflow:hidden;display:grid;place-items:center;background:radial-gradient(130% 130% at 30% 15%,#17171b,var(--bg));border:1px solid var(--line)}
.thumb:before{content:"";position:absolute;inset:0;background:linear-gradient(120deg,transparent 30%,color-mix(in srgb,var(--accent) 35%,transparent) 50%,transparent 70%);opacity:0;transition:opacity .5s}
.pg li:hover .thumb:before{opacity:1}
.thumb b{font-size:9rem;font-weight:400;color:var(--line2);transition:color .4s,transform .6s var(--ease)}
.pg li:hover .thumb b{color:var(--accent);transform:scale(1.08)}
.prow{margin-top:1.5rem;border-top:1px solid var(--line);padding-top:1.25rem;display:flex;justify-content:space-between;gap:1.5rem}
.prow h3{font-size:1.75rem;font-weight:600;letter-spacing:-.01em;transition:color .34s}
.pg li:hover h3{color:var(--accent)}
.prow p{margin-top:.5rem;max-width:42ch;font-size:1.0625rem;line-height:1.6;color:var(--muted)}
.prow div:last-child{flex-shrink:0;text-align:right;font-size:.8125rem;text-transform:uppercase;letter-spacing:.18em;color:var(--muted)}
.prow em{display:block;margin-top:.5rem;font-style:normal;font-weight:500;color:var(--accent)}
.tag{margin-top:.75rem;font-size:.8125rem;text-transform:uppercase;letter-spacing:.22em;color:var(--muted)}
/* numbers */
.stats{margin-top:4rem;display:grid;border-top:1px solid var(--line)}
@media(min-width:640px){.stats{grid-template-columns:1fr 1fr}}@media(min-width:1024px){.stats{grid-template-columns:repeat(4,1fr)}}
.stats div{display:flex;flex-direction:column;gap:1rem;border-bottom:1px solid var(--line);padding:2.5rem 0}
@media(min-width:640px){.stats div:nth-child(even){border-left:1px solid var(--line);padding-left:2rem}}
@media(min-width:1024px){.stats div{padding:3rem 0}.stats div:nth-child(n){border-left:1px solid var(--line);padding-left:2rem}.stats div:first-child{border-left:0;padding-left:0}}
.stats dd{font-size:7.5rem;line-height:.9;font-family:var(--display);letter-spacing:-.01em;transition:color .34s}
.stats div:hover dd{color:var(--accent)}
.stats dt{order:2;max-width:20ch;font-size:1.0625rem;text-transform:uppercase;letter-spacing:.14em;color:var(--muted);line-height:1.6}
/* voices */
.vg{margin-top:4rem;display:grid;gap:3rem var(--gutter)}
@media(min-width:1024px){.vg{grid-template-columns:5fr 7fr}}
.vb{display:flex;align-items:baseline;gap:1.25rem;width:100%;border-top:1px solid var(--line);padding:1.75rem 0;text-align:left}
.vg li:last-child .vb{border-bottom:1px solid var(--line)}
.vb .i{font-size:.8125rem;letter-spacing:.18em;color:var(--muted);transition:color .3s}
.vb h3{font-size:1.75rem;font-weight:600;letter-spacing:-.01em;color:var(--muted);transition:color .3s}
.vb small{display:block;margin-top:.25rem;font-size:.8125rem;text-transform:uppercase;letter-spacing:.18em;color:var(--muted)}
.vb .r{margin-left:auto;height:1px;width:0;background:var(--accent);transition:width .4s var(--ease);align-self:center}
.vb.on .i{color:var(--accent)}.vb.on h3{color:var(--fg)}.vb.on .r{width:2.5rem}
blockquote p{max-width:30ch;font-size:1.75rem;font-weight:500;line-height:1.3;letter-spacing:-.01em}
blockquote p .w{display:inline-block;opacity:0;transform:translateY(18px);animation:w .52s cubic-bezier(.165,.84,.44,1) forwards;animation-delay:calc(var(--k)*22ms)}
@keyframes w{to{opacity:1;transform:none}}
blockquote footer{margin-top:2rem;font-size:.8125rem;text-transform:uppercase;letter-spacing:.18em;color:var(--muted)}
/* contact */
#contact{padding-bottom:0}
#contact h2{margin-top:1.5rem;max-width:18ch;font-size:5rem;line-height:.95}
@media(min-width:640px){#contact h2{font-size:7.5rem;line-height:.9}}
#contact .lead{margin-top:2rem;max-width:44ch}
.mail{margin-top:3rem;display:inline-flex;align-items:baseline;gap:1rem;font-size:1.75rem;font-weight:600;letter-spacing:-.01em;word-break:break-all;transition:transform .34s,color .34s}
@media(min-width:640px){.mail{font-size:5rem}}
.mail:hover{transform:translateX(14px);color:var(--accent)}.mail i{font-style:normal;color:var(--accent)}
.fbar{margin-top:var(--section);border-top:1px solid var(--line);padding:3rem 0;display:grid;gap:2.5rem}
@media(min-width:1024px){.fbar{grid-template-columns:6fr 3fr 3fr}.fbar>:last-child{text-align:right}}
.sig{font-size:3.25rem;line-height:1}
.fbar nav{padding:0;display:block}
.soc a{display:flex;align-items:center;font-size:1.0625rem;color:var(--muted);transition:color .3s;line-height:2}
.soc a:before{content:"";height:1px;width:0;background:var(--accent);transition:width .3s,margin .3s}
.soc a:hover{color:var(--fg)}.soc a:hover:before{width:1.5rem;margin-right:.75rem}
.fbar p.small{letter-spacing:.18em}
@media(prefers-reduced-motion:reduce){#pre{display:none}.track{animation:none}.rv,.ln>span,.c,.hdesc,.cue,.w{transition:none!important;animation:none!important;opacity:1!important;transform:none!important}}
</style>
</head>
<body>

<!-- liquid hover effect (don't touch) -->
<svg width="0" height="0" style="position:absolute"><filter id="liq"><feTurbulence id="turb" type="fractalNoise" baseFrequency="0.009" numOctaves="2" result="n"/><feDisplacementMap id="disp" in="SourceGraphic" in2="n" scale="1"/></filter></svg>

<div id="pre"><b class="d">Alex Morgan</b><div id="cnt" class="d">0<i>%</i></div></div>

<header><nav>
  <a href="#top" class="logo"><div class="mono">AM</div><span>Alex Morgan</span></a>
  <ul class="links"><li><a href="#story">About</a></li><li><a href="#ventures">Projects</a></li><li><a href="#impact">Numbers</a></li><li><a href="#voices">Voices</a></li><li><a href="#contact">Contact</a></li></ul>
  <button class="burger" id="burger" aria-label="Menu"><i></i><i></i><i></i></button>
</nav></header>
<div id="menu"><a class="d" style="--i:0" href="#story">About</a><a class="d" style="--i:1" href="#ventures">Projects</a><a class="d" style="--i:2" href="#impact">Numbers</a><a class="d" style="--i:3" href="#voices">Voices</a><a class="d" style="--i:4" href="#contact">Contact</a></div>

<main>
<!-- ================= HERO ================= -->
<section id="top">
  <div class="toprow">
    <!-- ✏️ Four words that describe you -->
    <h2 class="d roles">
      <span class="ln" style="--d:2700ms"><span>Student</span></span>
      <span class="ln" style="--d:2780ms"><span>Builder</span></span>
      <span class="ln" style="--d:2860ms"><span>Learner</span></span>
      <span class="ln" style="--d:2940ms"><span>Hackathoner</span></span>
    </h2>
    <!-- ✏️ One or two sentences about you -->
    <p class="hdesc">I'm a Computer Science student who loves turning ideas into real websites and apps. Currently learning, building and shipping something new every month.</p>
  </div>

  <!-- ✏️ STEP 2: Add your photo! Save it in this folder as photo.png (transparent background looks best — remove.bg is free) -->
  <div class="portrait">
    <img src="photo.png" alt="Portrait of Alex Morgan" onerror="this.style.display='none';this.nextElementSibling.style.display='grid'">
    <div class="fallback d">AM</div>
  </div>
  <div class="fade"></div>

  <!-- ✏️ STEP 3: Your first name and last name (the big red text) -->
  <h1 class="name d" aria-label="Alex Morgan">
    <span class="l" data-split style="--o:2500ms">Alex</span>
    <span class="l" data-split style="--o:2740ms">Morgan</span>
  </h1>
  <div class="cue">Scroll to enter</div>
</section>

<!-- ================= MARQUEE ================= -->
<!-- ✏️ Your personal mottos (keep the same 5 or change them) -->
<section class="mq" style="padding:2rem 0" aria-label="Values">
  <div class="track d" id="track">
    <span>Learn Fast</span><span>Build Daily</span><span>Ship Early</span><span>Stay Curious</span><span>Never Stop Asking</span>
  </div>
</section>

<!-- ================= ABOUT ================= -->
<section id="story">
  <div class="grid2 about">
    <div>
      <div class="eyebrow">About Me</div>
      <h2 class="d big"><span class="ln"><span>Curious</span></span><span class="ln" style="--d:90ms"><span>by default.</span></span></h2>
      <!-- ✏️ Write 2-3 sentences about yourself -->
      <p class="lead rv" style="--d:150ms">I'm a second-year student who loves figuring out how things work and then building them myself. I started with a simple HTML page and now I'm making full projects, joining hackathons, and learning something new every week.</p>
    </div>
    <ul class="pr">
      <!-- ✏️ Four things you believe in. Edit the titles and the sentences. -->
      <li class="rv"><span class="n">01</span><div><h3>Learn by building</h3><p>Tutorials teach the basics. Real projects teach everything else. I try to build what I learn.</p></div></li>
      <li class="rv" style="--d:90ms"><span class="n">02</span><div><h3>Ask questions early</h3><p>Being stuck is normal. Asking for help quickly is how I move faster.</p></div></li>
      <li class="rv" style="--d:180ms"><span class="n">03</span><div><h3>Ship, then improve</h3><p>A live project beats a perfect idea on my laptop. I publish first and polish after.</p></div></li>
      <li class="rv" style="--d:270ms"><span class="n">04</span><div><h3>Grow with others</h3><p>Hackathons, clubs and teammates teach me things no classroom can.</p></div></li>
    </ul>
  </div>
</section>

<!-- ================= PROJECTS ================= -->
<section id="ventures">
  <div class="head">
    <div><div class="eyebrow">My Projects</div><h2 class="d big"><span class="ln"><span>Things I've built.</span></span></h2></div>
    <div class="small">04 / Projects</div>
  </div>
  <ul class="pg">
    <!-- ✏️ Replace each project: name, one-line description, year, status, tech used.
         Add a link by wrapping the <article> in <a href="https://github.com/you/repo" target="_blank"> -->
    <li class="rv"><article>
      <div class="thumb"><b class="d">01</b></div>
      <div class="prow"><div><h3>Campus Connect</h3><p>A community platform where students find events and join clubs.</p></div><div>2026<em>Live on Vercel</em></div></div>
      <div class="tag">HTML · CSS · JavaScript</div></article></li>
    <li class="rv" style="--d:120ms"><article>
      <div class="thumb"><b class="d">02</b></div>
      <div class="prow"><div><h3>Study Planner</h3><p>A simple web app to plan assignments, exams and daily study time.</p></div><div>2026<em>In progress</em></div></div>
      <div class="tag">React · Local Storage</div></article></li>
    <li class="rv"><article>
      <div class="thumb"><b class="d">03</b></div>
      <div class="prow"><div><h3>Sentiment Analysis</h3><p>A machine learning model that tells if a sentence is positive or negative.</p></div><div>2025<em>Completed</em></div></div>
      <div class="tag">Python · Scikit-learn</div></article></li>
    <li class="rv" style="--d:120ms"><article>
      <div class="thumb"><b class="d">04</b></div>
      <div class="prow"><div><h3>Hackathon Project</h3><p>Built in a weekend with a team. Add the name and what it does here.</p></div><div>2026<em>Team of 4</em></div></div>
      <div class="tag">Your tech stack here</div></article></li>
  </ul>
</section>

<!-- ================= NUMBERS ================= -->
<section id="impact">
  <div class="eyebrow">By The Numbers</div>
  <h2 class="d" style="margin-top:1.5rem"><span class="ln"><span>My journey so far.</span></span></h2>
  <!-- ✏️ Change the numbers to YOUR real ones -->
  <dl class="stats">
    <div class="rv"><dd>4</dd><dt>Projects built</dt></div>
    <div class="rv" style="--d:110ms"><dd>7</dd><dt>Skills learned</dt></div>
    <div class="rv" style="--d:220ms"><dd>2</dd><dt>Hackathons joined</dt></div>
    <div class="rv" style="--d:330ms"><dd>100+</dd><dt>Hours of coding</dt></div>
  </dl>
</section>

<!-- ================= VOICES ================= -->
<section id="voices">
  <div class="eyebrow">Voices</div>
  <h2 class="d" style="margin-top:1.5rem"><span class="ln"><span>What they say.</span></span></h2>
  <div class="vg">
    <ul id="vlist"></ul>
    <div><blockquote><p id="vq"></p><footer id="vf"></footer></blockquote></div>
  </div>
</section>

<!-- ================= CONTACT ================= -->
<footer id="contact">
  <div class="eyebrow">Let's Connect</div>
  <h2 class="d"><span class="ln"><span>Got an idea or</span></span><span class="ln" style="--d:90ms"><span>an opportunity?</span></span></h2>
  <p class="lead rv">I'm open to internships, collabs and hackathon teams. Say hi, I reply to every message.</p>
  <!-- ✏️ STEP 4: your real email -->
  <a class="mail" href="mailto:alex@example.com">alex@example.com <i>↗</i></a>

  <div class="fbar">
    <div><p class="sig d">Alex Morgan</p><p class="small" style="margin-top:1rem">Built on Vercel in my first session.</p></div>
    <nav class="soc" aria-label="Social">
      <!-- ✏️ Paste your own profile links -->
      <ul>
        <li><a href="https://www.linkedin.com" target="_blank" rel="noreferrer noopener">LinkedIn</a></li>
        <li><a href="https://github.com" target="_blank" rel="noreferrer noopener">GitHub</a></li>
        <li><a href="https://x.com" target="_blank" rel="noreferrer noopener">X / Twitter</a></li>
      </ul>
    </nav>
    <p class="small">© 2026 Alex Morgan. All rights reserved.</p>
  </div>
</footer>
</main>

<script src="https://cdn.jsdelivr.net/npm/lenis@1.3.19/dist/lenis.min.js"></script>
<script>
/* ✏️ Voices: what mentors, teammates or friends say about you (placeholders for now) */
const voices=[
 {q:"Alex picks up new tools faster than anyone on our team. Always the first to try and the first to help.",n:"Teammate Name",r:"Hackathon Teammate"},
 {q:"Asks great questions, finishes what they start, and explains things so everyone understands.",n:"Mentor Name",r:"Senior / Mentor"},
 {q:"Reliable, curious and creative. Alex turned a rough idea into a working demo in one weekend.",n:"Friend Name",r:"Project Partner"}
];

/* ---------- smooth scroll ---------- */
let lenis=null;
try{lenis=new Lenis({smoothWheel:true});(function raf(t){lenis.raf(t);requestAnimationFrame(raf)})(0)}catch(e){}
document.querySelectorAll('a[href^="#"]').forEach(a=>a.addEventListener("click",e=>{
  const t=document.querySelector(a.getAttribute("href"));if(!t)return;e.preventDefault();
  closeMenu();lenis?lenis.scrollTo(t):t.scrollIntoView({behavior:"smooth"})}));

/* ---------- mobile menu ---------- */
const burger=document.getElementById("burger"),menu=document.getElementById("menu");
function closeMenu(){burger.classList.remove("open");menu.classList.remove("open")}
burger.onclick=()=>{burger.classList.toggle("open");menu.classList.toggle("open")};

/* ---------- adaptive rem above 1920px ---------- */
function grid(){const w=innerWidth,r=((1920-w)/1920)*100*.6666,s=16-(16*r)/100;
  s>16?document.documentElement.style.fontSize=s+"px":document.documentElement.style.removeProperty("font-size")}
grid();addEventListener("resize",grid);

/* ---------- split hero name into letters ---------- */
document.querySelectorAll("[data-split]").forEach(el=>{
  const t=el.textContent;el.textContent="";
  [...t].forEach((ch,k)=>{const s=document.createElement("span");s.className="c";s.style.setProperty("--k",k);s.textContent=ch;el.appendChild(s)})});
/* marquee: duplicate list for a seamless loop */
const tr=document.getElementById("track");tr.innerHTML+=tr.innerHTML;

/* ---------- preloader ---------- */
const pre=document.getElementById("pre"),cnt=document.getElementById("cnt");
const reduce=matchMedia("(prefers-reduced-motion: reduce)").matches;
function start(){document.body.classList.add("go");lenis&&lenis.start()}
if(reduce){pre.classList.add("gone");start()}
else{
  lenis&&lenis.stop();scrollTo(0,0);
  const t0=performance.now();
  (function tick(now){
    const p=Math.min((now-t0)/2000,1);cnt.innerHTML=Math.round(p*100)+"<i>%</i>";
    if(p<1)return requestAnimationFrame(tick);
    pre.classList.add("fade");
    setTimeout(()=>{pre.classList.add("wipe");setTimeout(()=>{pre.classList.add("gone");lenis&&lenis.start()},650)},500);
  })(t0);
  /* hero text starts as the curtain lifts (~2.5s) */
  setTimeout(()=>document.body.classList.add("go"),2500);
}

/* ---------- reveal on scroll (plays once) ---------- */
const io=new IntersectionObserver(es=>es.forEach(e=>{if(e.isIntersecting){e.target.classList.add("in");io.unobserve(e.target)}}));
document.querySelectorAll(".rv,section h2:not(.roles),#contact h2").forEach(el=>io.observe(el));

/* ---------- voices ---------- */
const vl=document.getElementById("vlist"),vq=document.getElementById("vq"),vf=document.getElementById("vf");
function show(i){
  [...vl.querySelectorAll(".vb")].forEach((b,k)=>b.classList.toggle("on",k===i));
  const v=voices[i];vq.innerHTML="“"+v.q.split(" ").map((w,k)=>`<span class="w" style="--k:${k}">${w}&nbsp;</span>`).join("").replace(/&nbsp;(?=<\/span>$)/,"")+"”";
  vf.textContent=v.n+" — "+v.r}
voices.forEach((v,i)=>{
  const li=document.createElement("li");
  li.innerHTML=`<button class="vb"><span class="i">0${i+1}</span><span><h3>${v.n}</h3><small>${v.r}</small></span><span class="r"></span></button>`;
  const b=li.firstChild;b.addEventListener("mouseenter",()=>show(i));b.addEventListener("focus",()=>show(i));b.addEventListener("click",()=>show(i));
  vl.appendChild(li)});
show(0);

/* ---------- liquid hover on the portrait (desktop only) ---------- */
const img=document.querySelector(".portrait img"),disp=document.getElementById("disp"),turb=document.getElementById("turb");
if(img&&innerWidth>768){
  let x=1,v=0,target=1,run=false;
  function step(){
    const k=140,c=13,dt=1/60;v+=(-k*(x-target)-c*v)*dt;x+=v*dt;
    disp.setAttribute("scale",x.toFixed(2));
    turb.setAttribute("baseFrequency",(.009+(x-1)/29*.013).toFixed(4));
    Math.abs(v)<.05&&Math.abs(x-target)<.05?(run=false,disp.setAttribute("scale",target)):requestAnimationFrame(step)}
  const go=t=>{target=t;if(!run){run=true;requestAnimationFrame(step)}};
  img.addEventListener("mouseenter",()=>go(30));img.addEventListener("mouseleave",()=>go(1));
}
</script>
</body>
</html> -->
```

> 💡 Check the new version with **Go Live** first, so you know it looks right before you publish it.

### 6.2 Push the Update

```bash
git add index.html
git commit -m "Upgrade index.html with polished portfolio layout"
git push
```

### 6.3 Verify the Automatic Deployment

1. Open your **Vercel Dashboard > Deployments** tab. Within seconds a new deployment appears and starts building.
2. When it shows **Ready**, refresh your live **`.vercel.app`** URL.

**Expected result:** your upgraded portfolio is live, and you never touched Vercel manually. 🎉

---

## 🧰 Troubleshooting

| Problem | Fix |
|---------|-----|
| `git: command not found` | Restart VS Code or your computer. If it persists, reinstall Git. |
| **Go Live** button is missing | Make sure Live Server is installed, then reopen the folder in VS Code. |
| Page looks unstyled | Check that the file names are exactly `style.css` and `script.js`, and that `index.html` links to them. |
| `remote origin already exists` | Run `git remote set-url origin https://github.com/YOUR_GITHUB_USERNAME/myportfolio.git` |
| `Author identity unknown` | Run the two `git config` commands in [Step 4.1](#41-set-your-git-identity-first-time-only). |
| `Authentication failed` or `403` on push | Sign in through the browser prompt, or confirm the repo URL has your correct username. |
| `src refspec main does not match any` | You haven't committed yet. Run `git add` and `git commit` first. |
| Push rejected (`fetch first`) | Run `git pull origin main --allow-unrelated-histories --no-edit`, then push again. |
| Vercel shows **404** | Make sure your file is named `index.html` (lowercase) and sits at the top level of the repo, not inside a subfolder. |
| Live site didn't update | Confirm `git push` succeeded, check the **Deployments** tab, then hard-refresh with `Ctrl + Shift + R` (`Cmd + Shift + R` on Mac). |

---

## 📖 Mini Glossary

| Term | Plain-English meaning |
|------|-----------------------|
| **Repository (repo)** | A project folder tracked by Git and stored on GitHub |
| **Commit** | A saved snapshot of your changes, with a message |
| **Push** | Uploading your commits from your computer to GitHub |
| **Pull** | Downloading changes from GitHub to your computer |
| **Branch** | A line of development. `main` is the primary one |
| **Remote / origin** | The GitHub copy of your repo |
| **Localhost** | A website running only on your own computer |
| **Deploy** | Publishing your site so anyone can visit it |
| **CI/CD** | Automation that tests and deploys your code each time you push |

---

## 🙌 What's Next?

- Add your own projects, photo, and contact links to the portfolio
- Connect a custom domain in Vercel (**Project > Settings > Domains**)
- Learn branches and pull requests to work safely on bigger changes

**Happy building!** If this guide helped you, give it a ⭐ on GitHub.
