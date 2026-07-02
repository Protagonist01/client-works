<div align="center">

# Client Works

**A curated portfolio of freelance and agency projects by [Protagonist01](https://github.com/Protagonist01)**

NDA-safe case studies showcasing business outcomes, architecture decisions, and engineering craft — without exposing proprietary source code.

![Portfolio](https://img.shields.io/badge/Portfolio-Case_Studies-1a1a2e?style=flat)
![Status](https://img.shields.io/badge/Status-Active-2ecc71?style=flat)
![Projects](https://img.shields.io/badge/Projects-2-8e44ad?style=flat)

</div>

---

## Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### ⚙️ Automated Testimony Operations System

![Testimony System](works/testimony.png)

**Industry:** Faith-based Nonprofit

![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat&logo=supabase&logoColor=white)

Designed and developed an authenticated operations dashboard that reduced a manual workflow previously handled by **10 people over a week** to **one person in under an hour**.

🔗 **[Read the full case study →](automated-testimony-operations-system/README.md)**

</td>
<td width="50%" valign="top">

### 🍈 Fruit Quality Prediction System

![Fruit Quality System](works/fq4.png)

**Industry:** AgricTech · Research

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)

Full-stack ML web app combining image-based ripeness classification (**90.10% accuracy**) with multi-output post-harvest quality forecasting (**R² > 0.99**).

🔗 **[Read the full case study →](fruit-quality-prediction-system/README.md)**

</td>
</tr>
</table>

---

## Repository Structure

```text
client-works/
├── README.md                          ← You are here
├── works/                             ← Hero images for project cards
│
├── automated-testimony-operations-system/
│   ├── README.md                      ← STAR-format case study
│   ├── architecture.md                ← Sanitized architecture overview
│   ├── scrubbed-config.example.md     ← Anonymized config patterns
│   └── screenshots/                   ← Approved visual evidence
│
└── fruit-quality-prediction-system/
    ├── README.md                      ← STAR-format case study
    ├── architecture.md                ← Sanitized architecture overview
    ├── scrubbed-config.example.yaml   ← Anonymized config patterns
    └── screenshots/                   ← Approved visual evidence + demo GIF
```

---

<details>
<summary>🔒 Safety & Redaction Policy</summary>

### What's excluded

- Raw proprietary client source code
- Secrets, tokens, API keys, private URLs, client databases, production logs, or internal documentation
- Real client names (unless the client approved public attribution)
- Implementation internals beyond architecture notes and decision records

### What's included

- Business outcomes with verified metrics
- Sanitized architecture diagrams and data-flow overviews
- Anonymized configuration patterns
- Approved screenshots and demo media
- Engineering decision rationale

> Client names, private infrastructure details, and protected business logic are intentionally excluded or anonymized throughout.

</details>

<details>
<summary>📁 Adding a New Project</summary>

Use the [project preparation prompt](PROJECT_PREP_PROMPT.md) inside the original project workspace to generate a sanitized case-study folder, then copy only the generated output into this repository.

Each project folder should include:

| File / Folder | Purpose |
|---------------|---------|
| `README.md` | STAR-format case study (Situation → Task → Action → Result) |
| `architecture.md` | Sanitized architecture overview with private names removed |
| `scrubbed-config.example.*` | Anonymized configuration, CI/CD, or deployment sample |
| `screenshots/` | Approved screenshots, GIFs, mockups, or redacted captures |

</details>
