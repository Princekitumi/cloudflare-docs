# Usage Examples

This document provides comprehensive real-world examples of using the Cloudflare Docs APIs, components, and utilities together.

## Table of Contents

- [Getting Started](#getting-started)
- [Common Patterns](#common-patterns)
- [API Integration Examples](#api-integration-examples)
- [Component Usage Examples](#component-usage-examples)
- [Plugin Integration Examples](#plugin-integration-examples)
- [Worker Implementation Examples](#worker-implementation-examples)
- [Content Processing Examples](#content-processing-examples)
- [Advanced Use Cases](#advanced-use-cases)
- [Best Practices](#best-practices)

---

## Getting Started

### Basic Setup

```typescript
// Import commonly used utilities and components
import { getSchema } from "~/util/api";
import { getSidebar } from "~/util/sidebar";
import { track } from "~/util/zaraz";
import { APIRequest, FeatureTable, GitHubCode } from "~/components";
```

### Project Structure

```
src/
├── components/     # All reusable components
├── util/          # Utility functions
├── plugins/       # Custom plugins
├── content/       # Content collections
├── pages/         # Astro pages
└── layouts/       # Page layouts
```

---

## Common Patterns

### 1. Creating an API Documentation Page

```astro
---
// src/pages/api/zones.astro
import { Layout } from "~/layouts/Layout.astro";
import { APIRequest, FeatureTable, Details } from "~/components";
import { getSchema } from "~/util/api";

const schema = await getSchema();
const zoneEndpoints = schema.paths["/zones"];
---

<Layout title="Zones API">
  <h1>Zones API Reference</h1>
  
  <!-- API Request Examples -->
  <section>
    <h2>List Zones</h2>
    <APIRequest 
      path="/zones" 
      method="GET" 
      parameters={{
        page: 1,
        per_page: 20,
        order: "name",
        direction: "asc"
      }}
    />
  </section>

  <section>
    <h2>Create Zone</h2>
    <APIRequest 
      path="/zones" 
      method="POST" 
      json={{
        name: "example.com",
        type: "full"
      }}
    />
  </section>

  <!-- Feature Comparison -->
  <section>
    <h2>Zone Types</h2>
    <FeatureTable 
      id="zone-types"
      header={["Feature", "Full", "Partial", "Secondary"]}
      features="zones"
    />
  </section>

  <!-- Advanced Examples -->
  <Details summary="Advanced Configuration">
    <APIRequest 
      path="/zones/{zone_id}/settings/ssl" 
      method="PATCH"
      parameters={{ zone_id: "example-zone-id" }}
      json={{
        value: "flexible"
      }}
    />
  </Details>
</Layout>
```

### 2. Product Documentation with Interactive Components

```astro
---
// src/pages/workers/index.astro
import { Layout } from "~/layouts/Layout.astro";
import { 
  WorkersTemplates, 
  GitHubCode, 
  CompatibilityFlags,
  TunnelCalculator,
  YouTube 
} from "~/components";
import { getProductBySlug } from "~/util/products";

const product = await getProductBySlug("workers");
---

<Layout title="Cloudflare Workers">
  <h1>Cloudflare Workers</h1>
  
  <!-- Video Introduction -->
  <YouTube 
    id="IsQBHEQjfaQ" 
    title="Introduction to Cloudflare Workers"
  />

  <!-- Interactive Examples -->
  <section>
    <h2>Get Started</h2>
    <WorkersTemplates featured={true} />
  </section>

  <!-- Code Examples from GitHub -->
  <section>
    <h2>Example Implementation</h2>
    <GitHubCode 
      owner="cloudflare" 
      repo="workers-sdk" 
      path="templates/worker-hello-world/src/index.ts"
      lang="typescript"
      title="Hello World Worker"
    />
  </section>

  <!-- Configuration Options -->
  <section>
    <h2>Compatibility Flags</h2>
    <CompatibilityFlags category="nodejs" />
  </section>

  <!-- Cost Calculator -->
  <section>
    <h2>Pricing Calculator</h2>
    <TunnelCalculator 
      type="cost"
      defaultValues={{ requests: 100000, cpu_time: 10 }}
    />
  </section>
</Layout>
```

---

## API Integration Examples

### 1. Dynamic Schema-Based Documentation

```typescript
// src/util/api-docs.ts
import { getSchema } from "~/util/api";
import type { OpenAPIV3 } from "openapi-types";

export async function generateEndpointDocs(path: string, method: string) {
  const schema = await getSchema();
  const operation = schema.paths[path]?.[method.toLowerCase()];
  
  if (!operation) {
    throw new Error(`Operation ${method} ${path} not found`);
  }

  return {
    summary: operation.summary,
    description: operation.description,
    parameters: operation.parameters || [],
    requestBody: operation.requestBody,
    responses: operation.responses,
    tags: operation.tags || []
  };
}

// Usage in component
export async function getEndpointInfo(path: string, method: string) {
  try {
    const docs = await generateEndpointDocs(path, method);
    return docs;
  } catch (error) {
    console.error(`Failed to get docs for ${method} ${path}:`, error);
    return null;
  }
}
```

### 2. Automated Component Usage Tracking

```typescript
// src/util/analytics.ts
import { track } from "~/util/zaraz";
import { getComponentUsage } from "~/util/components";

export function trackComponentInteraction(
  componentName: string, 
  action: string, 
  properties?: Record<string, any>
) {
  track("component_interaction", {
    component: componentName,
    action,
    ...properties
  });
}

export async function generateUsageReport() {
  const components = ["APIRequest", "FeatureTable", "GitHubCode"];
  const usageData = await Promise.all(
    components.map(async (name) => ({
      name,
      usage: await getComponentUsage(name)
    }))
  );
  
  return usageData;
}
```

---

## Component Usage Examples

### 1. Interactive API Explorer

```astro
---
// src/components/APIExplorer.astro
import { APIRequest, Details, Type } from "~/components";
import { getSchema } from "~/util/api";

export interface Props {
  endpoint: string;
}

const { endpoint } = Astro.props;
const schema = await getSchema();
const pathInfo = schema.paths[endpoint];
---

<div class="api-explorer">
  <h3>API Explorer: {endpoint}</h3>
  
  {Object.entries(pathInfo).map(([method, operation]) => (
    <Details summary={`${method.toUpperCase()} ${endpoint}`}>
      <!-- Method Description -->
      <p>{operation.description}</p>
      
      <!-- Request Schema -->
      {operation.requestBody && (
        <div>
          <h4>Request Body</h4>
          <Type 
            name="RequestBody"
            definition={JSON.stringify(operation.requestBody.content, null, 2)}
            lang="json"
          />
        </div>
      )}
      
      <!-- Interactive Request -->
      <APIRequest 
        path={endpoint}
        method={method.toUpperCase()}
        parameters={{}}
      />
    </Details>
  ))}
</div>
```

### 2. Content Management Dashboard

```astro
---
// src/components/ContentDashboard.astro
import { 
  ProductChangelog, 
  LearningPathCatalog,
  ComponentsUsage,
  TagsUsage 
} from "~/components";
import { getAllProducts } from "~/util/products";

const products = await getAllProducts();
---

<div class="dashboard">
  <h2>Content Dashboard</h2>
  
  <!-- Recent Changes -->
  <section>
    <h3>Recent Updates</h3>
    {products.slice(0, 3).map(product => (
      <ProductChangelog 
        product={product.slug} 
        limit={3}
        showDates={true}
      />
    ))}
  </section>

  <!-- Learning Paths -->
  <section>
    <h3>Popular Learning Paths</h3>
    <LearningPathCatalog 
      difficulty="beginner"
      showProgress={true}
    />
  </section>

  <!-- Usage Analytics -->
  <section>
    <h3>Component Usage</h3>
    <ComponentsUsage />
    
    <h3>Tag Distribution</h3>
    <TagsUsage />
  </section>
</div>
```

---

## Plugin Integration Examples

### 1. Custom Content Processing Pipeline

```typescript
// src/util/content-processor.ts
import { unified } from "unified";
import rehypeParse from "rehype-parse";
import rehypeStringify from "rehype-stringify";

// Import custom plugins
import filterElements from "~/plugins/rehype/filter-elements";
import autolinkHeadings from "~/plugins/rehype/autolink-headings";
import externalLinks from "~/plugins/rehype/external-links";
import mermaid from "~/plugins/rehype/mermaid";

export async function processDocumentationHTML(
  html: string, 
  options: {
    baseUrl?: string;
    allowMermaid?: boolean;
    filterUnsafe?: boolean;
  } = {}
) {
  const processor = unified()
    .use(rehypeParse, { fragment: true });

  // Conditionally add plugins based on options
  if (options.filterUnsafe) {
    processor.use(filterElements, {
      allowedElements: [
        "p", "h1", "h2", "h3", "h4", "h5", "h6",
        "a", "strong", "em", "code", "pre",
        "ul", "ol", "li", "blockquote"
      ]
    });
  }

  processor
    .use(autolinkHeadings, { behavior: "prepend" })
    .use(externalLinks, { target: "_blank" });

  if (options.allowMermaid) {
    processor.use(mermaid, { theme: "default" });
  }

  if (options.baseUrl) {
    const { default: baseUrl } = await import("~/plugins/rehype/base-url");
    processor.use(baseUrl, { baseUrl: options.baseUrl });
  }

  processor.use(rehypeStringify);

  const result = await processor.process(html);
  return String(result);
}

// Usage example
export async function processArticle(article: { content: string; url: string }) {
  const processedHTML = await processDocumentationHTML(article.content, {
    baseUrl: "https://developers.cloudflare.com",
    allowMermaid: true,
    filterUnsafe: true
  });
  
  return {
    ...article,
    processedContent: processedHTML
  };
}
```

### 2. Search Integration with Custom Transformations

```typescript
// src/util/search-integration.ts
import docSearchConfig from "~/plugins/docsearch";
import { track } from "~/util/zaraz";

export function enhanceSearchResults(items: any[]) {
  return items.map(item => {
    // Add custom metadata
    const enhanced = {
      ...item,
      category: extractCategoryFromURL(item.url),
      lastModified: getLastModifiedDate(item.url),
      difficulty: inferDifficulty(item.content)
    };
    
    // Track search result enhancement
    track("search_result_enhanced", {
      url: item.url,
      category: enhanced.category
    });
    
    return enhanced;
  });
}

export function createCustomDocSearch() {
  return {
    ...docSearchConfig,
    transformItems: (items: any[]) => {
      // Apply default transformations
      const defaultTransformed = docSearchConfig.transformItems?.(items) || items;
      
      // Apply custom enhancements
      return enhanceSearchResults(defaultTransformed);
    },
    onSearchStart: (query: string) => {
      track("search_started", { query });
    },
    onSearchComplete: (query: string, results: any[]) => {
      track("search_completed", { 
        query, 
        resultCount: results.length 
      });
    }
  };
}
```

---

## Worker Implementation Examples

### 1. Advanced Markdown Conversion with Caching

```typescript
// worker/advanced-markdown.ts
import { htmlToMarkdown } from "../src/util/markdown";

export class AdvancedMarkdownWorker extends WorkerEntrypoint<Env> {
  private cache = new Map<string, string>();
  
  override async fetch(request: Request): Promise<Response> {
    const url = new URL(request.url);
    
    if (url.pathname.endsWith("/index.md")) {
      return this.handleMarkdownConversion(request);
    }
    
    if (url.pathname.endsWith("/markdown.json")) {
      return this.handleMarkdownMetadata(request);
    }
    
    return this.env.ASSETS.fetch(request);
  }
  
  private async handleMarkdownConversion(request: Request): Promise<Response> {
    const url = new URL(request.url);
    const htmlPath = url.pathname.replace("/index.md", "/");
    const cacheKey = `md:${htmlPath}`;
    
    // Check cache first
    if (this.cache.has(cacheKey)) {
      return new Response(this.cache.get(cacheKey), {
        headers: { "content-type": "text/markdown; charset=utf-8" }
      });
    }
    
    // Fetch HTML
    const htmlResponse = await this.env.ASSETS.fetch(
      new Request(new URL(htmlPath, url.origin), request)
    );
    
    if (!htmlResponse.ok) {
      return htmlResponse;
    }
    
    const html = await htmlResponse.text();
    const markdown = await htmlToMarkdown(html, url.toString());
    
    if (!markdown) {
      return new Response("Conversion failed", { status: 500 });
    }
    
    // Cache the result
    this.cache.set(cacheKey, markdown);
    
    return new Response(markdown, {
      headers: { 
        "content-type": "text/markdown; charset=utf-8",
        "cache-control": "public, max-age=3600"
      }
    });
  }
  
  private async handleMarkdownMetadata(request: Request): Promise<Response> {
    const url = new URL(request.url);
    const htmlPath = url.pathname.replace("/markdown.json", "/");
    
    const metadata = {
      originalUrl: new URL(htmlPath, url.origin).toString(),
      markdownUrl: new URL(htmlPath + "index.md", url.origin).toString(),
      generatedAt: new Date().toISOString(),
      cacheStatus: this.cache.has(`md:${htmlPath}`) ? "hit" : "miss"
    };
    
    return Response.json(metadata);
  }
}
```

### 2. Dynamic Redirect Management

```typescript
// worker/redirect-manager.ts
export class RedirectManager {
  private redirects: Map<string, string> = new Map();
  
  constructor(private env: Env) {
    this.loadRedirects();
  }
  
  private async loadRedirects() {
    try {
      const redirectsFile = await this.env.ASSETS.fetch("/_redirects");
      const content = await redirectsFile.text();
      
      this.parseRedirects(content);
    } catch (error) {
      console.error("Failed to load redirects:", error);
    }
  }
  
  private parseRedirects(content: string) {
    const lines = content.split('\n');
    
    for (const line of lines) {
      const trimmed = line.trim();
      if (trimmed && !trimmed.startsWith('#')) {
        const [from, to, status] = trimmed.split(/\s+/);
        if (from && to) {
          this.redirects.set(from, `${to}:${status || '301'}`);
        }
      }
    }
  }
  
  public findRedirect(pathname: string): { url: string; status: number } | null {
    // Check exact match
    const exactMatch = this.redirects.get(pathname);
    if (exactMatch) {
      const [url, status] = exactMatch.split(':');
      return { url, status: parseInt(status) };
    }
    
    // Check wildcard matches
    for (const [pattern, target] of this.redirects) {
      if (pattern.includes('*')) {
        const regex = new RegExp(pattern.replace('*', '(.*)'));
        const match = pathname.match(regex);
        if (match) {
          const [url, status] = target.split(':');
          const finalUrl = url.replace(':splat', match[1]);
          return { url: finalUrl, status: parseInt(status) };
        }
      }
    }
    
    return null;
  }
}
```

---

## Content Processing Examples

### 1. Batch Content Validation

```typescript
// scripts/validate-content.ts
import { getCollection } from "astro:content";
import { validateComponentProps } from "~/util/props";
import { extractPropsFromAstroComponent } from "~/util/props";

interface ValidationResult {
  file: string;
  errors: string[];
  warnings: string[];
}

export async function validateAllContent(): Promise<ValidationResult[]> {
  const results: ValidationResult[] = [];
  
  // Validate blog posts
  const posts = await getCollection("blog");
  for (const post of posts) {
    const validation = await validatePost(post);
    if (validation.errors.length > 0 || validation.warnings.length > 0) {
      results.push(validation);
    }
  }
  
  // Validate product documentation
  const products = await getCollection("products");
  for (const product of products) {
    const validation = await validateProduct(product);
    if (validation.errors.length > 0 || validation.warnings.length > 0) {
      results.push(validation);
    }
  }
  
  return results;
}

async function validatePost(post: any): Promise<ValidationResult> {
  const errors: string[] = [];
  const warnings: string[] = [];
  
  // Check required fields
  if (!post.data.title) {
    errors.push("Missing required field: title");
  }
  
  if (!post.data.description) {
    warnings.push("Missing description field");
  }
  
  // Validate component usage in content
  const componentMatches = post.body.match(/<(\w+)[^>]*>/g) || [];
  for (const match of componentMatches) {
    const componentName = match.match(/<(\w+)/)?.[1];
    if (componentName) {
      try {
        await validateComponentInContent(componentName, match);
      } catch (error) {
        errors.push(`Invalid component usage: ${error.message}`);
      }
    }
  }
  
  return {
    file: post.id,
    errors,
    warnings
  };
}

async function validateComponentInContent(componentName: string, usage: string) {
  // Extract props from usage
  const propsMatch = usage.match(/(\w+)=("[^"]*"|{[^}]*})/g) || [];
  const props: Record<string, any> = {};
  
  for (const prop of propsMatch) {
    const [key, value] = prop.split('=');
    try {
      props[key] = value.startsWith('{') ? 
        JSON.parse(value.slice(1, -1)) : 
        value.slice(1, -1);
    } catch {
      props[key] = value;
    }
  }
  
  // Validate against component schema
  const result = await validateComponentProps(componentName, props);
  if (!result.valid) {
    throw new Error(`Invalid props for ${componentName}: ${result.errors.map(e => e.message).join(', ')}`);
  }
}
```

### 2. Automated Link Checking

```typescript
// scripts/check-links.ts
import { getCollection } from "astro:content";
import { JSDOM } from "jsdom";

interface LinkCheckResult {
  url: string;
  status: number;
  error?: string;
}

export async function checkAllLinks(): Promise<Map<string, LinkCheckResult[]>> {
  const results = new Map<string, LinkCheckResult[]>();
  
  const posts = await getCollection("blog");
  const docs = await getCollection("docs");
  
  const allContent = [...posts, ...docs];
  
  for (const content of allContent) {
    const links = extractLinksFromContent(content.body);
    const linkResults = await Promise.all(
      links.map(link => checkLink(link))
    );
    
    results.set(content.id, linkResults);
  }
  
  return results;
}

function extractLinksFromContent(content: string): string[] {
  const dom = new JSDOM(content);
  const links = Array.from(dom.window.document.querySelectorAll('a[href]'));
  
  return links
    .map(link => link.getAttribute('href'))
    .filter((href): href is string => {
      return href !== null && 
             href.startsWith('http') && 
             !href.includes('localhost');
    });
}

async function checkLink(url: string): Promise<LinkCheckResult> {
  try {
    const response = await fetch(url, { 
      method: 'HEAD',
      signal: AbortSignal.timeout(5000)
    });
    
    return {
      url,
      status: response.status
    };
  } catch (error) {
    return {
      url,
      status: 0,
      error: error instanceof Error ? error.message : 'Unknown error'
    };
  }
}
```

---

## Advanced Use Cases

### 1. Multi-Language Documentation System

```astro
---
// src/components/LocalizedContent.astro
import { getCollection } from "astro:content";
import { getLangFromUrl, useTranslations } from "~/i18n/utils";

export interface Props {
  contentId: string;
  fallbackLang?: string;
}

const { contentId, fallbackLang = "en" } = Astro.props;
const lang = getLangFromUrl(Astro.url);
const t = useTranslations(lang);

// Try to get content in current language
let content;
try {
  content = await getEntry("docs", `${lang}/${contentId}`);
} catch {
  // Fallback to default language
  try {
    content = await getEntry("docs", `${fallbackLang}/${contentId}`);
  } catch {
    content = null;
  }
}
---

{content ? (
  <article lang={lang}>
    <h1>{content.data.title}</h1>
    {content.data.description && (
      <p class="description">{content.data.description}</p>
    )}
    <Content />
    
    {lang !== fallbackLang && (
      <aside class="translation-notice">
        <p>{t("content.translated_from", { lang: fallbackLang })}</p>
      </aside>
    )}
  </article>
) : (
  <div class="content-missing">
    <h1>{t("errors.content_not_found")}</h1>
    <p>{t("errors.content_not_found_description")}</p>
  </div>
)}
```

### 2. Dynamic API Documentation Generation

```typescript
// src/util/api-docs-generator.ts
import { getSchema } from "~/util/api";
import type { OpenAPIV3 } from "openapi-types";

export interface GeneratedDocs {
  endpoints: EndpointDoc[];
  schemas: SchemaDoc[];
  examples: ExampleDoc[];
}

export interface EndpointDoc {
  path: string;
  method: string;
  summary: string;
  description: string;
  parameters: ParameterDoc[];
  responses: ResponseDoc[];
  examples: string[];
}

export async function generateAPIDocs(
  filter?: {
    tags?: string[];
    paths?: string[];
  }
): Promise<GeneratedDocs> {
  const schema = await getSchema();
  const endpoints: EndpointDoc[] = [];
  const schemas: SchemaDoc[] = [];
  const examples: ExampleDoc[] = [];
  
  // Process endpoints
  for (const [path, pathItem] of Object.entries(schema.paths)) {
    if (filter?.paths && !filter.paths.some(p => path.startsWith(p))) {
      continue;
    }
    
    for (const [method, operation] of Object.entries(pathItem)) {
      if (typeof operation !== 'object' || !operation) continue;
      
      if (filter?.tags && !operation.tags?.some(tag => filter.tags?.includes(tag))) {
        continue;
      }
      
      const endpointDoc = await generateEndpointDoc(path, method, operation);
      endpoints.push(endpointDoc);
      
      // Generate examples
      const endpointExamples = await generateExamples(path, method, operation);
      examples.push(...endpointExamples);
    }
  }
  
  // Process schemas
  if (schema.components?.schemas) {
    for (const [name, schemaObj] of Object.entries(schema.components.schemas)) {
      const schemaDoc = generateSchemaDoc(name, schemaObj);
      schemas.push(schemaDoc);
    }
  }
  
  return { endpoints, schemas, examples };
}

async function generateEndpointDoc(
  path: string, 
  method: string, 
  operation: OpenAPIV3.OperationObject
): Promise<EndpointDoc> {
  return {
    path,
    method: method.toUpperCase(),
    summary: operation.summary || "",
    description: operation.description || "",
    parameters: (operation.parameters || []).map(param => ({
      name: param.name,
      in: param.in,
      required: param.required || false,
      description: param.description || "",
      schema: param.schema
    })),
    responses: Object.entries(operation.responses).map(([code, response]) => ({
      statusCode: code,
      description: response.description,
      schema: response.content?.["application/json"]?.schema
    })),
    examples: await generateCurlExamples(path, method, operation)
  };
}
```

---

## Best Practices

### 1. Error Handling Patterns

```typescript
// src/util/error-handling.ts
export class DocumentationError extends Error {
  constructor(
    message: string,
    public code: string,
    public context?: Record<string, any>
  ) {
    super(message);
    this.name = "DocumentationError";
  }
}

export function withErrorHandling<T extends any[], R>(
  fn: (...args: T) => Promise<R>,
  errorContext: string
) {
  return async (...args: T): Promise<R> => {
    try {
      return await fn(...args);
    } catch (error) {
      if (error instanceof DocumentationError) {
        throw error;
      }
      
      throw new DocumentationError(
        `Failed to ${errorContext}: ${error.message}`,
        "OPERATION_FAILED",
        { originalError: error, args }
      );
    }
  };
}

// Usage example
export const safeGetSchema = withErrorHandling(
  getSchema,
  "fetch API schema"
);

export const safeGenerateSidebar = withErrorHandling(
  getSidebar,
  "generate sidebar"
);
```

### 2. Performance Optimization

```typescript
// src/util/performance.ts
export class PerformanceTracker {
  private metrics = new Map<string, number[]>();
  
  async measureAsync<T>(
    operation: string,
    fn: () => Promise<T>
  ): Promise<T> {
    const start = performance.now();
    try {
      const result = await fn();
      this.recordMetric(operation, performance.now() - start);
      return result;
    } catch (error) {
      this.recordMetric(`${operation}_error`, performance.now() - start);
      throw error;
    }
  }
  
  private recordMetric(operation: string, duration: number) {
    if (!this.metrics.has(operation)) {
      this.metrics.set(operation, []);
    }
    
    const measurements = this.metrics.get(operation)!;
    measurements.push(duration);
    
    // Keep only last 100 measurements
    if (measurements.length > 100) {
      measurements.shift();
    }
  }
  
  getStats(operation: string) {
    const measurements = this.metrics.get(operation) || [];
    if (measurements.length === 0) return null;
    
    const sorted = [...measurements].sort((a, b) => a - b);
    return {
      count: measurements.length,
      avg: measurements.reduce((a, b) => a + b, 0) / measurements.length,
      min: sorted[0],
      max: sorted[sorted.length - 1],
      p50: sorted[Math.floor(sorted.length * 0.5)],
      p95: sorted[Math.floor(sorted.length * 0.95)],
      p99: sorted[Math.floor(sorted.length * 0.99)]
    };
  }
}

export const perf = new PerformanceTracker();

// Usage in components
export const optimizedGetSchema = () => 
  perf.measureAsync("getSchema", getSchema);

export const optimizedGenerateSidebar = (context: AstroGlobal) =>
  perf.measureAsync("getSidebar", () => getSidebar(context));
```

### 3. Configuration Management

```typescript
// src/config/index.ts
export interface DocsConfig {
  api: {
    baseUrl: string;
    timeout: number;
    retries: number;
  };
  components: {
    enableAnalytics: boolean;
    defaultTheme: "light" | "dark";
  };
  content: {
    enableMarkdownConversion: boolean;
    enableMermaid: boolean;
    maxContentLength: number;
  };
  search: {
    appId: string;
    apiKey: string;
    indexName: string;
  };
}

const defaultConfig: DocsConfig = {
  api: {
    baseUrl: "https://api.cloudflare.com/client/v4",
    timeout: 5000,
    retries: 3
  },
  components: {
    enableAnalytics: true,
    defaultTheme: "light"
  },
  content: {
    enableMarkdownConversion: true,
    enableMermaid: true,
    maxContentLength: 1000000
  },
  search: {
    appId: "D32WIYFTUF",
    apiKey: "5cec275adc19dd3bc17617f7d9cf312a",
    indexName: "prod_devdocs"
  }
};

export function getConfig(): DocsConfig {
  // Merge with environment-specific overrides
  const envConfig = getEnvironmentConfig();
  return mergeDeep(defaultConfig, envConfig);
}

function getEnvironmentConfig(): Partial<DocsConfig> {
  if (import.meta.env.PROD) {
    return {
      api: {
        timeout: 10000,
        retries: 5
      }
    };
  }
  
  return {
    components: {
      enableAnalytics: false
    }
  };
}
```

These examples demonstrate how to effectively combine the various APIs, components, and utilities to create powerful documentation features while maintaining good performance, error handling, and code organization.