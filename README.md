# WebTruthGuardian

A web app that checks whether a website is fake or unsafe. Enter a URL and it runs the site through VirusTotal and Google Safe Browsing, checks its SSL certificate and security headers, and returns a scan report.

## Features

- Website security analysis on demand
- Phishing detection through VirusTotal and Google Safe Browsing
- SSL certificate validation
- Security headers analysis
- User accounts and saved scan reports
- Shareable results

## Tech stack

| Layer | Tools |
| --- | --- |
| Front end | React, Tailwind CSS |
| Back end | Express on Node.js |
| Database | PostgreSQL with Drizzle ORM |
| Auth | Session-based |
| External APIs | VirusTotal, Google Safe Browsing |

## Run it locally

You need Node.js 18 or later, PostgreSQL, and API keys for VirusTotal and Google Safe Browsing.

```bash
git clone https://github.com/hemanthnagasai/WebTruthGuardian.git
cd WebTruthGuardian
npm install
cp .env.example .env   # then fill in your own values
npm run db:push        # create the database tables
npm run dev
```

The app runs at http://localhost:5000.

Never commit your `.env` file. It is listed in `.gitignore`.

### Getting the API keys

- **VirusTotal:** sign up at virustotal.com and copy the API key from your profile.
- **Google Safe Browsing:** create a project in Google Cloud Console, enable the Safe Browsing API, and create an API key.

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Build for production |
| `npm run start` | Start the production server |
| `npm run db:push` | Push database schema changes |

## Architecture

The front end and back end are served from the same Express server. Sessions handle authentication, Drizzle ORM handles database queries, and each scan combines results from the external security APIs.

## License

MIT
