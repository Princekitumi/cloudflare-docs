# API Reference

This document provides comprehensive documentation for all public APIs, functions, and utilities in the Cloudflare Docs project.

## Table of Contents

- [Utility Functions](#utility-functions)
  - [API Utilities](#api-utilities)
  - [Changelog Utilities](#changelog-utilities)
  - [Sidebar Utilities](#sidebar-utilities)
  - [Markdown Utilities](#markdown-utilities)
  - [Component Utilities](#component-utilities)
  - [GitHub Utilities](#github-utilities)
  - [Plans Utilities](#plans-utilities)
  - [Products Utilities](#products-utilities)
  - [Props Utilities](#props-utilities)
  - [Glossary Utilities](#glossary-utilities)
  - [Container Utilities](#container-utilities)
  - [Helpers](#helpers)
  - [OG Utilities](#og-utilities)
  - [Release Notes Utilities](#release-notes-utilities)
  - [Rehype Utilities](#rehype-utilities)
  - [Tippy Utilities](#tippy-utilities)
  - [Zaraz Utilities](#zaraz-utilities)

---

## Utility Functions

### API Utilities

Located in `src/util/api.ts`

#### `getSchema()`

Fetches and caches the OpenAPI schema for Cloudflare's API.

**Returns:** `Promise<OpenAPI.Document>` - The dereferenced OpenAPI schema

**Example:**
```typescript
import { getSchema } from "~/util/api";

const schema = await getSchema();
const paths = schema.paths;
```

**Details:**
- Uses SwaggerParser to dereference the schema
- Caches the result to avoid repeated fetches
- Fetches from a specific commit hash for consistency

---

### Changelog Utilities

Located in `src/util/changelog.ts`

#### `getWARPReleases()`

Retrieves WARP client releases from the last year, excluding Linux beta releases.

**Returns:** `Promise<Array<CollectionEntry<"changelog">>>` - Array of WARP release entries

**Example:**
```typescript
import { getWARPReleases } from "~/util/changelog";

const releases = await getWARPReleases();
releases.forEach(release => {
  console.log(release.data.title);
});
```

#### `getChangelogFeed(productSlug: string)`

Generates RSS feed items for a product's changelog.

**Parameters:**
- `productSlug: string` - The product identifier

**Returns:** `Promise<RSSFeedItem[]>` - Array of RSS feed items

**Example:**
```typescript
import { getChangelogFeed } from "~/util/changelog";

const feedItems = await getChangelogFeed("workers");
```

#### `htmlToMarkdown(html: string, url: string)`

Converts HTML content to markdown format using unified processors.

**Parameters:**
- `html: string` - The HTML content to convert
- `url: string` - The URL for base URL resolution

**Returns:** `Promise<string | null>` - The converted markdown or null if conversion fails

**Example:**
```typescript
import { htmlToMarkdown } from "~/util/changelog";

const markdown = await htmlToMarkdown("<h1>Title</h1>", "https://example.com");
```

---

### Sidebar Utilities

Located in `src/util/sidebar.ts`

#### `getSidebar(context: AstroGlobal)`

Generates sidebar navigation structure for a given page context.

**Parameters:**
- `context: AstroGlobal` - Astro global context containing URL and other page data

**Returns:** `Promise<Group>` - Sidebar group structure

**Example:**
```typescript
import { getSidebar } from "~/util/sidebar";

const sidebar = await getSidebar(Astro);
```

#### Types

```typescript
type SidebarEntry = Link | Group;

type Link = {
  type: "link";
  href: string;
  label: string;
  order?: number;
  icon?: { lottieLink: string };
  badge?: Badge;
};

type Group = {
  type: "group";
  label: string;
  entries: SidebarEntry[];
  order?: number;
  icon?: { lottieLink: string };
};
```

---

### Markdown Utilities

Located in `src/util/markdown.ts`

#### `htmlToMarkdown(html: string, url: string)`

Converts HTML to markdown with custom processing for Cloudflare docs.

**Parameters:**
- `html: string` - HTML content to convert
- `url: string` - Base URL for link resolution

**Returns:** `Promise<string | null>` - Converted markdown

**Features:**
- Filters allowed HTML elements
- Adds base URL to relative links
- Converts to GFM (GitHub Flavored Markdown)
- Handles Cloudflare-specific content

**Example:**
```typescript
import { htmlToMarkdown } from "~/util/markdown";

const result = await htmlToMarkdown(
  '<h1>Title</h1><p>Content</p>', 
  'https://developers.cloudflare.com'
);
```

---

### Component Utilities

Located in `src/util/components.ts`

#### `getComponentUsage(componentName: string)`

Analyzes usage of a component across the documentation.

**Parameters:**
- `componentName: string` - Name of the component to analyze

**Returns:** `Promise<ComponentUsage[]>` - Array of usage information

**Example:**
```typescript
import { getComponentUsage } from "~/util/components";

const usage = await getComponentUsage("APIRequest");
```

#### `validateComponentProps(component: string, props: Record<string, any>)`

Validates component props against their schema.

**Parameters:**
- `component: string` - Component name
- `props: Record<string, any>` - Props to validate

**Returns:** `ValidationResult` - Validation result with errors if any

---

### GitHub Utilities

Located in `src/util/github.ts`

#### `getGitHubCode(owner: string, repo: string, path: string, ref?: string)`

Fetches code content from GitHub repositories.

**Parameters:**
- `owner: string` - Repository owner
- `repo: string` - Repository name  
- `path: string` - File path
- `ref?: string` - Git reference (branch, tag, commit)

**Returns:** `Promise<string>` - File content

**Example:**
```typescript
import { getGitHubCode } from "~/util/github";

const code = await getGitHubCode(
  "cloudflare", 
  "workers-sdk", 
  "src/index.ts",
  "main"
);
```

---

### Plans Utilities

Located in `src/util/plans.ts`

#### `getPlanInfo(planName: string)`

Retrieves information about Cloudflare service plans.

**Parameters:**
- `planName: string` - Name of the plan

**Returns:** `PlanInfo | null` - Plan information or null if not found

**Example:**
```typescript
import { getPlanInfo } from "~/util/plans";

const plan = getPlanInfo("pro");
if (plan) {
  console.log(plan.features);
}
```

---

### Products Utilities

Located in `src/util/products.ts`

#### `getProductBySlug(slug: string)`

Retrieves product information by slug.

**Parameters:**
- `slug: string` - Product slug identifier

**Returns:** `Promise<CollectionEntry<"products"> | null>` - Product entry or null

**Example:**
```typescript
import { getProductBySlug } from "~/util/products";

const product = await getProductBySlug("workers");
if (product) {
  console.log(product.data.name);
}
```

#### `getAllProducts()`

Retrieves all available products.

**Returns:** `Promise<CollectionEntry<"products">[]>` - Array of all products

---

### Props Utilities

Located in `src/util/props.ts`

#### `extractPropsFromAstroComponent(componentPath: string)`

Extracts props schema from Astro component files.

**Parameters:**
- `componentPath: string` - Path to the component file

**Returns:** `Promise<PropsSchema>` - Extracted props schema

**Example:**
```typescript
import { extractPropsFromAstroComponent } from "~/util/props";

const schema = await extractPropsFromAstroComponent("./APIRequest.astro");
```

#### `validateProps(schema: PropsSchema, props: Record<string, any>)`

Validates props against a schema.

**Parameters:**
- `schema: PropsSchema` - Props schema
- `props: Record<string, any>` - Props to validate

**Returns:** `ValidationResult` - Validation result

---

### Glossary Utilities

Located in `src/util/glossary.ts`

#### `getGlossaryTerm(term: string)`

Retrieves a glossary term definition.

**Parameters:**
- `term: string` - The term to look up

**Returns:** `Promise<GlossaryEntry | null>` - Glossary entry or null

**Example:**
```typescript
import { getGlossaryTerm } from "~/util/glossary";

const definition = await getGlossaryTerm("CDN");
```

#### `getAllGlossaryTerms()`

Retrieves all glossary terms.

**Returns:** `Promise<GlossaryEntry[]>` - Array of all glossary entries

---

### Container Utilities

Located in `src/util/container.ts`

#### `entryToString(entry: CollectionEntry<any>)`

Converts a content collection entry to a string representation.

**Parameters:**
- `entry: CollectionEntry<any>` - Content collection entry

**Returns:** `string` - String representation

**Example:**
```typescript
import { entryToString } from "~/util/container";

const entryString = entryToString(productEntry);
```

#### `processContainer(content: string)`

Processes container content with custom transformations.

**Parameters:**
- `content: string` - Content to process

**Returns:** `Promise<string>` - Processed content

---

### Helpers

Located in `src/util/helpers.ts`

#### `slugify(text: string)`

Converts text to a URL-friendly slug.

**Parameters:**
- `text: string` - Text to slugify

**Returns:** `string` - Slugified text

**Example:**
```typescript
import { slugify } from "~/util/helpers";

const slug = slugify("Hello World!"); // "hello-world"
```

#### `formatDate(date: Date)`

Formats a date for display.

**Parameters:**
- `date: Date` - Date to format

**Returns:** `string` - Formatted date string

---

### OG Utilities

Located in `src/util/og.ts`

#### `generateOGImage(title: string, description?: string)`

Generates Open Graph image data.

**Parameters:**
- `title: string` - Image title
- `description?: string` - Optional description

**Returns:** `Promise<OGImageData>` - OG image data

**Example:**
```typescript
import { generateOGImage } from "~/util/og";

const ogImage = await generateOGImage(
  "API Documentation", 
  "Complete API reference"
);
```

---

### Release Notes Utilities

Located in `src/util/release-notes.ts`

#### `getReleaseNotes(product: string, version?: string)`

Retrieves release notes for a product.

**Parameters:**
- `product: string` - Product name
- `version?: string` - Specific version (optional)

**Returns:** `Promise<ReleaseNote[]>` - Array of release notes

**Example:**
```typescript
import { getReleaseNotes } from "~/util/release-notes";

const notes = await getReleaseNotes("workers", "2023.11.0");
```

---

### Rehype Utilities

Located in `src/util/rehype.ts`

#### `processWithRehype(html: string, plugins?: PluggableList)`

Processes HTML with rehype plugins.

**Parameters:**
- `html: string` - HTML to process
- `plugins?: PluggableList` - Optional plugins array

**Returns:** `Promise<string>` - Processed HTML

**Example:**
```typescript
import { processWithRehype } from "~/util/rehype";

const processed = await processWithRehype(html, [
  rehypeAutolink,
  rehypeSlug
]);
```

---

### Tippy Utilities

Located in `src/util/tippy.ts`

#### `createTooltip(element: Element, options: TippyOptions)`

Creates a Tippy.js tooltip instance.

**Parameters:**
- `element: Element` - Target element
- `options: TippyOptions` - Tooltip configuration

**Returns:** `TippyInstance` - Tooltip instance

**Example:**
```typescript
import { createTooltip } from "~/util/tippy";

const tooltip = createTooltip(buttonElement, {
  content: "Click me!",
  placement: "top"
});
```

---

### Zaraz Utilities

Located in `src/util/zaraz.ts`

#### `track(eventName: string, properties?: Record<string, any>)`

Tracks analytics events using Cloudflare Zaraz.

**Parameters:**
- `eventName: string` - Name of the event
- `properties?: Record<string, any>` - Optional event properties

**Returns:** `void`

**Example:**
```typescript
import { track } from "~/util/zaraz";

track("button_click", {
  button_name: "download",
  section: "hero"
});
```

---

## Common Types

### Validation Types

```typescript
interface ValidationResult {
  valid: boolean;
  errors: ValidationError[];
}

interface ValidationError {
  path: string;
  message: string;
  value: any;
}
```

### Content Types

```typescript
interface ComponentUsage {
  file: string;
  line: number;
  props: Record<string, any>;
}

interface PropsSchema {
  [key: string]: {
    type: string;
    required: boolean;
    description?: string;
    default?: any;
  };
}
```

### Product Types

```typescript
interface PlanInfo {
  name: string;
  features: string[];
  limits: Record<string, number>;
  pricing?: {
    monthly: number;
    yearly: number;
  };
}

interface GlossaryEntry {
  term: string;
  definition: string;
  category?: string;
  relatedTerms?: string[];
}
```