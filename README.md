<p align="center">
  <img src="assets/favicon.png" width="80" alt="lobster.tools logo" />
</p>

<h1 align="center">lobster.tools</h1>

<p align="center">
  curated directory for OpenClaw bot tools<br/>
  <em>no slop. just the good shit.</em>
</p>

<p align="center">
  <a href="https://lobster.tools">live site</a> •
  <a href="https://x.com/deeflectcom">twitter</a>
</p>

---

![og image](assets/og-image.jpg)

## what is this

A Product Hunt-style directory but specifically for OpenClaw ecosystem tools. Creators submit their stuff, I curate it, community discovers new tools.

The OpenClaw Discord was getting messy — good projects buried under memes. Needed a proper showcase.

## how it works

1. Sign in with X (we use your handle for attribution)
2. Fill out the form — name, URL, screenshot
3. I review it, approve the good ones
4. Get featured if it's really solid

![browse page](screenshots/browse.jpg)

## tech

| what | why |
|------|-----|
| **React 19** | latest hotness, concurrent features |
| **Convex** | real-time db that actually makes sense. type-safe queries, file storage built-in |
| **Clerk** | X oauth in like 10 minutes instead of fighting with NextAuth |
| **Tailwind 4** | the vite plugin is stupid fast now |
| **Vercel** | free tier handles everything |

### why convex over supabase?

honestly? DX. writing convex functions feels like writing typescript, not SQL strings. real-time just works — no subscription setup. and file uploads are one function call.

### the schema

```typescript
tools: {
  name, slug, tagline, description,
  url, screenshotId, categoryId,
  creatorId, status, featured, sortOrder
}

users: {
  clerkId, username, image, isAdmin
}

categories: {
  slug, name, emoji, color
}
```

## categories

- 🚀 Hosting
- 🧠 Skills  
- 🔧 Tools
- 💻 Hardware
- 👥 Community
- 📚 Resources

## design notes

went for a magazine cutout / scrapbook vibe:
- dashed selection frames
- scattered pixel decorations  
- mix of serif + sans-serif
- playful angles

there's also a snake game in the footer because why not

![submit page](screenshots/submit.jpg)

## what i learned

- clerk's X oauth setup changed recently — "shared credentials" got deprecated, had to use custom app
- convex is genuinely great for small projects. zero backend code
- renamed categories twice before landing on ones that actually fit

## maybe later

- [ ] upvoting
- [ ] weekly newsletter of new tools
- [ ] RSS feed
- [ ] API for programmatic submissions

---

built by [@deeflectcom](https://x.com/deeflectcom) for the [OpenClaw](https://openclaw.ai) community
