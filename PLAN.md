# Eve Online Tools — PI Scanner (Next.js App)

## Context

Build a Next.js web app that serves as a collection of tools for Eve Online players. The first tool is a **PI Scanner**: given a constellation name, it fetches all planets via the ESI public API, identifies planet types, and analyzes the full P0→P4 production chain — telling the player what raw resources, basic materials, refined/specialized/advanced commodities are achievable within that constellation. The app uses an Eve-themed dark UI and wires up EVE SSO OAuth from day one so future tools can use character-specific data.

---

## Learning Approach

This project is structured as a **learning vehicle** for Node.js, server-side best practices, and SOLID principles. Implementation is re-sequenced **inside-out** — starting with pure domain logic (no dependencies) and building outward to infrastructure, API, UI, and auth.

### Challenge Mode

Each phase follows this loop:

1. **Brief** — what to build, which principle applies, what to watch for
2. **Implement** — attempt it yourself
3. **Review** — check principle adherence, suggest improvements, explain trade-offs
4. **Deep dive** — use `/learn` anytime to go deeper on a concept

---

## Corrections from Original Plan

- **No `src/` directory** — scaffold uses root-level `app/`, `@/*` maps to `./`. All paths are `lib/`, `db/`, `types/`, etc. at root.
- **Next.js 16 uses `proxy.ts`**, not `middleware.ts` — see `node_modules/next/dist/docs/01-app/03-api-reference/03-file-conventions/proxy.md`
- **Tailwind v4** — no `tailwind.config.ts`. Theme uses `@theme inline` in `globals.css`
- **Vitest** — must be added for testing (see `node_modules/next/dist/docs/01-app/02-guides/testing/vitest.md`)

---

## External Static Data Sources

Two additional data sources supplement the ESI API:

### 1. EVE SDE (Static Data Export)

- Download (JSON Lines): `developers.eveonline.com/static-data/eve-online-static-data-latest-jsonl.zip`
- Download (YAML): `developers.eveonline.com/static-data/eve-online-static-data-latest-yaml.zip`
- The full table list is not published — download the ZIP to inspect. Key use: P3/P4 production chain data from industry activity tables (`activityID: 4`).

### 2. robincakeellis/extra-eve-static-data (GitHub)

- Repo: `https://github.com/robincakeellis/extra-eve-static-data`
- **`planets.csv`** (TSV): Every planet in the game — `solarSystemID`, `planetID`, `planetName`, `planetTypeID`, `typeName`, `typeIconID`. ~March 2024, sourced from CCP.
- **`icons/`**: PNG images named `{typeIconID}-{TypeName}.png` (e.g. `10136-Temperate.png`)
- **Key architectural impact**: Bundling this CSV as a local JSON lookup eliminates all individual planet ESI calls. ESI calls per constellation scan drop from ~80+ down to ~10 (1 search + 1 constellation + ~8 system calls). Planet types essentially never change, so stale data risk is negligible.
- Planet type icons are also available via CCP's image server: `https://images.evetech.net/types/{typeIconID}/icon?size=64`

---

## Tech Stack

```bash
# Scaffold (already done — Next.js 16, App Router, TypeScript, Tailwind, @/* alias)
npx create-next-app@latest eve-tools --typescript --tailwind --eslint --app --import-alias "@/*" --turbopack

# Testing
npm install -D vitest @vitejs/plugin-react vite-tsconfig-paths

# Auth
npm install next-auth@5.0.0-beta.31

# GraphQL server + schema builder
npm install graphql graphql-yoga @pothos/core

# GraphQL client (pairs with existing TanStack Query)
npm install graphql-request

# Client-side data fetching + validation
npm install @tanstack/react-query@5 @tanstack/react-query-devtools zod

# Database (Neon Postgres + Drizzle ORM)
npm install drizzle-orm @neondatabase/serverless
npm install -D drizzle-kit

# Script runner
npm install -D tsx

# Upstash Redis — for caching dynamic ESI character data (add when first character tool is built)
# npm install @upstash/redis

# UI base
npx shadcn@latest init
npx shadcn@latest add button card input badge skeleton tooltip separator
```

---

## Directory Structure

```
eve-tools/
├── .env.local                         # DATABASE_URL, AUTH_SECRET, EVE_CLIENT_ID/SECRET, UPSTASH_*
├── .env.example
├── drizzle.config.ts                  # Drizzle Kit config (points to db/schema.ts + Neon URL)
├── vitest.config.mts                  # Vitest config with tsconfigPaths plugin
├── proxy.ts                           # Next.js 16 route protection (replaces middleware.ts)
├── auth.ts                            # Auth.js v5 root config
│
├── app/
│   ├── layout.tsx                     # Root layout: providers + SiteHeader
│   ├── page.tsx                       # Homepage: ToolGrid
│   ├── globals.css                    # Tailwind v4 @theme inline + Eve colors
│   ├── api/
│   │   ├── auth/[...nextauth]/route.ts
│   │   └── graphql/route.ts           # GraphQL Yoga handler (GET + POST)
│   └── tools/pi-scanner/page.tsx
│
├── graphql/
│   ├── builder.ts                     # Pothos SchemaBuilder singleton
│   ├── schema.ts                      # Imports all type files → builds + exports schema
│   ├── types/
│   │   ├── universe.ts                # Region, Constellation, System, Planet object types
│   │   └── pi.ts                      # PIAnalysis, P2Result, PartialP2Result types
│   └── resolvers/
│       └── universe.ts                # Query.constellation, Query.searchConstellations
│
├── components/
│   ├── layout/SiteHeader.tsx          # Logo + nav links + AuthButton
│   ├── auth/AuthButton.tsx            # Sign in / character portrait dropdown
│   ├── home/
│   │   ├── ToolCard.tsx
│   │   └── ToolGrid.tsx
│   ├── pi-scanner/
│   │   ├── PIScanner.tsx              # Root client component (owns query state)
│   │   ├── ConstellationSearch.tsx
│   │   ├── PIResultsPanel.tsx
│   │   ├── PlanetList.tsx
│   │   ├── P0ResourcesPanel.tsx
│   │   ├── P1Panel.tsx
│   │   ├── P2Panel.tsx                # Shows partial matches ("missing 1 P1")
│   │   ├── P3Panel.tsx
│   │   ├── P4Panel.tsx
│   │   ├── CommodityBadge.tsx
│   │   └── PlanetTypeBadge.tsx
│   └── ui/                            # shadcn-generated, Eve-restyled
│
├── hooks/
│   ├── useConstellationPI.ts          # TanStack Query → GraphQL constellation query
│   └── useConstellationSearch.ts      # TanStack Query → GraphQL searchConstellations (autocomplete)
│
├── db/
│   ├── index.ts                       # Neon + Drizzle client singleton
│   ├── schema.ts                      # All table definitions (universe + future character tables)
│   └── queries/
│       └── universe.ts                # Repository functions returning domain types
│
├── lib/
│   ├── graphql/
│   │   ├── client.ts                  # graphql-request client pointed at /api/graphql
│   │   └── queries/
│   │       └── pi-scanner.ts          # PI_SCANNER_QUERY document + inferred response type
│   ├── esi/
│   │   └── client.ts                  # fetch wrapper — dormant until first character tool
│   ├── pi/
│   │   ├── data.ts                    # P0_BY_PLANET_TYPE, P0_TO_P1, P1_TO_P2, P2_TO_P3, P3_TO_P4
│   │   ├── analyzer.ts                # Pure fn: planet rows → PIAnalysisResult
│   │   └── __tests__/
│   │       └── analyzer.test.ts       # Unit tests for analyzer
│   ├── tools-registry.ts              # ToolDefinition[] — drives homepage ToolGrid
│   ├── providers.tsx                  # TanStack QueryClientProvider
│   └── utils.ts                       # cn() and misc helpers
│
├── types/
│   ├── pi.ts                          # PI domain types (PIAnalysisResult, P2Result, etc.)
│   ├── universe.ts                    # Universe domain types (Planet, System, etc.)
│   ├── next-auth.d.ts                 # session.user augmentation
│   └── env.d.ts
│
└── scripts/
    ├── seed-universe.ts               # SDE → insert regions, constellations, systems
    ├── seed-planets.ts                # planets.csv → insert planets (skip Shattered)
    └── seed-pi-chains.ts              # Optional: PI chain data from SDE into DB
```

---

## PI Data (Static, Lives in `lib/pi/data.ts`)

### Planet Type IDs

| Planet Type | ESI type_id | P0 Resources                                                                |
| ----------- | ----------- | --------------------------------------------------------------------------- |
| Temperate   | 11          | Autotrophs, Carbon Compounds, Complex Organisms, Micro Organisms            |
| Ice         | 12          | Aqueous Liquids, Heavy Metals, Micro Organisms, Noble Gas, Suspended Plasma |
| Gas         | 13          | Aqueous Liquids, Ionic Solutions, Noble Gas, Reactive Gas, Suspended Plasma |
| Oceanic     | 2014        | Aqueous Liquids, Complex Organisms, Micro Organisms, Planktic Colonies      |
| Lava        | 2015        | Base Metals, Felsic Magma, Heavy Metals, Non-CS Crystals                    |
| Barren      | 2016        | Base Metals, Carbon Compounds, Micro Organisms, Noble Metals                |
| Storm       | 2017        | Aqueous Liquids, Base Metals, Ionic Solutions, Noble Gas, Suspended Plasma  |
| Plasma      | 2063        | Aqueous Liquids, Base Metals, Heavy Metals, Noble Gas, Non-CS Crystals      |

### P0 → P1 (one-to-one; some P0s produce the same P1)

| P0                | P1                 |
| ----------------- | ------------------ |
| Aqueous Liquids   | Water              |
| Autotrophs        | Biofuels           |
| Base Metals       | Reactive Metals    |
| Carbon Compounds  | Biofuels           |
| Complex Organisms | Proteins           |
| Felsic Magma      | Silicon            |
| Heavy Metals      | Toxic Metals       |
| Ionic Solutions   | Electrolytes       |
| Micro Organisms   | Bacteria           |
| Noble Gas         | Oxygen             |
| Noble Metals      | Precious Metals    |
| Non-CS Crystals   | Chiral Structures  |
| Planktic Colonies | Biomass            |
| Reactive Gas      | Oxidizing Compound |
| Suspended Plasma  | Plasmoids          |

### P1 pairs → P2 (22 commodities, each needs exactly 2 P1 types)

| P2 Commodity                   | Required P1s                           |
| ------------------------------ | -------------------------------------- |
| Biopolymers                    | Proteins + Biofuels                    |
| Coolant                        | Electrolytes + Water                   |
| Enriched Uranium               | Toxic Metals + Precious Metals         |
| Fertilizer                     | Bacteria + Proteins                    |
| Genetically Enhanced Livestock | Proteins + Biomass                     |
| Livestock                      | Biofuels + Biomass                     |
| Mechanical Parts               | Reactive Metals + Precious Metals      |
| Microfiber Shielding           | Silicon + Biomass                      |
| Miniature Electronics          | Silicon + Chiral Structures            |
| Nanites                        | Bacteria + Reactive Metals             |
| Oxides                         | Oxygen + Oxidizing Compound            |
| Polyaramids                    | Oxidizing Compound + Chiral Structures |
| Polytextiles                   | Biofuels + Oxygen                      |
| Rocket Fuel                    | Electrolytes + Plasmoids               |
| Silicate Glass                 | Silicon + Oxygen                       |
| Superconductors                | Plasmoids + Water                      |
| Supertensile Plastics          | Oxygen + Biomass                       |
| Synthetic Oil                  | Electrolytes + Oxygen                  |
| Test Cultures                  | Bacteria + Water                       |
| Transmitter                    | Chiral Structures + Plasmoids          |
| Viral Agent                    | Bacteria + Biomass                     |
| Water-Cooled CPU               | Reactive Metals + Water                |

### P2 → P3 / P3 → P4

Sourced from the Eve SDE (`industryActivity.yaml`, activityID 4 = PI reactions). Placeholder empty objects on first build; P3/P4 panels show "Data pending" until populated. Note: some P3 products require 3 P2 inputs — `analyzer.ts` handles variable-length input arrays.

---

## Database Architecture (Neon + Drizzle)

### Philosophy: Cold-start as much as possible

| Data                                      | Storage                              | Update trigger                                |
| ----------------------------------------- | ------------------------------------ | --------------------------------------------- |
| Regions, constellations, systems, planets | Neon Postgres                        | Re-run seed script on major game patch        |
| PI production chain (P0→P4)               | TypeScript constants in `pi/data.ts` | Code change on balance patch                  |
| Planet type → P0 resource mappings        | TypeScript constants                 | Code change                                   |
| Character skills, wallet, corp            | Upstash Redis with TTL               | Live ESI + short-lived cache (added per tool) |
| Market prices, character location         | ESI live only — never stored         | N/A                                           |

### Drizzle Schema (`db/schema.ts`)

```typescript
import { pgTable, integer, varchar, real, serial } from "drizzle-orm/pg-core";

export const regions = pgTable("regions", {
  regionId: integer("region_id").primaryKey(),
  name: varchar("name", { length: 100 }).notNull(),
});

export const constellations = pgTable("constellations", {
  constellationId: integer("constellation_id").primaryKey(),
  name: varchar("name", { length: 100 }).notNull(),
  regionId: integer("region_id")
    .notNull()
    .references(() => regions.regionId),
});

export const systems = pgTable("systems", {
  systemId: integer("system_id").primaryKey(),
  name: varchar("name", { length: 100 }).notNull(),
  constellationId: integer("constellation_id")
    .notNull()
    .references(() => constellations.constellationId),
  securityStatus: real("security_status"),
});

export const planets = pgTable("planets", {
  planetId: integer("planet_id").primaryKey(),
  name: varchar("name", { length: 100 }).notNull(),
  systemId: integer("system_id")
    .notNull()
    .references(() => systems.systemId),
  planetTypeId: integer("planet_type_id").notNull(),
  typeName: varchar("type_name", { length: 20 }).notNull(), // "Temperate", "Oceanic", etc.
  typeIconId: integer("type_icon_id").notNull(),
});

// Future: character cache tables added here (character_skills, character_info, etc.)
```

### PI Scanner Data Flow — Zero ESI Calls at Runtime

```
Browser → POST /api/graphql { query: PIScanner, variables: { name: "Kimotoro" } }
               ↓ GraphQL Yoga routes to constellation resolver
           DB: SELECT planets via systems→constellations JOIN   (1 query)
               ↓
           analyzePI(planets) → PIAnalysisResult                (pure TS)
               ↓
           GraphQL response shaped exactly to client query
```

Zero ESI calls. One DB query. Response shaped precisely to what the client asked for — no over-fetching.

### Seed Scripts

Run once locally before first deploy; re-run after significant game patches.

**`scripts/seed-universe.ts`**
Sources: EVE SDE YAML/JSONL download (`mapRegions`, `mapConstellations`, `mapSolarSystems`).
Upserts all regions → constellations → systems in dependency order.

**`scripts/seed-planets.ts`**
Sources: `planets.csv` from `https://raw.githubusercontent.com/robincakeellis/extra-eve-static-data/master/planets.csv`
Fetches the TSV, parses rows, upserts into `planets` table. Skips Shattered planets (typeIconId 10140) — they don't support PI.

**`scripts/seed-pi-chains.ts`** _(optional — only needed if PI chain data moves to DB)_
Sources: Hardcoded from `lib/pi/data.ts`. If P3/P4 data from SDE is added, this script populates `pi_resources` and `pi_chain` tables.

### Drizzle Client (`db/index.ts`)

```typescript
import { neon } from "@neondatabase/serverless";
import { drizzle } from "drizzle-orm/neon-http";
import * as schema from "./schema";

const sql = neon(process.env.DATABASE_URL!);
export const db = drizzle(sql, { schema });
```

Neon's serverless driver uses HTTP rather than a persistent TCP connection — correct for Vercel's stateless edge/serverless functions.

### ESI — Live Data Only

After seeding, the ESI client is only invoked for **dynamic character data** (future tools). Not called during PI Scanner scans. When character tools are added:

- Short-lived responses (skills, location) → Upstash Redis (`@upstash/redis`) with TTL matching ESI cache headers
- Auth tokens → managed by Auth.js v5 via JWT

Planet icon URL (from `typeIconId` stored in DB):
`https://images.evetech.net/types/{typeIconId}/icon?size=64`

---

## GraphQL API (GraphQL Yoga + Pothos)

### Server — `app/api/graphql/route.ts`

```typescript
import { createYoga } from "graphql-yoga";
import { schema } from "@/graphql/schema";

const yoga = createYoga({ schema, graphqlEndpoint: "/api/graphql" });
export const { GET, POST } = { GET: yoga, POST: yoga };
```

GraphQL Yoga handles both GET (GraphiQL IDE in dev) and POST (queries). In production, disable GraphiQL via `graphiql: process.env.NODE_ENV === "development"`.

### Schema Builder — `graphql/builder.ts`

```typescript
import SchemaBuilder from "@pothos/core";
import { db } from "@/db";

export const builder = new SchemaBuilder<{
  Context: { db: typeof db };
}>({});

builder.queryType({}); // required root type declaration
```

The `db` instance is passed through context so all resolvers access the same connection.

### GraphQL Schema Design

```graphql
type Query {
  constellation(name: String!): Constellation
  searchConstellations(query: String!): [ConstellationResult!]!
}

type ConstellationResult {
  id: Int!
  name: String!
  regionName: String!
}

type Constellation {
  id: Int!
  name: String!
  region: Region!
  systems: [System!]!
  planets: [Planet!]!
  piAnalysis: PIAnalysis! # computed — calls analyzer.ts
}

type Region {
  id: Int!
  name: String!
}

type System {
  id: Int!
  name: String!
  securityStatus: Float!
  planets: [Planet!]!
}

type Planet {
  id: Int!
  name: String!
  type: PlanetType!
  typeIconUrl: String! # resolved: images.evetech.net/types/{typeIconId}/icon?size=64
  p0Resources: [String!]! # resolved from P0_BY_PLANET_TYPE[planet.typeName]
}

enum PlanetType {
  TEMPERATE
  ICE
  GAS
  OCEANIC
  LAVA
  BARREN
  STORM
  PLASMA
}

type PIAnalysis {
  availableP0: [String!]!
  availableP1: [String!]!
  availableP2: [P2Result!]!
  partialP2: [PartialP2Result!]!
  availableP3: [String!]!
  availableP4: [String!]!
}

type P2Result {
  name: String!
  requiredP1: [String!]!
}
type PartialP2Result {
  name: String!
  have: [String!]!
  missing: [String!]!
}
```

### Key Resolver — `constellation` query

```typescript
// graphql/resolvers/universe.ts
builder.queryField("constellation", (t) =>
  t.field({
    type: ConstellationType,
    nullable: true,
    args: { name: t.arg.string({ required: true }) },
    resolve: async (_, { name }, { db }) => {
      const result = await db
        .select({
          /* constellation + region fields */
        })
        .from(constellations)
        .innerJoin(regions, eq(constellations.regionId, regions.regionId))
        .where(ilike(constellations.name, name))
        .limit(1);
      return result[0] ?? null;
    },
  }),
);
```

The `planets` field on `Constellation` is a separate resolver that fetches via the system → planet join. `piAnalysis` calls `analyzePI(planets)` — the same pure function, just invoked from a GraphQL field resolver instead of a Route Handler.

### PI Scanner Query Document — `lib/graphql/queries/pi-scanner.ts`

```typescript
import { gql } from "graphql-request";

export const PI_SCANNER_QUERY = gql`
  query PIScanner($name: String!) {
    constellation(name: $name) {
      id
      name
      region {
        name
      }
      planets {
        id
        name
        type
        typeIconUrl
        p0Resources
      }
      piAnalysis {
        availableP0
        availableP1
        availableP2 {
          name
          requiredP1
        }
        partialP2 {
          name
          have
          missing
        }
        availableP3
        availableP4
      }
    }
  }
`;
```

### Client Hook — `hooks/useConstellationPI.ts`

```typescript
import { useQuery } from "@tanstack/react-query";
import { request } from "graphql-request";
import { PI_SCANNER_QUERY } from "@/lib/graphql/queries/pi-scanner";

export function useConstellationPI(name: string | null) {
  return useQuery({
    queryKey: ["pi-scanner", name],
    queryFn: () => request("/api/graphql", PI_SCANNER_QUERY, { name: name! }),
    enabled: !!name,
    staleTime: 1000 * 60 * 60 * 24,
  });
}
```

### Data Flow

```
Browser → POST /api/graphql  { query: PIScanner, variables: { name: "Kimotoro" } }
               ↓ GraphQL Yoga routes to constellation resolver
           DB: SELECT planets via systems→constellations JOIN   (1 query)
               ↓
           piAnalysis resolver calls analyzePI(planets)          (pure TS)
               ↓
           GraphQL response shaped exactly to client query
```

Zero ESI calls. One DB query. Response shaped precisely to what the client asked for — no over-fetching.

### Future Character Tools

When a character tool (e.g. skills viewer) is added, the schema grows:

```graphql
type Query {
  character(id: Int!): Character # requires auth
}
type Character {
  id: Int!
  name: String!
  skills: [CharacterSkill!]! # resolver: check Upstash cache → ESI → write cache
  corporation: Corporation!
}
```

The resolver pattern for ESI + Upstash:

```typescript
resolve: async (char, _, { session }) => {
  const cached = await redis.get(`skills:${char.id}`);
  if (cached) return cached;
  const live = await fetchESISkills(char.id, session.accessToken);
  await redis.set(`skills:${char.id}`, live, { ex: 120 }); // 120s TTL
  return live;
};
```

---

## EVE SSO OAuth (Auth.js v5)

```typescript
// auth.ts
export const { handlers, signIn, signOut, auth } = NextAuth({
  providers: [
    {
      id: "eveonline",
      name: "EVE Online",
      type: "oauth",
      authorization: {
        url: "https://login.eveonline.com/v2/oauth/authorize",
        params: { scope: "publicData" },
      },
      token: "https://login.eveonline.com/v2/oauth/token",
      userinfo: "https://login.eveonline.com/oauth/verify",
      clientId: process.env.EVE_CLIENT_ID,
      clientSecret: process.env.EVE_CLIENT_SECRET,
      profile(profile) {
        return {
          id: String(profile.CharacterID),
          name: profile.CharacterName,
          image: `https://images.evetech.net/characters/${profile.CharacterID}/portrait`,
        };
      },
    },
  ],
  callbacks: {
    jwt({ token, account, profile }) {
      if (account && profile) {
        token.characterId = profile.CharacterID;
        token.accessToken = account.access_token;
      }
      return token;
    },
    session({ session, token }) {
      session.user.characterId = token.characterId;
      session.user.accessToken = token.accessToken;
      return session;
    },
  },
});
```

**Before running:** Register app at https://developers.eveonline.com/ with callback URL `http://localhost:3000/api/auth/callback/eveonline`, connection type "Authentication Only". Copy Client ID + Secret into `.env.local`.

### `.env.local` — All Required Variables

```
# Neon Postgres (from Neon dashboard → Connection Details → connection string)
DATABASE_URL=postgresql://...

# Auth.js
AUTH_SECRET=<random 32-char secret — run: openssl rand -base64 32>

# EVE Online SSO (from developers.eveonline.com)
EVE_CLIENT_ID=...
EVE_CLIENT_SECRET=...

# Upstash Redis — add when first character tool is built
# UPSTASH_REDIS_REST_URL=...
# UPSTASH_REDIS_REST_TOKEN=...
```

---

## Eve UI Theme

Tailwind v4 — defined via `@theme inline` in `globals.css`:

```css
@theme inline {
  --color-eve-bg: #0a0e14;
  --color-eve-panel: #0d1520;
  --color-eve-border: #1e3a5f;
  --color-eve-accent: #4fc3f7;
  --color-eve-bright: #00e5ff;
  --color-eve-text: #c8d6e5;
  --color-eve-dim: #6b8aaa;
  --color-planet-lava: #f97316;
  --color-planet-ice: #bae6fd;
  --color-planet-gas: #a78bfa;
  --color-planet-storm: #facc15;
  --color-planet-barren: #a16207;
  --color-planet-temperate: #4ade80;
  --color-planet-oceanic: #38bdf8;
  --color-planet-plasma: #f472b6;
}
```

`globals.css` sets `html { background: #0a0e14; color: #c8d6e5 }` with a subtle grid texture overlay.

---

## Homepage Extensibility

```typescript
// lib/tools-registry.ts — adding a new tool = one array entry
export const TOOLS_REGISTRY: ToolDefinition[] = [
  {
    id: "pi-scanner",
    title: "PI Scanner",
    href: "/tools/pi-scanner",
    status: "live",
    requiresAuth: false,
    description: "Analyze P0→P4 chains for any constellation.",
  },
  // Future: market tool, industry planner, etc.
];
```

ToolCard hover: border transitions to `eve-accent`, subtle cyan glow.

---

## PI Scanner UI States

| State   | UI                                                         |
| ------- | ---------------------------------------------------------- |
| Idle    | Search input + "Scan Planets" button                       |
| Loading | Skeleton planet cards + "Scanning constellation..."        |
| Error   | Red-bordered card + retry button                           |
| Success | PlanetList → P0 → P1 → P2 (with partial matches) → P3 → P4 |

**P2 partial match** (key UX): if 1 of 2 required P1s is available, card shows amber border + "Missing: [resource]" — tells the player exactly which planet type to add.

---

## Implementation Order (Learning-Optimized)

### Phase 0: Tooling Setup

**Concept:** Dev environment — test runner + visual foundation

| What       | Files                                                 |
| ---------- | ----------------------------------------------------- |
| Add Vitest | `vitest.config.mts`, `package.json`                   |
| Eve theme  | `app/globals.css` (`@theme inline`), `app/layout.tsx` |

**Challenge brief:** Set up Vitest so `npm test` works with a placeholder test. Replace the Tailwind theme with Eve colors using `@theme inline` (not a config file). Dev server should show the dark Eve background.

**Verify:** `npm test` passes, `npm run dev` renders dark Eve UI.

---

### Phase 1: Pure Functions & Single Responsibility

**Principle:** SRP — a module has one reason to change. Pure functions — same input, same output, no side effects.

| What           | Files                               |
| -------------- | ----------------------------------- |
| Static PI data | `lib/pi/data.ts`                    |
| PI analyzer    | `lib/pi/analyzer.ts`                |
| Tests          | `lib/pi/__tests__/analyzer.test.ts` |

**Challenge brief:** Build `data.ts` with all static PI chain mappings as plain constants. Build `analyzer.ts` with a single exported `analyzePI(planets)` function. It must be **pure** — no DB, no fetch, no global state. Given the same planets, always the same result. `data.ts` has one job (hold game data), `analyzer.ts` has one job (compute analysis). Neither does anything else.

**Key review points:**

- Is `data.ts` purely declarative (exports constants, no computation)?
- Is `analyzePI` truly pure (no Next.js imports, no fetch, no console.log)?
- Do tests test behavior ("given Temperate + Lava, P2 includes Miniature Electronics") not implementation?

**Verify:** All tests pass. Kimotoro case: Temperate + Lava → Miniature Electronics in P2, Enriched Uranium absent.

---

### Phase 2: Domain Types & Interface Segregation

**Principle:** ISP — no client depends on interfaces it doesn't use. Define narrow, focused types.

| What           | Files                                  |
| -------------- | -------------------------------------- |
| PI types       | `types/pi.ts`                          |
| Universe types | `types/universe.ts`                    |
| Refactor       | `lib/pi/analyzer.ts`, `lib/pi/data.ts` |

**Challenge brief:** Extract all inline type annotations into proper domain types. The analyzer only needs `typeName` from a planet — its input type should reflect that narrow requirement (`{ typeName: PlanetType }`), not the full `Planet` type with id, systemId, etc. Keep types in focused files, not one barrel export. All tests must pass unchanged — structural typing compatibility is your proof.

**Key review points:**

- Narrow input types for analyzer vs. full `Planet` type for DB consumers?
- No `any` types or type assertions?
- Tests unchanged and still green?

---

### Phase 3: Database Layer & Dependency Inversion

**Principle:** DIP — high-level modules depend on abstractions, not concretions. Repository pattern.

| What    | Files                                                               |
| ------- | ------------------------------------------------------------------- |
| Schema  | `db/schema.ts`                                                      |
| Client  | `db/index.ts`                                                       |
| Queries | `db/queries/universe.ts`                                            |
| Config  | `drizzle.config.ts`, `.env.local`, `.env.example`, `types/env.d.ts` |

**Challenge brief:** Set up Neon + Drizzle. Define the 4-table schema. Create query functions in `db/queries/universe.ts` that return **domain types** (from Phase 2), not Drizzle row types. The caller never imports from `drizzle-orm` — it gets clean domain objects. If you swap Drizzle for Prisma later, only these query functions change.

**Key review points:**

- Query functions return `Planet[]`, `Constellation | null` — not `typeof planets.$inferSelect`?
- No Drizzle imports leak into `lib/pi/` or `types/`?
- DB client created once in `db/index.ts`, shared by query functions?

**Verify:** `drizzle-kit generate` + `drizzle-kit migrate` succeed.

---

### Phase 4: Seed Scripts

**Concept:** System boundary handling — external data, error handling, data pipelines.

| What          | Files                      |
| ------------- | -------------------------- |
| Universe seed | `scripts/seed-universe.ts` |
| Planets seed  | `scripts/seed-planets.ts`  |

**Challenge brief:** Build seed scripts that populate the DB from external data. Insert in dependency order (regions → constellations → systems → planets). Make scripts idempotent with upserts. Handle errors at the boundary (fetch failures, unexpected data). Batch inserts for performance. Filter out Shattered planets (typeIconId 10140).

**Key review points:**

- Batched inserts, not one-at-a-time?
- Idempotent (re-runnable without duplicates)?
- TSV parsing correct (tab-separated, not comma)?
- Uses shared `db` client from `db/index.ts`?

**Verify:** `SELECT COUNT(*) FROM planets` ≈ 65,000; `SELECT COUNT(*) FROM constellations` ≈ 1,100.

---

### Phase 5: GraphQL API & Open/Closed Principle

**Principle:** OCP — open for extension, closed for modification. Pothos lets you add types in new files without modifying existing ones.

| What      | Files                                              |
| --------- | -------------------------------------------------- |
| Builder   | `graphql/builder.ts`                               |
| Types     | `graphql/types/universe.ts`, `graphql/types/pi.ts` |
| Resolvers | `graphql/resolvers/universe.ts`                    |
| Schema    | `graphql/schema.ts`                                |
| Route     | `app/api/graphql/route.ts`                         |

**Challenge brief:** Build the GraphQL API with Pothos + Yoga. Create the full schema from the spec. Notice how Pothos lets you define types in separate files — adding a future `Character` type means a new file, never modifying existing ones. Resolvers should be thin: call Phase 3 query functions + Phase 1 analyzer. No business logic in resolvers.

**Key review points:**

- Thin resolvers (delegate to query functions and `analyzePI`)?
- Schema split by domain (universe types, pi types)?
- `p0Resources` resolved from `P0_BY_PLANET_TYPE`, not from DB?
- `typeIconUrl` resolved using the formula?

**Verify:** GraphiQL at `localhost:3000/api/graphql`, Kimotoro query returns real data.

---

### Phase 6: Client Integration

**Concept:** How well-structured backends make frontend work simple.

| What           | Files                                                            |
| -------------- | ---------------------------------------------------------------- |
| GraphQL client | `lib/graphql/client.ts`, `lib/graphql/queries/pi-scanner.ts`     |
| Providers      | `lib/providers.tsx`                                              |
| Hooks          | `hooks/useConstellationPI.ts`, `hooks/useConstellationSearch.ts` |
| Components     | `components/pi-scanner/*`, `app/tools/pi-scanner/page.tsx`       |

**Challenge brief:** Wire the frontend to your GraphQL API. Notice how simple this is — `useConstellationPI` is ~10 lines because the backend already shapes the data. Components just render what the hook returns. The P2 panel is the most interesting: show full matches in cyan, partial matches in amber with the missing resource named.

**Key review points:**

- `Providers` is `"use client"`?
- Search is debounced?
- No business logic in components?
- P2 partial matches clearly show what's missing?

**Verify:** Search "Kimotoro" → planet grid + P2 partial matches displayed.

---

### Phase 7: Auth & Liskov Substitution

**Principle:** LSP — any OAuth provider is substitutable without changing consuming code.

| What        | Files                                                    |
| ----------- | -------------------------------------------------------- |
| Auth config | `auth.ts`                                                |
| Route       | `app/api/auth/[...nextauth]/route.ts`                    |
| Protection  | `proxy.ts` (NOT `middleware.ts`)                         |
| UI          | `components/auth/AuthButton.tsx`, `types/next-auth.d.ts` |

**Challenge brief:** Add EVE SSO with Auth.js v5. Use `proxy.ts` for route protection (Next.js 16's replacement for middleware — read the docs). The key insight: if you later add Discord login, `AuthButton`, `proxy.ts`, and the session object all work identically. PI Scanner stays public.

**Verify:** EVE SSO → character portrait in header. PI Scanner accessible without login.

---

### Phase 8: Homepage, Registry & Polish

**Principle:** OCP in UI — adding a tool = one array entry, no component changes.

| What       | Files                                                                                              |
| ---------- | -------------------------------------------------------------------------------------------------- |
| Registry   | `lib/tools-registry.ts`                                                                            |
| Components | `components/home/ToolCard.tsx`, `components/home/ToolGrid.tsx`, `components/layout/SiteHeader.tsx` |
| Pages      | `app/page.tsx`, `app/layout.tsx`                                                                   |
| Polish     | `app/globals.css` final theme                                                                      |

**Challenge brief:** Build the homepage driven by `TOOLS_REGISTRY`. Adding a future Market Tool = one array entry + one route file. `ToolGrid` and `SiteHeader` never change. Initialize shadcn/ui and restyle with Eve theme tokens.

**Verify:** Homepage renders tool grid, cards link to scanner, `npm run build` succeeds.

---

## Concept Progression Summary

| Phase | Principle                    | What You Build              | Key Deliverable                        |
| ----- | ---------------------------- | --------------------------- | -------------------------------------- |
| 0     | Tooling setup                | Vitest + Eve theme          | `npm test` works, dark UI renders      |
| 1     | SRP + Pure Functions         | PI analyzer engine          | `analyzePI()` with passing tests       |
| 2     | ISP + TypeScript contracts   | Domain types                | Narrow, focused interfaces             |
| 3     | DIP + Repository pattern     | Database layer              | Query functions returning domain types |
| 4     | System boundary handling     | Seed scripts                | 65K planets in Neon                    |
| 5     | OCP + Thin resolvers         | GraphQL API                 | GraphiQL returns Kimotoro data         |
| 6     | Full-stack integration       | Frontend hooks + components | Working PI Scanner UI                  |
| 7     | LSP + Cross-cutting concerns | Auth + route protection     | EVE SSO login                          |
| 8     | OCP in UI + Polish           | Homepage + tool registry    | Complete, extensible app               |

---

## Verification (End-to-End)

1. `npm test` — analyzer unit tests pass
2. `npm run dev` → GraphiQL at `/api/graphql` returns Kimotoro data
3. PI Scanner page: search → results → P2 partial matches highlighted
4. "Sign in with EVE Online" → SSO redirect → character name + portrait in header
5. `npm run build` — no TypeScript errors
