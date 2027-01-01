# Gopal Gudipati · Software Developer

[Visit my portfolio](https://gopal-gudipati-portfolio.vercel.app/) · [Download my résumé](https://gopal-gudipati-portfolio.vercel.app/Gopal-Gudipati-Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/v-s-s-s-gopal-gudipati/)

I build REST APIs with Java and Spring Boot, and full-stack applications with React and PostgreSQL. At Leadrat, I work on a real estate CRM, tracing issues from the filters people use in the browser to the workflows that process their documents.

**Open to software developer roles.** [Get in touch](https://gopal-gudipati-portfolio.vercel.app/#contact)

## Selected projects

| Project | Engineering focus | Explore |
| --- | --- | --- |
| Cyber-Heist | The server regenerates puzzle answers from a seed to validate guesses without exposing solutions to players. | [Case study](https://gopal-gudipati-portfolio.vercel.app/case-study.html?project=cyber-heist) · [Play](https://cyber-heist-nine.vercel.app) |
| StayNest | Role-based access for guests, hosts and admins across property listings and bookings. | [Case study](https://gopal-gudipati-portfolio.vercel.app/case-study.html?project=staynest) · [Demo](https://stay-nest-delta.vercel.app) |
| AI FitTrack | Workout logging, nutrition tracking and AI-assisted food recognition with portion estimates. | [Case study](https://gopal-gudipati-portfolio.vercel.app/case-study.html?project=fittrack) · [Demo](https://fitness-tracker-sepia-nine.vercel.app) |
| Smart Todo | Scheduled reminders backed by PostgreSQL and Supabase. | [Case study](https://gopal-gudipati-portfolio.vercel.app/case-study.html?project=smart-todo) · [Demo](https://smart-todo-murex.vercel.app) |
| Smart Air Pollution Detector | My M.Tech research compared four machine learning models for predicting air pollution levels. | [Source](https://github.com/GopalGudipati/Smart-Air-Pollution-Detection-using-Machine-Learning) · [Demo](https://smart-air-pollution-detection.onrender.com) |
| NIFTY Intelligence | Personal market-research app focused on explainable NIFTY 50 analysis; real-data ingestion and live validation are still in progress. | [Repository](https://github.com/GopalGudipati/Nifty-Intelligence) |

## Technical writing

- [How Cyber-Heist generates and checks puzzles](https://gopal-gudipati-portfolio.vercel.app/writing-puzzle-engine.html)
- [How Smart Todo schedules reminders in the database](https://gopal-gudipati-portfolio.vercel.app/writing-db-scheduler.html)

## Run the portfolio locally

The portfolio uses HTML, CSS and vanilla JavaScript. It requires no build step or API keys. With Git and Python 3 installed, run the following commands.

```sh
git clone https://github.com/GopalGudipati/portfolio.git
cd portfolio
python -m http.server 8000 --bind 127.0.0.1
```

Open [localhost on port 8000](http://127.0.0.1:8000/). On Windows, use `py -3` in place of `python` if needed.

Try switching themes, filtering projects and playing the [60-second puzzle demo](https://gopal-gudipati-portfolio.vercel.app/#play). The demo runs in the browser. The full multiplayer game uses a separate backend.

## Maintain the site

| Files | What to update |
| --- | --- |
| [index.html](index.html) | Introduction, availability, projects, experience and contact links |
| [styles.css](styles.css) | Responsive layouts and light and dark themes |
| [script.js](script.js) | Navigation, filters, puzzle demo, theme preferences and GitHub activity |
| [case-study-content.js](case-study-content.js) and [case-studies.js](case-studies.js) | Case study content and rendering |
| [writing.html](writing.html) and `writing-*.html` | Article index and individual articles |
| [sw.js](sw.js) and [manifest.webmanifest](manifest.webmanifest) | Offline files, cache version and installation metadata |

The GitHub activity strip falls back to a static list when the API is unavailable. The contact form opens a draft in the visitor’s email app. The visitor sends it from there.

## Deploy to Vercel

Deploy from the repository root using Node.js and npm. The [Vercel configuration](vercel.json) serves the root directly. The local `dist/` folder is excluded.

```sh
npx vercel login
npx vercel
```

Review the preview on mobile and desktop in both themes. When changing cached assets, bump `CACHE` in [sw.js](sw.js) before deploying so returning visitors receive the updated files.

```sh
npx vercel --prod
```
