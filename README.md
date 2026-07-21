# Postemply

![Next.js](https://img.shields.io/badge/Next.js-15.4.7-000000?style=for-the-badge&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-19.1.0-20232a?style=for-the-badge&logo=react&logoColor=61dafb)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06b6d4?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Convex](https://img.shields.io/badge/Convex-1.25.4-8b5cf6?style=for-the-badge&logo=convex&logoColor=white)
![Gemini](https://img.shields.io/badge/Google_Gemini-2.0_Flash-4285f4?style=for-the-badge&logo=google&logoColor=white)

![Postemply app preview](assets/banner.svg)

Postemply is an AI-powered email template builder built with Next.js. It gives each signed-in user a focused workspace for designing, generating, and saving responsive email templates without touching code.

The project combines a visual drag-and-drop editor with Google Gemini AI: describe the email you want, get a generated layout, tweak every element visually, and copy the final HTML when you are ready to send.

## Table of contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
  - [Environment variables](#environment-variables)
- [App routes](#app-routes)
- [Useful commands](#useful-commands)
- [Notes](#notes)

## Features

- Google OAuth sign-in/sign-out
- Personal template workspace scoped to the authenticated user
- AI-generated email templates from a simple text prompt
- Visual drag-and-drop layout builder with 1, 2, 3, and 4 column rows
- Editable elements: Text, Paragraph, Image, Logo, Button, Divider, Logo Header, and Social Icons
- Live settings panel for colors, spacing, typography, alignment, images, and links
- Desktop and mobile preview toggle
- Save templates to a Convex cloud database
- Copy the generated email HTML to the clipboard
- Dashboard listing all saved templates
- Responsive landing page with feature overview

## Tech stack

| Layer | Tools |
| --- | --- |
| Framework | Next.js 15.4.7, React 19.1 |
| Styling | Tailwind CSS v4, shadcn/ui components |
| Backend | Convex (serverless database and API), Next.js API routes |
| AI | Google Generative AI (Gemini 2.0 Flash) |
| Auth | Google OAuth via `@react-oauth/google` |
| Icons | Lucide React, React Icons |

## Project structure

```text
postemply/
├── app/                        # Next.js App Router pages and layouts
│   ├── (main)/                 # Authenticated route group
│   │   ├── dashboard/          # Dashboard and template creation entry
│   │   └── editor/             # Visual template editor
│   ├── api/                    # API routes
│   │   └── ai-email-generate/  # AI template generation endpoint
│   ├── client-layout.js        # Client-side providers wrapper
│   ├── provider.js             # Global React contexts
│   └── authGuard.js            # Route guard for protected pages
├── components/
│   ├── custom/                 # App-specific components (editor, settings, dashboard)
│   ├── layoutElements/         # Column layout and drag-drop logic
│   └── ui/                     # shadcn/ui primitive components
├── config/                     # AI model configuration
├── convex/                     # Convex schema, queries, and mutations
├── context/                    # React context definitions
├── public/                     # Static assets (images, logos, videos)
├── assets/                     # README images and banner
├── next.config.mjs
├── tailwind.config.mjs
├── package.json
└── README.md
```

## Getting started

### 1. Clone the repository

```powershell
git clone https://github.com/<your-username>/postemply.git
cd postemply
```

### 2. Install dependencies

```powershell
npm install
```

### 3. Configure environment variables

Create a `.env.local` file in the project root and fill in the values below:

```env
# Convex
CONVEX_DEPLOYMENT=dev:<your-deployment-name>
NEXT_PUBLIC_CONVEX_URL=https://<your-deployment-name>.convex.cloud

# Google OAuth
NEXT_PUBLIC_GOOGLE_CLIENT_ID=<your-google-client-id>
NEXT_PUBLIC_GOOGLE_CLIENT_SECRET=<your-google-client-secret>

# Google Gemini
NEXT_PUBLIC_GEMINI_API_KEY=<your-gemini-api-key>
```

### 4. Start Convex

If you are using a local Convex project, run the dev server before starting Next.js:

```powershell
npx convex dev
```

### 5. Run the development server

```powershell
npm run dev
```

Open the app locally:

```text
http://localhost:3000/
```

## App routes

| Route | Description |
| --- | --- |
| `/` | Landing page with hero, features, and CTA. |
| `/dashboard` | Authenticated dashboard listing saved templates. |
| `/dashboard/create` | Create a new template from a prompt. |
| `/editor/[templateId]` | Visual editor for designing and editing a template. |
| `/api/ai-email-generate` | POST endpoint that generates a template JSON via Gemini. |

## Useful commands

Run the Next.js development server:

```powershell
npm run dev
```

Build for production:

```powershell
npm run build
```

Start the production server:

```powershell
npm run start
```

Run the linter:

```powershell
npm run lint
```

Start the Convex dev server:

```powershell
npx convex dev
```

Deploy Convex functions:

```powershell
npx convex deploy
```

## Notes

- The app relies on external services: Convex for data, Google for authentication, and Google Gemini for AI generation. Make sure all three are configured before running the project.
- This project is built with Next.js 15, React 19, and Tailwind CSS v4, so some patterns may differ from older Next.js or Tailwind versions.
- Placeholder images in generated templates use `/logo.png` and `/picture.png`, which are served from the `public/` folder.
