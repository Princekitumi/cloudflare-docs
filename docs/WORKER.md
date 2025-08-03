# Cloudflare Worker Documentation

This document provides comprehensive documentation for the Cloudflare Worker that powers the documentation site's redirects and markdown conversion functionality.

## Table of Contents

- [Overview](#overview)
- [Worker Class API](#worker-class-api)
- [Fetch Handler](#fetch-handler)
- [Markdown Conversion](#markdown-conversion)
- [Redirects System](#redirects-system)
- [Environment Variables](#environment-variables)
- [Configuration](#configuration)
- [Deployment](#deployment)
- [Testing](#testing)
- [Error Handling](#error-handling)

---

## Overview

The Cloudflare Worker (`worker/index.ts`) is a WorkerEntrypoint that handles:

1. **Markdown Conversion** - Converts HTML pages to markdown format
2. **Redirects Processing** - Handles URL redirects based on `_redirects` file
3. **Static Asset Serving** - Serves static assets with fallback behavior
4. **ZIP File Serving** - Provides markdown archives for download

### Key Features

- Server-side HTML to Markdown conversion
- Dynamic redirect evaluation
- Trailing slash normalization
- Asset serving with error handling
- Download support for markdown archives

---

## Worker Class API

### Class Definition

```typescript
export default class extends WorkerEntrypoint<Env> {
  override async fetch(request: Request): Promise<Response>
}
```

The worker extends `WorkerEntrypoint<Env>` and implements a single `fetch` method that handles all incoming requests.

### Environment Interface

```typescript
interface Env {
  VENDORED_MARKDOWN: R2Bucket;  // R2 bucket for markdown files
  ASSETS: Fetcher;              // Asset fetcher service
}
```

---

## Fetch Handler

The main `fetch` method processes requests through multiple handlers in order:

### Request Flow

```mermaid
graph TD
    A[Incoming Request] --> B{URL ends with /markdown.zip?}
    B -->|Yes| C[Serve ZIP from R2]
    B -->|No| D{URL ends with /index.md?}
    D -->|Yes| E[Convert HTML to Markdown]
    D -->|No| F[Process Redirects]
    F --> G{Redirect found?}
    G -->|Yes| H[Return Redirect Response]
    G -->|No| I[Try with Trailing Slash]
    I --> J{Redirect found?}
    J -->|Yes| H
    J -->|No| K[Serve Static Asset]
    
    C --> L[Return Response]
    E --> M{Conversion successful?}
    M -->|Yes| N[Return Markdown]
    M -->|No| O[Return 404]
    H --> L
    K --> L
    N --> L
    O --> L
```

### Method Signature

```typescript
override async fetch(request: Request): Promise<Response>
```

**Parameters:**
- `request: Request` - The incoming HTTP request

**Returns:**
- `Promise<Response>` - The HTTP response

---

## Markdown Conversion

### Feature: HTML to Markdown Conversion

The worker provides on-demand conversion of HTML pages to markdown format.

#### Endpoint

```
GET /path/to/page/index.md
```

#### Process

1. Constructs HTML URL by removing `index.md` suffix
2. Fetches HTML content from the assets service
3. Converts HTML to markdown using `htmlToMarkdown` utility
4. Returns markdown with appropriate content-type header

#### Implementation

```typescript
if (request.url.endsWith("/index.md")) {
  const htmlUrl = request.url.replace("index.md", "");
  const res = await this.env.ASSETS.fetch(htmlUrl, request);

  if (res.status === 404) {
    return res;
  }

  if (
    res.status === 200 &&
    res.headers.get("content-type")?.startsWith("text/html")
  ) {
    const html = await res.text();
    const markdown = await htmlToMarkdown(html, request.url);

    if (!markdown) {
      return new Response("Not Found", { status: 404 });
    }

    return new Response(markdown, {
      headers: {
        "content-type": "text/markdown; charset=utf-8",
      },
    });
  }
}
```

#### Response Headers

- `Content-Type: text/markdown; charset=utf-8`

#### Error Handling

- Returns 404 if HTML page doesn't exist
- Returns 404 if markdown conversion fails
- Preserves other HTTP status codes from source

---

## Redirects System

### Feature: Dynamic URL Redirects

The worker evaluates redirects based on a `_redirects` file using the `redirects-in-workers` library.

#### Configuration

```typescript
const redirectsEvaluator = generateRedirectsEvaluator(redirectsFileContents, {
  maxLineLength: 10_000,    // Usually 2_000
  maxStaticRules: 10_000,   // Usually 2_000  
  maxDynamicRules: 2_000,   // Usually 100
});
```

#### Redirect Evaluation Process

1. **Primary Evaluation** - Check exact URL match
2. **Trailing Slash Fallback** - Try with forced trailing slash
3. **Error Handling** - Log errors and continue

#### Implementation

```typescript
try {
  const redirect = await redirectsEvaluator(request, this.env.ASSETS);
  if (redirect) {
    return redirect;
  }
} catch (error) {
  console.error("Could not evaluate redirects", error);
}

// Try with forced trailing slash
try {
  const forceTrailingSlashURL = new URL(
    request.url.replace(/([^/])$/, "$1/"),
    request.url,
  );
  const redirect = await redirectsEvaluator(
    new Request(forceTrailingSlashURL, request),
    this.env.ASSETS,
  );
  if (redirect) {
    return redirect;
  }
} catch (error) {
  console.error(
    "Could not evaluate redirects with a forced trailing slash",
    error,
  );
}
```

#### Redirect File Format

The `_redirects` file follows Netlify-style redirect syntax:

```
# Basic redirects
/old-path /new-path 301

# Wildcard redirects  
/blog/* /news/:splat 301

# Query parameter redirects
/search?q=:query /search/:query 301

# Conditional redirects
/api/* /api/v2/:splat 301 Country=US
```

---

## Environment Variables

### Required Environment Bindings

#### VENDORED_MARKDOWN

**Type:** `R2Bucket`
**Purpose:** R2 bucket containing markdown archives

**Usage:**
```typescript
const res = await this.env.VENDORED_MARKDOWN.get("markdown.zip");
```

#### ASSETS

**Type:** `Fetcher` 
**Purpose:** Service binding for static asset fetching

**Usage:**
```typescript
const res = await this.env.ASSETS.fetch(request);
```

### Configuration in wrangler.toml

```toml
[[r2_buckets]]
binding = "VENDORED_MARKDOWN"
bucket_name = "docs-markdown"

[[services]]
binding = "ASSETS"
service = "assets-service"
```

---

## Configuration

### Wrangler Configuration

The worker is configured through `wrangler.toml`:

```toml
name = "cloudflare-docs-worker"
main = "worker/index.ts"
compatibility_date = "2024-01-01"

[env.production]
# Production environment variables

[env.preview]  
# Preview environment variables
```

### TypeScript Configuration

The worker uses its own TypeScript configuration:

```json
{
  "extends": "../tsconfig.json",
  "compilerOptions": {
    "types": ["@cloudflare/workers-types"]
  },
  "include": ["**/*"]
}
```

---

## Deployment

### Development

```bash
# Start local development server
npm run dev

# Or directly with wrangler
npx wrangler dev worker/index.ts
```

### Production Deployment

```bash
# Deploy to Cloudflare Workers
npx wrangler deploy worker/index.ts

# Deploy with environment
npx wrangler deploy worker/index.ts --env production
```

### CI/CD Pipeline

The worker is automatically deployed via GitHub Actions:

```yaml
- name: Deploy Worker
  run: npx wrangler deploy worker/index.ts
  env:
    CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
```

---

## Testing

### Unit Tests

Tests are located in `worker/index.worker.test.ts`:

```typescript
import { describe, it, expect } from "vitest";
import worker from "./index";

describe("Worker", () => {
  it("should convert HTML to markdown", async () => {
    const request = new Request("https://example.com/page/index.md");
    const response = await worker.fetch(request, env, ctx);
    
    expect(response.status).toBe(200);
    expect(response.headers.get("content-type")).toBe("text/markdown; charset=utf-8");
  });

  it("should handle redirects", async () => {
    const request = new Request("https://example.com/old-path");
    const response = await worker.fetch(request, env, ctx);
    
    expect(response.status).toBe(301);
    expect(response.headers.get("location")).toBe("/new-path");
  });
});
```

### Running Tests

```bash
# Run worker tests
npm run test

# Run with coverage
npm run test -- --coverage

# Run specific test file
npm run test worker/index.worker.test.ts
```

### Test Environment

Tests use Cloudflare's Vitest pool for Workers:

```typescript
// vitest.config.ts
export default defineConfig({
  test: {
    pool: "@cloudflare/vitest-pool-workers",
    poolOptions: {
      workers: {
        wrangler: {
          configPath: "./wrangler.toml",
        },
      },
    },
  },
});
```

---

## Error Handling

### Error Types and Responses

#### Markdown Conversion Errors

```typescript
// HTML page not found
if (res.status === 404) {
  return res; // Pass through 404
}

// Conversion failure
if (!markdown) {
  return new Response("Not Found", { status: 404 });
}
```

#### Redirect Evaluation Errors

```typescript
try {
  const redirect = await redirectsEvaluator(request, this.env.ASSETS);
  if (redirect) {
    return redirect;
  }
} catch (error) {
  console.error("Could not evaluate redirects", error);
  // Continue to next handler
}
```

#### General Error Handling

```typescript
try {
  // Worker logic
} catch (error) {
  console.error("Unknown error", error);
  // Fallback to asset serving
}

return this.env.ASSETS.fetch(request);
```

### Logging and Monitoring

The worker logs errors for monitoring:

```typescript
console.error("Could not evaluate redirects", error);
console.error("Could not evaluate redirects with a forced trailing slash", error);
console.error("Unknown error", error);
```

### Fallback Behavior

All error paths ultimately fall back to serving static assets:

```typescript
return this.env.ASSETS.fetch(request);
```

---

## API Examples

### Convert Page to Markdown

```bash
# Request
GET /workers/get-started/index.md

# Response  
HTTP/1.1 200 OK
Content-Type: text/markdown; charset=utf-8

# Getting Started with Workers

This guide will help you...
```

### Download Markdown Archive

```bash
# Request
GET /markdown.zip

# Response
HTTP/1.1 200 OK
Content-Type: application/zip

# ZIP file content
```

### Redirect Handling

```bash
# Request
GET /old-workers-path

# Response
HTTP/1.1 301 Moved Permanently
Location: /workers/

# Automatic redirect
```

### Static Asset Serving

```bash
# Request
GET /images/diagram.png

# Response
HTTP/1.1 200 OK
Content-Type: image/png

# Image data
```

---

## Performance Considerations

### Caching

- HTML to markdown conversion is done on-demand
- No caching layer for converted markdown
- Static assets are cached by Cloudflare's CDN

### Optimization

- Redirects are evaluated efficiently using optimized rule engine
- Large redirect files are supported (10,000+ rules)
- Fallback behavior minimizes response times

### Resource Limits

- Worker CPU time: Limited by Cloudflare Workers runtime
- Memory usage: Optimized for large redirect files
- Request timeout: 30 seconds for subrequests

---

## Security Considerations

### Content Security

- Markdown conversion sanitizes HTML input
- No user-generated content is processed
- Static file serving follows standard security practices

### Access Control

- Worker runs with limited permissions
- R2 bucket access is scoped to specific bucket
- Asset service binding provides controlled access

### Input Validation

- URL validation for markdown conversion
- Redirect rule validation during build
- Error handling prevents information disclosure

This worker provides essential functionality for the Cloudflare Docs site, enabling dynamic content conversion and intelligent request routing while maintaining high performance and security standards.