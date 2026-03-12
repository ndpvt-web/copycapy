<p align="center">
  <img src="assets/copycapy-hero.png" alt="CopyCapy - Detective Capybara investigating a website" width="600" />
</p>

<h1 align="center">CopyCapy</h1>
<h3 align="center"><em>The Chill Capybara of Website Cloning</em></h3>

<p align="center">
  <strong>Give me a URL. I'll give you back a production-grade, template-ready codebase.</strong><br/>
  Like a capybara sitting calmly among crocodiles, CopyCapy approaches website cloning with methodical calm.<br/>
  No panic. No shortcuts. Just vibes and clean code.
</p>

<p align="center">
  <a href="#installation">Install</a> |
  <a href="#how-it-works">How It Works</a> |
  <a href="#the-5-phases">The 5 Phases</a> |
  <a href="#battle-scars">Battle Scars</a> |
  <a href="#faq-frequently-asked-capybaras">FAQ</a>
</p>

---

## What Is This?

CopyCapy is a **Claude Code skill** that turns any website URL into a production-grade, template-ready Next.js codebase. It doesn't just copy -- it *reverse-engineers*, *improves*, and makes the result **rebrandable for any business** via a single config file.

Think of it as `git clone` but for the *vibes* of a website.

```
You:    "CopyCapy https://some-amazing-site.com"
Capy:   *puts on detective hat*
        *browses every page*
        *takes 47 screenshots*
        *builds entire site from scratch*
        *hands you a Next.js project*
You:    "...it's better than the original"
Capy:   *nods calmly*
```

### Who Is This For?

- **Founders**: "I want a site like [competitor] but for my business"
- **Developers**: "I need a production template based on this design"
- **Designers**: "I want to study how this site is structured"
- **Students**: "I want to learn how real production sites are built"
- **Anyone who's ever said**: "I wish I could just... copy that site"

---

## Installation

Drop the skill into your Claude Code skills directory:

```bash
# Clone the repo
git clone https://github.com/ndpvt-web/copycapy.git

# Copy to Claude Code skills
cp -r copycapy ~/.claude/skills/copycapy
```

Or if you're already in Claude Code:

```
"Install the copycapy skill from https://github.com/ndpvt-web/copycapy"
```

That's it. One line. The capybara is now in your toolkit.

---

## How It Works

<p align="center">
  <img src="assets/copycapy-chameleon.png" alt="CopyCapy transforming a website" width="500" />
</p>

CopyCapy doesn't screenshot-and-trace like a toddler with tracing paper. It does a **deep structural analysis** of the target site, then **rebuilds it from scratch** using modern tooling.

### The Secret Sauce: `site-config.ts`

Every CopyCapy project is driven by a **single configuration file**. Change this one file = rebrand the entire site for any business.

```typescript
// src/lib/site-config.ts -- THE template engine
export const siteConfig = {
  name: "YourBrand",           // Change brand
  tagline: "Your tagline",     // Change messaging
  hero: { ... },               // Change hero content
  features: [ ... ],           // Change features
  pricing: { ... },            // Change pricing
  testimonials: [ ... ],       // Change social proof
  theme: {                     // Change colors
    primary: "#7C3AED",
    secondary: "#06B6D4",
  },
};
```

**Zero hardcoded content in components.** Every component reads from the config. Swap the config, swap the business.

---

## The 5 Phases

```
  URL ──> [ RECON ] ──> [ DESIGN ] ──> [ SETUP ] ──> [ BUILD ] ──> [ VERIFY ] ──> Production Site
           spy capy     architect      plumber        chef capy     zen capy
           browses      plans the      avoids         cooks the     meditates
           everything   blueprint      7 pitfalls     components    through bugs
```

### Phase 1: Reconnaissance

<p align="center">
  <img src="assets/copycapy-recon.png" alt="Spy Capy in the Matrix" width="500" />
</p>

**The spy phase.** CopyCapy infiltrates the target site like a capybara in a hot spring -- quietly, thoroughly, and with zero stress.

What happens:
- Navigates to every page in the site (not just the homepage -- *every* page)
- Scrolls through each page at 800px intervals, capturing screenshots
- Extracts all navigation links, headings, and page structure via DOM queries
- Maps section positions, heights, and content for pixel-accurate reconstruction
- Pulls design tokens: fonts, colors, spacing from computed styles

**Why this matters:** Most website "cloners" only look at the homepage. That's like judging a book by its cover. The pricing page, about page, and feature pages each have unique design patterns. Skip them and your clone looks like a demo, not a real site.

### Phase 2: Architecture Design

**The blueprint phase.** CopyCapy takes everything from recon and designs the template architecture:

- Creates the `site-config.ts` with ALL content mapped
- Plans component hierarchy (one component per visual section)
- Maps color-coded sections (cyan for features, orange for textbooks, etc.)
- Identifies dark vs light section transitions
- Plans mock UI components (coded, not images)

### Phase 3: Project Setup

**The plumbing phase.** This is where most cloning attempts die. CopyCapy has memorized **7 specific pitfalls** from battle experience (see [Battle Scars](#battle-scars)) and avoids every single one.

```bash
# CopyCapy's setup (battle-tested)
mkdir project && cd project
npm init -y
# Immediately fix the CommonJS trap
sed -i 's/commonjs/module/' package.json
npm install next react react-dom typescript @types/react @types/node \
  tailwindcss @tailwindcss/postcss postcss lucide-react framer-motion
```

### Phase 4: Building

<p align="center">
  <img src="assets/copycapy-build.png" alt="Chef Capy assembling components" width="500" />
</p>

**The cooking phase.** Chef Capy assembles components on the Project Build Board:

- One component per visual section (Hero, Stats, Features, AI, Testimonials, FAQ, Footer...)
- Mock UIs coded as real React components (not placeholder images)
- Color-coded feature sections with theme mapping
- Framer Motion scroll animations on every section
- Dark sections for AI/premium features
- Responsive design across all breakpoints

**The Mock UI Secret:** Instead of using screenshots for app previews, CopyCapy builds them as actual coded components. A "Question Bank" preview isn't an image -- it's a real card with question text, difficulty badges, and grading UI. This means:
- Crisp at any resolution
- Fully editable
- No image asset management
- Template truly self-contained

### Phase 5: Verification

<p align="center">
  <img src="assets/copycapy-zen.png" alt="Zen Capy meditating through errors" width="500" />
</p>

**The zen phase.** While errors rage around it, CopyCapy remains calm:

- Runs `next build` and checks for compilation errors
- Verifies every route returns HTTP 200
- Checks browser console for zero errors
- Tests through the actual proxy URL (not just localhost)
- Exports the port for public preview

---

## Battle Scars

> *"Experience is simply the name we give our mistakes."*
> -- Oscar Wilde, who clearly never debugged Turbopack through a reverse proxy

These are **real failures** from CopyCapy's origin story, preserved so no capybara makes the same mistake twice:

### The 7 Deadly Pitfalls

| # | Name | What Went Wrong | The Fix |
|---|------|----------------|---------|
| 1 | **The Cookie Banner Trap** | Clicked "Allow" on a cookie banner. It was actually a link to `/auth/login`. Lost context entirely. | Never click overlay buttons. Remove them via DOM: `el.remove()` |
| 2 | **The Turbopack Proxy Disaster** | Dev server worked on localhost. Through proxy? `ChunkLoadError` on every page except homepage. Hours of debugging. | Always use `next build && next start` (production mode) behind proxies |
| 3 | **The Zombie Port** | Killed server. `EADDRINUSE`. Killed harder. Still `EADDRINUSE`. Ghost process haunting port 3000. | Kill by exact PID. Verify with `ss -tlnp`. Wait 2 seconds. Trust nothing. |
| 4 | **The CommonJS War** | `npm init -y` sets `"type": "commonjs"`. All source uses ES imports. Build screams in confusion. | Change to `"type": "module"` immediately after `npm init` |
| 5 | **The Invisible Hero** | Hero section rendered as blank white space. DOM showed text was there. Just... invisible. | Framer Motion `initial={{ opacity: 0 }}` + viewport detection. Normal in real browsers. |
| 6 | **The Standalone Trap** | Set `output: "standalone"`. Production server returned 500 on all routes. Every. Single. One. | Only use standalone for Docker. Default: empty config `{}` |
| 7 | **The Glob Copy Failure** | Used `cp /tmp/*.png dest/` to copy latest screenshot. Glob expanded to 47 files. Wrong one copied. | Always `ls -t \| head -1` to get the most recent file explicitly |

### What These Pitfalls Have In Common

They're all **environment-specific gotchas** that work fine in one context and explode in another. CopyCapy has seen them all so you don't have to.

---

## Tech Stack

CopyCapy generates projects using this proven-stable stack:

| Tool | Version | Why |
|------|---------|-----|
| Next.js | 16 | App Router, static prerendering, zero config |
| TypeScript | Strict | Because `any` is not a personality |
| Tailwind CSS | 4 | `@tailwindcss/postcss`, utility-first |
| Framer Motion | Latest | Scroll-triggered animations that actually work |
| Lucide React | Latest | Clean, consistent icon library |

---

## Output Structure

Every CopyCapy project follows this structure:

```
your-project/
  src/
    app/
      layout.tsx            # Root layout (navbar + footer wrapper)
      page.tsx              # Homepage (composes all sections)
      globals.css           # Tailwind config + custom animations
      pricing/page.tsx      # Pricing page (dark theme)
      about/page.tsx        # About page (editorial style)
      features/page.tsx     # Features page (color-coded cards)
      contact/page.tsx      # Contact page (form + info cards)
    components/
      Navbar.tsx            # Sticky nav with dropdowns + mobile
      Hero.tsx              # Animated hero with CTAs
      StatsBar.tsx          # Metrics bar with icons
      FeatureSection.tsx    # Color-coded feature blocks + mock UIs
      AISection.tsx         # Dark AI showcase section
      CourseworkSection.tsx # Grading demo section
      Testimonials.tsx      # Review cards masonry grid
      ImpactCards.tsx       # Metric impact cards
      AllFeatures.tsx       # Feature grid
      FAQ.tsx               # Animated accordion
      CTASection.tsx        # Call-to-action with illustration
      Footer.tsx            # Multi-column footer
    lib/
      site-config.ts        # THE config file (change this = rebrand everything)
  public/
    capybara.png            # Because every project needs a capybara
```

---

## FAQ (Frequently Asked Capybaras)

**Q: Does this steal content from websites?**
A: No. CopyCapy reverse-engineers the *structure and design patterns*, then rebuilds everything from scratch with sample content. No assets, images, or copyrighted text are copied. Think "inspired by" not "stolen from".

**Q: Is the output pixel-perfect?**
A: No, and intentionally so. CopyCapy creates *inspired-by* versions that are often cleaner than the original. The goal is a production template, not a forgery.

**Q: Why Next.js? Why not plain HTML?**
A: Because we're not animals. (Well, technically the capybara is.) Next.js gives us static prerendering, TypeScript, component architecture, and the App Router. The output is production-grade, not a hobby project.

**Q: Can I use this for my business?**
A: Yes! Change the `site-config.ts` file and the entire site rebrands. That's literally the whole point.

**Q: Why is the capybara so calm?**
A: Capybaras are the world's largest rodent and can befriend literally any animal. They've evolved beyond stress. CopyCapy channels this energy into website cloning.

**Q: What if the target site has dynamic content / authentication?**
A: CopyCapy clones the public-facing marketing site. It doesn't replicate backends, databases, or authenticated areas. It's a frontend template generator, not a full-stack duplicator.

**Q: How long does it take?**
A: About 10-15 minutes for a 5-page site. The capybara works fast when motivated.

---

## Keywords

> *For the search engines and the curious humans who find things by typing random words*

website cloner, clone website UI, copy website design, website template generator, reverse engineer website, Next.js website template, clone any website, website design to code, copy website layout, Tailwind CSS website clone, production website template, SaaS template, EdTech template, landing page cloner, website to React, website to Next.js, AI website builder, one-click website clone, rebrandable website template, white-label website, website design system extractor, Claude Code skill, AI coding agent skill, capybara developer tools

---

## Contributing

Found a new pitfall? Survived a cloning disaster? Open a PR and add it to the Battle Scars section. Every lesson learned saves the next capybara from suffering.

---

## License

MIT -- Clone freely, build boldly, stay chill.

---

<p align="center">
  <br/>
  <strong>CopyCapy</strong><br/>
  <em>Because capybaras get along with everyone...<br/>and so does your new template.</em>
  <br/><br/>
  <img src="assets/copycapy-zen.png" alt="Zen Capy" width="300" />
</p>
