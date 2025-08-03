# Cloudflare Docs - Developer Documentation

Welcome to the comprehensive developer documentation for the Cloudflare Docs project. This documentation covers all public APIs, components, utilities, plugins, and implementation patterns used in the documentation site.

## 📚 Documentation Sections

### [API Reference](./API_REFERENCE.md)
Complete documentation for all utility functions and helper modules.

**Covers:**
- API utilities for OpenAPI schema handling
- Changelog and release management
- Sidebar generation
- Content processing utilities
- GitHub integration
- Product and plan management
- Analytics and tracking

**Quick Links:**
- [`getSchema()`](./API_REFERENCE.md#getschema) - Fetch OpenAPI schema
- [`getSidebar()`](./API_REFERENCE.md#getsidebar) - Generate navigation
- [`track()`](./API_REFERENCE.md#track) - Analytics tracking

---

### [Component Reference](./COMPONENTS.md)
Documentation for all 50+ custom components including props, usage, and examples.

**Component Categories:**
- **Core Components** - APIRequest, FeatureTable, GitHubCode
- **Content Components** - Glossary, YouTube, Markdown rendering
- **UI Components** - Cards, badges, layouts
- **Interactive Components** - Calculators, catalogs, search
- **Product-Specific** - Workers, Pages, R2 components

**Quick Links:**
- [APIRequest](./COMPONENTS.md#apirequest) - Interactive API documentation
- [FeatureTable](./COMPONENTS.md#featuretable) - Plan comparison tables
- [GitHubCode](./COMPONENTS.md#githubcode) - Live code examples

---

### [Plugin Reference](./PLUGINS.md)
Documentation for custom plugins used in content processing and site functionality.

**Plugin Types:**
- **Rehype Plugins** - HTML processing and transformation
- **Search Plugins** - DocSearch integration and customization
- **Code Plugins** - Syntax highlighting and interactive features

**Key Plugins:**
- [Filter Elements](./PLUGINS.md#filter-elements) - Content sanitization
- [Mermaid](./PLUGINS.md#mermaid) - Diagram rendering
- [DocSearch](./PLUGINS.md#docsearch) - Search functionality

---

### [Worker Documentation](./WORKER.md)
Complete guide to the Cloudflare Worker powering the documentation site.

**Worker Features:**
- HTML to Markdown conversion
- Dynamic redirects processing
- Static asset serving
- Download functionality

**Key Endpoints:**
- `GET /path/index.md` - Convert HTML to Markdown
- `GET /markdown.zip` - Download markdown archive
- Automatic redirects with trailing slash handling

---

### [Usage Examples](./EXAMPLES.md)
Real-world examples combining APIs, components, and utilities.

**Example Categories:**
- Common implementation patterns
- API integration examples
- Complex component usage
- Plugin configuration
- Worker customization
- Content processing workflows

---

## 🚀 Quick Start

### Basic Setup

```typescript
// Import commonly used utilities and components
import { getSchema } from "~/util/api";
import { getSidebar } from "~/util/sidebar";
import { track } from "~/util/zaraz";
import { 
  APIRequest, 
  FeatureTable, 
  GitHubCode,
  YouTube 
} from "~/components";
```

### Project Structure Overview

```
src/
├── components/           # All reusable components
│   ├── index.ts         # Component exports
│   ├── APIRequest.astro # API documentation component
│   ├── FeatureTable.astro
│   └── ...
├── util/                # Utility functions
│   ├── api.ts          # OpenAPI integration
│   ├── changelog.ts    # Content management
│   ├── sidebar.ts      # Navigation generation
│   └── ...
├── plugins/             # Custom plugins
│   ├── docsearch/      # Search configuration
│   └── rehype/         # Content processing
├── content/             # Content collections
├── pages/               # Astro pages
└── layouts/             # Page layouts

worker/
├── index.ts            # Main worker implementation
└── index.worker.test.ts # Worker tests

docs/                   # This documentation
├── README.md           # This file
├── API_REFERENCE.md    # API documentation
├── COMPONENTS.md       # Component documentation
├── PLUGINS.md          # Plugin documentation
├── WORKER.md           # Worker documentation
└── EXAMPLES.md         # Usage examples
```

---

## 🔗 Common Use Cases

### 1. Creating API Documentation

```astro
---
import { APIRequest, FeatureTable } from "~/components";
---

<h1>Zones API</h1>

<APIRequest 
  path="/zones" 
  method="GET" 
  parameters={{ page: 1, per_page: 20 }}
/>

<FeatureTable 
  id="zone-plans"
  features="zones"
  header={["Feature", "Free", "Pro", "Business"]}
/>
```

### 2. Adding Interactive Examples

```astro
---
import { GitHubCode, YouTube, WorkersTemplates } from "~/components";
---

<YouTube id="example-video" title="Workers Introduction" />

<GitHubCode 
  owner="cloudflare" 
  repo="workers-sdk" 
  path="templates/hello-world/src/index.ts"
  lang="typescript"
/>

<WorkersTemplates category="api" featured={true} />
```

### 3. Content Processing

```typescript
import { htmlToMarkdown } from "~/util/markdown";
import { processWithRehype } from "~/util/rehype";

// Convert HTML to markdown
const markdown = await htmlToMarkdown(html, baseUrl);

// Process with custom plugins
const processed = await processWithRehype(html, [
  rehypeFilter,
  rehypeMermaid
]);
```

---

## 📊 Architecture Overview

### Component System

The documentation site uses a component-based architecture with:

- **50+ Custom Components** for different content types
- **Type-safe Props** with TypeScript interfaces
- **Server-side Rendering** with Astro
- **Client-side Interactivity** with React where needed

### Content Processing Pipeline

```mermaid
graph LR
    A[Markdown/HTML] --> B[Rehype Plugins]
    B --> C[Filter Elements]
    C --> D[Add Anchors]
    D --> E[Process Mermaid]
    E --> F[External Links]
    F --> G[Final HTML]
```

### API Integration

- **OpenAPI Schema** fetching and caching
- **Dynamic Documentation** generation
- **GitHub Integration** for live code examples
- **Analytics Tracking** with Zaraz

---

## 🔧 Development Workflow

### Setting Up

1. **Install Dependencies**
   ```bash
   npm install
   ```

2. **Start Development Server**
   ```bash
   npm run dev
   ```

3. **Type Checking**
   ```bash
   npm run check
   ```

### Building Components

1. Create component in `src/components/`
2. Add TypeScript interface for props
3. Export from `src/components/index.ts`
4. Document in [COMPONENTS.md](./COMPONENTS.md)

### Creating Utilities

1. Add function to appropriate `src/util/` file
2. Include JSDoc comments
3. Add TypeScript types
4. Document in [API_REFERENCE.md](./API_REFERENCE.md)

### Testing

```bash
# Run all tests
npm test

# Run worker tests specifically
npm test worker/

# Run with coverage
npm test -- --coverage
```

---

## 📈 Performance Guidelines

### Component Performance

- Use Astro components for static content
- Use React components only when interactivity is needed
- Lazy load heavy components
- Optimize images and assets

### API Optimization

- Cache OpenAPI schema fetches
- Use parallel requests where possible
- Implement proper error handling
- Track performance metrics

### Content Processing

- Minimize plugin usage in production
- Cache processed content when possible
- Use efficient regex patterns
- Profile content processing times

---

## 🛠 Customization Guide

### Adding New Components

```typescript
// 1. Create component file
// src/components/MyComponent.astro
---
export interface Props {
  title: string;
  optional?: string;
}

const { title, optional } = Astro.props;
---

<div class="my-component">
  <h3>{title}</h3>
  {optional && <p>{optional}</p>}
</div>

// 2. Export from index
// src/components/index.ts
export { default as MyComponent } from "./MyComponent.astro";

// 3. Document usage
// Update COMPONENTS.md with props and examples
```

### Creating Custom Plugins

```typescript
// 1. Create plugin file
// src/plugins/rehype/my-plugin.ts
import { visit } from "unist-util-visit";
import type { Root, Element } from "hast";

export default function myPlugin(options = {}) {
  return function transformer(tree: Root) {
    visit(tree, "element", (node: Element) => {
      // Plugin logic here
    });
  };
}

// 2. Document in PLUGINS.md
```

### Extending the Worker

```typescript
// worker/index.ts
export default class extends WorkerEntrypoint<Env> {
  override async fetch(request: Request): Promise<Response> {
    // Add custom endpoints
    if (request.url.endsWith("/custom-endpoint")) {
      return this.handleCustomEndpoint(request);
    }
    
    // Existing logic...
  }
  
  private async handleCustomEndpoint(request: Request): Promise<Response> {
    // Custom implementation
  }
}
```

---

## 🤝 Contributing

### Documentation Standards

- Use clear, descriptive headings
- Include code examples for all APIs
- Add TypeScript interfaces for all props
- Provide real-world usage examples
- Keep examples up to date

### Code Standards

- Follow TypeScript strict mode
- Use meaningful variable names
- Add JSDoc comments for public APIs
- Include error handling
- Write tests for utilities

### Pull Request Process

1. Update relevant documentation
2. Add or update tests
3. Verify type checking passes
4. Test in local development
5. Update examples if needed

---

## 📞 Support and Resources

### Getting Help

- **GitHub Issues** - Bug reports and feature requests
- **Documentation** - This comprehensive guide
- **Examples** - Real-world usage patterns
- **TypeScript** - Full type safety and IntelliSense

### External Resources

- [Astro Documentation](https://docs.astro.build/)
- [Cloudflare Workers Docs](https://developers.cloudflare.com/workers/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Starlight Guide](https://starlight.astro.build/)

### Key Dependencies

- **Astro** - Static site generation and components
- **Starlight** - Documentation framework
- **TypeScript** - Type safety and developer experience
- **Tailwind CSS** - Styling and design system
- **Unified/Rehype** - Content processing
- **Cloudflare Workers** - Edge computing and APIs

---

## 📝 License

This documentation is part of the Cloudflare Docs project. See the main repository for license information.

**Content License:** [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/)  
**Code License:** [MIT License](https://opensource.org/licenses/MIT)

---

*Last updated: January 2025*  
*Documentation version: 1.0.0*

## Next Steps

1. **Explore the [API Reference](./API_REFERENCE.md)** to understand available utilities
2. **Check out [Components](./COMPONENTS.md)** to see what's available for your pages
3. **Review [Examples](./EXAMPLES.md)** for implementation patterns
4. **Read [Plugin docs](./PLUGINS.md)** if you need custom content processing
5. **Study [Worker implementation](./WORKER.md)** for advanced customization

Happy documenting! 🚀