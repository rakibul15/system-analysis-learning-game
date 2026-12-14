# ParcelGo: learn system design by playing

A delivery city where every level teaches a system-design idea, based on Alex Xu's *System Design Interview*, Volumes 1 and 2, with a bonus chapter based on Martin Kleppmann's *Designing Data-Intensive Applications*.

**▶ Play: [parcelgo-system-design.vercel.app](https://parcelgo-system-design.vercel.app)**

> Google sign-in works only at this address. The old address (`system-analysis-learning-game.vercel.app`) redirects here.

[বাংলায় পড়ুন ↓](#বাংলা)

## What's in it

41 levels across seven chapters: 30 in the six main chapters and 11 in the bonus chapter. Each level has six steps: briefing → estimate → animated lesson (two checkpoints) → simulator (one per level, with 3 missions) → boss round (5 questions) → result. Answers use confidence marking (sure or guess).

| Screen | What it does |
|---|---|
| City | Map of the chapters |
| Level | The six steps above |
| Practice | Estimation drills, design challenges, explain-aloud practice, and a lab to replay any simulator |
| Builder | Draw an architecture by placing parts and dragging arrows; rules check it (6 briefs) |
| Incident | Read a production alert, dashboards and logs, then make three decisions (8 incidents) |
| Mock | A 45-minute interview in five stages, with interviewer questions and a rubric at the end |
| Review | Spaced repetition at 1, 3, 7, 16 and 35 days |
| Profile | Interview readiness, mastery, export and import |

It installs as a PWA and works offline after the first visit. It has sound, which can be turned off from the header.

**Languages:** Bengali and English, switched with the `EN` / `বাং` button in the header. English level content lives in `src/content/levels/en/`, and interface text goes through `tr(bn, en)` (`src/shared/lib/i18n.ts`). Tests check that levels have the same structure in both languages and that no Bengali text is left in the English version.

## Quality checks

CI runs on every push to `main` and on every pull request:

- type checks and unit tests (Vitest);
- a check that screens use colour tokens, not raw colours;
- a check that generated content metadata is up to date;
- a production build, then a check that the first download stays within its size budget;
- end-to-end tests (Playwright) on desktop and phone.

## How I built it

I built ParcelGo with Claude, Anthropic's AI coding assistant, and Claude wrote the code: it is the author of 61 commits and co-author of every other commit that changes the game. My part was deciding what the game should be, and making sure what came back was right.

**What I decided**

- The idea: a delivery city where each level teaches one idea from Alex Xu's *System Design Interview*, with a bonus chapter from Martin Kleppmann's *Designing Data-Intensive Applications*.
- The shape of a level: six steps from briefing to boss round, with confidence marking so that a lucky guess doesn't count as knowing.
- The order of the work: a pilot of one level (Level 3, load balancing) to prove the traffic engine, then all 30 main levels, then the practice, builder, incident and mock-interview modes.

**How the work was checked**

- Until 18 November, work went straight to `main`. Since then every change has come as a pull request: 21 so far, and every one passed type checks, unit tests, a production build within its size budget, and the Playwright end-to-end tests on desktop and phone.
- Tests guard the things generated content gets subtly wrong. The missions of the 18 spec-driven simulators are played through to prove each can be completed. The English levels must have exactly the same structure as the Bengali ones. And the right answer can't stand out by its length: it must be shorter than 1.5× the longest wrong option, in both languages, a test added when the answers turned out to be guessable that way.
- Speed is measured rather than assumed: switching chapter tabs on the map went from 3.8 s to 80 ms Interaction to Next Paint (INP) on a CPU slowed 4×.

## Running it

```bash
npm install
npm run dev        # http://localhost:5173
npm test           # engine tests
npm run build      # dist/ — runs on any static host (hash URLs)
```

## Structure (Feature-Sliced Design + simulators + content)

```
src/
  app/            router, global styles, design tokens (Tailwind @theme)
  pages/          map/, level/, review/, practice/, builder/, incident/, mock/, profile/
  widgets/        traffic-stage/, lesson-player/, city-map/
  features/       estimation drill, practice prompts, builder rules, incidents, mock script
  entities/       progress/ (Zustand, saved to localStorage, versioned)
  shared/lib/     Bengali numerals, easing
  simulators/     traffic/ — pure TypeScript engine, with tests
                  frame/ — one layout shared by every simulator (controls, picture, numbers, missions)
                  sims/ — 11 hand-built simulators (cache, rate limiter, hash ring …)
                  knob/ — declarative engine + 18 specs; tests prove every mission can be completed
                  registry.ts — lazy-loads the component named by a level's `simulator` id
  content/        data for the 41 levels (levels/ch1–ch7.ts, ch7ddia.ts), validated with Zod schemas; the first option is always the correct one, and the UI shuffles them
```

### Traffic engine

Every traffic-style level runs on one engine; a level only changes the rules
(`TrafficRules`: how many hubs, their capacity, how fast parcels arrive, which hub fails and when,
who routes — the player or round robin — and whether there are health checks).
A new level means new rules and text in `src/content/levels/`, with no change to the engine.

---

## বাংলা

ParcelGo: delivery city-তে খেলে system design শেখা (Alex Xu-র *System Design Interview* Vol 1 ও 2 অবলম্বনে)।

**▶ খেলুন: [parcelgo-system-design.vercel.app](https://parcelgo-system-design.vercel.app)**

> Google login শুধু এই ঠিকানায় চলে। পুরোনো ঠিকানা (`system-analysis-learning-game.vercel.app`) খুললে app নিজেই এখানে নিয়ে আসে।

সাত অধ্যায়ে ৪১টা level। প্রতিটা level-এ ছয় ধাপ: ব্রিফিং → অনুমান → animated lesson (দুটো checkpoint) → simulator (প্রতিটা level-এর নিজের, ৩টা mission) → boss (৫ প্রশ্ন) → ফল। নম্বর confidence marking-এ (নিশ্চিত/আন্দাজ)।

Screen:
- **শহর**: অধ্যায় অনুযায়ী map
- **Level**: ছয় ধাপ
- **Practice**: estimation drill, design challenge, মুখে বলা, simulator lab (যেকোনো simulator আবার)
- **Builder**: অংশ বসিয়ে তীর টেনে architecture আঁকা, নিয়ম দিয়ে যাচাই (৬টা brief)
- **Incident**: production alert, dashboard আর log পড়ে তিনটা সিদ্ধান্ত (৮টা incident)
- **Mock**: ৪৫ মিনিটের interview, পাঁচ ধাপ, interviewer-এর প্রশ্ন, শেষে rubric
- **Review**: spaced repetition ১/৩/৭/১৬/৩৫ দিন
- **প্রোফাইল**: interview readiness, দখল, export/import

Install করা যায় (PWA), একবার খোলার পর offline-এ চলে। শব্দ আছে, header থেকে বন্ধ করা যায়।

**ভাষা:** বাংলা আর English। Header-এর `EN` / `বাং` বোতামে বদলায়। Level content `src/content/levels/en/`-এ, interface-এর লেখা `tr(bn, en)` দিয়ে (`src/shared/lib/i18n.ts`)। Test নিশ্চিত করে দুই ভাষার level-এর গঠন হুবহু এক আর English-এ কোনো বাংলা লেখা বাকি নেই।

### চালানো

```bash
npm install
npm run dev        # http://localhost:5173
npm test           # engine-এর test
npm run build      # dist/ — যেকোনো static host-এ চলে (hash URL)
```

### গঠন (Feature-Sliced Design + simulators + content)

```
src/
  app/            router, global style, design tokens (Tailwind @theme)
  pages/          map/, level/, review/, practice/, builder/, incident/, mock/, profile/
  widgets/        traffic-stage/, lesson-player/, city-map/
  features/       estimation drill, practice prompts, builder rules, incidents, mock script
  entities/       progress/ (Zustand, localStorage-এ, versioned)
  shared/lib/     বাংলা সংখ্যা, easing
  simulators/     traffic/ — খাঁটি TypeScript engine, test সহ
                  frame/ — সব simulator-এর এক layout (control, ছবি, সংখ্যা, mission)
                  sims/ — ১১টা হাতে বানানো simulator (cache, rate limiter, hash ring …)
                  knob/ — declarative engine + ১৮টা spec; test প্রমাণ করে প্রতিটা mission সম্ভব
                  registry.ts — level-এর `simulator` id থেকে lazy-loaded component
  content/        ৪১ level-এর ডেটা (levels/ch1–ch7.ts, ch7ddia.ts), Zod schema দিয়ে যাচাই; প্রথম option-ই সঠিক, UI shuffle করে
```

#### Traffic engine

সব traffic-ধাঁচের level একটাই engine-এ চলে; level শুধু নিয়ম বদলায়
(`TrafficRules`: কতগুলো hub, ধারণক্ষমতা, parcel কত দ্রুত আসে, কোন hub কখন বিগড়ায়,
কে route করে: player না round robin, health check আছে কি না)।
নতুন level = `src/content/levels/` এ নতুন নিয়ম + লেখা, engine-এ হাত দিতে হয় না।
