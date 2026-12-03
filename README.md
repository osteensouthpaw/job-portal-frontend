# Job Board Frontend

A modern, responsive job board built with Next.js and TypeScript. Job seekers can discover opportunities and manage applications, while recruiters can post jobs and find candidates.

## Screenshots

### Find Jobs
![Job board application](./docs/screenshots/application-submitted.png)

### Profile Setup
![Profile setup and skills form](./docs/screenshots/profile-setup.png)

### Sign Up
![Sign-up page](./docs/screenshots/sign-up.png)

### Candidate Profile
![Candidate profile dashboard](./docs/screenshots/candidate-profile.png)

## Demo

[Watch the demo video](./docs/videos/demo.mp4)

## Features

- User registration and authentication
- Job search and filtering
- Detailed job listings
- Job applications
- Job posting for recruiters
- Candidate profiles and onboarding
- Responsive layouts for desktop and mobile

## Tech Stack

- [Next.js](https://nextjs.org/)
- [TypeScript](https://www.typescriptlang.org/)
- [Tailwind CSS](https://tailwindcss.com/)
- [ShadCN/UI](https://ui.shadcn.com/) and [Radix UI](https://www.radix-ui.com/)
- [Axios](https://axios-http.com/)
- [TanStack Query](https://tanstack.com/query/latest)
- [React Hook Form](https://react-hook-form.com/)
- [Zod](https://zod.dev/)
- [UploadThing](https://uploadthing.com/)
- [next-themes](https://github.com/pacocoursey/next-themes)

## Getting Started

### Prerequisites

- Node.js 18 or later
- npm
- A running instance of the backend

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/osteensouthpaw/job-portal-frontend.git
   cd job-portal-frontend
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Create a `.env.local` file in the project root:

   ```env
   NEXT_PUBLIC_BASE_URL=http://localhost:8080
   ```

   Set the URL to the address of your backend.

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open [http://localhost:3000](http://localhost:3000).

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run start` | Start the production server |
| `npm run lint` | Run lint checks |

## Backend Integration

The frontend communicates with the backend through its API client. Configure the backend URL with `NEXT_PUBLIC_BASE_URL` in `.env.local`.

For local development, make sure the backend allows credentialed CORS requests from `http://localhost:3000`.

## Project Structure

```text
src/
├── app/          # App Router pages and layouts
├── components/   # Shared and feature-level UI components
├── contexts/     # React contexts
├── hooks/        # Reusable hooks
└── services/     # API service modules
```

## Contributing

1. Create a feature branch.
2. Make and test your changes.
3. Run `npm run lint` and `npm run build`.
4. Open a pull request with a summary and testing details.
