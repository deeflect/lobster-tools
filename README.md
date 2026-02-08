# 🦞 lobster.tools

> A curated directory of quality tools for OpenClaw AI bots

**Live:** [lobster.tools](https://lobster.tools)

![Homepage](screenshots/homepage.jpg)

---

## Overview

**lobster.tools** is a Product Hunt-style directory specifically for the OpenClaw ecosystem. It showcases hand-picked apps, sites, and utilities that help AI bots do more.

The tagline says it all: *"No slop. Just the good shit."*

### The Problem

The OpenClaw community was growing, but there was no central place to discover quality tools. Discord channels were getting buried, good projects were getting lost in the noise.

### The Solution

A beautifully designed, curated directory where:
- Creators can submit their tools with X/Twitter authentication
- Community members can browse and discover new tools
- Editors can feature the best submissions
- Everything is categorized and searchable

---

## Screenshots

### Browse Page
Filter by category, search by name — find the right tool fast.

![Browse](screenshots/browse.jpg)

### Submit Flow
Sign in with X, fill out the form, upload a screenshot. Simple.

![Submit](screenshots/submit.jpg)

---

## Tech Stack

| Layer | Technology | Why |
|-------|------------|-----|
| **Frontend** | React 19 + TypeScript | Latest React with better performance |
| **Styling** | Tailwind CSS 4 | Utility-first, rapid iteration |
| **Routing** | React Router 7 | Client-side navigation |
| **Backend** | Convex | Real-time database with TypeScript functions |
| **Auth** | Clerk | X/Twitter OAuth, user management |
| **Hosting** | Vercel | Edge deployment, analytics built-in |
| **Analytics** | Vercel Analytics | Privacy-friendly, no cookies |

### Why This Stack?

**Convex over Supabase/Firebase:**
- Type-safe queries that feel like writing TypeScript
- Real-time by default — no subscriptions to manage
- File storage built-in (for tool screenshots)
- Automatic caching and invalidation

**Clerk over Auth0/NextAuth:**
- Beautiful pre-built components
- X/Twitter OAuth in minutes, not hours
- User metadata syncs to my database automatically

**React 19:**
- Concurrent features for smoother UX
- Better Suspense handling
- Form actions (not used yet, but ready)

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                      Vercel Edge                        │
│                    (lobster.tools)                      │
└─────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────┐
│                   React Frontend                        │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │   Browse    │  │   Submit    │  │    Admin    │     │
│  │    Page     │  │    Page     │  │    Panel    │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
└─────────────────────────────────────────────────────────┘
          │                │                │
          ▼                ▼                ▼
┌─────────────────────────────────────────────────────────┐
│                   Convex Backend                        │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │   tools.*   │  │  users.*    │  │ categories.*│     │
│  │  (queries)  │  │  (sync)     │  │  (queries)  │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
│                                                         │
│  ┌─────────────┐  ┌─────────────┐                      │
│  │   Storage   │  │   admin.*   │                      │
│  │ (screenshots)│  │ (mutations) │                      │
│  └─────────────┘  └─────────────┘                      │
└─────────────────────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────────────────────┐
│                      Clerk                              │
│              (X/Twitter OAuth)                          │
└─────────────────────────────────────────────────────────┘
```

---

## Database Schema

```typescript
// tools table
{
  name: string,
  slug: string,           // URL-friendly identifier
  tagline: string,
  description?: string,
  url: string,
  screenshotId: Id<"_storage">,
  iconId?: Id<"_storage">,
  categoryId: string,
  creatorId: Id<"users">,
  status: "pending" | "approved" | "rejected",
  featured: boolean,
  sortOrder?: number,     // For featured ordering
  createdAt: number,
  approvedAt?: number,
}

// users table
{
  clerkId?: string,
  name?: string,
  username?: string,      // Twitter handle
  image?: string,         // Profile picture
  isAdmin?: boolean,
}

// categories table
{
  slug: string,
  name: string,
  emoji: string,
  color: string,
}
```

---

## Key Features

### 1. Real-time Updates
Tools appear instantly when approved. No refresh needed — Convex handles subscriptions automatically.

### 2. Image Optimization
Screenshots are uploaded to Convex Storage and served from their CDN. No need for external image hosting.

### 3. Admin Panel
Protected by Clerk user ID. Only the owner can approve/reject submissions, toggle featured status, and manage tools.

### 4. Category Filtering
Six curated categories:
- 🚀 Hosting
- 🧠 Skills  
- 🔧 Tools
- 💻 Hardware
- 👥 Community
- 📚 Resources

### 5. Editor's Picks
Featured tools have a `sortOrder` field for precise ordering on the homepage.

---

## Design Decisions

### Magazine Cutout Aesthetic
The visual style is inspired by collage/scrapbook design:
- Dashed selection frames around featured items
- Scattered pixel decorations
- Mix of serif and sans-serif typography
- Playful angles and highlights

### Snake Game Easter Egg
The footer contains a playable snake game that activates when you scroll to it. Just a fun touch.

### Modal vs. Navigation
Tool details open in a modal overlay instead of navigating to a new page. Keeps the browsing flow smooth and reduces page loads.

---

## Lessons Learned

1. **Convex is great for small projects** — Zero backend code, just TypeScript functions. The DX is excellent.

2. **Clerk's X OAuth has quirks** — Had to set up custom redirect URLs and deal with "shared credentials" deprecation.

3. **Tailwind 4 is fast** — The new Vite plugin is noticeably faster than v3.

4. **Start with good categories** — Renamed categories twice before landing on ones that actually fit the tools being submitted.

---

## Future Ideas

- [ ] Upvoting system
- [ ] Weekly newsletter of new tools
- [ ] Tool creator verification badges
- [ ] API for programmatic submissions
- [ ] RSS feed

---

## Credits

Built by [@deeflectcom](https://x.com/deeflectcom)

Part of the [OpenClaw](https://openclaw.ai) ecosystem.
