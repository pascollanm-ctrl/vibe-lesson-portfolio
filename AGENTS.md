# AGENTS.md - Pascollan Muriki Portfolio

This document provides essential information for AI agents and developers working on this codebase.

## 📋 Project Overview

**Purpose**: Minimal, bold portfolio website for Pascollan Muriki focused on showcasing work and driving newsletter signups.

**Tech Stack**:
- **Framework**: Astro 4.x (static site generator, zero JS by default)
- **Styling**: Tailwind CSS 3.x
- **Hosting**: Netlify (static hosting)
- **Language**: TypeScript (via Astro's TS config)

## 🏗️ Project Structure

```
/
├── public/              # Static assets (served as-is)
│   ├── favicon.svg      # Site favicon (red "P" on black)
│   └── robots.txt       # Search engine crawler instructions
│
├── src/
│   ├── components/      # Reusable Astro components
│   │   ├── Header.astro       # Site navigation (Home, About, Projects)
│   │   ├── Footer.astro       # Footer with dynamic year (2026)
│   │   ├── NewsletterForm.astro  # Email signup form (frontend only)
│   │   └── ProjectCard.astro     # Individual project display card
│   │
│   ├── layouts/         # Page layout templates
│   │   └── Layout.astro # Base layout (includes Header, Footer, fonts, SEO)
│   │
│   ├── pages/           # Route pages (file-based routing)
│   │   ├── index.astro      # Home page (/)
│   │   ├── about.astro      # About page (/about)
│   │   └── projects.astro   # Projects page (/projects)
│   │
│   └── styles/
│       └── globals.css  # Global styles + Tailwind directives
│
├── astro.config.mjs     # Astro configuration (plugins, site URL, output)
├── tailwind.config.mjs  # Tailwind customization (colors, fonts)
├── tsconfig.json        # TypeScript configuration
├── netlify.toml         # Netlify deployment configuration
└── package.json         # Dependencies and scripts
```

## 🎨 Design System

### Color Palette
- **White**: `#ffffff` - Primary background
- **Black**: `#000000` - Primary text and borders
- **Violent Red**: `#E10600` - Accent color for CTAs, links, highlights
  - Use Tailwind class: `text-violent-red`, `bg-violent-red`, `border-violent-red`

### Typography
- **Headings**: `font-heading` → 'Khand', sans-serif (bold, uppercase)
- **Body**: `font-body` → 'Switzer', sans-serif
- Fonts loaded from Fontshare CDN (configured in Layout.astro)

### Layout Guidelines
- **Max content width**: 960px (centered)
- **Padding**: Generous spacing (`px-6`, `py-16 md:py-24`)
- **Responsive**: Mobile-first approach using Tailwind breakpoints
- **White space**: Lots of breathing room, minimal clutter

### Component Patterns

#### Header Component
- Props: `currentPage?: string` (for active link highlighting)
- Navigation links: `/`, `/about`, `/projects`
- Active page shows red color (`text-violent-red font-bold`)

#### NewsletterForm Component
- Props:
  - `variant?: 'primary' | 'secondary'` (default: 'primary')
  - `title?: string` (default: 'Join My Weekly Newsletter')
  - `subtitle?: string` (optional description)
- Primary variant: Black background, white text
- Secondary variant: White background, standard styling
- Form action: `#` (placeholder, no backend yet)
- Fields: Email input, Submit button

#### ProjectCard Component
- Props:
  - `title: string` (required)
  - `description: string` (required)
  - `imageUrl?: string` (optional - shows placeholder if missing)
  - `link?: string` (default: '#')
- Styling: Black border, hover shows red border

#### Layout Component
- Props:
  - `title: string` (page title for `<title>` tag)
  - `description: string` (meta description)
  - `currentPage?: string` (passed to Header)
- Includes: Font links, SEO meta tags, favicon, Header, Footer

## 📝 Placeholder Content Strategy

**CRITICAL**: All placeholder content is marked with `[PLACEHOLDER: ...]` tags.

### Where Placeholders Exist:

1. **Home Page** (`src/pages/index.astro`):
   - Hero tagline/subtitle
   - About section text
   - Both clearly marked

2. **About Page** (`src/pages/about.astro`):
   - Personal story section
   - Accomplishments list (3 items)
   - Current focus section
   - Contact information section

3. **Projects Page** (`src/pages/projects.astro`):
   - Introduction paragraph
   - Projects array (4 placeholder projects)
   - Each project has title, description, imageUrl (undefined), link

### Replacing Placeholders:
- **DO**: Replace placeholder text while maintaining structure
- **DO**: Keep the same HTML/CSS structure
- **DO NOT**: Remove placeholder markers until actual content is added
- **DO NOT**: Change the component props or structure unnecessarily

## 🔧 Development Workflow

### Commands
```bash
npm install          # Install dependencies (required first)
npm run dev          # Start dev server (http://localhost:4321)
npm run build        # Build for production (outputs to dist/)
npm run preview      # Preview production build locally
```

### File Changes
- Astro supports hot module replacement (HMR)
- Changes to `.astro` files auto-reload in browser
- CSS changes are also hot-reloaded

### Adding New Pages
1. Create new `.astro` file in `src/pages/`
2. Import and use `Layout` component
3. Add route to Header navigation if needed
4. File name = route (e.g., `contact.astro` → `/contact`)

### Adding New Components
1. Create `.astro` file in `src/components/`
2. Export interface for Props using TypeScript
3. Use Tailwind classes for styling
4. Follow existing design patterns

## 🚀 Deployment

### Netlify Configuration
- **Build command**: `npm run build`
- **Publish directory**: `dist/`
- Configuration file: `netlify.toml`

### Deployment Options:
1. **Git-based**: Connect repo to Netlify, auto-deploy on push
2. **CLI**: `netlify deploy --prod` (after `npm run build`)
3. **Drag & Drop**: Upload `dist/` folder to Netlify Drop

### Site URL
- Currently set to: `https://pascollan-muriki.netlify.app`
- Update in `astro.config.mjs` if domain changes

## ⚠️ Important Notes for AI Agents

### DO:
- ✅ Use Tailwind utility classes (don't write custom CSS unless necessary)
- ✅ Follow existing component patterns and structure
- ✅ Maintain the minimal, bold aesthetic
- ✅ Keep newsletter signup forms prominent on all pages
- ✅ Use placeholder markers when adding new placeholder content
- ✅ Ensure mobile responsiveness (test with Tailwind's responsive prefixes)
- ✅ Preserve TypeScript types and interfaces
- ✅ Keep components reusable and modular

### DON'T:
- ❌ Add unnecessary JavaScript (Astro ships zero JS by default)
- ❌ Use inline styles (use Tailwind classes)
- ❌ Change the color palette without good reason
- ❌ Clutter the design (maintain white space)
- ❌ Remove SEO meta tags or accessibility features
- ❌ Break the component prop interfaces
- ❌ Add external dependencies without updating package.json

### Code Style:
- Use semantic HTML
- Use Astro's component syntax (`.astro` files)
- Props defined with TypeScript interfaces at top of file
- CSS via Tailwind classes (no `<style>` tags unless absolutely necessary)
- Comments for placeholder content: `[PLACEHOLDER: description]`

## 🎯 Key Features to Maintain

1. **Newsletter Signup**: Primary CTA, visible on all pages
2. **Performance**: Zero JS by default, optimized static output
3. **SEO**: Meta tags, sitemap, robots.txt configured
4. **Accessibility**: Semantic HTML, proper heading hierarchy
5. **Responsive Design**: Mobile-first, works on all screen sizes
6. **Clean Code**: Well-structured, documented, maintainable

## 🔍 Common Tasks

### Adding a New Project:
1. Edit `src/pages/projects.astro`
2. Add object to `projects` array:
   ```javascript
   {
     title: 'Project Name',
     description: 'Project description',
     imageUrl: '/projects/image.jpg', // or undefined for placeholder
     link: '/projects/project-slug' // or '#' for no link
   }
   ```

### Changing Site Colors:
1. Edit `tailwind.config.mjs`
2. Update color values in `theme.extend.colors`
3. Existing components will automatically use new colors

### Adding Newsletter Backend:
1. Option A (Netlify Forms):
   - Add `netlify` attribute to form in `NewsletterForm.astro`
   - Add hidden input: `<input type="hidden" name="_to" value="email@example.com">`
   
2. Option B (Third-party service):
   - Update form `action` attribute to service endpoint
   - Adjust form fields as required by service

### Modifying Navigation:
1. Edit `src/components/Header.astro`
2. Update navigation links in `<ul>` element
3. Ensure `currentPage` prop is passed from pages using Layout

## 📚 Resources

- **Astro Docs**: https://docs.astro.build/
- **Tailwind Docs**: https://tailwindcss.com/docs
- **Netlify Docs**: https://docs.netlify.com/
- **Fontshare**: https://www.fontshare.com/ (Khand, Switzer fonts)

## 🐛 Troubleshooting

### Build Errors:
- Ensure all dependencies installed: `npm install`
- Check TypeScript errors: `npm run build`
- Verify all imports are correct

### Styling Issues:
- Check Tailwind config includes correct content paths
- Verify fonts are loaded (check Network tab in dev tools)
- Ensure Tailwind classes are not purged (check `tailwind.config.mjs`)

### Deployment Issues:
- Verify `netlify.toml` configuration is correct
- Check build command and publish directory match Netlify settings
- Ensure `dist/` folder is generated after build

---

**Last Updated**: 2026
**Project Status**: Active Development
**Maintainer**: Pascollan Muriki

