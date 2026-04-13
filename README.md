# 👀 GitPeek — GitHub Profile Viewer

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![GitHub API](https://img.shields.io/badge/GitHub%20API-181717?style=for-the-badge&logo=github&logoColor=white)

> Search any GitHub user and instantly see their profile, stats, and top repositories — all in one clean dark UI!

---

## ✨ Features

- 🔍 **Search Any User** — Type any GitHub username and get full profile instantly
- 📊 **Live Stats** — Repos, Followers, Following, Gists count
- 📁 **Top Repos** — Shows top 6 repos sorted by stars with language & fork info
- 🌐 **Zero Dependencies** — Pure HTML/CSS/JS, no npm, no frameworks
- 🎨 **GitHub-inspired Dark UI** — Feels like home for developers
- ⚡ **Fast** — Uses GitHub REST API directly

---


## 🛠️ Setup

### 1. Clone the repo
```bash
git clone https://github.com/madhacker912/github-profile-viewer.git
cd github-profile-viewer
```

### 2. Open in browser
```bash
# No setup needed! Just open:
open index.html
```

> **Note:** GitHub API allows 60 requests/hour unauthenticated. For more, add a GitHub token.

---

## 📁 Project Structure

```
github-profile-viewer/
├── index.html      # Complete app — HTML + CSS + JS
└── README.md       # You are here
```

---

## 🧠 How It Works

1. User enters a GitHub username
2. App fetches from `api.github.com/users/{username}` and `api.github.com/users/{username}/repos`
3. Profile, stats, and top repos rendered instantly
4. Click any repo card → opens directly on GitHub

---

## 🔧 API Used

```
GET https://api.github.com/users/{username}
GET https://api.github.com/users/{username}/repos?sort=stars&per_page=6
```

No API key needed for basic usage!

---

## 📜 License

MIT License — free to use! 🚀

---

## 👨‍💻 Author

**Saksham Gupta** — Vibe Coder from Kanpur 🎯

[![GitHub](https://img.shields.io/badge/GitHub-madhacker912-181717?style=flat&logo=github)](https://github.com/madhacker912)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Saksham--Gupta-0077B5?style=flat&logo=linkedin)](https://linkedin.com/in/Saksham-Gupta-9125obito)
[![Portfolio](https://img.shields.io/badge/Portfolio-saksham9125.netlify.app-00C7B7?style=flat&logo=netlify)](https://saksham9125.netlify.app)
