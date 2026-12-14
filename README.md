# Personal Portfolio Website

A personal portfolio for Jihee Kim, showcasing full-stack development projects, technical skills, education, and experience in a responsive single-page website.

[View Live Website](https://my-portfolio-website-kappa-eight.vercel.app/)

![Jihee Kim's portfolio homepage](portfolio-preview.png)

## Tech Stack

- **Framework:** Next.js 15.1.3, React 18, TypeScript
- **Styling and animation:** Tailwind CSS 3, Framer Motion, React Animated Cursor
- **Media:** React Player, Swiper
- **Contact integrations:** EmailJS, Tawk.to
- **Deployment:** Vercel

## Features

- Responsive landing page with a Toronto live clock and a personalized introduction.
- Featured project cards with embedded video demonstrations and hover effects.
- About section with a resume link, technical skills, education, experience, and an image gallery.
- Custom cursor, magnetic buttons, and a grain overlay for an interactive visual presentation.
- Contact form with service and budget selections, EmailJS delivery, and success feedback.
- Embedded Tawk.to live chat widget.

## Structure

```text
app/           App Router page, layout, and global styles
sections/      Landing, featured work, about, and contact sections
components/    Cards, navigation, UI elements, and visual effects
data/          Project, gallery, and technology-stack content
lib/           Shared utilities, type declarations, and chat helpers
public/        Static assets
```

## Purpose

Present development work and professional background in one place, while giving potential employers and collaborators a direct way to get in touch.

## Local Setup

With Node.js and pnpm available:

```bash
pnpm install
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000).

For a production build:

```bash
pnpm build
pnpm start
```

Before reusing the project, replace the EmailJS configuration in `sections/contact.tsx` and the Tawk.to embed in `components/tawkwidge.tsx` with your own service settings. Update the portfolio content in `data/` and the section components as needed.
