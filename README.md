# URL Inspector API - Cloudflare Workers

A comprehensive URL analysis and inspection API built for Cloudflare Workers. This is a **100% stateless** API-only backend designed to run on Cloudflare's edge network.

## Features

- **URL Inspection**: Full website analysis including SSL, performance, SEO, and security
- **Technology Detection**: Identify frameworks, CMS, analytics tools, and more
- **SEO Analysis**: Meta tags, headings, canonical URLs, robots.txt, sitemaps
- **Security Scanning**: SSL validation, security headers, HSTS analysis
- **Performance Metrics**: Response times, page size, compression, caching

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | API info and health check |
| `/health` | GET | Health status |
| `/api/status` | GET | API status |
| `/api/config` | GET | API configuration |
| `/api/inspect?url=` | GET | Full URL inspection |
| `/api/inspect` | POST | Batch URL inspection |
| `/api/basic?url=` | GET | Basic URL info |
| `/api/full?url=` | GET | Complete analysis |
| `/api/ssl?url=` | GET | SSL certificate analysis |
| `/api/security?url=` | GET | Security scanning |
| `/api/performance?url=` | GET | Performance metrics |
| `/api/seo?url=` | GET | SEO analysis |
| `/api/developer?url=` | GET | Developer tools |
| `/api/business?url=` | GET | Business intelligence |
| `/api/audit?url=` | GET | Comprehensive audit |
| `/api/ultimate?url=` | GET | Ultimate analysis |

## Deployment via GitHub (Recommended)

### Step 1: Create GitHub Repository

1. Download this code
2. Create a new GitHub repository
3. Push all files to GitHub

### Step 2: Get Cloudflare API Token

1. Go to [Cloudflare Dashboard](https://dash.cloudflare.com)
2. Click your profile icon → **My Profile** → **API Tokens**
3. Click **Create Token**
4. Use the **Edit Cloudflare Workers** template
5. Copy the token

### Step 3: Get Cloudflare Account ID

1. Go to [Cloudflare Dashboard](https://dash.cloudflare.com)
2. Click **Workers & Pages**
3. Copy your **Account ID** from the right sidebar

### Step 4: Add GitHub Secrets

In your GitHub repository:
1. Go to **Settings** → **Secrets and variables** → **Actions**
2. Add these secrets:
   - `CLOUDFLARE_API_TOKEN` - Your API token from Step 2
   - `CLOUDFLARE_ACCOUNT_ID` - Your Account ID from Step 3

### Step 5: Deploy

Push to the `main` or `master` branch, and the GitHub Action will automatically deploy to Cloudflare Workers.

Your API will be live at: `https://url-inspector-api.<YOUR_SUBDOMAIN>.workers.dev`

## Manual Deployment

If you prefer to deploy manually:

```bash
# Install dependencies
npm install

# Login to Cloudflare
npx wrangler login

# Deploy
npm run deploy
```

## Local Development

```bash
# Install dependencies
npm install

# Run development server
npm run dev
```

The API will be available at `http://localhost:5000`

## Usage Examples

### Basic URL Inspection

```bash
curl "https://your-worker.workers.dev/api/inspect?url=https://example.com"
```

### Full Analysis

```bash
curl "https://your-worker.workers.dev/api/full?url=https://example.com"
```

### Security Check

```bash
curl "https://your-worker.workers.dev/api/security?url=https://example.com"
```

### SEO Analysis

```bash
curl "https://your-worker.workers.dev/api/seo?url=https://example.com"
```

### Batch Inspection

```bash
curl -X POST "https://your-worker.workers.dev/api/inspect" \
  -H "Content-Type: application/json" \
  -d '{"urls": ["https://example.com", "https://google.com"]}'
```

## Response Format

All responses follow this format:

```json
{
  "success": true,
  "timestamp": "2025-12-03T16:00:00.000Z",
  "request_id": "req_1234567890_abc123",
  "url": "https://example.com",
  "...data fields..."
}
```

## Configuration

Environment variables in `wrangler.toml`:

| Variable | Default | Description |
|----------|---------|-------------|
| `ENVIRONMENT` | production | Environment name |
| `API_VERSION` | 1.0.0 | API version |
| `MAX_BATCH_SIZE` | 50 | Maximum URLs per batch |
| `DEFAULT_TIMEOUT` | 12000 | Request timeout in ms |

## Tech Stack

- **Runtime**: Cloudflare Workers (V8 Isolates)
- **Framework**: Hono
- **Language**: TypeScript

## License

MIT
