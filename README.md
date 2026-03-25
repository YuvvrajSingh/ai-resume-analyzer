# 🧠 Resumind: AI Resume Analyzer

<div align="center">

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white&style=for-the-badge)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white&style=for-the-badge)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white&style=for-the-badge)
![React Router](https://img.shields.io/badge/React_Router-7-CA4245?logo=reactrouter&logoColor=white&style=for-the-badge)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white&style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white&style=for-the-badge)

**Transform your job search with AI-driven ATS optimization.**

[Explore Demo](#demo) • [Key Features](#features) • [Tech Stack](#tech-stack) • [Getting Started](#getting-started)

</div>

![Resumind Banner](public/readme/hero-banner.png)

## 📝 Overview

**Resumind** is a high-performance, AI-powered resume analysis platform designed to help job seekers bypass "The Black Hole" of Applicant Tracking Systems (ATS). By leveraging modern AI models and role-specific context, Resumind provides granular feedback on your resume's impact, tone, and technical alignment.

### 🎬 Demo

![Resumind Demo](public/readme/demo.gif)

## ✨ Key Features

- **🔐 Secure Puter Auth:** Enterprise-grade sign-in flow powered by the Puter JS SDK.
- **📄 PDF Intelligence:** Seamless PDF uploads with automatic first-page preview generation via `pdfjs-dist`.
- **🎯 Role-Aware Analysis:** Feedback isn't generic; it's tailored to your specific Job Title and Job Description.
- **📊 Structured Scoring:** Comprehensive breakdown across five pillars:
  - **ATS Compatibility**
  - **Tone & Style**
  - **Content Quality**
  - **Structural Integrity**
  - **Skill Gap Analysis**
- **🗂️ Analysis History:** A persistent dashboard to track your improvements and previous resume versions.
- **🛠️ Developer Utility:** Built-in `/wipe` route for rapid local testing and data reset.

## 🛠️ Tech Stack

| Category             | Technology                           |
| :------------------- | :----------------------------------- |
| **Frontend**         | React 19, Vite 6, TypeScript         |
| **Routing**          | React Router 7                       |
| **State Management** | Zustand                              |
| **Styling**          | Tailwind CSS v4                      |
| **Backend / BaaS**   | Puter SDK (Auth, FS, KV Storage, AI) |
| **PDF Processing**   | pdfjs-dist                           |
| **Deployment**       | Docker (Ready)                       |

---

## ⚙️ How It Works

1.  **Authentication:** User initializes a session via Puter's cloud environment.
2.  **Context Injection:** User provides the target job description to guide the AI's "lens."
3.  **Storage:** The resume is stored in Puter's decentralized file system.
4.  **Transformation:** The PDF is converted to a PNG for visual previewing.
5.  **Inference:** The AI model processes the resume against a strict JSON schema for consistent feedback.
6.  **Persistence:** Metadata and results are keyed in Puter KV for instant dashboard retrieval.

## 🛣️ Routes

- **`/`**: Dashboard & Resume History
- **`/auth`**: Login/Logout management
- **`/upload`**: Multi-step resume analysis wizard
- **`/resume/:id`**: Deep-dive feedback and scoring page
- **`/wipe`**: (Dev Only) Data destruction utility

---

## 📂 Project Structure

```text
├── app/
│   ├── routes/          # Page-level components & route logic
│   ├── components/      # Atomic UI units (Uploader, Score Cards, Modals)
│   ├── lib/
│   │   ├── puter.ts     # Zustand store & Puter service wrappers
│   │   └── pdf2img.ts   # Canvas-based PDF conversion logic
├── constants/           # Prompt templates & JSON schemas
├── types/               # TypeScript interfaces & DTOs
└── public/              # Static assets & PDF workers

```

## 🚀 Getting Started

1.  **Clone the Repository:**
    ```bash
    git clone
    cd resumind
    ```
2.  **Install Dependencies:**

    ```bash
    npm install
    ```

3.  **Run the Development Server:**
    ```bash
    npm run dev
    ```
4.  **Access the App:**
5.  Open [http://localhost:5173](http://localhost:5173) in your browser.
6.  **Authentication:**
    - Click "Sign In" to authenticate via Puter.
    - Once signed in, you can upload your resume and job description for analysis.
    - Use the dashboard to view past analyses and track your progress.
    - For testing purposes, use the `/wipe` route to clear all data and start fresh.
    - **Note:** Ensure you have a Puter account and API key configured for authentication and storage.
    - **Deployment:**
    - To prepare for production deployment, build the app with:
    ```bash
    npm run build
    ```
    - The output will be in the `dist/` directory, ready for hosting on any static site service or containerization with Docker.
    - **Dockerization:**
    - A `Dockerfile` is included for containerized deployment. Build and run with:
    ```bash
    docker build -t resumind .
    docker run -p 5173:5173 resumind
    ```
