# Pascollan Muriki - Portfolio Website

A minimal, bold portfolio website built with Astro, Tailwind CSS, and deployed on Netlify.

## 🎨 Design

- **Clean & Minimal**: Lots of white space, no clutter
- **Bold Typography**: Khand for headings, Switzer for body text
- **Color Palette**: White, Black, and Violent Red (#E10600) accent
- **Responsive**: Mobile-first design that works on all devices

## 🚀 Tech Stack

- **Framework**: [Astro](https://astro.build/) - Static site generator that ships zero JS by default
- **Styling**: [Tailwind CSS](https://tailwindcss.com/) - Utility-first CSS framework
- **Hosting**: [Netlify](https://netlify.com/) - Static site hosting

## 📁 Project Structure

```
/
├── public/
│   ├── favicon.svg
│   ├── robots.txt
│   └── placeholder-project.jpg
├── src/
│   ├── components/
│   │   ├── Header.astro      # Site navigation
│   │   ├── Footer.astro      # Site footer
│   │   ├── NewsletterForm.astro  # Email signup form
│   │   └── ProjectCard.astro # Project display component
│   ├── layouts/
│   │   └── Layout.astro      # Base page layout
│   ├── pages/
│   │   ├── index.astro       # Home page
│   │   ├── about.astro       # About page
│   │   └── projects.astro    # Projects page
│   └── styles/
│       └── globals.css       # Global styles and Tailwind
├── astro.config.mjs          # Astro configuration
├── tailwind.config.mjs       # Tailwind configuration
├── netlify.toml              # Netlify deployment config
└── package.json
```

## 🛠️ Setup Instructions

### Prerequisites

- Node.js 18+ installed
- npm or yarn package manager

### Installation

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Start the development server:**
   ```bash
   npm run dev
   ```

3. **Open your browser:**
   Navigate to `http://localhost:4321` to see your site locally.

### Build for Production

```bash
npm run build
```

This creates a `dist/` folder with optimized static files ready for deployment.

### Preview Production Build

```bash
npm run preview
```

## 📝 Replacing Placeholder Content

All placeholder content is clearly marked with `[PLACEHOLDER: ...]` tags. Replace these with actual content:

1. **Home Page** (`src/pages/index.astro`):
   - Hero tagline/subtitle
   - About section text

2. **About Page** (`src/pages/about.astro`):
   - Personal story
   - Accomplishments list
   - Current focus
   - Contact information

3. **Projects Page** (`src/pages/projects.astro`):
   - Update the `projects` array with real project data
   - Replace placeholder images in `public/` folder
   - Update project descriptions

4. **Images**:
   - Add project images to the `public/` folder (e.g., `public/projects/project1.jpg`)
   - Update the `imageUrl` property in the projects array with the correct paths
   - If no image is provided, a placeholder will be shown automatically

5. **Newsletter Form**:
   - The form is currently frontend-only
   - Connect to your newsletter service (e.g., Mailchimp, ConvertKit, Netlify Forms) when ready

## 🌐 Deployment to Netlify

### Option 1: Deploy via Netlify Dashboard

1. **Push your code to GitHub/GitLab/Bitbucket**

2. **Go to [Netlify](https://app.netlify.com/)**

3. **Click "Add new site" → "Import an existing project"**

4. **Connect your repository**

5. **Configure build settings:**
   - **Build command**: `npm run build`
   - **Publish directory**: `dist`

6. **Click "Deploy site"**

Netlify will automatically detect the `netlify.toml` configuration file.

### Option 2: Deploy via Netlify CLI

1. **Install Netlify CLI:**
   ```bash
   npm install -g netlify-cli
   ```

2. **Build your site:**
   ```bash
   npm run build
   ```

3. **Deploy:**
   ```bash
   netlify deploy --prod
   ```

### Option 3: Drag and Drop

1. **Build your site:**
   ```bash
   npm run build
   ```

2. **Drag the `dist` folder to [Netlify Drop](https://app.netlify.com/drop)**

## 🔧 Configuration

### Site URL

Update the site URL in `astro.config.mjs`:

```javascript
site: 'https://your-domain.netlify.app',
```

### Newsletter Form

The newsletter form is currently a placeholder. To add backend functionality:

1. **Using Netlify Forms:**
   - Add `netlify` attribute to the form
   - Add a hidden input with `name="_to"` pointing to your email
   - Netlify will handle form submissions automatically

2. **Using a third-party service:**
   - Update the form `action` attribute to your service endpoint
   - Adjust form fields as needed

## 📱 Features

- ✅ Responsive design (mobile, tablet, desktop)
- ✅ SEO optimized with meta tags
- ✅ Sitemap generation
- ✅ Accessible navigation
- ✅ Fast performance (zero JS shipped by default)
- ✅ Newsletter signup forms on all pages

## 📄 License

This project is created for Pascollan Muriki.

## 🆘 Support

For issues or questions:
1. Check the [Astro documentation](https://docs.astro.build/)
2. Review [Tailwind CSS docs](https://tailwindcss.com/docs)
3. Check [Netlify documentation](https://docs.netlify.com/)

---

Built with ❤️ using Astro

