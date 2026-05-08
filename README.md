# Portfolio

A modern, responsive, and interactive personal portfolio website built with Next.js 16. This portfolio showcases projects, skills, and professional information with a focus on performance and user experience.

## Features

- **Next.js 16** - Built on the latest version of Next.js for optimal performance
- **Responsive Design** - Fully responsive layout that works on all devices
- **Interactive Elements** - Subtle animations and hover effects for a premium feel
- **Dark Mode** - Built-in support for dark mode with toggle
- **Project Showcase** - Detailed project pages with descriptions and images
- **Markdown Support** - Blog posts and articles can be written in Markdown
- **SEO Optimized** - Built-in SEO features for better search engine visibility

## Tech Stack

- **Framework**: [Next.js 16](https://nextjs.org/)
- **Language**: [TypeScript](https://www.typescriptlang.org/)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/)
- **UI Components**: [Radix UI](https://www.radix-ui.com/) + Custom Components
- **Icons**: [Lucide React](https://lucide.dev/)
- **Deployment**: Vercel

## Getting Started

### Prerequisites

- Node.js (v18 or higher)
- npm, yarn, or pnpm

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/portfolio.git
   ```

2. Navigate to the project directory:
   ```bash
   cd portfolio
   ```

3. Install dependencies:
   ```bash
   npm install
   # or
   yarn install
   # or
   pnpm install
   ```

### Development

Start the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) to view the app in your browser.

### Build

Build the application for production:

```bash
npm run build
# or
yarn build
# or
pnpm build
```

### Run Production

Start the production server:

```bash
npm run start
# or
yarn start
# or
pnpm start
```

## Folder Structure

```
portfolio/
├── app/                    # Next.js App Router pages
├── components/             # Reusable React components
├── content/                # Content files (projects, blog posts)
│   ├── projects/           # Project details
│   └── blog/               # Blog posts
├── lib/                    # Utility functions
├── public/                 # Static assets
└── styles/                 # Global styles
```

## Customization

### Adding a New Project

1. Create a new Markdown file in `content/projects/`:
   ```bash
   # Example: content/projects/project-alpha.md
   ```

2. Add frontmatter and content:
   ```markdown
   ---
   title: "Project Alpha"
   description: "A short description of the project."
   date: 2024-01-15
   tags:
     - nextjs
     - tailwindcss
   image: "/images/project-alpha.png"
   github: "https://github.com/your-username/project-alpha"
   demo: "https://project-alpha.vercel.app"
   ---  

   ## About
   
   Detailed description of the project...
   ```

### Changing Theme

Edit the Tailwind CSS configuration in `tailwind.config.js` or update the color variables in `styles/globals.css`.

## Deployment

This project is optimized for Vercel deployment. Simply link your GitHub repository to Vercel and deploy:

```bash
# 1. Push your changes to GitHub
git push origin main

# 2. Go to Vercel and deploy from your dashboard
```

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- [Next.js](https://nextjs.org/)
- [Tailwind CSS](https://tailwindcss.com/)
- [Radix UI](https://www.radix-ui.com/)
- [Lucide Icons](https://lucide.dev/)

---

*Built with ❤️ using Next.js 16*