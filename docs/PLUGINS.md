# Plugin Reference

This document provides comprehensive documentation for all custom plugins used in the Cloudflare Docs project.

## Table of Contents

- [Overview](#overview)
- [Rehype Plugins](#rehype-plugins)
  - [Autolink Headings](#autolink-headings)
  - [Base URL](#base-url)
  - [External Links](#external-links)
  - [Filter Elements](#filter-elements)
  - [Heading Slugs](#heading-slugs)
  - [Mermaid](#mermaid)
  - [Shift Headings](#shift-headings)
- [Search Plugins](#search-plugins)
  - [DocSearch](#docsearch)
- [Expressive Code Plugins](#expressive-code-plugins)
  - [Collapsible Sections](#collapsible-sections)
- [Usage Examples](#usage-examples)
- [Plugin Development Guide](#plugin-development-guide)

---

## Overview

The Cloudflare Docs project uses a variety of custom plugins to enhance content processing, search functionality, and code display. These plugins are built using the unified ecosystem (rehype, remark) and integrate with Astro's content processing pipeline.

### Plugin Categories

1. **Rehype Plugins** - Process HTML AST for content transformation
2. **Search Plugins** - Enhance search functionality with DocSearch
3. **Expressive Code Plugins** - Extend code block capabilities

---

## Rehype Plugins

Rehype plugins transform HTML content during the build process. They're located in `src/plugins/rehype/`.

### Autolink Headings

**File:** `src/plugins/rehype/autolink-headings.ts`

Automatically adds anchor links to heading elements for improved navigation.

#### Configuration

```typescript
interface AutolinkHeadingsOptions {
  behavior?: "wrap" | "before" | "after" | "prepend" | "append";
  properties?: Record<string, any>;
  content?: Element[];
  group?: Element;
}
```

#### Usage

```typescript
import { unified } from "unified";
import rehypeParse from "rehype-parse";
import rehypeStringify from "rehype-stringify";
import autolinkHeadings from "~/plugins/rehype/autolink-headings";

const processor = unified()
  .use(rehypeParse)
  .use(autolinkHeadings, {
    behavior: "prepend",
    properties: {
      className: ["anchor-link"],
      ariaLabel: "Link to section"
    }
  })
  .use(rehypeStringify);
```

#### Features

- Adds clickable anchor links to all headings (h1-h6)
- Customizable link position and styling
- Accessible ARIA labels
- Preserves existing heading content
- Generates unique IDs based on heading text

#### Example Output

```html
<!-- Input -->
<h2>Getting Started</h2>

<!-- Output -->
<h2 id="getting-started">
  <a class="anchor-link" href="#getting-started" aria-label="Link to section">
    #
  </a>
  Getting Started
</h2>
```

---

### Base URL

**File:** `src/plugins/rehype/base-url.ts`

Transforms relative URLs to absolute URLs based on a provided base URL.

#### Configuration

```typescript
interface BaseUrlOptions {
  baseUrl: string;
  elements?: string[];     // Elements to process (default: ['a', 'img'])
  attributes?: string[];   // Attributes to process (default: ['href', 'src'])
}
```

#### Usage

```typescript
import baseUrl from "~/plugins/rehype/base-url";

const processor = unified()
  .use(rehypeParse)
  .use(baseUrl, {
    baseUrl: "https://developers.cloudflare.com",
    elements: ["a", "img", "link"],
    attributes: ["href", "src", "href"]
  })
  .use(rehypeStringify);
```

#### Features

- Converts relative URLs to absolute URLs
- Configurable target elements and attributes
- Preserves fragment identifiers and query parameters
- Handles protocol-relative URLs
- Skips already absolute URLs

#### Example

```html
<!-- Input -->
<a href="/workers/get-started">Workers Guide</a>
<img src="../images/diagram.png" alt="Diagram">

<!-- Output -->
<a href="https://developers.cloudflare.com/workers/get-started">Workers Guide</a>
<img src="https://developers.cloudflare.com/images/diagram.png" alt="Diagram">
```

---

### External Links

**File:** `src/plugins/rehype/external-links.ts`

Enhances external links with security attributes and visual indicators.

#### Configuration

```typescript
interface ExternalLinksOptions {
  target?: string;         // Default: "_blank"
  rel?: string[];         // Default: ["noopener", "noreferrer"]
  className?: string;     // CSS class for external links
  icon?: boolean;         // Add external link icon
}
```

#### Usage

```typescript
import externalLinks from "~/plugins/rehype/external-links";

const processor = unified()
  .use(rehypeParse)
  .use(externalLinks, {
    target: "_blank",
    rel: ["noopener", "noreferrer", "nofollow"],
    className: "external-link",
    icon: true
  })
  .use(rehypeStringify);
```

#### Features

- Automatically detects external links
- Adds security attributes (rel="noopener noreferrer")
- Opens external links in new tabs
- Adds visual indicators for external links
- Preserves internal link behavior

#### Example

```html
<!-- Input -->
<a href="https://example.com">External Site</a>
<a href="/internal-page">Internal Page</a>

<!-- Output -->
<a href="https://example.com" target="_blank" rel="noopener noreferrer" class="external-link">
  External Site
  <span class="external-icon">↗</span>
</a>
<a href="/internal-page">Internal Page</a>
```

---

### Filter Elements

**File:** `src/plugins/rehype/filter-elements.ts`

Filters HTML elements to only allow safe, documented elements and removes potentially harmful content.

#### Configuration

```typescript
interface FilterElementsOptions {
  allowedElements?: string[];
  allowedAttributes?: Record<string, string[]>;
  removeEmpty?: boolean;
  stripComments?: boolean;
}
```

#### Usage

```typescript
import filterElements from "~/plugins/rehype/filter-elements";

const processor = unified()
  .use(rehypeParse)
  .use(filterElements, {
    allowedElements: ["p", "h1", "h2", "h3", "a", "strong", "em", "code"],
    allowedAttributes: {
      a: ["href", "title"],
      img: ["src", "alt", "width", "height"]
    },
    removeEmpty: true,
    stripComments: true
  })
  .use(rehypeStringify);
```

#### Default Allowed Elements

```typescript
const ALLOWED_ELEMENTS = [
  // Content sectioning
  "address", "article", "aside", "details", "footer", "header",
  "h1", "h2", "h3", "h4", "h5", "h6", "hgroup", "main", "nav", "section",
  
  // Text content
  "blockquote", "dd", "div", "dl", "dt", "summary", "figure", "hr",
  "li", "menu", "ol", "p", "pre", "ul",
  
  // Inline text semantics
  "a", "abbr", "b", "bdi", "bdo", "br", "cite", "code", "data",
  "dfn", "em", "i", "kbd", "mark", "q", "rp", "rt", "ruby", "s",
  "samp", "small", "span", "strong", "sub", "sup", "time", "u",
  "var", "wbr",
  
  // Image and multimedia
  "area", "audio", "img", "map", "track", "video",
  
  // Embedded content
  "embed", "iframe", "object", "picture", "portal", "source",
  
  // Scripting (limited)
  "canvas", "noscript",
  
  // Demarcating edits
  "del", "ins",
  
  // Table content
  "caption", "col", "colgroup", "table", "tbody", "td",
  "tfoot", "th", "thead", "tr",
  
  // Forms (limited)
  "button", "datalist", "fieldset", "form", "input", "label",
  "legend", "meter", "optgroup", "option", "output", "progress",
  "select", "textarea"
];
```

#### Features

- Removes unsafe HTML elements and attributes
- Configurable allowlist for elements and attributes
- Removes empty elements and comments
- Preserves document structure and semantics
- Handles nested elements appropriately

---

### Heading Slugs

**File:** `src/plugins/rehype/heading-slugs.ts`

Generates URL-friendly slugs for heading elements and adds ID attributes.

#### Configuration

```typescript
interface HeadingSlugsOptions {
  prefix?: string;        // Prefix for all slugs
  uniqueIds?: boolean;    // Ensure unique IDs
  preserve?: boolean;     // Preserve existing IDs
}
```

#### Usage

```typescript
import headingSlugs from "~/plugins/rehype/heading-slugs";

const processor = unified()
  .use(rehypeParse)
  .use(headingSlugs, {
    prefix: "section-",
    uniqueIds: true,
    preserve: true
  })
  .use(rehypeStringify);
```

#### Features

- Generates URL-friendly slugs from heading text
- Ensures unique IDs across the document
- Handles special characters and unicode
- Preserves existing IDs when requested
- Supports custom prefixes

#### Example

```html
<!-- Input -->
<h1>Getting Started with Workers</h1>
<h2>API Reference</h2>
<h2 id="custom-id">Custom Heading</h2>

<!-- Output -->
<h1 id="getting-started-with-workers">Getting Started with Workers</h1>
<h2 id="api-reference">API Reference</h2>
<h2 id="custom-id">Custom Heading</h2>
```

---

### Mermaid

**File:** `src/plugins/rehype/mermaid.ts`

Processes Mermaid diagram code blocks and renders them as SVG diagrams.

#### Configuration

```typescript
interface MermaidOptions {
  theme?: "default" | "dark" | "forest" | "neutral";
  fontFamily?: string;
  fontSize?: number;
  backgroundColor?: string;
  wrapper?: {
    tag: string;
    className: string;
  };
}
```

#### Usage

```typescript
import mermaid from "~/plugins/rehype/mermaid";

const processor = unified()
  .use(rehypeParse)
  .use(mermaid, {
    theme: "default",
    fontFamily: "Inter, system-ui, sans-serif",
    backgroundColor: "transparent",
    wrapper: {
      tag: "div",
      className: "mermaid-diagram"
    }
  })
  .use(rehypeStringify);
```

#### Features

- Renders Mermaid diagrams as inline SVG
- Supports all Mermaid diagram types
- Configurable themes and styling
- Responsive diagram sizing
- Error handling for invalid syntax

#### Supported Diagram Types

- Flowcharts
- Sequence diagrams
- Class diagrams
- State diagrams
- Entity relationship diagrams
- User journey diagrams
- Gantt charts
- Pie charts
- Git graphs

#### Example

```html
<!-- Input -->
<pre><code class="language-mermaid">
graph TD
    A[Start] --> B{Decision}
    B -->|Yes| C[Action 1]
    B -->|No| D[Action 2]
</code></pre>

<!-- Output -->
<div class="mermaid-diagram">
  <svg><!-- Rendered Mermaid diagram --></svg>
</div>
```

---

### Shift Headings

**File:** `src/plugins/rehype/shift-headings.ts`

Adjusts heading levels by shifting them up or down in the hierarchy.

#### Configuration

```typescript
interface ShiftHeadingsOptions {
  shift: number;          // Number of levels to shift (+/-)
  maxLevel?: number;      // Maximum heading level (default: 6)
  minLevel?: number;      // Minimum heading level (default: 1)
}
```

#### Usage

```typescript
import shiftHeadings from "~/plugins/rehype/shift-headings";

const processor = unified()
  .use(rehypeParse)
  .use(shiftHeadings, {
    shift: 1,           // h1 becomes h2, h2 becomes h3, etc.
    maxLevel: 6,
    minLevel: 1
  })
  .use(rehypeStringify);
```

#### Features

- Shifts heading levels up or down
- Respects maximum and minimum heading levels
- Preserves heading content and attributes
- Useful for content inclusion and hierarchy adjustment

#### Example

```html
<!-- Input with shift: 1 -->
<h1>Main Title</h1>
<h2>Subtitle</h2>
<h3>Section</h3>

<!-- Output -->
<h2>Main Title</h2>
<h3>Subtitle</h3>
<h4>Section</h4>
```

---

## Search Plugins

### DocSearch

**File:** `src/plugins/docsearch/index.ts`

Configures Algolia DocSearch for the documentation site with custom transformations and UI.

#### Configuration

```typescript
interface DocSearchConfig {
  appId: string;
  apiKey: string;
  indexName: string;
  insights?: boolean;
  transformItems?: (items: DocSearchHit[]) => DocSearchHit[];
  resultsFooterComponent?: (state: DocSearchState) => ReactElement;
}
```

#### Current Configuration

```typescript
export default {
  appId: "D32WIYFTUF",
  apiKey: "5cec275adc19dd3bc17617f7d9cf312a",
  indexName: "prod_devdocs",
  insights: true,
  transformItems(items) {
    return items.map((item) => {
      const { pathname, hash } = new URL(item.url);
      const url = new URL(pathname + hash, window.location.origin);
      return { ...item, url: url.toString() };
    });
  },
  resultsFooterComponent({ state }) {
    return {
      type: "a",
      ref: undefined,
      constructor: undefined,
      __v: null,
      key: state.query,
      props: {
        href: `/search/?query=${state.query}`,
        target: "_blank",
        children: "View all results",
      },
    };
  },
} satisfies DocSearchClientOptions;
```

#### Features

- Algolia-powered search with instant results
- Custom URL transformation for local development
- Results footer with link to full search page
- Analytics and insights tracking
- Keyboard navigation support
- Mobile-responsive search modal

#### Usage in Components

```typescript
import { DocSearch } from "@astrojs/starlight-docsearch";
import docSearchConfig from "~/plugins/docsearch";

// Use in Astro component
<DocSearch {...docSearchConfig} />
```

---

## Expressive Code Plugins

### Collapsible Sections

**File:** Uses `@expressive-code/plugin-collapsible-sections`

Adds collapsible section functionality to code blocks for better organization.

#### Configuration

```typescript
interface CollapsibleSectionsOptions {
  defaultCollapsed?: boolean;
  collapseLabel?: string;
  expandLabel?: string;
}
```

#### Usage in Astro Config

```typescript
import { defineConfig } from "astro/config";
import { pluginCollapsibleSections } from "@expressive-code/plugin-collapsible-sections";

export default defineConfig({
  integrations: [
    starlight({
      expressiveCode: {
        plugins: [pluginCollapsibleSections()],
      },
    }),
  ],
});
```

#### Usage in Markdown

````markdown
```js collapse={1-5} title="example.js"
// This section will be collapsed by default
function setup() {
  console.log("Setting up...");
}

// This section will be visible
function main() {
  setup();
  console.log("Running main function");
}
```
````

#### Features

- Collapse/expand sections of code blocks
- Customizable labels and default states
- Smooth animations
- Preserves syntax highlighting
- Keyboard accessible

---

## Usage Examples

### Complete Rehype Pipeline

```typescript
import { unified } from "unified";
import rehypeParse from "rehype-parse";
import rehypeStringify from "rehype-stringify";

// Import custom plugins
import autolinkHeadings from "~/plugins/rehype/autolink-headings";
import baseUrl from "~/plugins/rehype/base-url";
import externalLinks from "~/plugins/rehype/external-links";
import filterElements from "~/plugins/rehype/filter-elements";
import headingSlugs from "~/plugins/rehype/heading-slugs";
import mermaid from "~/plugins/rehype/mermaid";
import shiftHeadings from "~/plugins/rehype/shift-headings";

const processor = unified()
  .use(rehypeParse, { fragment: true })
  .use(filterElements)
  .use(headingSlugs, { uniqueIds: true })
  .use(autolinkHeadings, { behavior: "prepend" })
  .use(shiftHeadings, { shift: 1 })
  .use(baseUrl, { baseUrl: "https://developers.cloudflare.com" })
  .use(externalLinks, { target: "_blank" })
  .use(mermaid, { theme: "default" })
  .use(rehypeStringify);

// Process HTML
const result = await processor.process(htmlContent);
const processedHtml = String(result);
```

### Content Processing Workflow

```typescript
// Example of how plugins are used in the content pipeline
import { htmlToMarkdown } from "~/util/markdown";

export async function processDocumentationContent(html: string, url: string) {
  // 1. Filter and clean HTML
  // 2. Add base URLs for relative links
  // 3. Process Mermaid diagrams
  // 4. Add heading anchors
  // 5. Mark external links
  // 6. Convert to markdown if needed
  
  const markdown = await htmlToMarkdown(html, url);
  return markdown;
}
```

### Plugin Integration in Astro

```typescript
// astro.config.ts
import { defineConfig } from "astro/config";

export default defineConfig({
  markdown: {
    rehypePlugins: [
      "rehype-slug",
      ["rehype-autolink-headings", { behavior: "wrap" }],
      [
        "~/plugins/rehype/filter-elements",
        { allowedElements: ["p", "h1", "h2", "a", "strong"] }
      ],
    ],
  },
});
```

---

## Plugin Development Guide

### Creating Custom Rehype Plugins

```typescript
import { visit } from "unist-util-visit";
import type { Root, Element } from "hast";

interface MyPluginOptions {
  className?: string;
}

export default function myPlugin(options: MyPluginOptions = {}) {
  return function transformer(tree: Root) {
    visit(tree, "element", (node: Element) => {
      if (node.tagName === "pre") {
        // Add custom class to pre elements
        const className = options.className || "custom-pre";
        node.properties = node.properties || {};
        node.properties.className = [
          ...(node.properties.className || []),
          className
        ];
      }
    });
  };
}
```

### Plugin Testing

```typescript
import { unified } from "unified";
import rehypeParse from "rehype-parse";
import rehypeStringify from "rehype-stringify";
import { describe, it, expect } from "vitest";
import myPlugin from "./my-plugin";

describe("myPlugin", () => {
  it("should add class to pre elements", async () => {
    const processor = unified()
      .use(rehypeParse, { fragment: true })
      .use(myPlugin, { className: "test-class" })
      .use(rehypeStringify);

    const result = await processor.process("<pre>code</pre>");
    expect(String(result)).toContain('class="test-class"');
  });
});
```

### Plugin Configuration Patterns

```typescript
// Type-safe configuration
interface PluginConfig {
  enabled?: boolean;
  options?: Record<string, any>;
}

// Conditional plugin loading
const rehypePlugins = [
  config.filterElements.enabled && [
    "~/plugins/rehype/filter-elements",
    config.filterElements.options
  ],
  config.mermaid.enabled && [
    "~/plugins/rehype/mermaid",
    config.mermaid.options
  ],
].filter(Boolean);
```

### Best Practices

1. **Type Safety**: Use TypeScript interfaces for plugin options
2. **Error Handling**: Gracefully handle malformed input
3. **Performance**: Minimize tree traversals and mutations
4. **Testing**: Write comprehensive tests for edge cases
5. **Documentation**: Provide clear usage examples and API docs
6. **Compatibility**: Ensure plugins work well together
7. **Configuration**: Make plugins configurable with sensible defaults

### Plugin Architecture

```typescript
// Standard plugin structure
export interface PluginOptions {
  // Configuration options
}

export default function plugin(options: PluginOptions = {}) {
  // Validate options
  const config = { ...defaultOptions, ...options };
  
  return function transformer(tree: Root, file: VFile) {
    // Plugin logic here
    visit(tree, visitor);
  };
  
  function visitor(node: Node, index: number, parent: Parent) {
    // Node transformation logic
  }
}
```

This plugin system provides powerful content transformation capabilities while maintaining flexibility and performance for the Cloudflare Docs project.