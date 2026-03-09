
# Multi-Language Documentation Portal – Next.js

This project is a **multi-language documentation portal built using Next.js**.
The goal of this project is to demonstrate how modern documentation platforms can be built with **fast static rendering, versioned documentation, internationalization, and interactive UI features**.

The application uses **Next.js App Router**, **Markdown-based documentation**, and **Incremental Static Regeneration (ISR)** to deliver fast and up-to-date documentation pages.

The portal also integrates useful features such as **language switching, documentation versioning, search, table of contents navigation, code block copy functionality, and an API reference page rendered with Swagger UI**.

To ensure consistent setup and deployment, the entire application is **containerized using Docker and Docker Compose**.

---

# Project Objectives

The main objectives of this project are:

* Build a **versioned documentation platform**
* Support **multiple languages**
* Implement **Incremental Static Regeneration (ISR)**
* Provide **interactive documentation features**
* Integrate **API documentation using Swagger UI**
* Containerize the application using **Docker**

This architecture reflects how real documentation portals are built for developer products.

---

# Technologies Used

**Framework**

* Next.js (App Router)

**Language**

* TypeScript

**Styling**

* Tailwind CSS

**Documentation Format**

* Markdown

**API Documentation**

* swagger-ui-react

**Testing**

* Jest

**Containerization**

* Docker
* Docker Compose

---

# Project Structure

```
Next.js-Multi-Language-Documentation-Site-main
│
├── _docs/                       # Markdown documentation content
│   ├── v1/
│   │   ├── de/
│   │   ├── en/
│   │   ├── es/
│   │   └── fr/
│   │
│   ├── v2/
│   │   ├── de/
│   │   ├── en/
│   │   ├── es/
│   │   └── fr/
│   │
│   └── v3/
│       ├── de/
│       ├── en/
│       ├── es/
│       └── fr/
│
├── public/
│   ├── locales/                 # Translation files
│   │   ├── de/common.json
│   │   ├── en/common.json
│   │   ├── es/common.json
│   │   └── fr/common.json
│   │
│   ├── openapi.json             # OpenAPI specification
│   └── assets
│
├── src/
│   ├── app/
│   │   ├── [lang]/
│   │   │   ├── docs/
│   │   │   │   └── [version]/
│   │   │   │       ├── layout.tsx
│   │   │   │       └── [slug]/
│   │   │   │           └── page.tsx
│   │   │   │
│   │   │   ├── layout.tsx
│   │   │   └── page.tsx
│   │   │
│   │   ├── api/
│   │   │   └── search/
│   │   │       └── route.ts
│   │   │
│   │   ├── api-reference/
│   │   │   └── page.tsx
│   │   │
│   │   ├── globals.css
│   │   ├── layout.tsx
│   │   └── page.tsx
│   │
│   ├── components/
│   │   ├── CodeBlock.tsx
│   │   ├── FeedbackWidget.tsx
│   │   ├── Header.tsx
│   │   ├── LanguageSwitcher.tsx
│   │   ├── Search.tsx
│   │   ├── Sidebar.tsx
│   │   ├── SidebarNav.tsx
│   │   ├── TableOfContents.tsx
│   │   ├── ThemeProvider.tsx
│   │   ├── ThemeToggle.tsx
│   │   └── VersionSelector.tsx
│   │
│   ├── lib/
│   │   └── docs.ts
│   │
│   ├── __tests__/
│   │   └── ui.test.tsx
│   │
│   ├── types/
│   │   └── swagger-ui-react.d.ts
│   │
│   └── get-dictionary.ts
│
├── Dockerfile
├── docker-compose.yml
├── .env.example
├── middleware.ts
├── next.config.ts
├── jest.config.js
└── package.json
```

---

# Documentation Content

All documentation content is stored inside the **`_docs` directory**.

The structure is organized by **version and language**.

Example:

```
_docs/v1/en/introduction.md
_docs/v1/es/introduction.md
_docs/v2/fr/configuration.md
```

This structure allows the application to serve documentation pages based on:

* selected **language**
* selected **version**

---

# Incremental Static Regeneration (ISR)

Documentation pages are generated using **Incremental Static Regeneration**.

Routes follow this structure:

```
/{lang}/docs/{version}/{slug}
```

Examples:

```
/en/docs/v1/introduction
/es/docs/v2/getting-started
/fr/docs/v3/configuration
```

Pages are pre-rendered at build time and revalidated every **60 seconds**.

This provides:

* fast static page performance
* automatic content refresh without rebuilding the entire site

---

# Internationalization (i18n)

The documentation portal supports **four languages**:

* English (en)
* Spanish (es)
* French (fr)
* German (de)

Translations for UI elements are stored in:

```
public/locales/
```

Each language has its own translation file:

```
en/common.json
es/common.json
fr/common.json
de/common.json
```

Locale-based routing allows users to access documentation in their preferred language.

Example:

```
/en/docs/v1/introduction
/es/docs/v1/introduction
```

---

# Language Switcher

A **language switcher component** is available in the header.

Component location:

```
src/components/LanguageSwitcher.tsx
```

The switcher updates the URL to the selected locale while keeping the same documentation page.

---

# Sidebar Navigation

The documentation layout includes a sidebar that displays navigation links for documentation pages.

Components:

```
src/components/Sidebar.tsx
src/components/SidebarNav.tsx
```

The sidebar allows users to navigate between documentation pages for the current version.

---

# Version Selector

Documentation is available in three versions:

* v1
* v2
* v3

The version selector allows switching between versions while staying on the same page.

Component:

```
src/components/VersionSelector.tsx
```

Example navigation:

```
/en/docs/v1/introduction
/en/docs/v2/introduction
```

---

# Full-Text Search

The project includes a **client-side search feature** for documentation.

Component:

```
src/components/Search.tsx
```

Search requests are handled through the API route:

```
src/app/api/search/route.ts
```

Users can search documentation content and view matching results.

---

# Table of Contents

Each documentation page automatically generates a **table of contents** based on headings in the Markdown content.

Component:

```
src/components/TableOfContents.tsx
```

The table of contents allows users to quickly navigate between sections of the page.

---

# Code Blocks with Copy Function

Documentation pages support code snippets with a **copy-to-clipboard button**.

Component:

```
src/components/CodeBlock.tsx
```

Users can copy code examples directly from documentation pages.

---

# Feedback Widget

Each documentation page contains a simple **feedback widget**.

Component:

```
src/components/FeedbackWidget.tsx
```

Users can submit feedback through a text input, and a success message is shown after submission.

No backend service is required.

---

# Theme Switching

The application supports **light and dark themes**.

Components:

```
src/components/ThemeProvider.tsx
src/components/ThemeToggle.tsx
```

User theme preference is saved locally and applied to the application.

---

# API Reference Page

The project includes an API reference page rendered using **Swagger UI**.

Route:

```
/api-reference
```

Component:

```
src/app/api-reference/page.tsx
```

The API documentation is generated from the OpenAPI specification located at:

```
public/openapi.json
```

Swagger UI provides an interactive interface for viewing API endpoints.

---

# Docker Setup

The project is fully containerized using Docker.

---

## Dockerfile

The Dockerfile builds and runs the Next.js application inside a container.

The process includes:

1. Installing dependencies
2. Building the Next.js project
3. Starting the application server

---

## Docker Compose

The application can be started using Docker Compose.

The `docker-compose.yml` file defines a service named:

```
app
```

Features:

* builds from the Dockerfile
* exposes port **3000**
* includes a **health check** that verifies the application is running

---

# Environment Variables

Environment variables required for the application are documented in:

```
.env.example
```

Example:

```
NODE_ENV=development
NEXT_PUBLIC_SITE_URL=http://localhost:3000
```

The `.env.example` file acts as a template for creating a local `.env` file.

---

# Running the Project

### Clone the repository

```
git clone <repository-url>
cd Next.js-Multi-Language-Documentation-Site-main
```

---

### Create environment variables

```
cp .env.example .env
```

---

### Run the application using Docker

```
docker-compose up --build
```

---

### Access the application

Open the browser and visit:

```
http://localhost:3000
```

---

# Testing

The project includes Jest-based tests.

Test files are located in:

```
src/__tests__/
```

These tests verify core UI behavior.

---

# Conclusion

This project demonstrates how a modern documentation portal can be built using Next.js. By combining Incremental Static Regeneration, internationalization, Markdown-based documentation, and Docker containerization, the application provides a scalable solution for documentation websites and developer portals.

The architecture enables fast content delivery while maintaining flexibility for future expansion.
