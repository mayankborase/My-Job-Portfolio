# Mayank Borase — Developer Portfolio

Personal developer portfolio showcasing projects, technical skills, education, training, and certifications. Built with React 19, TypeScript, Vite, and Tailwind CSS.

![React](https://img.shields.io/badge/React-19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-5+-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

## ✨ Features

- **Responsive Hero & About Sections** — Clean introduction, animated marquee bar, and focus-area cards
- **Interactive Project Showcase** — Filterable project cards with detailed modals covering problem statement, features, tech stack, challenges, and future scope
- **Categorized Skills Matrix** — Languages, Web Development, Backend & Databases, Mobile, AI/ML, and Developer Tools
- **Education, Training & Certifications** — Structured timeline of academic coursework and hands-on engineering work
- **Resume & Contact Sections** — Integrated resume preview modal and direct contact details
- **Dynamic Visual Polish** — Smooth animations powered by `motion` plus a liquid background and theme dock

## 🛠️ Tech Stack

- **Frontend:** React 19, TypeScript, Vite
- **Styling:** Tailwind CSS v4, Lucide React icons
- **Animations:** Motion
- **Backend / Utilities:** Express, dotenv, `@google/genai` (configured in `package.json`)

## 📁 Project Structure

```text
My-Job-Portfolio/
├── .github/workflows/codeql.yml
├── README.md
└── mayank-portfolio-source/
    ├── index.html
    ├── metadata.json
    ├── package.json
    ├── tsconfig.json
    ├── vite.config.ts
    └── src/
        ├── App.tsx
        ├── main.tsx
        ├── index.css
        ├── components/      # UI sections, modals, cards, navbar, theme dock
        └── data/
            ├── profile.ts   # Name, bio, socials, resume config
            ├── projects.ts  # Portfolio project entries & details
            ├── skills.ts    # Skill categories & floating badges
            └── timeline.ts  # Education, training, certifications
```

## 🚀 Run Locally

The app source lives inside the `mayank-portfolio-source/` directory.

```bash
# 1. Clone the repository
git clone https://github.com/mayankborase/My-Job-Portfolio.git

# 2. Move into the app directory
cd My-Job-Portfolio/mayank-portfolio-source

# 3. Install dependencies
npm install

# 4. Start the development server
npm run dev
```

### Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts Vite dev server on port `3000` |
| `npm run build` | Builds the production bundle |
| `npm run preview` | Previews the production build locally |
| `npm run lint` | Runs TypeScript type checking (`tsc --noEmit`) |
| `npm run clean` | Removes `dist` and `server.js` |

## ✏️ Customization

To update portfolio content, edit the typed data files inside `mayank-portfolio-source/src/data/`:
- `profile.ts` — bio, location, social links, resume summary
- `projects.ts` — project listings, tags, and modal case studies
- `skills.ts` — skill categories and proficiency levels
- `timeline.ts` — education, training, and certification items

## 📬 Contact

- **GitHub:** [@mayankborase](https://github.com/mayankborase)
- **LinkedIn:** [mayank-borase-474a842a3](https://www.linkedin.com/in/mayank-borase-474a842a3)
- **Email:** mayankborase9@gmail.com
