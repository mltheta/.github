<div align="center">

<img src="https://raw.githubusercontent.com/mltheta/mltheta/main/public/logo.png" alt="MLTheta Logo" width="110" />

# MLTheta

### Learn. Visualize. Experiment. Understand AI.

*Don't just read it — rotate it, simulate it, and test yourself, on the web or offline on your phone.*

[![Website](https://img.shields.io/badge/Website-mltheta.site-3b82f6?style=for-the-badge&logo=vercel&logoColor=white)](https://www.mltheta.site)
[![Android APK](https://img.shields.io/badge/Android%20APK-v2.1.0-3ddc84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/mltheta/mltheta-mobile/releases/latest)
[![License](https://img.shields.io/badge/License-MIT%20%2F%20CC--BY--SA-6366f1?style=for-the-badge)](https://github.com/mltheta/mltheta)
[![Contact](https://img.shields.io/badge/Contact-contact%40mltheta.site-ec4899?style=for-the-badge&logo=gmail&logoColor=white)](mailto:contact@mltheta.site)

</div>

---

## 👋 About MLTheta

**MLTheta** is a free, open-source, visual, and interactive Machine Learning textbook and learning platform designed for college and undergraduate students.

Instead of treating Machine Learning as a wall of static equations and black-box boilerplate, MLTheta pairs rigorous mathematical derivations and mobile-first LaTeX rendering with **interactive 2D/3D visualizations**, **hands-on WebGL simulations**, **structured study planning**, **MCQ revision banks**, and **offline-first Android support**.

---

## 🗂️ Organization Repositories

MLTheta is structured as a modular ecosystem across four repositories:

| Repository | Purpose | Tech / Contents |
| :--- | :--- | :--- |
| **[`mltheta/mltheta`](https://github.com/mltheta/mltheta)** | Core interactive textbook, 3D Curriculum Universe, Study Planner, 3D Simulation Lab, and static web platform | Next.js 15, React 19, TypeScript, Tailwind CSS, MDX, D3, Three.js, KaTeX |
| **[`mltheta/mltheta-mobile`](https://github.com/mltheta/mltheta-mobile)** | Native offline-first Android wrapper packaging the static web export into signed release APKs (`v2.1.0`, <15 MB, Android 7.0+) | Capacitor 8, Android SDK, Gradle, automated release CI |
| **[`mltheta/resources`](https://github.com/mltheta/resources)** | Decoupled academic study notes vault synced directly into lesson pages and `/resources` | LaTeX sources (`.tex`), compiled PDFs (`.pdf`), summary sheets (`.md`), Jupyter notebooks (`.ipynb`) |
| **[`mltheta/.github`](https://github.com/mltheta/.github)** | Organization profile, community documentation, and shared metadata | Organization `profile/README.md` |

---

## ✨ Platform Highlights

- **🌌 3D Curriculum Universe (`/`):** Explore all **7 curriculum parts (galaxies)**, **35 chapters (star systems)**, and **158 topics (planets)** in an interactive Three.js cosmos—drag to orbit, click any galaxy, star, or planet to fly in, and track completed topics with orbital progress rings.
- **📅 Smart Study Planner (`/plan` & `/plan/new`):** Search across all 158 topics, choose from 7 curated learning tracks (`ML Foundations Starter`, `Math for Machine Learning`, `Classical ML Mastery`, `Deep Learning & Transformers`, `LLMs & Applied NLP`, `MLOps & Deployment`, `3D Interactive Labs`), auto-include and topologically order prerequisites, set weekly study days, and export `.ics` calendar schedules with 10-minute session reminders.
- **🧪 3D Simulation Lab (`/simulate` & `/embed/simulate/[id]`):** Experiment with real-time WebGL simulations (`Gradient descent`, `Orbits`, `Sorting race`, `Wave interference`) featuring drag-to-orbit cameras, parameter sliders, presets, live telemetry, and iframe embeds.
- **📖 Interactive 8-Section Lessons (`/learn`):** Every lesson follows a unified pedagogical blueprint (`What is it?` → `Why we need it` → `Explained in detail` → `What to try` → `Notes & Formula` → `Quiz` → `Teach & Solidify` → `Resources & GitHub`), combining interactive D3/Three.js figures, symbol tables, active-recall prompts, and up to 25 MCQs per topic.
- **📚 Study Resource Vault (`/resources`):** Browse and download LaTeX notes, PDFs, Python references, and Jupyter notebooks synced from [`mltheta/resources`](https://github.com/mltheta/resources).
- **🌐 Bilingual & Eye-Care Reading UX:** English (`EN`) and Bengali (`বাংলা`) language toggle, warm sepia paper palette (`#f4eed9`) alongside dark mode, collapsible Focus sidebar, and instant `Cmd/Ctrl + K` command search.
- **📱 Offline-First Android App:** Standalone signed Android APK built via [`mltheta/mltheta-mobile`](https://github.com/mltheta/mltheta-mobile/releases/latest) so students can read lessons, manipulate 2D/3D figures, and take quizzes with zero internet connection.

---

## 📚 Curriculum Architecture (7 Parts · 35 Chapters · 158 Topics)

| Part | Title | Chapters | Topics | Focus Areas |
| :--- | :--- | :---: | :---: | :--- |
| **0** | **Programming and Tools** | 5 | 24 | Python fundamentals, NumPy, pandas, Matplotlib/Seaborn, Git & SQL |
| **1** | **Math Foundations** | 5 | 28 | Linear algebra, calculus, probability, statistics, optimization & information theory |
| **2** | **Data Handling** | 4 | 16 | EDA, missing data & outliers, feature scaling/encoding, data splitting & leakage |
| **3** | **Classical Machine Learning** | 6 | 33 | Regression, classification, ensemble methods, clustering, dimensionality reduction, evaluation |
| **4** | **Deep Learning** | 6 | 24 | MLPs, backprop, regularization, CNNs, RNNs/LSTMs, attention & transformers, VAEs/GANs |
| **5** | **Specialized Areas** | 6 | 24 | Computer vision, NLP, LLMs (RAG, LoRA, prompting), time series, recommenders, RL |
| **6** | **MLOps and Deployment** | 3 | 9 | Experiment tracking, dataset/model versioning, API serving, Docker, drift & monitoring |
| **Total** | **Full Curriculum** | **35** | **158** | *49 interactive MDX lessons live and growing* |

---

## 🛠️ Tech Stack

- **Web Framework:** Next.js 15 (App Router, static export `out/`), React 19, TypeScript 5, Tailwind CSS
- **Authoring & Math:** MDX (`@next/mdx`), KaTeX (`remark-math`, `rehype-katex`), PrismJS
- **Visualizations:** Three.js (3D Universe, 3D surface plots, interactive simulations), D3.js (interactive 2D figures), Framer Motion, Lucide Icons
- **Mobile Runtime:** Capacitor 8 (`@capacitor/app`, `@capacitor/browser`, `@capacitor/network`, `@capacitor/preferences`, `@capacitor/share`, `@capacitor/splash-screen`, `@capacitor/status-bar`), Java JDK 17/21, Android Gradle
- **CI/CD:** GitHub Actions (ESLint, TypeScript/Next.js static build checks, web bundle packaging, and automated Android APK releases)

---

## 🤝 Contributing

We welcome educators, students, researchers, and developers! Whether you are authoring a new lesson, building a 2D/3D visualization, translating to Bengali, writing LaTeX study notes, or fixing UI bugs, we keep contributions conflict-free:

### Core Rule: `1 Contributor = 1 Branch = 1 Topic`

1. **Claim an open issue** in [`mltheta/mltheta/issues`](https://github.com/mltheta/mltheta/issues) (or pick an issue labeled `good first issue`).
2. **Create a focused branch** from `main`:
   - `content/<part-slug>/<topic-slug>` for lessons & figures
   - `feat/<name>` or `fix/<name>` for platform features & fixes
3. **Author & verify:**
   - For lessons: follow the 8-section template in [`CONTRIBUTING.md`](https://github.com/mltheta/mltheta/blob/main/CONTRIBUTING.md) and run `npm run lint` + `npm run build` in `mltheta/mltheta`.
   - For study notes, PDFs, and notebooks: contribute under `<part>/<chapter>/<topic>/` in [`mltheta/resources`](https://github.com/mltheta/resources) (do not commit heavy binaries into `mltheta/mltheta`).
4. **Open a Pull Request** referencing the issue (`Closes #<issue-number>`).

---

## 📜 Licensing

- **Source Code:** [MIT License](https://opensource.org/licenses/MIT)
- **Educational Content & Lessons:** [CC-BY-SA](https://creativecommons.org/licenses/by-sa/4.0/) (study notes in `mltheta/resources` under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/))

---

## 📬 Links & Contact

- **Website:** [www.mltheta.site](https://www.mltheta.site) (mirror: [mlens-theta.vercel.app](https://mlens-theta.vercel.app))
- **Android Releases:** [github.com/mltheta/mltheta-mobile/releases](https://github.com/mltheta/mltheta-mobile/releases/latest)
- **Issues & Feature Requests:** [github.com/mltheta/mltheta/issues](https://github.com/mltheta/mltheta/issues)
- **Discussions & Ideas:** [github.com/mltheta/mltheta/discussions](https://github.com/mltheta/mltheta/discussions)
- **Email:** [contact@mltheta.site](mailto:contact@mltheta.site)

<div align="center">
  <sub>Built in the open by the MLTheta community at <a href="https://www.mltheta.site">www.mltheta.site</a></sub>
</div>
