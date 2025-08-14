# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

LeverCast is a web application for busy entrepreneurs to capture, format, and publish content ideas using LLM-powered templates for social media platforms (initially LinkedIn and Twitter).

## Commands

### Development
```bash
npm run dev       # Start development server on http://localhost:3000
npm run build     # Build production bundle
npm run start     # Start production server
npm run lint      # Run ESLint checks
```

## Architecture

### Tech Stack
- **Framework**: Next.js 15.4.6 with App Router
- **UI Components**: Shadcn UI (initialized with New York style)
- **Styling**: Tailwind CSS v4 with CSS variables
- **Icons**: Lucide React
- **Utilities**: clsx, tailwind-merge for className management

### Planned Integrations (per specifications)
- **Authentication**: Clerk Auth
- **Database**: Supabase with Prisma ORM
- **Payments**: Stripe
- **Notifications**: Sonner toast
- **Social Media**: OAuth for LinkedIn and Twitter

### Project Structure
- `/src/app/` - Next.js App Router pages and layouts
- `/src/components/` - React components (ui components will be in `/src/components/ui/`)
- `/src/lib/` - Utility functions and shared logic
- `/docs/` - Project documentation including specifications

### Key Files
- `components.json` - Shadcn UI configuration
- `docs/levercast-software-specifications.md` - Complete system design and requirements

### Path Aliases
- `@/*` maps to `./src/*`
- `@/components` - Component directory
- `@/lib` - Library utilities
- `@/components/ui` - Shadcn UI components

## Planned Routes (per specifications)
- `/dashboard` - Central hub for all features
- `/edit-post` - Content creation interface
- `/posts` - List/grid view of posts with status indicators
- `/settings` - User and app configuration
- `/templates` - LLM-powered content templates

## Database Schema (planned)
- Users (managed by Clerk)
- Posts (raw content, formatted content, status, timestamps)
- Templates (LLM prompts and metadata)
- Social Integrations (OAuth tokens, platform connections)

## Development Notes
- TypeScript strict mode is enabled
- Using Geist font family
- Shadcn components should be installed as needed using `npx shadcn@latest add [component]`