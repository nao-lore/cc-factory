# cc-factory

A Claude Code plugin for solo builders who ship small, measure fast, and scale what works.

```
You -> Secretary -> Scout -> Workshop -> SEO -> Monitor -> Repeat
```

## Why

Building one big product is a bet. Building twenty small ones is a strategy.

cc-factory is a virtual organization that runs inside Claude Code, optimized for one workflow: **find a niche, build a micro-product, optimize for SEO, deploy, and move on to the next one.** Products that get traction get attention. Products that don't get retired. No sentimentality.

Inspired by [cc-company](https://github.com/Shin-sibainu/cc-company), rebuilt from scratch for a different purpose: not general business management, but a **product manufacturing line**.

## How it works

```
.factory/
├── CLAUDE.md              # Factory rules & owner profile
├── secretary/             # Entry point. TODO, brainstorm, decisions.
│   ├── inbox/
│   ├── todos/
│   └── notes/
├── portfolio/             # All products, tracked in one dashboard
│   ├── dashboard.md       # <- The heart of the factory
│   └── products/
├── scout/                 # Niche discovery & validation
│   ├── opportunities/
│   └── killed/
├── workshop/              # Build & ship
│   ├── blueprints/
│   └── ship-log/
└── seo/                   # Search optimization
    ├── keywords/
    └── content/
```

You talk to the **secretary**. The secretary routes your request to the right department. You never need to think about the structure - just say what you need.

## Install

```
/install nao-lore/cc-factory
```

## Quick start

```
> /factory

Secretary: Welcome! I'm your factory secretary.
           What kind of products do you want to build?

> Web tools, micro-SaaS, anything small

Secretary: Got it! What's your target?

> Passive income, ¥50k/mo eventually

Secretary: Preferred tech stack?

> Next.js + Vercel

-> .factory/ is created. Ready to go.
```

## Daily usage

### Find a niche

```
> /factory
> Find me a niche for a web tool

Secretary: On it. Let me check some keywords.
-> scout/ is auto-created, research begins
-> Writes opportunity file with search volume, competition, verdict
```

### Build a product

```
> Let's build json-formatter

Secretary: Starting a blueprint.
-> workshop/ is auto-created
-> Blueprint written, build begins
-> 2-4 hours later: deployed to Vercel
-> Portfolio dashboard updated
```

### Check the dashboard

```
> How are my products doing?

Secretary:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Factory Dashboard
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Live     🟢 3 products (2,100 PV/mo)
  Building 🔵 1 product
  Ideas    ⚪ 5 products

  Top: json-formatter (1,400 PV/mo)
  Needs attention: csv-tools (stalled)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### SEO pass

```
> Optimize json-formatter for SEO

Secretary: Running the SEO checklist.
-> seo/ is auto-created
-> Keyword research, meta tags, structured data, sitemap
-> Checklist saved to seo/keywords/json-formatter.md
```

## The cycle

Every product follows the same path:

```
Scout ──> Build ──> SEO ──> Monitor ──> Decide
  │                                       │
  │         ┌── Growing? Double down ─────┤
  │         │                             │
  └─ Next ◄─┤── Stalled? Retire ─────────┘
             │
             └── Stable? Leave it alone
```

The secretary tracks where each product is and nudges you forward.

## Product lifecycle

| Status | Meaning |
|--------|---------|
| `idea` | Captured, not yet validated |
| `validated` | Search volume confirmed, competition is beatable |
| `building` | In development |
| `live` | Deployed, SEO done, monitoring |
| `growing` | Getting traction, worth investing more |
| `stable` | Passive income, no action needed |
| `stalled` | No traction after 60 days |
| `retired` | Abandoned (learning recorded) |

## Design decisions

### Why departments, not just files?

Each department has its own `CLAUDE.md` with specialized rules. The scout knows how to evaluate niches. The workshop knows the build checklist. The SEO department has the full optimization checklist. This means Claude Code gets **domain-specific context** for each type of work, not generic instructions.

### Why secretary as entry point?

Cognitive load reduction. You don't need to remember which department handles what. Say what you need, the secretary figures out the rest. Same principle as cc-company, proven to work well.

### Why portfolio dashboard?

When you're running 10+ products, you need a single view of everything. The dashboard is a markdown file, not a database - easy to read, easy to update, works everywhere. It's the factory's heartbeat.

### Why departments are created on first use?

cc-company asks "should I create this department?" after detecting repeated patterns. That's polite but slow. cc-factory creates departments instantly on first relevant request. Speed over ceremony. You're here to ship, not to configure.

### Why retired, not deleted?

Every killed niche and retired product is a data point. The `scout/killed/` directory and retired product cards build up institutional knowledge about what doesn't work in your space. That's valuable.

## Comparison with cc-company

| | cc-company | cc-factory |
|---|---|---|
| **Purpose** | General business management | Micro-product pipeline |
| **Departments** | 9 generic (PM, HR, Finance...) | 5 focused (Scout, Workshop, SEO...) |
| **Core artifact** | TODO lists | Portfolio dashboard |
| **Department creation** | After 2 repeated patterns | Instantly on first use |
| **Mindset** | "Run a business" | "Ship fast, measure, repeat" |
| **Target user** | Anyone starting a business | Solo builder optimizing for passive income |

cc-factory is not a fork of cc-company. It's a ground-up redesign for a specific workflow.

## Tech stack defaults

Products built through the workshop default to:

- **Framework**: Next.js (App Router)
- **Styling**: Tailwind CSS
- **Hosting**: Vercel (free tier)
- **Analytics**: Vercel Analytics + GA4
- **Ads**: Google AdSense
- **Payments**: Stripe Checkout (if freemium)

Override per product in the blueprint.

## License

MIT
