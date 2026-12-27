# Tailwind portfolio

Browse skills, selected work and contact information in a responsive personal portfolio.

[![CI](https://github.com/Sohail-AI-Architect/portfolio_tailwind_css/actions/workflows/ci.yml/badge.svg)](https://github.com/Sohail-AI-Architect/portfolio_tailwind_css/actions/workflows/ci.yml) ![Next.js 16.5.3](https://img.shields.io/badge/Next.js%2016.5.3-155e75?style=flat-square) ![React 19](https://img.shields.io/badge/React%2019-374151?style=flat-square) ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-6d28d9?style=flat-square)

[Check runs](https://github.com/Sohail-AI-Architect/portfolio_tailwind_css/actions) · [Report an issue](https://github.com/Sohail-AI-Architect/portfolio_tailwind_css/issues)

## How it works

Next.js renders the portfolio. Tailwind handles responsive styles and AOS supplies scroll animations. Use the nested application folder as the project root for builds and hosting.

## Run locally

Use Node.js 24 and npm.

~~~sh
git clone https://github.com/Sohail-AI-Architect/portfolio_tailwind_css.git
cd portfolio_tailwind_css
cd portfolio-tailwind-css-main/
npm ci
npm run dev
~~~

Open [localhost:3000](http://localhost:3000). No environment credentials are required.

## Verify changes

~~~sh
npm run lint
npm run typecheck
npm run build
~~~
