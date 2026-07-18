# Cursor Project Instructions

## Project Overview

- **Name:** cusror-test-project
- **Purpose:** Web development project built with Next.js and TypeScript
- **Status:** New project — Next.js setup pending

## Tech Stack

- **Runtime:** Node.js
- **Framework:** Next.js (App Router)
- **Language:** TypeScript
- **UI Library:** React
- **Styling:** (e.g. Tailwind CSS, CSS Modules)
- **Package Manager:** npm

## Coding Standards

- Write clean, readable, and maintainable code
- Follow existing patterns and conventions in the codebase
- Use meaningful variable and function names
- Keep changes focused — avoid unrelated edits
- Add comments only for non-obvious logic

## Project Structure

```
cusror-test-project/
├── cursor.md          # AI instructions (this file)
├── app/               # Next.js App Router (pages, layouts, API routes)
├── public/            # Static assets
├── components/        # Reusable React components
├── lib/               # Utilities and shared logic
├── types/             # TypeScript type definitions
├── tsconfig.json      # TypeScript configuration
└── package.json       # Dependencies
```

## AI Agent Guidelines

When working on this project:

1. Read surrounding code before making changes
2. Match existing naming, formatting, and architecture
3. Prefer minimal, focused diffs over large refactors
4. Do not add unnecessary dependencies or abstractions
5. Run or suggest relevant tests after changes
6. Do not commit unless explicitly asked

## Commands

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Run tests
npm test
```

## Notes

Update this file as the project grows — add stack versions, folder layout, API patterns, and team conventions here so Cursor AI stays aligned with your project.
