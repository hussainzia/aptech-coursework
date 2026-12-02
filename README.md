<div align="center">

# 📚 Aptech Coursework

**My web development course work at Aptech: projects, practice pages and assignments**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)

### [🌐 Try the projects live →](https://hussainzia.github.io/aptech-coursework/)

</div>

---

## ⭐ Featured projects

| Project | Description | Tech |
|---------|-------------|------|
| [**Star Classes website**](Aptech/E-Project%20Star%20Classes/Project) ([live](https://hussainzia.github.io/aptech-coursework/Aptech/E-Project%20Star%20Classes/Project/)) | My e-project: a responsive website for a coaching academy with a hero slider, course filter and search, faculty, contact form and map | HTML, CSS, Bootstrap 5, JS |
| [**Rock Paper Scissors**](Aptech/js/rock%2Cpaper%2Csciessor) | Browser game with a scoreboard, keyboard shortcuts and animated results | HTML, CSS, JS |
| [**CRUD app**](Aptech/js/crud) | Add, edit and delete items. Saved in the browser with `localStorage` | HTML, CSS, JS |
| [**Calculator**](Aptech/web/portfolio/script.html) | Dark-theme calculator with keyboard support | HTML, CSS, JS |
| [**PHP login system**](Aptech/php/login) ([live demo](https://hussainzia.github.io/aptech-coursework/Aptech/php/login/demo/)) | Sign up, log in and log out with hashed passwords and prepared statements | PHP, MySQL, Bootstrap |
| [**News website**](Aptech/js/news%20web) | News cards generated from a JavaScript array | HTML, CSS, JS |

## 🗂️ What's inside

```
Aptech/
├── E-Project Star Classes/   Final e-project website
├── PROJECT/                  Early versions of the e-project and footer experiments
├── js/                       JavaScript practice: arrays, functions, DOM, events, mini apps
├── advance js/               DOM, objects, arrays and API practice
├── php/login/                PHP + MySQL login system (+ demo/ for GitHub Pages)
├── Bootstrap/                Bootstrap layouts, sliders and components
├── w3school/                 CSS cards, colours and responsive layouts
├── web/                      HTML & CSS basics: tags, tables, flexbox, positioning
├── tech wiz/                 "Home Styler" pages and product cards
├── nav bar/ · responsive/    Navigation bar and responsive design practice
└── Dart/                     First Dart programs
```

## 🚀 How to run

Most projects are plain HTML, CSS and JavaScript:

1. Download the repo (**Code → Download ZIP**) or clone it:
   ```bash
   git clone https://github.com/hussainzia/aptech-coursework.git
   ```
2. Open any `index.html` in your browser. For the best result, use the VS Code **Live Server** extension.

The PHP login system needs a local server such as XAMPP. See [its README](Aptech/php/login/README.md) for the steps.

> **Why is the PHP version not live?** GitHub Pages only serves static files (HTML, CSS, JavaScript), so it cannot run PHP, Laravel or MySQL. The [live demo](https://hussainzia.github.io/aptech-coursework/Aptech/php/login/demo/) runs the same sign-up, login and logout pages in the browser instead. To put the real PHP version online, use a PHP host such as InfinityFree or a VPS.

## 🛠️ Recent clean-up

- **Repository tidy-up:** removed Office files, PDFs, zip archives and editor settings so the repo only holds the coursework code (about 6 MB instead of 97 MB).
- **PHP login live demo:** added a browser version that runs on GitHub Pages, and fixed image and stylesheet links that broke on GitHub Pages.
- **Star Classes:** rebuilt the page so it is fully responsive. Shrunk the banner images from about 25 MB each to about 200 KB. Fixed the slider skipping slides (Bootstrap was loaded twice). Fixed the broken download links and the footer, which wasn't loading.
- **JavaScript practice:** fixed crashes from a wrong `getElementById("#id")` call, a missing button id, a `home.html` reference without quotes, and undefined variables.
- **CRUD app:** item text is now inserted safely, so typing HTML can't inject code.
- **PHP login:** fixed syntax errors and now uses hashed passwords, prepared statements and sessions.
- **Calculator:** repaired a file that contained pasted chat text and only evaluates valid maths expressions.

---

<div align="center">

Made by [Hussain Zia](https://github.com/hussainzia)

</div>
