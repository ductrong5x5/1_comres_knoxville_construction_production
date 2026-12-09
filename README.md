# Comres Construction

### A renovation website designed to make the next step feel easy.

**Live website:** [comresknoxville.com](https://comresknoxville.com)

Comres is a commercial and residential renovation company serving Knoxville, Tennessee. I designed and built this responsive website to help visitors understand the company’s services, explore completed projects, meet the team, and start a project inquiry in a few clear steps.

The experience brings together warm editorial styling, project photography, simple navigation, and a practical contact flow. It is built to feel like an introduction to the company—not just a list of services.

The visual direction uses warm stone backgrounds, forest-green accents, generous typography, and full-width project imagery. Shared navigation and footer components keep the experience consistent as visitors move between pages.

## Explore the experience

| Page | What visitors can do |
| --- | --- |
| **Home** (`/`) | Get an immediate sense of Comres through a full-screen project hero, service previews, featured work, a rotating five-star review area, and a clear path to get in touch. |
| **Services** (`/services`) | Compare residential and commercial renovation offerings, review common project types, and move toward an inquiry. |
| **Our Work** (`/work`) | Browse projects grouped by job. Each project uses its `main`-named image as the preview; selecting it opens the full gallery with large photos and next/previous navigation. Social profile buttons sit with the project photography. |
| **About** (`/about`) | Learn about the company’s approach, values, and team through an introductory story and portrait. |
| **Contact** (`/contact`) | Send a project inquiry with name, email, phone, project type, message, and optional photos from a device. The page also presents the company’s contact and social details. |

### Details that shape the experience

- Responsive navigation with a mobile menu and direct routes for each page.
- A photo-led portfolio that keeps the Work page easy to scan while preserving each job’s complete gallery.
- A full-size photo viewer with keyboard and on-screen navigation.
- A rotating review presentation with five-star visuals and manual controls. before presenting it as real feedback.
- A contact form that accepts up to four JPG, PNG, or WebP images, up to 2 MB each, with an 8 MB combined image limit.
- Centralized business contact and social profile values for easier updates.

## How the site is built

- **React** provides reusable page and interface components.
- **Vite** handles local development and production builds.
- **Lucide** supplies interface and social icons.
- **Cloudflare Workers** serve the site assets and validate contact form submissions at `/api/contact`.
- **Google Apps Script** receives validated inquiries, attaches uploaded photos, and sends the email to the configured inbox.

The page content and reusable components live in `src/main.jsx`; responsive visual styles are in `src/styles.css`. The app selects a page component from the current URL path and wraps it in shared site navigation and footer components. Project images are organized by page in `src/photos/`. Work galleries are discovered from folders under `src/photos/work/job_*/`, so adding a supported image to a job folder adds it to that project’s gallery automatically.

## Run locally

### Requirements

- Node.js 20.19 or later (or 22.12 or later) and npm
- Cloudflare account access to deploy the Worker
- A Google Apps Script Web App for inquiry delivery

### Start the development server

```bash
npm install
npm run dev
```

Vite prints the local URL in the terminal. Create and preview a production build with:

```bash
npm run build
npm run preview
```

## Update content

- **Company details:** Edit `BUSINESS_INFO` near the top of `src/main.jsx` to change the phone number, email, address, Instagram URL, or Facebook URL.
- **Team details:** Edit `TEAM_MEMBERS` in `src/main.jsx` and update the related portrait in `src/photos/about/team/`.
- **Project galleries:** Add JPG, JPEG, PNG, WebP, or AVIF photos to a folder such as `src/photos/work/job_12/`. Name the preferred preview photo `main.jpg` (or another supported extension); it will appear first. Update `JOB_DETAILS` in `src/main.jsx` to set the project title and location/type.
- **Page images:** Keep photos in the matching folder under `src/photos/home/`, `about/`, `contact/`, `services/`, `work/`, or `logo/`.
- **Design:** Edit `src/styles.css` to adjust colors, spacing, typography, and mobile layouts.

## Configure inquiry delivery

The browser sends contact form data to the Worker at `/api/contact`. Configure these values in Cloudflare Worker **Settings → Variables and Secrets**:

| Binding | Type | Purpose |
| --- | --- | --- |
| `GOOGLE_SCRIPT_URL` | Variable | Deployed Google Apps Script Web App URL ending in `/exec`. |
| `GOOGLE_SCRIPT_SECRET` | Secret | Long random shared value used to authenticate requests. Set the same value in the Apps Script code. |

Set `RECEIVING_EMAIL` in `google-apps-script/Code.gs` to the inbox that should receive inquiries. Follow [`google-apps-script/README.md`](google-apps-script/README.md) to update and redeploy the Web App. Never commit or publish the shared secret.

## Deploy

Authenticate Wrangler if needed, then build and deploy from this project directory:

```bash
npx wrangler login
npm run build
npx wrangler deploy
```

The Worker and static asset settings are defined in `wrangler.toml`. Configure `GOOGLE_SCRIPT_URL` and `GOOGLE_SCRIPT_SECRET` before using the live contact form. After deployment, open [comresknoxville.com](https://comresknoxville.com), submit a test inquiry, and verify email delivery and any attached photos.

## Project structure

```text
src/
  index.js                 Cloudflare Worker contact API
  main.jsx                 React pages, content, and reusable components
  styles.css               Site-wide and responsive styles
  photos/                  Images organized by page and project
google-apps-script/
  Code.gs                  Inquiry validation, photo attachments, and email delivery
  README.md                Apps Script setup and deployment guide
wrangler.toml              Worker and static asset configuration
```

---

**Planning a renovation or need a website with the same care for detail?** Explore the live Comres experience at [comresknoxville.com](https://comresknoxville.com), or contact me to discuss a project.
