<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=transparent&fontColor=3B82F6&height=120&text=Introduction%20to%20CSS3&fontSize=44&fontAlignY=45&desc=University%20of%20Michigan%20%E2%80%A2%20Coursera%20Final%20Capstone%20Project&descAlignY=76&descSize=16" alt="Introduction to CSS3 — Coursera Project" />

  <p>
    <a href="https://shariar-ahamed.github.io/CSS3_Coursera_Project/">
      <img src="https://img.shields.io/badge/Live_Demo-Explore_Site-0056D2?style=for-the-badge&logo=githubpages&logoColor=white" alt="Live Demo" />
    </a>
    <img src="https://img.shields.io/badge/Coursera-University_of_Michigan-00274C?style=for-the-badge&logo=coursera&logoColor=FFCB05" alt="Coursera UMich" />
    <img src="https://img.shields.io/badge/CSS3-Grid_%26_Flexbox-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
    <img src="https://img.shields.io/badge/A11y-Skip_Link-10B981?style=for-the-badge" alt="Accessibility" />
  </p>
</div>

---

## 🎓 Course & Credential Context

| Attribute | Details |
| :--- | :--- |
| **Course** | Introduction to CSS3 *(Web Design for Everybody Specialization)* |
| **Institution** | University of Michigan |
| **Platform** | Coursera |
| **Deliverable** | Final Peer-Graded Multi-Page Website Assignment |
| **Live Deployment** | [shariar-ahamed.github.io/CSS3_Coursera_Project](https://shariar-ahamed.github.io/CSS3_Coursera_Project/) |

---

## 📖 Overview

This repository contains my final capstone submission for the **Introduction to CSS3** course by the **University of Michigan** on **Coursera**. The project demonstrates foundational modern CSS layout techniques, keyboard accessibility, box-model styling, and interactive pseudo-class selectors across a cohesive 3-page static website.

---

## 🧪 Rubric Requirements & CSS3 Implementation

| Requirement | CSS Implementation (`style.css`) | Page Scope |
| :--- | :--- | :--- |
| **Keyboard Accessibility** | `.skip-link` positioned off-screen (`left: -999px`) and revealed dynamically on `:focus` | All pages |
| **Flexbox Navigation** | `.navbar ul` horizontal Flexbox layout (`#2c3e50`) with smooth `#e67e22` `:hover` transitions | All pages |
| **CSS Box Model** | `.styled-image` combining `border: 4px solid #3498db`, `padding: 5px`, and `border-radius: 12px` | All pages |
| **CSS Grid Layout** | `.gallery-grid` 3-column layout (`grid-template-columns: repeat(3, 1fr)`, `gap: 15px`) | `gallery.html` |
| **Structural Pseudo-Class** | `.gallery-grid img:nth-child(even)` applying alternating `border-radius: 50px` framing | `gallery.html` |
| **Interactive Typography** | `.hover-text:hover` smooth color (`#e74c3c`) & font-weight transition | `about.html` |

---

## 📄 Multi-Page Structure

```text
CSS3_Coursera_Project/
├── index.html      # Home page — skip link, Flexbox navbar, intro & hero image
├── gallery.html    # Photo gallery — 3-column CSS Grid & :nth-child alternating frames (5 images)
├── about.html      # About page — course overview, image framing & hover text effect
├── style.css       # Unified stylesheet (accessibility, Flexbox, Grid, Box Model, pseudo-classes)
└── README.md       # Academic documentation
```

---

## 🚀 Run Locally

```bash
# Clone the repository
git clone https://github.com/Shariar-Ahamed/CSS3_Coursera_Project.git
cd CSS3_Coursera_Project

# Open index.html in any modern web browser
```

---

## 👨‍💻 Author

**Shariar Ahamed**  
💻 GitHub: [@Shariar-Ahamed](https://github.com/Shariar-Ahamed)
