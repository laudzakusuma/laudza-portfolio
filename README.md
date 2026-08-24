# Portfolio

A modern developer portfolio built to showcase my work across **Web3, AI, Blockchain, and Frontend Engineering**.

This portfolio combines interactive 3D experiences, smooth motion, and a dark futuristic aesthetic to create a personal space where I showcase the products, experiments, and technologies I'm building.

> **Web3 • AI • Frontend • Blockchain**

---

## About This Portfolio

Welcome to my personal portfolio.

I'm **Laudza Kusuma**, a developer focused on building products at the intersection of **Web3, AI, Blockchain, and modern frontend engineering**.

This website is designed to be more than a traditional portfolio. It is an interactive representation of the technologies, projects, and ideas I work with.

### What you'll find here

* Interactive 3D skill experience
* Smooth scroll and motion animations
* Dark futuristic interface
* Selected projects and experiments
* Technology stack
* Experience and achievements
* Social links and contact information
* Responsive design across desktop and mobile
* Optimized production deployment

---

## What I Build

### Blockchain & Web3

Building decentralized applications and blockchain-powered products with technologies such as:

* Solidity
* Sui Move
* Stellar
* Midnight
* Smart Contracts
* Web3 Applications
* DeFi / Blockchain Infrastructure

### Artificial Intelligence

Exploring AI-powered products and intelligent interfaces involving:

* AI applications
* AI-assisted products
* Intelligent automation
* AI + Web3 integration
* Agent-based experiences

### Frontend Engineering

Building modern, responsive, and interactive interfaces using:

* React
* Next.js
* TypeScript
* JavaScript
* Framer Motion
* GSAP
* Three.js

---

## Featured Projects

### Credence

**Private Credit Passport for MSMEs**

A privacy-focused financial identity and credit verification platform designed to help MSMEs prove financial credibility without unnecessarily exposing sensitive financial information.

**Technologies**

`Web3` `Midnight` `Stellar` `React` `TypeScript` `Blockchain`

---

### HEMORA

An AI-focused healthcare technology project exploring how intelligent systems can support healthcare-related decision making and experiences.

**Technologies**

`AI` `Machine Learning` `React` `TypeScript`

---

### MEDIVAULT

A technology project exploring the combination of digital health infrastructure, AI, and decentralized technologies.

**Technologies**

`AI` `Web3` `Blockchain` `React` `TypeScript`

---

## Technology Stack

| Layer           | Technologies                                           |
| --------------- | ------------------------------------------------------ |
| **Frontend**    | React, Next.js, TypeScript, JavaScript                 |
| **Blockchain**  | Solidity, Sui Move, Stellar, Midnight                  |
| **AI**          | AI Applications, Machine Learning, Intelligent Systems |
| **3D / Motion** | Three.js, GSAP, Framer Motion                          |
| **Backend**     | Node.js                                                |
| **Tools**       | Git, GitHub, Vercel                                    |

---

## Interactive 3D Skills

The portfolio includes an interactive 3D keyboard where each key represents a technology from my stack.

Skills currently represented in the experience can include:

```text
React
TypeScript
JavaScript
Next.js
Node.js
Solidity
Sui Move
Stellar
Midnight
Three.js
```

The interactive keyboard is powered by **Spline** and connected to the skill data inside the application.

To update the skills:

1. Open the Spline scene.
2. Update the corresponding keycaps.
3. Match the keycap object names with the entries in `src/data/constants.ts`.
4. Update the skill information in `SKILLS`.
5. Export the updated scene back into `public/assets/`.

The Spline object names and the skill definitions must remain synchronized for the interaction system to work correctly.

---

## Project Structure

```text
src/
├── app/
├── components/
├── data/
│   ├── config.ts
│   ├── constants.ts
│   └── projects.tsx
├── hooks/
├── lib/
└── ...
```

### Main customization files

| File                    | Purpose                                        |
| ----------------------- | ---------------------------------------------- |
| `src/data/config.ts`    | Personal identity, metadata, social links      |
| `src/data/projects.tsx` | Projects and project information               |
| `src/data/constants.ts` | Skills and experience                          |
| `public/assets/`        | Images, screenshots, OG assets and other media |

---

## Configuration

Personal information is centralized inside:

```text
src/data/config.ts
```

Example:

```ts
const config = {
  title: "Laudza Kusuma | Blockchain Engineer",

  description: {
    long: "Blockchain Engineer building at the intersection of Web3, AI, and frontend engineering.",
    short: "Blockchain Engineer • Web3 • AI • Frontend",
  },

  keywords: [
    "Laudza Kusuma",
    "Blockchain Engineer",
    "Web3 Developer",
    "Frontend Developer",
    "AI Developer",
    "Solidity",
    "Sui Move",
    "Stellar",
    "Midnight",
  ],

  author: "Laudza Kusuma",

  email: "your-email@example.com",

  site: "https://yourdomain.com",

  githubUsername: "laudzakusuma",
  githubRepo: "laudza-portfolio",

  social: {
    twitter: "https://x.com/yourusername",
    linkedin: "https://linkedin.com/in/yourusername",
    instagram: "https://instagram.com/yourusername",
    github: "https://github.com/laudzakusuma",
  },
};
```

---

## Getting Started

### Requirements

* Node.js 18+
* pnpm, npm, or yarn

### Installation

Clone my repository:

```bash
git clone https://github.com/laudzakusuma/laudza-portfolio.git
cd laudza-portfolio
```

Install dependencies:

```bash
pnpm install
```

Create the environment file:

```bash
cp .env.example .env.local
```

Configure the required environment variables.

Then run the development server:

```bash
pnpm dev
```

Open:

```text
http://localhost:3000
```

---

## Deployment

This portfolio can be deployed using **Vercel**.

### Deploy

1. Push the project to GitHub.
2. Import the repository into Vercel.
3. Configure environment variables.
4. Deploy.

After deployment, every push to the main branch can automatically trigger a new production deployment.

---

## Optional Realtime Features

The portfolio architecture also supports optional realtime functionality such as:

* Live cursors
* Online presence
* Realtime chat
* Visitor interactions

These features can be enabled through:

```env
NEXT_PUBLIC_WS_URL=your-websocket-server
```

Without the realtime backend, the portfolio works normally as a static/standard web experience.

---

## Design Philosophy

The visual direction of this portfolio is based on three principles:

**Minimal**

Keep the interface clean so the projects remain the main focus.

**Interactive**

Motion and interaction should communicate something, not exist only as decoration.

**Technical**

The interface should reflect the kind of products I build: modern, experimental, and technology-driven.

---

## Contact

I'm always interested in building interesting things around:

**Web3 · Blockchain · AI · Frontend · Creative Technology**

GitHub:
https://github.com/laudzakusuma

LinkedIn:
https://linkedin.com/in/yourusername

X:
https://x.com/yourusername

---

## License & Attribution

This portfolio is based on an open-source portfolio project originally created by **Naresh Khatri** and distributed under the **MIT License**.

The original project's license and copyright notice are retained in this repository as required by the license.

The content, personal information, projects, branding, and portfolio presentation in this repository have been customized for **Laudza Kusuma**.

Original repository:

https://github.com/Naresh-Khatri/3d-portfolio

---

## Built with

**React · Next.js · TypeScript · Tailwind CSS · GSAP · Framer Motion · Spline · Lenis**

Built and customized by **Laudza Kusuma**.
