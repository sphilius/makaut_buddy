# CLAUDE.md - AI Assistant Guide for Makaut Buddy

This document provides comprehensive guidance for AI coding assistants working with the Makaut Buddy codebase. It covers architecture, conventions, workflows, and best practices specific to this project.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Technology Stack](#technology-stack)
3. [Architecture & Design Patterns](#architecture--design-patterns)
4. [Codebase Structure](#codebase-structure)
5. [Key Conventions](#key-conventions)
6. [Development Workflows](#development-workflows)
7. [Common Tasks](#common-tasks)
8. [Testing Guidelines](#testing-guidelines)
9. [Deployment Process](#deployment-process)
10. [Troubleshooting](#troubleshooting)
11. [Known Issues & Technical Debt](#known-issues--technical-debt)

---

## Project Overview

**Name:** Makaut Buddy
**Purpose:** Educational platform for MAKAUT university students providing study materials (videos, notes, PYQ)
**Repository:** https://github.com/Arindam200/makaut_buddy
**Live URL:** https://makaut-buddy.vercel.app

### Core Functionality

1. **Resource Management**: CRUD operations for study materials
2. **User Authentication**: Clerk-based auth with role-based access
3. **Resource Discovery**: Search, filter, and browse study materials
4. **Admin Controls**: Upload and manage resources (admin-only)

---

## Technology Stack

### Frontend
- **Next.js 14.2.3** (App Router) - React framework
- **React 18.2.0** - UI library
- **TailwindCSS 3.4.3** - Utility-first CSS
- **NextUI 2.1.13** - Component library
- **Material-UI 5.15.18** - Additional components
- **Framer Motion 10.17.12** - Animations

### Backend
- **Next.js API Routes** - Serverless functions
- **MongoDB** - Database
- **Mongoose 8.7.1** - ODM (Object Data Modeling)

### Authentication & Storage
- **Clerk 5.0.1** - Authentication/Authorization
- **Cloudinary** - Image/file hosting

### DevOps
- **Vercel** - Hosting & deployment
- **ESLint** - Code linting
- **Prettier** - Code formatting

---

## Architecture & Design Patterns

### Next.js App Router Structure

This project uses the Next.js 14 App Router (not Pages Router). Key differences:

- **File-based routing** using folders in `src/app/`
- **Server Components** by default (use `"use client"` for client components)
- **Route groups** using `(groupName)` folders (don't affect URL)
- **Layouts** for shared UI across routes
- **API routes** in `src/app/api/` folders

### Key Design Patterns

1. **Context API for State Management**
   - `ThemeContext.jsx`: Dark theme (forced)
   - `NotesDataContext.jsx`: Study resources state
   - `UsersessionContext.jsx`: User authentication state

2. **Component Composition**
   - Reusable components in `src/app/components/`
   - Low-level UI primitives in `src/app/ui/`
   - Page-specific components co-located with routes

3. **Middleware Pattern**
   - Clerk middleware for route protection (`src/middleware.js`)
   - Rate limiting middleware for API routes (`src/app/api/_middleware/rateLimit.js`)

4. **Repository Pattern**
   - Database models in `src/app/models/`
   - Connection management in `src/app/lib/`

---

## Codebase Structure

```
makaut_buddy/
├── src/
│   ├── app/                                # Next.js App Router root
│   │   │
│   │   ├── (auth)/                         # Route group for authentication
│   │   │   ├── login/[[...login]]/         # Clerk login (catch-all route)
│   │   │   └── join/[[...join]]/           # Clerk signup (catch-all route)
│   │   │
│   │   ├── (onboarding)/                   # Route group for onboarding
│   │   │   └── welcome/                    # Welcome page after signup
│   │   │
│   │   ├── dashboard/                      # Protected dashboard route
│   │   │   ├── page.jsx                    # Main dashboard page
│   │   │   ├── options.jsx                 # Filter/option components
│   │   │   └── searchbar.jsx               # Search functionality
│   │   │
│   │   ├── user-profile/[[...user-profile]]/ # Clerk user profile page
│   │   │
│   │   ├── api/                            # API routes
│   │   │   ├── _middleware/                # Shared middleware
│   │   │   │   └── rateLimit.js            # Rate limiting (10 req/60s)
│   │   │   │
│   │   │   └── v1/                         # API version 1
│   │   │       ├── createResource/         # POST /api/v1/createResource
│   │   │       │   └── route.js            # Create resource handler
│   │   │       │
│   │   │       ├── getResource/            # GET /api/v1/getResource?sub=subject
│   │   │       │   └── route.js            # Fetch resources by subject
│   │   │       │
│   │   │       ├── updateResource/[id]/    # PUT /api/v1/updateResource/:id
│   │   │       │   └── route.js            # Update resource handler
│   │   │       │
│   │   │       ├── deleteResource/[id]/    # DELETE /api/v1/deleteResource/:id
│   │   │       │   └── route.js            # Delete resource handler
│   │   │       │
│   │   │       └── getAuth/                # GET /api/v1/getAuth
│   │   │           └── route.js            # Get user auth info
│   │   │
│   │   ├── components/                     # Reusable components
│   │   │   ├── Navbar/                     # Navigation bar
│   │   │   │   ├── Navbar.jsx              # Main navbar component
│   │   │   │   └── ThemeToggleButton.jsx   # Theme toggle (unused)
│   │   │   │
│   │   │   ├── Footer/                     # Footer component
│   │   │   ├── Hero/                       # Hero section
│   │   │   │   ├── Hero.jsx                # Hero component
│   │   │   │   └── Globe.jsx               # 3D globe visualization
│   │   │   │
│   │   │   ├── Stat/                       # Statistics display
│   │   │   ├── Features/                   # Features section
│   │   │   ├── FAQ/                        # FAQ section
│   │   │   ├── Button/                     # Custom button
│   │   │   ├── Tabs/                       # Tab navigation
│   │   │   │   └── Data.jsx                # Hardcoded tab data
│   │   │   │
│   │   │   ├── Dropdown/                   # Dropdown selector
│   │   │   ├── UploadComponent/            # Cloudinary upload widget
│   │   │   └── SearchBarComponent/         # Search component
│   │   │
│   │   ├── ui/                             # Low-level UI components
│   │   │   ├── card.jsx                    # Resource card
│   │   │   ├── tabs.jsx                    # Tab component
│   │   │   ├── Spotlight.jsx               # Spotlight animation
│   │   │   ├── title.jsx                   # Title component
│   │   │   ├── infinite-moving-cards.jsx   # Infinite scroll cards
│   │   │   └── searchicon.jsx              # Search icon
│   │   │
│   │   ├── Context/                        # React Context providers
│   │   │   ├── ThemeContext.jsx            # Theme state (dark mode)
│   │   │   ├── NotesDataContext.jsx        # Resources state
│   │   │   ├── UsersessionContext.jsx      # User session state
│   │   │   ├── DataContext.jsx             # ⚠️ UNUSED - candidate for removal
│   │   │   └── DataState.jsx               # ⚠️ UNUSED - candidate for removal
│   │   │
│   │   ├── models/                         # MongoDB/Mongoose models
│   │   │   └── Resource.js                 # Resource schema
│   │   │
│   │   ├── lib/                            # Utility libraries
│   │   │   └── mongoose.js                 # MongoDB connection pool
│   │   │
│   │   ├── utils/                          # Helper functions
│   │   │   ├── subjectStreamData.js        # Subject/semester data
│   │   │   ├── counter.jsx                 # Counter utility
│   │   │   └── cn.js                       # Classname utility (clsx + tailwind-merge)
│   │   │
│   │   ├── layout.jsx                      # Root layout (providers, fonts)
│   │   ├── page.jsx                        # Home page
│   │   ├── providers.jsx                   # NextUI provider wrapper
│   │   └── globals.css                     # Global styles, CSS variables
│   │
│   └── middleware.js                       # Clerk auth middleware (root level)
│
├── public/                                  # Static files
│   ├── Readme.png                          # README banner image
│   ├── empty-box.png                       # Empty state illustration
│   └── logo_shade_180.svg                  # Logo file
│
├── docs/                                    # Documentation
│   ├── issue_template.md                   # GitHub issue template
│   └── pull_request_template.md            # GitHub PR template
│
├── .github/
│   └── ISSUE_TEMPLATE/                     # GitHub issue templates
│
├── Configuration Files
├── next.config.js                          # Next.js configuration
├── tailwind.config.js                      # Tailwind CSS config (custom utilities)
├── postcss.config.js                       # PostCSS configuration
├── jsconfig.json                           # Path aliases (@/...)
├── tsconfig.json                           # TypeScript config
├── .eslintrc.json                          # ESLint rules
├── .env.example                            # Environment variables template
├── package.json                            # Dependencies & scripts
├── package-lock.json                       # Locked dependencies
├── .gitignore                              # Git ignore rules
│
├── Documentation
├── README.md                               # Project overview & setup
├── CONTRIBUTING.md                         # Contribution guidelines
├── CODE_OF_CONDUCT.md                      # Community code of conduct
├── SECURITY.md                             # Security policy
├── UPDATES.md                              # Project status report
└── CLAUDE.md                               # This file (AI assistant guide)
```

---

## Key Conventions

### Naming Conventions

1. **Files & Folders**
   - Components: PascalCase folders with PascalCase files (`Hero/Hero.jsx`)
   - Pages: lowercase `page.jsx` (Next.js convention)
   - API routes: lowercase `route.js` (Next.js convention)
   - Utilities: camelCase files (`subjectStreamData.js`)

2. **React Components**
   - Function components (no class components)
   - Default exports for pages and main components
   - Named exports for utilities

3. **Variables**
   - camelCase for variables and functions
   - PascalCase for components
   - UPPER_SNAKE_CASE for constants
   - Descriptive names (avoid abbreviations)

### Code Style

1. **Import Order**
   ```javascript
   // 1. React/Next.js
   import { useState } from 'react';
   import Link from 'next/link';

   // 2. Third-party libraries
   import axios from 'axios';
   import { UserButton } from '@clerk/nextjs';

   // 3. Internal components
   import Navbar from '../components/Navbar/Navbar';

   // 4. Contexts
   import { NotesDataContext } from '../Context/NotesDataContext';

   // 5. Utilities
   import { cn } from '../utils/cn';

   // 6. Styles (if any)
   import './styles.css';
   ```

2. **Component Structure**
   ```javascript
   "use client"; // If client component

   import statements...

   export default function ComponentName() {
     // 1. Context/hooks
     const { state } = useContext(SomeContext);
     const [localState, setLocalState] = useState(initial);

     // 2. Derived state/variables
     const derivedValue = computeSomething(state);

     // 3. Effects
     useEffect(() => {
       // effect logic
     }, [dependencies]);

     // 4. Event handlers
     const handleClick = () => {
       // handler logic
     };

     // 5. Render helpers (if complex)
     const renderSection = () => {
       return <div>...</div>;
     };

     // 6. Main render
     return (
       <div>
         {/* JSX */}
       </div>
     );
   }
   ```

3. **Styling**
   - Use TailwindCSS utility classes
   - Use `cn()` utility to merge classes conditionally
   - Avoid inline styles unless dynamic
   - Use NextUI components when appropriate

### Database Conventions

1. **Mongoose Models**
   - File name matches model name: `Resource.js`
   - Schema suffix: `ResourceSchema`
   - Enable timestamps: `{ timestamps: true }`
   - Export: `mongoose.models.Resource || mongoose.model('Resource', ResourceSchema)`

2. **Field Names**
   - Lowercase, descriptive
   - Use full words (not abbreviations)
   - Exception: `sem` (semester), `pyq` (previous year questions) - domain-specific

### API Conventions

1. **API Routes**
   - Location: `src/app/api/v1/<endpoint>/route.js`
   - Exports: Named exports matching HTTP methods (`GET`, `POST`, `PUT`, `DELETE`)
   - Middleware: Wrap handlers with middleware functions

2. **Response Format**
   ```javascript
   // Success
   return NextResponse.json({ data: result }, { status: 200 });

   // Error
   return NextResponse.json({ error: 'Error message' }, { status: 400 });
   ```

3. **Error Handling**
   ```javascript
   try {
     // operation
     return NextResponse.json({ data }, { status: 200 });
   } catch (error) {
     console.error('Operation failed:', error);
     return NextResponse.json({ error: error.message }, { status: 500 });
   }
   ```

---

## Development Workflows

### Local Development Setup

1. **Clone Repository**
   ```bash
   git clone https://github.com/Arindam200/makaut_buddy.git
   cd makaut_buddy
   ```

2. **Install Dependencies**
   ```bash
   npm install
   ```

3. **Environment Setup**
   - Copy `.env.example` to `.env`
   - Fill in required environment variables:
     ```
     NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
     CLERK_SECRET_KEY=sk_test_...
     NEXT_PUBLIC_API_URL=http://localhost:3000
     NEXT_PUBLIC_CLOUD_NAME=your_cloud_name
     NEXT_PUBLIC_CLOUD_PRESET=your_preset
     MONGODB_URI=mongodb+srv://...
     ```

4. **Run Development Server**
   ```bash
   npm run dev
   # Runs on http://localhost:3000
   ```

5. **Code Quality**
   ```bash
   npm run lint        # Check linting
   npm run format      # Format code with Prettier
   ```

### Git Workflow

1. **Create Feature Branch**
   ```bash
   git checkout -b feature/your-feature-name
   # or
   git checkout -b fix/bug-description
   ```

2. **Make Changes**
   - Write clean, documented code
   - Follow existing conventions
   - Test locally

3. **Commit**
   ```bash
   git add .
   git commit -m "feat: add feature description"
   # or
   git commit -m "fix: resolve bug description"
   ```

   **Commit Message Format:**
   - `feat:` new feature
   - `fix:` bug fix
   - `docs:` documentation changes
   - `style:` formatting, missing semicolons, etc.
   - `refactor:` code refactoring
   - `test:` adding tests
   - `chore:` maintenance tasks

4. **Push & Create PR**
   ```bash
   git push origin feature/your-feature-name
   ```
   - Go to GitHub and create Pull Request
   - Use PR template in `docs/pull_request_template.md`
   - Request review from maintainers

### Adding a New API Endpoint

1. **Create Route File**
   ```bash
   mkdir -p src/app/api/v1/newEndpoint
   touch src/app/api/v1/newEndpoint/route.js
   ```

2. **Implement Handler**
   ```javascript
   import { NextResponse } from 'next/server';
   import dbConnect from '../../../lib/mongoose.js';
   import { rateLimitMiddleware } from '../../_middleware/rateLimit.js';

   async function HANDLER(request) {
     await dbConnect();

     try {
       // Your logic here
       return NextResponse.json({ data: result }, { status: 200 });
     } catch (error) {
       return NextResponse.json({ error: error.message }, { status: 500 });
     }
   }

   export const GET = rateLimitMiddleware(HANDLER);
   ```

3. **Test Endpoint**
   - Use Postman or curl
   - Verify rate limiting works
   - Check error handling

### Adding a New Page

1. **Create Route Folder**
   ```bash
   mkdir -p src/app/newpage
   ```

2. **Create Page File**
   ```javascript
   // src/app/newpage/page.jsx
   export default function NewPage() {
     return (
       <div>
         <h1>New Page</h1>
       </div>
     );
   }
   ```

3. **Add Metadata (Optional)**
   ```javascript
   export const metadata = {
     title: 'Page Title',
     description: 'Page description',
   };
   ```

4. **Protect Route (If Needed)**
   - Update `src/middleware.js` matcher
   - Add route to `isProtectedRoute` matcher

### Adding a New Component

1. **Create Component Folder**
   ```bash
   mkdir -p src/app/components/NewComponent
   ```

2. **Create Component File**
   ```javascript
   // src/app/components/NewComponent/NewComponent.jsx
   "use client"; // if client component

   export default function NewComponent({ prop1, prop2 }) {
     return (
       <div className="...">
         {/* Component JSX */}
       </div>
     );
   }
   ```

3. **Import and Use**
   ```javascript
   import NewComponent from '../components/NewComponent/NewComponent';

   <NewComponent prop1="value" prop2={value} />
   ```

---

## Common Tasks

### Adding a New Subject

**Location:** `src/app/utils/subjectStreamData.js`

```javascript
export const subject = [
  // Existing subjects...
  {
    label: "New Subject Name",
    value: "New Subject Name",
    sem: 1, // or 2, 3, etc.
  },
];
```

**Important:** The `value` field must match exactly what's stored in the database for filtering to work.

### Adding a New Semester Stream

**Location:** `src/app/utils/subjectStreamData.js`

```javascript
export const stream = [
  // Existing streams...
  {
    label: "B.Tech CSE 3rd Semester",
    value: "B.Tech CSE 3rd Semester",
    sem: 3,
  },
];
```

### Modifying the Resource Schema

**Location:** `src/app/models/Resource.js`

```javascript
const ResourceSchema = new mongoose.Schema({
  // Existing fields...
  newField: {
    type: String,
    required: true, // if required
    default: 'default value', // if default
  },
}, { timestamps: true });
```

**Note:** Changes to schema may require data migration.

### Updating Rate Limit Settings

**Location:** `src/app/api/_middleware/rateLimit.js`

```javascript
const rateLimit = 10;              // Number of requests
const rateLimitPeriod = 60 * 1000; // Time window in ms (60 seconds)
```

**⚠️ Warning:** Current implementation uses in-memory storage. Not suitable for production serverless. See [Known Issues](#known-issues--technical-debt).

### Adding a New Context

1. **Create Context File**
   ```javascript
   // src/app/Context/NewContext.jsx
   "use client";

   import { createContext, useState } from 'react';

   export const NewContext = createContext();

   export function NewProvider({ children }) {
     const [state, setState] = useState(initialValue);

     return (
       <NewContext.Provider value={{ state, setState }}>
         {children}
       </NewContext.Provider>
     );
   }
   ```

2. **Add to Root Layout**
   ```javascript
   // src/app/layout.jsx
   import { NewProvider } from './Context/NewContext';

   <NewProvider>
     {children}
   </NewProvider>
   ```

3. **Use in Components**
   ```javascript
   import { useContext } from 'react';
   import { NewContext } from '../Context/NewContext';

   const { state, setState } = useContext(NewContext);
   ```

---

## Testing Guidelines

**⚠️ Current Status:** No testing infrastructure exists yet.

### Recommended Testing Setup

1. **Unit Tests**: Jest + React Testing Library
2. **Integration Tests**: Jest
3. **E2E Tests**: Playwright or Cypress
4. **API Tests**: Supertest or Playwright

### Future Test Structure

```
src/
├── app/
│   └── components/
│       └── Button/
│           ├── Button.jsx
│           └── Button.test.jsx       # Component test
└── __tests__/
    ├── api/
    │   └── getResource.test.js       # API test
    └── integration/
        └── dashboard.test.js          # Integration test
```

### Writing Tests (When Implemented)

```javascript
// Example component test
import { render, screen } from '@testing-library/react';
import Button from './Button';

describe('Button Component', () => {
  it('renders with correct text', () => {
    render(<Button>Click me</Button>);
    expect(screen.getByText('Click me')).toBeInTheDocument();
  });
});
```

---

## Deployment Process

### Vercel Deployment (Production)

**Automatic Deployment:**
- Push to `main` branch → Auto-deploys to production
- Push to feature branch → Creates preview deployment

**Manual Deployment:**
```bash
# Using Vercel CLI
npm install -g vercel
vercel                    # Preview
vercel --prod             # Production
```

### Environment Variables

**Set in Vercel Dashboard:**
1. Go to Project Settings → Environment Variables
2. Add all variables from `.env.example`
3. Set for Production, Preview, or Development environments

**Required Variables:**
- `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`
- `CLERK_SECRET_KEY`
- `NEXT_PUBLIC_API_URL` (use Vercel URL in production)
- `NEXT_PUBLIC_CLOUD_NAME`
- `NEXT_PUBLIC_CLOUD_PRESET`
- `MONGODB_URI`

### Build Process

```bash
npm run build             # Create production build
npm run start             # Start production server locally
```

**Build Output:**
- `.next/` folder contains optimized build
- Server components pre-rendered
- Client components bundled

---

## Troubleshooting

### Common Issues

#### 1. "Module not found" Error

**Problem:** Import path is incorrect

**Solution:**
- Check path alias in `jsconfig.json`
- Use `@/app/...` for src/app paths
- Verify file exists and exports match

#### 2. MongoDB Connection Fails

**Problem:** Database connection error

**Solutions:**
- Verify `MONGODB_URI` in `.env`
- Check MongoDB Atlas IP whitelist (allow 0.0.0.0/0 for development)
- Ensure database user has correct permissions
- Check network connection

#### 3. Clerk Authentication Not Working

**Problem:** Users can't sign in/up

**Solutions:**
- Verify Clerk keys in `.env`
- Check Clerk dashboard for application status
- Ensure middleware is properly configured
- Verify route matchers in `src/middleware.js`

#### 4. Cloudinary Upload Fails

**Problem:** File upload doesn't work

**Solutions:**
- Check Cloudinary cloud name and preset
- Verify unsigned upload is enabled in Cloudinary settings
- Check browser console for errors
- Ensure upload widget script loads

#### 5. Rate Limiting Not Working

**Problem:** Rate limit doesn't trigger

**Known Issue:** In-memory implementation doesn't work across serverless instances.

**Temporary Solution:** Test locally only

**Proper Solution:** Implement Redis-based rate limiting (see UPDATES.md)

#### 6. Dark Mode Not Applied

**Problem:** UI shows light theme

**Check:**
- `ThemeContext` is wrapping app in `layout.jsx`
- `globals.css` has dark mode classes
- Components use dark mode Tailwind classes

### Debugging Tips

1. **Check Browser Console**
   - React errors appear here
   - Network requests visible in Network tab

2. **Check Server Logs**
   ```bash
   npm run dev
   # Watch terminal for server-side errors
   ```

3. **Inspect API Responses**
   - Use browser DevTools Network tab
   - Use Postman for API testing
   - Check response status codes

4. **Database Issues**
   - Use MongoDB Compass to inspect database
   - Check MongoDB Atlas logs
   - Verify data structure matches schema

---

## Known Issues & Technical Debt

### Critical Issues

1. **Rate Limiting Implementation (Priority: HIGH)**
   - **Problem:** Uses in-memory Map, doesn't work in serverless
   - **Location:** `src/app/api/_middleware/rateLimit.js`
   - **Solution:** Implement Redis/Vercel KV
   - **Tracking:** See UPDATES.md

2. **Limited Subject Coverage (Priority: HIGH)**
   - **Problem:** Only 4 subjects, only 1st semester populated
   - **Location:** `src/app/utils/subjectStreamData.js`
   - **Solution:** Add subjects for all semesters
   - **Tracking:** See UPDATES.md

### Medium Priority

3. **Commented Authentication Code**
   - **Location:** `src/app/api/v1/getResource/route.js:13-15`
   - **Action Needed:** Decide to implement or remove

4. **Unused Context Files**
   - **Files:** `DataContext.jsx`, `DataState.jsx`
   - **Action Needed:** Remove or implement

5. **Console Logs in Production**
   - **Locations:** Various files
   - **Action Needed:** Remove or use proper logging library

### Low Priority

6. **No Pagination**
   - **Impact:** Performance issues as resources grow
   - **Solution:** Implement pagination or infinite scroll

7. **No Error Boundaries**
   - **Impact:** Poor UX if errors occur
   - **Solution:** Add React error boundaries

8. **No Tests**
   - **Impact:** Harder to maintain, risk of regressions
   - **Solution:** Set up testing framework

### When Working on This Codebase

**Do:**
- ✅ Follow existing code patterns
- ✅ Use TypeScript types if adding TS files
- ✅ Add comments for complex logic
- ✅ Test locally before pushing
- ✅ Update documentation if needed
- ✅ Use meaningful commit messages

**Don't:**
- ❌ Add more console.log statements
- ❌ Create new unused files
- ❌ Break existing API contracts
- ❌ Commit `.env` files
- ❌ Skip the PR process
- ❌ Ignore ESLint warnings

---

## Quick Reference

### Important Files

| File | Purpose |
|------|---------|
| `src/app/layout.jsx` | Root layout, providers, metadata |
| `src/app/page.jsx` | Home page |
| `src/app/dashboard/page.jsx` | Main dashboard |
| `src/middleware.js` | Clerk auth middleware |
| `src/app/models/Resource.js` | Database schema |
| `src/app/lib/mongoose.js` | DB connection |
| `src/app/utils/subjectStreamData.js` | Subject/semester data |
| `tailwind.config.js` | Tailwind customization |
| `next.config.js` | Next.js configuration |

### Useful Commands

```bash
# Development
npm run dev              # Start dev server
npm run build            # Build production
npm run start            # Start production server
npm run lint             # Run ESLint
npm run format           # Format with Prettier

# Git
git checkout -b feature/name    # New feature branch
git commit -m "type: message"   # Commit with convention

# Deployment
vercel                   # Deploy preview
vercel --prod            # Deploy production
```

### API Endpoints

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/api/v1/getResource?sub=subject` | Fetch resources |
| POST | `/api/v1/createResource` | Create resource (admin) |
| PUT | `/api/v1/updateResource/[id]` | Update resource (admin) |
| DELETE | `/api/v1/deleteResource/[id]` | Delete resource (admin) |
| GET | `/api/v1/getAuth` | Get user auth info |

### Environment Variables

```
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY    # Clerk public key
CLERK_SECRET_KEY                      # Clerk secret
NEXT_PUBLIC_API_URL                   # API base URL
NEXT_PUBLIC_CLOUD_NAME                # Cloudinary name
NEXT_PUBLIC_CLOUD_PRESET              # Cloudinary preset
MONGODB_URI                           # MongoDB connection
```

---

## Additional Resources

- **Next.js Docs:** https://nextjs.org/docs
- **React Docs:** https://react.dev
- **Tailwind CSS:** https://tailwindcss.com/docs
- **Clerk Docs:** https://clerk.com/docs
- **MongoDB Docs:** https://www.mongodb.com/docs
- **Vercel Docs:** https://vercel.com/docs

---

## Contributing to This Guide

This document should be updated when:
- Architecture changes
- New patterns are introduced
- Dependencies are updated
- Workflows change
- Common issues are discovered

To update:
1. Edit `CLAUDE.md`
2. Commit with message: `docs: update CLAUDE.md - description`
3. Create PR for review

---

**Last Updated:** November 17, 2025
**Maintainer:** Makaut Buddy Team
**Version:** 1.0.0
