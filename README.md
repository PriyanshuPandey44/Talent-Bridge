# Talent Bridge: Recruitment & Placement Website

A modern recruitment platform for the Indian market. Companies can submit hiring requirements, candidates can register and upload resumes, and the Talent Bridge team manages everything from a secure admin panel.

## Live links

| | Link |
|---|---|
| **Website** | https://talent-bridge-lovat-theta.vercel.app/ |
| **Admin panel** | https://talent-bridge-lovat-theta.vercel.app/admin |

The admin panel is protected by a login. Credentials are not stored in this repository.

## What the project does

**Public website**

| Page | Purpose |
|---|---|
| `/` Home | Hero, services tabs, industries, process, stats, contact form |
| `/about` | Company introduction, mission, vision, recruitment approach |
| `/services` | IT, Non-IT, BFSI, Sales & BD, HR & Admin, Customer Support & Operations |
| `/hire-talent` | Employer form: company, contact, role, openings, location, JD upload |
| `/find-a-job` | Candidate form: personal details, skills, preferred role, resume upload, consent |
| `/jobs` | Current job openings (managed from the admin panel) |
| `/contact` | Contact form, email, WhatsApp button (when configured) |
| `/privacy-policy` | Privacy policy (template, review before launch) |

**Admin panel (`/admin`)**

- Dashboard with counts of new enquiries and registrations
- Company hiring enquiries: view, search, filter by status, update status, download JD
- Candidate registrations: view, search by name, email, skills, role or location, filter by status and experience, update status, download resume
- Job listings: add, hide/publish, delete
- Contact enquiries: view, search, update status

**Security and quality**

- Files are validated by type and content (PDF, DOC, DOCX only, max 4 MB) and stored in a private bucket
- Admin file downloads use short-lived signed links
- Honeypot field, rate limiting, optional Cloudflare Turnstile
- Admin login with a signed, HTTP-only cookie
- Database tables are locked with Row Level Security; only the server can access them
- SEO: page metadata, sitemap, robots.txt, structured data
- Responsive layout for mobile, tablet and desktop

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Next.js 14 (App Router) |
| Styling | Plain CSS (`app/globals.css`) |
| Database | Supabase (PostgreSQL) |
| File storage | Supabase Storage (private bucket `uploads`) |
| Email alerts | Resend (optional) |
| Spam protection | Honeypot, rate limit, Cloudflare Turnstile (optional) |
| Hosting | Vercel |
| Images | Unsplash |

## Project structure

```
app/
  (site)/            Public pages (home, about, services, hire-talent, find-a-job, jobs, contact, privacy-policy)
  admin/             Admin login, dashboard, enquiries, candidates, jobs
  api/submit/[type]  Form handler (employer, candidate, contact)
  api/admin/file     Secure resume/JD download (admin only)
  globals.css        All styles
components/          Header, Footer, Form, Tabs, Counter, Photo, PageHero
lib/
  data.js            Services, industries, process steps, stats (edit text here)
  images.js          Unsplash photo IDs (change photos here)
  admin.js           Admin table configuration
  auth.js            Admin login and session
  mail.js            Email notification via Resend
  supabase.js        Database client
supabase/schema.sql  Database tables and storage bucket
```

## Run locally

**Requirements:** Node.js 18 or newer.

```bash
git clone https://github.com/PriyanshuPandey44/Talent-Bridge.git
cd Talent-Bridge
npm install
cp .env.example .env.local     # on Windows PowerShell: Copy-Item .env.example .env.local
# fill in .env.local (see below)
npm run dev
```

Open http://localhost:3000. The admin panel is at http://localhost:3000/admin.

## Setup guide

### 1. Database (Supabase)

1. Create a free project at https://supabase.com (region: Mumbai).
2. Open **SQL Editor**, paste the full contents of `supabase/schema.sql` and run it. This creates the tables and the private `uploads` bucket.
3. Open **Project Settings, then API Keys** and copy the **Project URL** and the **service_role / secret** key.

### 2. Environment variables

Copy `.env.example` to `.env.local` and fill in:

| Variable | Required | Description |
|---|---|---|
| `NEXT_PUBLIC_SITE_URL` | Yes | Public website URL |
| `NEXT_PUBLIC_CONTACT_EMAIL` | Yes | Business email shown on the site |
| `NEXT_PUBLIC_WHATSAPP` | No | WhatsApp number with country code, digits only (e.g. `919876543210`). Leave empty to hide the button |
| `SUPABASE_URL` | Yes | Supabase Project URL |
| `SUPABASE_SERVICE_ROLE_KEY` | Yes | Supabase secret key (server only, never share) |
| `ADMIN_EMAIL` | Yes | Admin login email |
| `ADMIN_PASSWORD` | Yes | Admin login password (use a strong one) |
| `ADMIN_SECRET` | Yes | Long random string used to sign login sessions |
| `RESEND_API_KEY` | No | Enables email alerts for new enquiries |
| `MAIL_FROM` | No | Sender address (must be on a domain verified in Resend) |
| `NOTIFY_TO` | No | Inbox(es) that receive alerts, comma separated |
| `NEXT_PUBLIC_TURNSTILE_SITE_KEY` | No | Cloudflare Turnstile site key |
| `TURNSTILE_SECRET` | No | Cloudflare Turnstile secret |

Generate a random `ADMIN_SECRET` (PowerShell):

```powershell
-join ((48..57)+(65..90)+(97..122) | Get-Random -Count 48 | % {[char]$_})
```

**Never commit `.env.local`.** It is already listed in `.gitignore`.

### 3. Email alerts (optional)

1. Create an account at https://resend.com and create an API key.
2. Set `RESEND_API_KEY`, `MAIL_FROM` and `NOTIFY_TO`.
3. For testing, `MAIL_FROM=Talent Bridge <onboarding@resend.dev>` works, but alerts are delivered only to the email you used to sign up for Resend. For production, verify your own domain in Resend.

Without these variables the site works normally. Enquiries are saved in the database and visible in the admin panel; only the email alert is skipped.

### 4. Spam protection (optional)

Create a free Cloudflare Turnstile widget (add your domain and `localhost`), then set the two Turnstile variables.

## Deploy on Vercel

1. Push this repository to GitHub.
2. In Vercel choose **Add New, then Project** and import the repository (framework is detected as Next.js).
3. Add all variables from the table above under **Environment Variables**, using a new random `ADMIN_SECRET` for production.
4. Click **Deploy**. Do not add the optional Supabase integration; the manual variables are enough.
5. To use a custom domain, open **Settings, then Domains**.
6. After changing any environment variable, redeploy from the **Deployments** tab.

## Using the admin panel

1. Open `/admin` and sign in with `ADMIN_EMAIL` and `ADMIN_PASSWORD`.
2. Use the top menu: Dashboard, Company enquiries, Candidates, Jobs, Contact enquiries.
3. Use the search box and filters, change a status from the dropdown and press **Save**.
4. Use **Download JD** or **Download resume** to open uploaded files.
5. In **Jobs**, add a listing to show it on the public `/jobs` page.

## Customising

- **Text and services:** edit `lib/data.js`
- **Photos:** edit the Unsplash IDs in `lib/images.js` (the ID is the part after `photo-` in an `images.unsplash.com` URL)
- **Colours and layout:** edit `app/globals.css`
- **Stats shown on the home page:** `STATS` in `lib/data.js` (replace with your real figures)

## Known limitations

- Uploads are limited to 4 MB because of the Vercel request body limit.
- Rate limiting is in-memory per server instance; enable Turnstile for stronger protection.
- Admin access uses a single login from environment variables (no multiple users or roles).
- The privacy policy is a template and should be reviewed by a legal advisor (India's DPDP Act, 2023).
- Photos are loaded from Unsplash; credit is shown in the footer.

## Before going live checklist

- [ ] Replace the demo email and WhatsApp number with the company's own
- [ ] Use a strong `ADMIN_PASSWORD` and a new `ADMIN_SECRET`
- [ ] Delete test entries from the Supabase tables
- [ ] Set up Resend so email alerts work
- [ ] Replace placeholder statistics with real figures
- [ ] Review the privacy policy
- [ ] Test all three forms (contact, hire talent, find a job) including file upload

## Credits

Photos by contributors on [Unsplash](https://unsplash.com).
