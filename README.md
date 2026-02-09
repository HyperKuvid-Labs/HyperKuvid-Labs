# HyperKuvid-Labs

Website for the art gallery of featured projects.

## Mission & Goals

HyperKuvid-Labs is dedicated to building an immersive platform that showcases developer projects as an interactive "Art Gallery". Our goal is to elevate the way software projects are presented, moving beyond static lists to dynamic, 3D experiences. We also aim to empower developers with AI-driven tools, such as digital twins that can answer questions on their behalf.

## Domains & Projects

### 🎨 Immersive Showcase (`apps/client`)

The centerpiece of our platform is a sophisticated frontend application built with **Next.js**, **React**, **Three.js** (@react-three/fiber), and **Framer Motion**. This application transforms project portfolios into an interactive 3D gallery, allowing visitors to explore featured works in a visually stunning environment.

### 🌐 Standard Web Interface (`apps/web`)

Complementing the showcase is our core web interface, built with **Next.js**. This application handles standard web interactions and serves as a foundational component for the platform's user interface.

### ⚙️ Backend Services (`apps/backend`)

Powering the platform is a robust backend service built with **Node.js** and **Express**. Key features include:

-   **API Services**: RESTful APIs documented with Swagger.
-   **Data Management**: Uses **Prisma** ORM with **PostgreSQL** for reliable data persistence.
-   **Authentication**: Secure user authentication using JWT.
-   **Workflow Automation**: Automated email notifications (via Nodemailer) for project approvals and rejections.

### 🤖 AI Personal Assistant

We are experimenting with AI to create personalized digital assistants. Using Google's **Gemini API**, our "Ask Me" bot can ingest personal data and project history to answer questions as if it were the developer themselves, providing a unique, interactive way for users to learn about creators.

### 📚 Documentation (`apps/docs`)

Comprehensive documentation for the platform and its components, built with **Next.js**.

## Tech Stack Summary

-   **Frontend**: Next.js, React, Tailwind CSS, Three.js, Framer Motion
-   **Backend**: Node.js, Express, Prisma, PostgreSQL
-   **AI**: Google Gemini API
-   **Tooling**: Turborepo, Bun, ESLint, TypeScript
