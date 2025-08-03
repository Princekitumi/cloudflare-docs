# Component Reference

This document provides comprehensive documentation for all custom components in the Cloudflare Docs project.

## Table of Contents

- [Overview](#overview)
- [Core Components](#core-components)
  - [APIRequest](#apirequest)
  - [CopyPageButton](#copypagebutton)
  - [FeatureTable](#featuretable)
  - [GitHubCode](#githubcode)
  - [DirectoryListing](#directorylisting)
- [Content Components](#content-components)
  - [Glossary](#glossary)
  - [GlossaryTooltip](#glossarytooltip)
  - [Markdown](#markdown)
  - [YouTube](#youtube)
- [UI Components](#ui-components)
  - [InlineBadge](#inlinebadge)
  - [LinkTitleCard](#linktitlecard)
  - [FourCardGrid](#fourcardgrid)
  - [Details](#details)
- [Data Display Components](#data-display-components)
  - [NetworkMap](#networkmap)
  - [ProductChangelog](#productchangelog)
  - [TunnelCalculator](#tunnelcalculator)
  - [Stream](#stream)
- [Product-Specific Components](#product-specific-components)
  - [WorkersTemplates](#workerstemplates)
  - [WranglerConfig](#wranglerconfig)
  - [CompatibilityFlags](#compatibilityflags)
  - [PagesBuildEnvironment](#pagesbuildenv)
- [Interactive Components](#interactive-components)
  - [SubtractIPCalculator](#subtractipcalculator)
  - [ModelCatalog](#modelcatalog)
  - [FieldCatalog](#fieldcatalog)
  - [ProductCatalog](#productcatalog)
- [Search Components](#search-components)
  - [LearningPathCatalog](#learningpathcatalog)
  - [HeaderDropdowns](#headerdropdowns)
- [Utility Components](#utility-components)
  - [Flex](#flex)
  - [Width](#width)
  - [Example](#example)
  - [Type](#type)

---

## Overview

All components are exported from `src/components/index.ts` and can be imported individually or as a group. Components are built using Astro and React, providing both server-side rendering and client-side interactivity where needed.

### Import Examples

```typescript
// Import individual components
import { APIRequest, FeatureTable } from "~/components";

// Import all components
import * as Components from "~/components";
```

---

## Core Components

### APIRequest

**File:** `src/components/APIRequest.astro`

Renders an interactive API request example with CURL command generation and response display.

#### Props

```typescript
interface APIRequestProps {
  path: string;                          // API endpoint path
  method: "GET" | "HEAD" | "POST" | "PUT" | "DELETE" | "PATCH";
  parameters?: Record<string, any>;      // Query/path parameters
  json?: Record<string, any> | Array<Record<string, any>>; // JSON body
  form?: Record<string, any>;           // Form data
  code?: Omit<ComponentProps<typeof Code>, "title">; // Custom code props
}
```

#### Usage

```astro
---
import { APIRequest } from "~/components";
---

<!-- Basic GET request -->
<APIRequest 
  path="/zones/{zone_id}" 
  method="GET" 
  parameters={{ zone_id: "example-zone-id" }}
/>

<!-- POST request with JSON body -->
<APIRequest 
  path="/zones" 
  method="POST" 
  json={{
    name: "example.com",
    type: "full"
  }}
/>

<!-- Request with form data -->
<APIRequest 
  path="/zones/{zone_id}/dns_records" 
  method="POST" 
  parameters={{ zone_id: "zone-id" }}
  form={{
    type: "A",
    name: "subdomain",
    content: "192.0.2.1"
  }}
/>
```

#### Features

- Automatically fetches OpenAPI schema for validation
- Generates CURL commands
- Shows request/response examples
- Validates parameters against API schema
- Supports different content types (JSON, form data)

---

### CopyPageButton

**File:** `src/components/CopyPageButton.tsx`

A React component that provides options to view or copy the current page as markdown.

#### Props

```typescript
interface CopyPageButtonProps {
  // No props - component is self-contained
}
```

#### Usage

```astro
---
import { CopyPageButton } from "~/components";
---

<CopyPageButton />
```

#### Features

- Opens markdown version of current page
- Copies markdown content to clipboard
- Floating UI tooltip with options
- Analytics tracking via Zaraz
- Success/error state management

#### State Management

```typescript
type CopyState = "idle" | "success" | "error";
```

---

### FeatureTable

**File:** `src/components/FeatureTable.astro`

Displays a comparison table of features across different plans or products.

#### Props

```typescript
interface FeatureTableProps {
  id: string;           // Unique identifier for the table
  header?: string[];    // Column headers
  features?: string;    // Product/feature category
}
```

#### Usage

```astro
---
import { FeatureTable } from "~/components";
---

<FeatureTable 
  id="workers-plans" 
  header={["Feature", "Free", "Workers Paid"]}
  features="workers"
/>
```

#### Data Sources

Features are loaded from content collections based on the `features` prop:

```yaml
# content/features/workers.yaml
features:
  - name: "Requests per day"
    free: "100,000"
    paid: "Unlimited"
  - name: "CPU time per request"
    free: "10ms"
    paid: "50ms"
```

---

### GitHubCode

**File:** `src/components/GitHubCode.astro`

Fetches and displays code from GitHub repositories with syntax highlighting.

#### Props

```typescript
interface GitHubCodeProps {
  owner: string;        // Repository owner
  repo: string;         // Repository name
  path: string;         // File path
  ref?: string;         // Git reference (branch, tag, commit)
  lang?: string;        // Language for syntax highlighting
  title?: string;       // Display title
  lines?: string;       // Line range (e.g., "10-20")
}
```

#### Usage

```astro
---
import { GitHubCode } from "~/components";
---

<!-- Fetch entire file -->
<GitHubCode 
  owner="cloudflare" 
  repo="workers-sdk" 
  path="packages/wrangler/src/index.ts"
  ref="main"
  lang="typescript"
  title="Wrangler Entry Point"
/>

<!-- Fetch specific lines -->
<GitHubCode 
  owner="cloudflare" 
  repo="cloudflare-docs" 
  path="src/components/Example.astro"
  lines="1-25"
  lang="astro"
/>
```

---

### DirectoryListing

**File:** `src/components/DirectoryListing.astro`

Displays a navigable directory structure, typically for API endpoints or file systems.

#### Props

```typescript
interface DirectoryListingProps {
  path: string;         // Directory path to display
  baseUrl?: string;     // Base URL for links
  depth?: number;       // Maximum depth to show
}
```

#### Usage

```astro
---
import { DirectoryListing } from "~/components";
---

<DirectoryListing 
  path="/api/v4" 
  baseUrl="https://developers.cloudflare.com/api"
  depth={3}
/>
```

---

## Content Components

### Glossary

**File:** `src/components/Glossary.astro`

Renders a glossary of terms with search and filtering capabilities.

#### Props

```typescript
interface GlossaryProps {
  filter?: string;      // Filter terms by category
  search?: boolean;     // Enable search functionality
  alphabetical?: boolean; // Sort alphabetically
}
```

#### Usage

```astro
---
import { Glossary } from "~/components";
---

<!-- Full glossary with search -->
<Glossary search={true} alphabetical={true} />

<!-- Filtered glossary -->
<Glossary filter="security" />
```

---

### GlossaryTooltip

**File:** `src/components/GlossaryTooltip.astro`

Provides hover tooltips for glossary terms within content.

#### Props

```typescript
interface GlossaryTooltipProps {
  term: string;         // Glossary term
  children: any;        // Content to wrap
}
```

#### Usage

```astro
---
import { GlossaryTooltip } from "~/components";
---

<p>
  A <GlossaryTooltip term="CDN">content delivery network</GlossaryTooltip> 
  improves performance.
</p>
```

---

### Markdown

**File:** `src/components/Markdown.astro`

Renders markdown content with custom processing.

#### Props

```typescript
interface MarkdownProps {
  content: string;      // Markdown content
  inline?: boolean;     // Render as inline content
}
```

#### Usage

```astro
---
import { Markdown } from "~/components";
---

<Markdown content="# Hello World\n\nThis is **bold** text." />
<Markdown content="Inline *emphasis*" inline={true} />
```

---

### YouTube

**File:** `src/components/YouTube.astro`

Embeds YouTube videos with responsive design and privacy enhancements.

#### Props

```typescript
interface YouTubeProps {
  id: string;           // YouTube video ID
  title?: string;       // Video title for accessibility
  start?: number;       // Start time in seconds
  playlist?: string;    // Playlist ID
}
```

#### Usage

```astro
---
import { YouTube } from "~/components";
---

<YouTube 
  id="dQw4w9WgXcQ" 
  title="Introduction to Cloudflare Workers"
  start={30}
/>
```

---

## UI Components

### InlineBadge

**File:** `src/components/InlineBadge.astro`

Displays inline badges for status, plan requirements, or categories.

#### Props

```typescript
interface InlineBadgeProps {
  variant?: "default" | "plan" | "status" | "beta" | "new";
  text: string;
  color?: string;       // Custom color
}
```

#### Usage

```astro
---
import { InlineBadge } from "~/components";
---

<InlineBadge variant="plan" text="Pro" />
<InlineBadge variant="beta" text="Beta" />
<InlineBadge variant="status" text="Available" color="green" />
```

---

### LinkTitleCard

**File:** `src/components/LinkTitleCard.astro`

Creates a clickable card with title, description, and optional icon.

#### Props

```typescript
interface LinkTitleCardProps {
  href: string;         // Link destination
  title: string;        // Card title
  description?: string; // Card description
  icon?: string;        // Icon name or URL
  external?: boolean;   // External link indicator
}
```

#### Usage

```astro
---
import { LinkTitleCard } from "~/components";
---

<LinkTitleCard 
  href="/workers/get-started"
  title="Get Started with Workers"
  description="Build and deploy your first Worker"
  icon="workers"
/>
```

---

### FourCardGrid

**File:** `src/components/FourCardGrid.astro`

Arranges content in a responsive four-card grid layout.

#### Props

```typescript
interface FourCardGridProps {
  children: any;        // Card content
}
```

#### Usage

```astro
---
import { FourCardGrid, LinkTitleCard } from "~/components";
---

<FourCardGrid>
  <LinkTitleCard href="/workers" title="Workers" />
  <LinkTitleCard href="/pages" title="Pages" />
  <LinkTitleCard href="/r2" title="R2" />
  <LinkTitleCard href="/d1" title="D1" />
</FourCardGrid>
```

---

### Details

**File:** `src/components/Details.astro`

Creates collapsible content sections.

#### Props

```typescript
interface DetailsProps {
  summary: string;      // Summary text for toggle
  open?: boolean;       // Initially open state
  children: any;        // Collapsible content
}
```

#### Usage

```astro
---
import { Details } from "~/components";
---

<Details summary="Advanced Configuration" open={false}>
  <p>Advanced configuration options...</p>
</Details>
```

---

## Data Display Components

### NetworkMap

**File:** `src/components/NetworkMap.astro`

Displays an interactive map of Cloudflare's global network.

#### Props

```typescript
interface NetworkMapProps {
  type?: "data-centers" | "edge-locations" | "all";
  interactive?: boolean;
  region?: string;      // Focus on specific region
}
```

#### Usage

```astro
---
import { NetworkMap } from "~/components";
---

<NetworkMap type="data-centers" interactive={true} />
<NetworkMap type="edge-locations" region="north-america" />
```

---

### ProductChangelog

**File:** `src/components/ProductChangelog.astro`

Displays recent changes and updates for a specific product.

#### Props

```typescript
interface ProductChangelogProps {
  product: string;      // Product identifier
  limit?: number;       // Number of entries to show
  showDates?: boolean;  // Show publication dates
}
```

#### Usage

```astro
---
import { ProductChangelog } from "~/components";
---

<ProductChangelog product="workers" limit={5} showDates={true} />
```

---

### TunnelCalculator

**File:** `src/components/TunnelCalculator.astro`

Interactive calculator for Cloudflare Tunnel configurations.

#### Props

```typescript
interface TunnelCalculatorProps {
  type?: "bandwidth" | "connections" | "cost";
  defaultValues?: Record<string, number>;
}
```

#### Usage

```astro
---
import { TunnelCalculator } from "~/components";
---

<TunnelCalculator 
  type="bandwidth" 
  defaultValues={{ users: 100, bandwidth: 1000 }}
/>
```

---

### Stream

**File:** `src/components/Stream.astro`

Embeds Cloudflare Stream videos with player customization.

#### Props

```typescript
interface StreamProps {
  videoId: string;      // Stream video ID
  controls?: boolean;   // Show player controls
  autoplay?: boolean;   // Auto-play video
  muted?: boolean;      // Start muted
  poster?: string;      // Poster image URL
  preload?: "none" | "metadata" | "auto";
}
```

#### Usage

```astro
---
import { Stream } from "~/components";
---

<Stream 
  videoId="abc123def456" 
  controls={true}
  autoplay={false}
  poster="/images/video-poster.jpg"
/>
```

---

## Product-Specific Components

### WorkersTemplates

**File:** `src/components/WorkersTemplates.astro`

Displays available Cloudflare Workers templates with filtering.

#### Props

```typescript
interface WorkersTemplatesProps {
  category?: string;    // Filter by category
  language?: string;    // Filter by programming language
  featured?: boolean;   // Show only featured templates
}
```

#### Usage

```astro
---
import { WorkersTemplates } from "~/components";
---

<WorkersTemplates category="api" language="typescript" />
<WorkersTemplates featured={true} />
```

---

### WranglerConfig

**File:** `src/components/WranglerConfig.astro`

Generates Wrangler configuration examples based on inputs.

#### Props

```typescript
interface WranglerConfigProps {
  projectName?: string;
  compatibility?: string[];
  vars?: Record<string, string>;
  routes?: string[];
}
```

#### Usage

```astro
---
import { WranglerConfig } from "~/components";
---

<WranglerConfig 
  projectName="my-worker"
  compatibility={["nodejs_compat"]}
  vars={{ API_KEY: "your-api-key" }}
  routes={["example.com/*"]}
/>
```

---

### CompatibilityFlags

**File:** `src/components/CompatibilityFlags.astro`

Displays Workers compatibility flags with descriptions.

#### Props

```typescript
interface CompatibilityFlagsProps {
  flags?: string[];     // Specific flags to show
  showAll?: boolean;    // Show all available flags
  category?: string;    // Filter by category
}
```

#### Usage

```astro
---
import { CompatibilityFlags } from "~/components";
---

<CompatibilityFlags flags={["nodejs_compat", "streams_enable_constructors"]} />
<CompatibilityFlags category="nodejs" />
```

---

### PagesBuildEnvironment

**File:** `src/components/PagesBuildEnvironment.astro`

Shows build environment information for Cloudflare Pages.

#### Props

```typescript
interface PagesBuildEnvironmentProps {
  framework?: string;   // Framework name
  version?: string;     // Framework version
  showCommands?: boolean; // Show build commands
}
```

#### Usage

```astro
---
import { PagesBuildEnvironment } from "~/components";
---

<PagesBuildEnvironment 
  framework="react" 
  version="18.x"
  showCommands={true}
/>
```

---

## Interactive Components

### SubtractIPCalculator

**File:** `src/components/SubtractIPCalculator.tsx`

React component for calculating IP address ranges and subnets.

#### Props

```typescript
interface SubtractIPCalculatorProps {
  defaultCIDR?: string; // Default CIDR block
  showBinary?: boolean; // Show binary representation
}
```

#### Usage

```astro
---
import { SubtractIPCalculator } from "~/components";
---

<SubtractIPCalculator 
  defaultCIDR="192.168.1.0/24" 
  showBinary={true}
/>
```

---

### ModelCatalog

**File:** `src/components/ModelCatalog.tsx`

Interactive catalog of AI models with filtering and search.

#### Props

```typescript
interface ModelCatalogProps {
  category?: string;    // Filter by model category
  provider?: string;    // Filter by provider
  searchable?: boolean; // Enable search
}
```

#### Usage

```astro
---
import { ModelCatalog } from "~/components";
---

<ModelCatalog category="text-generation" searchable={true} />
```

---

### FieldCatalog

**File:** `src/components/FieldCatalog.tsx`

Displays and filters API field documentation.

#### Props

```typescript
interface FieldCatalogProps {
  endpoint: string;     // API endpoint
  method?: string;      // HTTP method
  section?: "request" | "response" | "both";
}
```

#### Usage

```astro
---
import { FieldCatalog } from "~/components";
---

<FieldCatalog 
  endpoint="/zones"
  method="POST"
  section="request"
/>
```

---

### ProductCatalog

**File:** `src/components/ProductCatalog.tsx`

Interactive catalog of Cloudflare products with filtering.

#### Props

```typescript
interface ProductCatalogProps {
  category?: string;    // Filter by category
  plan?: string;        // Filter by plan availability
  featured?: boolean;   // Show featured products
}
```

#### Usage

```astro
---
import { ProductCatalog } from "~/components";
---

<ProductCatalog category="security" plan="free" />
```

---

## Search Components

### LearningPathCatalog

**File:** `src/components/LearningPathCatalog.tsx`

Displays available learning paths with progress tracking.

#### Props

```typescript
interface LearningPathCatalogProps {
  category?: string;    // Filter by category
  difficulty?: "beginner" | "intermediate" | "advanced";
  showProgress?: boolean; // Show completion progress
}
```

#### Usage

```astro
---
import { LearningPathCatalog } from "~/components";
---

<LearningPathCatalog 
  category="workers"
  difficulty="beginner"
  showProgress={true}
/>
```

---

### HeaderDropdowns

**File:** `src/components/HeaderDropdowns.tsx`

Provides header navigation dropdowns with search functionality.

#### Props

```typescript
interface HeaderDropdownsProps {
  searchEnabled?: boolean;
  quickLinks?: Array<{
    title: string;
    href: string;
    description?: string;
  }>;
}
```

#### Usage

```astro
---
import { HeaderDropdowns } from "~/components";
---

<HeaderDropdowns 
  searchEnabled={true}
  quickLinks={[
    { title: "Workers", href: "/workers", description: "Serverless compute" },
    { title: "Pages", href: "/pages", description: "Static site hosting" }
  ]}
/>
```

---

## Utility Components

### Flex

**File:** `src/components/Flex.astro`

Provides flexible layout container with CSS flexbox.

#### Props

```typescript
interface FlexProps {
  direction?: "row" | "column" | "row-reverse" | "column-reverse";
  justify?: "start" | "end" | "center" | "between" | "around" | "evenly";
  align?: "start" | "end" | "center" | "baseline" | "stretch";
  wrap?: boolean;
  gap?: string;
  children: any;
}
```

#### Usage

```astro
---
import { Flex } from "~/components";
---

<Flex direction="row" justify="between" align="center" gap="1rem">
  <div>Item 1</div>
  <div>Item 2</div>
  <div>Item 3</div>
</Flex>
```

---

### Width

**File:** `src/components/Width.astro`

Controls content width with responsive breakpoints.

#### Props

```typescript
interface WidthProps {
  size?: "sm" | "md" | "lg" | "xl" | "full";
  children: any;
}
```

#### Usage

```astro
---
import { Width } from "~/components";
---

<Width size="lg">
  <p>This content has a large max-width</p>
</Width>
```

---

### Example

**File:** `src/components/Example.astro`

Wraps content in an example container with styling.

#### Props

```typescript
interface ExampleProps {
  title?: string;       // Example title
  description?: string; // Example description
  children: any;
}
```

#### Usage

```astro
---
import { Example } from "~/components";
---

<Example title="Basic Usage" description="Simple example">
  <p>Example content here</p>
</Example>
```

---

### Type

**File:** `src/components/Type.astro`

Displays type information with syntax highlighting.

#### Props

```typescript
interface TypeProps {
  name: string;         // Type name
  definition?: string;  // Type definition
  lang?: string;        // Language for highlighting
}
```

#### Usage

```astro
---
import { Type } from "~/components";
---

<Type 
  name="APIResponse" 
  definition="interface APIResponse<T> { data: T; success: boolean; }"
  lang="typescript"
/>
```

---

## Best Practices

### Component Usage Guidelines

1. **Import Strategy**: Import only the components you need to optimize bundle size
2. **Props Validation**: All components include TypeScript props validation
3. **Accessibility**: Components follow WCAG guidelines and include proper ARIA attributes
4. **Performance**: Components are optimized for SSR with minimal client-side JavaScript
5. **Responsive Design**: All components work across different screen sizes

### Styling

Components use Tailwind CSS for styling with design system tokens:

```astro
<!-- Use design system classes -->
<div class="bg-gray-50 dark:bg-gray-900 p-4 rounded-lg">
  <!-- Component content -->
</div>
```

### Error Handling

Components include comprehensive error handling:

```astro
---
// Component will throw descriptive errors
if (!requiredProp) {
  throw new Error(`[ComponentName] requiredProp is required`);
}
---
```

### Analytics Integration

Interactive components automatically track usage:

```typescript
// Components use the Zaraz utility for tracking
import { track } from "~/util/zaraz";

track("component_interaction", {
  component: "ComponentName",
  action: "click"
});
```