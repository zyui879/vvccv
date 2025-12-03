# URL Inspector API - Cloudflare Workers

## Overview

URL Inspector API is a **100% stateless** URL analysis and inspection service built entirely for Cloudflare Workers. This is an API-only backend (no frontend) that runs on Cloudflare's edge network, providing real-time URL inspection, SSL analysis, security scanning, SEO analysis, and performance monitoring.

**Optimized for RapidAPI:** No database, no storage required. RapidAPI handles API keys, rate limiting, and billing. Just deploy and sell!

The API analyzes websites across multiple dimensions including SSL certificates, security headers, performance metrics, SEO factors, and technology stacks - all in real-time with zero storage dependencies.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Runtime Platform
- **Platform**: Cloudflare Workers (Edge Computing)
- **Framework**: Hono (lightweight web framework for edge environments)
- **Language**: TypeScript with ES2022 target
- **Module System**: ESNext with bundler resolution

### Core Design Patterns

**API Structure**: RESTful API with route-based organization. Each functional area (inspect, SSL, security, performance, SEO, webhooks, monitoring, API keys) is separated into dedicated route modules that are mounted on the main Hono application.

**Middleware Architecture**: The application uses a middleware chain including CORS (permissive origin policy), request logging, timing headers, and custom rate limiting. All API routes pass through the rate limiting middleware before reaching handlers.

**Response Standardization**: All API responses follow a consistent structure via `createStandardResponse()` utility that includes success status, timestamp, request ID, and either data or error information. This ensures predictable response formats across all endpoints.

**Security-First URL Validation**: Before processing any URL, the system validates against blocked domains (localhost, internal networks), private IP ranges (10.x, 172.16-31.x, 192.168.x, 127.x), metadata endpoints, and dangerous ports. This prevents SSRF attacks and internal network scanning.

**Rate Limiting Strategy**: Uses Cloudflare KV for distributed rate limiting with per-IP tracking. Implements both per-minute and daily limits that vary by API key tier (free: 10/min, premium: 100/min, enterprise: 1000/min). Rate limit state is stored in KV with automatic expiration.

**Tiered API Key System**: API keys are prefixed by tier (free_, pro_, premium_, ent_) to enable instant tier detection without database lookups. Keys are 24-byte random hex strings with tier-specific prefixes for easy identification and routing.

### Data Storage

**Database**: Cloudflare D1 (SQLite-based) for persistent data storage including API keys, webhooks, monitored URLs, and scan history. The application includes migration management via Wrangler CLI.

**Key-Value Storage**: Two KV namespaces - RATE_LIMIT_KV for rate limiting state and CACHE_KV for caching inspection results. KV provides global, eventually-consistent storage ideal for rate limiting across edge locations.

**Queue System**: WEBHOOK_QUEUE (Cloudflare Queue) for asynchronous webhook delivery. When events occur (scans complete, monitors trigger), messages are queued for reliable delivery without blocking API responses.

### URL Inspection Architecture

**Inspector Service**: Central `URLInspector` class performs multi-faceted URL analysis including:
- HTTP request with timeout and abort controller
- Geo-location lookup based on hostname/IP
- SSL certificate analysis (for HTTPS URLs)
- Performance metrics calculation
- Technology stack detection from HTML and headers
- SEO analysis from page content
- Security analysis including header checks

**Enhanced Analysis Services** (added December 2025):
- **DNS Analysis**: Full DNS record lookup (A, AAAA, MX, TXT, NS, CNAME, SOA) using Cloudflare DoH API with email security scoring (SPF, DKIM, DMARC)
- **Robots.txt Analysis**: Parser for robots.txt with user-agent rules, allow/disallow patterns, and sitemap references
- **Sitemap Analysis**: XML sitemap parsing with URL counting, lastmod detection, and changefreq analysis
- **Structured Data Detection**: Extraction of Open Graph, Twitter Cards, Schema.org (JSON-LD & Microdata), and Dublin Core metadata
- **Content Analysis**: Link analysis (internal/external/broken), form detection, iframe inventory, script analysis with mixed content detection
- **Social Media & Contact Extraction**: Detection of social media links, email addresses, phone numbers, and physical addresses
- **Cookie Analysis**: Cookie inventory with security scoring (Secure, HttpOnly, SameSite), privacy scoring, and category classification
- **HSTS Check**: HTTP Strict Transport Security validation including max-age, includeSubDomains, preload status, and preload list membership
- **Enhanced Technology Detection**: Comprehensive tech stack identification with confidence scores for frameworks, CDNs, CMS, analytics, payment systems, etc.

**Timeout Management**: Uses AbortController pattern to enforce request timeouts (default 12 seconds, configurable). Prevents long-running requests from blocking workers.

**Parallel Analysis**: Multiple analysis functions (geo-location, SSL, performance, technology, SEO, security) run in parallel using Promise.all for optimal performance.

### API Endpoints Organization

**Core Inspection Endpoints**: Multiple granularity levels from basic info to ultimate analysis. Single URL via GET with query params, batch processing via POST with JSON body.

**Enhanced Analysis Endpoints**:
- `/api/dns` - Full DNS record analysis
- `/api/robots` - Robots.txt parsing
- `/api/sitemap` - Sitemap.xml analysis
- `/api/structured-data` - Schema.org, Open Graph, Twitter Cards
- `/api/content` - Links, forms, iframes, scripts
- `/api/social` - Social media and contact info
- `/api/cookies` - Cookie and privacy analysis
- `/api/hsts` - HSTS configuration check
- `/api/technologies` - Enhanced tech stack detection
- `/api/crawl-analysis` - Combined robots + sitemap + SEO
- `/api/full-analysis` - Comprehensive all-in-one analysis

**Management Endpoints**: CRUD operations for API keys, webhooks, and monitors. All require API key authentication via X-API-Key header.

**Status Endpoints**: Health checks, metrics, and configuration endpoints for monitoring and debugging.

### Authentication & Authorization

**API Key Authentication**: Header-based (X-API-Key) or query parameter (api_key). Keys are validated against D1 database with active status check. Tier information extracted from key prefix for instant authorization decisions.

**No Session Management**: Stateless authentication - every request validated independently. No cookies or session tokens.

### Error Handling

**Structured Error Responses**: All errors return standardized JSON with error type, message, error category, and request ID. Includes specific error types: ValidationError, AuthenticationError, SecurityError, InternalError.

**Graceful Degradation**: URL inspection continues even if specific analysis components fail (e.g., SSL analysis fails but basic info still returns).

## External Dependencies

### Cloudflare Services

**D1 Database**: SQLite-compatible database for API keys, webhooks, monitors, and history. Accessed via `env.DB` binding. Schema managed through migrations in `wrangler d1 migrations`.

**KV Namespaces**: 
- RATE_LIMIT_KV: Stores per-IP rate limit counters with TTL
- CACHE_KV: Caches URL inspection results (implied by naming, specific usage not in provided files)

**Queues**: WEBHOOK_QUEUE for asynchronous webhook event processing. Messages contain event type, payload, and target webhook URLs.

**Workers Runtime**: Runs on Cloudflare's V8 isolate-based edge runtime. Uses Workers-specific APIs (fetch, crypto.randomUUID, etc.).

### NPM Packages

**Hono (^4.10.7)**: Lightweight web framework designed for edge computing. Provides routing, middleware, context handling, and built-in utilities (CORS, logger, timing).

**@cloudflare/workers-types (^4.20241022.0)**: TypeScript definitions for Cloudflare Workers APIs including D1, KV, Queue, and environment bindings.

**Wrangler (^3.114.15)**: Official Cloudflare Workers CLI for development, deployment, and D1 management. Provides local development server and migration tools.

### External APIs & Services

**IP Geolocation**: Inspector service calls geolocation APIs to resolve hostname/IP to country, region, city information (specific provider not shown in provided code).

**Cloudflare DNS-over-HTTPS (DoH)**: Explicit DNS record queries via `cloudflare-dns.com/dns-query` for comprehensive DNS analysis including MX priorities, SPF/DKIM/DMARC detection.

**SSL/TLS Endpoints**: HTTPS requests automatically validate certificates. SSL info extracted from response metadata (note: detailed certificate info limited by Workers fetch API).

**Google DNS API**: Used for IP address resolution via `dns.google/resolve` to get real A records for hostnames.

**IP-API.com**: Used for IP geolocation to get country, city, ISP, and ASN information from resolved IP addresses.

### Data Quality Principles (Updated December 2025)

The API prioritizes returning **only real, verifiable data**. Where data cannot be accurately measured or obtained, the API returns `null` with clear explanations rather than simulated values.

**Performance Metrics**:
- Real measurable data: DNS lookup time, server response time, content download time, total load time, page size
- Not measurable from Workers (returned as null): TLS handshake time, TCP connection time, FCP, LCP, CLS, TTI
- These browser-specific metrics require a real browser environment and cannot be accurately measured from a server-side fetch

**SSL Analysis**:
- Verifiable: HTTPS presence, HSTS configuration, CSP headers, security score based on headers
- Not accessible from Workers fetch (clearly indicated): Certificate issuer, validity dates, exact TLS version, cipher suite

**Technology Detection**:
- Uses strict regex patterns to minimize false positives
- Detects technologies only when definitive markers are present (e.g., specific script URLs, framework-specific DOM attributes)
- Confidence scores reflect detection certainty

**Contact Information**:
- Filters out placeholder emails (example.com, test.com, domain.com patterns)
- Phone numbers must be in proper format and contextually verified (near tel: links, phone labels)
- Addresses extracted only from proper `<address>` tags with street/postal indicators

### Security Constraints

**Blocked Resources**: Private IP ranges, internal domains (.internal, .local, .corp), localhost, metadata endpoints (169.254.169.254, metadata.google.internal).

**Port Restrictions**: Blocks access to administrative/database ports (22, 23, 25, 53, 110, 143, 993, 995, 1433, 1521, 3306, 5432, 6379, 27017).

**Protocol Limitations**: Only HTTP and HTTPS protocols supported. Other schemes rejected at validation layer.

## Recent Changes (December 2025)

### API Improvements for Cloudflare Deployment

1. **Enhanced Security Validation**: All enhanced routes (`/api/dns`, `/api/robots`, etc.) now use the main security utility that checks for private IPs, blocked domains, and blocked ports - consistent with core inspection endpoints.

2. **Improved Error Handling**: All API routes now have consistent error handling with fallback messages to prevent undefined errors from being exposed.

3. **Rate Limit Header Handling**: Fixed rate limit header reading in inspect routes to properly handle cases where headers may not be set.

4. **Database Transactions**: Scheduled cleanup now uses `env.DB.batch()` for transactional cleanup of scan history, webhook logs, and daily rate limit resets.

5. **Webhook Queue Improvements**:
   - Input validation for webhook URL and secret
   - 30-second timeout with AbortController
   - Smart retry logic (retry on 5xx errors, ack on 4xx)
   - Delay-based retries (30s default, 60s for server errors)

6. **Batch Inspect Sanitization**:
   - JSON parsing validation
   - URL length limit (2048 characters)
   - Protocol validation before security check
   - Timeout capping (max 30 seconds)
   - Safe error messages with URL truncation

7. **API Documentation**: Added `/api/docs` endpoint with comprehensive API documentation including all endpoints, parameters, authentication, rate limiting, and response formats.

### Specialized Endpoints Added (December 2025)

Added 8 standalone endpoints that work without database (stateless):

| Endpoint | Description |
|----------|-------------|
| `/api/docs` | Static API documentation with all endpoints listed |
| `/api/dns?url=<url>` | DNS records analysis (A, AAAA, MX, TXT, NS, CNAME) |
| `/api/technologies?url=<url>` | Technology stack detection from HTML and headers |
| `/api/robots?url=<url>` | robots.txt parsing with sitemaps and crawl rules |
| `/api/sitemap?url=<url>` | sitemap.xml analysis with URL counting |
| `/api/content?url=<url>` | Page content analysis (links, forms, iframes, scripts) |
| `/api/cookies?url=<url>` | Cookie analysis with privacy and security scoring |
| `/api/hsts?url=<url>` | HSTS header validation and preload status |

All specialized endpoints follow the same patterns:
- URL validation with security checks (SSRF protection)
- Consistent error response format
- 10-second timeout for external fetches
- No database required (fully stateless)

### Build Configuration Update

Updated `wrangler.toml` to use TypeScript source (`src/index.ts`) instead of pre-bundled `worker.js` for development. This enables hot-reload during development and ensures changes are immediately reflected.