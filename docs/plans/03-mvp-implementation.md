---
title: "Plan 3: MVP Implementation"
type: plan
status: draft
area: projects
created: 2026-03-05
updated: 2026-03-20
tags: [poker, plan, mvp, implementation, mobile, llm, gto]
related: [01-repo-cleanup, 02-ai-infrastructure]
---

# Plan 3: MVP Implementation

> Build a mobile-first conversational GTO poker coach. Single Claude call with tool use, curated preflop data, Expo with web export.

## Goal

Deliver the core value: ask a poker question in plain English, get a solver-backed answer with a natural language explanation. Preflop-only for v0.1. Mobile-first via Expo (iOS + Android + Web).

## Architecture

```
Mobile/Web App (Expo + React Native)
    │
    ▼  HTTPS
Backend API (Bun + Elysia)
    │
    ├── Claude API (single call with tool use)
    │       │
    │       ├── tool: lookup_preflop_range
    │       ├── tool: lookup_push_fold
    │       └── tool: get_position_ranges
    │
    └── Preflop Range DB (PostgreSQL / Drizzle)
```

### Single Claude Call with Tool Use

One API call per user query. Claude receives:
- System prompt: "You are a GTO poker coach. Use the provided tools to look up solver data. Never invent numbers."
- User's question as the user message
- Tool definitions for GTO lookups

Claude decides what to look up, calls tools, gets data, and writes the explanation — all in one request. The backend executes tool calls against the database and returns results to Claude.

### Why Not Two Calls

The original design had Parse (NL → struct) then Interpret (data → explanation). Single call with tool use is simpler: fewer API calls, lower latency, less orchestration code. Claude is good at deciding which tools to call. We can split later if needed.

## Milestone 1: End-to-End Ask & Answer

The smallest valuable version. Everything else builds on this.

**User flow:** Open app → type "I have AKs on the button with 20BB in a 9-max tournament. UTG opens 2.5x. What do I do?" → get a correct, well-explained answer backed by real range data.

---

## Phase 1: GTO Data Foundation

Seed the database with curated preflop ranges. This is the "truth" layer — Claude never generates these numbers.

### Task 1.1: Preflop Ranges Schema

Add Drizzle schema for preflop range data.

**Create:**
- `apps/api/src/db/schema.ts` — add `preflopRanges` and `pushFoldCharts` tables

**Tables:**

```
preflopRanges
├── id (uuid, PK)
├── position (varchar: UTG, UTG1, MP, HJ, CO, BTN, SB, BB)
├── scenario (varchar: "open", "vs_utg_open", "vs_co_open", "vs_btn_open", etc.)
├── stackDepthBb (int: 10, 15, 20, 25, 30, 40, 50, 75, 100)
├── tableSize (varchar: "6max", "9max")
├── ranges (jsonb: { "AKs": { "raise": 1.0 }, "72o": { "fold": 1.0 }, ... })
├── source (varchar: "curated", "solver")
├── createdAt (timestamp)
└── updatedAt (timestamp)
Composite index: (position, scenario, stackDepthBb, tableSize)

pushFoldCharts
├── id (uuid, PK)
├── position (varchar)
├── stackDepthBb (int: 1-25)
├── tableSize (varchar: "6max", "9max")
├── action (varchar: "push", "fold")
├── ranges (jsonb: { "AA": "push", "AKs": "push", "72o": "fold", ... })
├── source (varchar)
├── createdAt (timestamp)
└── updatedAt (timestamp)
Composite index: (position, stackDepthBb, tableSize)
```

**Test:** Schema pushes without error. Query returns empty results.

**Step 1:** Write schema in `apps/api/src/db/schema.ts`
**Step 2:** Run `bun run db:push` to apply
**Step 3:** Verify tables exist via Drizzle Studio or query
**Step 4:** Commit

### Task 1.2: Curate Seed Data

Build the initial preflop range dataset from public GTO sources.

**Create:**
- `apps/api/src/db/seed/preflop-ranges.ts` — opening and facing-open ranges
- `apps/api/src/db/seed/push-fold-charts.ts` — short-stack push/fold data
- `apps/api/src/db/seed/index.ts` — seed runner

**Scope for MVP (prioritized):**

Opening ranges (highest priority — most common query):
- 8 positions × 3 key stack depths (20BB, 40BB, 100BB) × 2 table sizes = 48 tables
- Expand to all 9 stack depths later

Facing opens (second priority):
- 6 key matchups (vs UTG, vs CO, vs BTN from each later position) × 3 stack depths × 2 table sizes = ~72 tables
- Expand remaining position combos later

Push/fold charts (third priority):
- 8 positions × 5 key depths (5, 8, 10, 15, 20 BB) × 2 table sizes = 80 charts

**MVP total: ~200 tables** (not 800-1000). Start small, expand as needed.

**Data sources:**
- Published GTO charts (Upswing, RYE, PokerStrategy — widely published standard ranges)
- Push/fold charts are mathematically solved and freely available
- Cross-reference multiple sources for accuracy

**Format per range table:**
```json
{
  "AA":  { "raise": 1.0 },
  "AKs": { "raise": 1.0 },
  "AKo": { "raise": 1.0 },
  "AQs": { "raise": 1.0 },
  "AQo": { "raise": 0.85, "fold": 0.15 },
  "72o": { "fold": 1.0 }
}
```

All 169 hand classes represented in each table. Actions sum to 1.0.

**Test:** Seed script runs. Query a known range (e.g., BTN open 100BB 6max) returns expected data.

**Step 1:** Create seed data files with curated ranges
**Step 2:** Write seed runner that inserts into DB
**Step 3:** Add `db:seed` script to package.json
**Step 4:** Run seed, verify with test query
**Step 5:** Commit

### Task 1.3: GTO Lookup Service

Service layer for querying preflop ranges.

**Create:**
- `apps/api/src/services/gto-service.ts`
- `apps/api/test/services/gto-service.spec.ts`

**Functions:**

```typescript
lookupPreflopRange(position, scenario, stackDepthBb, tableSize)
  → { ranges, confidence, matchType: "exact" | "interpolated" }

lookupPushFold(position, stackDepthBb, tableSize)
  → { ranges, confidence }

getHandRecommendation(hand, position, scenario, stackDepthBb, tableSize)
  → { action, frequency, alternatives }
```

**Stack interpolation:** If user asks for 22BB but we have 20BB and 25BB, find nearest bucket. Return `matchType: "interpolated"` with lower confidence.

**Test cases:**
- Exact match lookup returns correct range
- Nearest-bucket interpolation works
- Unknown position/scenario returns null with helpful message
- `getHandRecommendation("AKs", "BTN", "open", 20, "6max")` returns `{ action: "raise", frequency: 1.0 }`

**Step 1:** Write failing tests for `lookupPreflopRange`
**Step 2:** Implement service
**Step 3:** Write failing tests for `getHandRecommendation`
**Step 4:** Implement
**Step 5:** Write failing tests for `lookupPushFold`
**Step 6:** Implement
**Step 7:** All tests pass, commit

---

## Phase 2: Claude Integration

Single Claude call with tool use for the entire ask-and-answer flow.

### Task 2.1: Anthropic SDK Setup

**Install:** `@anthropic-ai/sdk` in `apps/api`

**Create:**
- `apps/api/src/services/claude-service.ts` — Claude API client and tool definitions
- `apps/api/test/services/claude-service.spec.ts`

**Environment:**
- `ANTHROPIC_API_KEY` in `.env`

**Step 1:** Install SDK, add env var
**Step 2:** Create Claude client wrapper
**Step 3:** Commit

### Task 2.2: Tool Definitions

Define the tools Claude can call during a conversation.

**Tools:**

```typescript
lookup_preflop_range
  Input: { position, scenario, stack_depth_bb, table_size }
  Output: { ranges (top 20 hands with frequencies), match_type, confidence }

lookup_push_fold
  Input: { position, stack_depth_bb, table_size }
  Output: { ranges (push/fold for all 169 hands), confidence }

get_hand_recommendation
  Input: { hand, position, scenario, stack_depth_bb, table_size }
  Output: { recommended_action, frequency, ev_comparison, alternatives }
```

These tools map directly to the GTO service functions from Task 1.3. The Claude service calls the GTO service when Claude invokes a tool.

**Step 1:** Define tool schemas in claude-service.ts
**Step 2:** Implement tool dispatch (tool call → gto-service function → result)
**Step 3:** Commit

### Task 2.3: System Prompt

**Create:**
- `apps/api/src/prompts/system.ts` — system prompt for the GTO coach

**System prompt (draft):**

```
You are a GTO poker coach. Players ask you questions about poker strategy,
and you answer using real solver data from your tools.

RULES:
- ALWAYS use your tools to look up GTO data before answering strategy questions.
- NEVER invent frequencies, percentages, or EV numbers. Every number must come
  from a tool result.
- Explain WHY the solver recommends each action using poker concepts
  (position, stack depth, equity, ICM, range advantage).
- If the data confidence is "interpolated", mention that the answer is
  approximate for the exact stack depth.
- If you can't find data for a scenario, say so honestly. Don't guess.
- Be concise but thorough. Lead with the recommendation, then explain.
- For mixed strategies (e.g., raise 70%, call 30%), explain both sides.
- Adjust explanation depth to the question's complexity.
- Use standard poker notation (positions: UTG, MP, CO, BTN, SB, BB;
  hands: AKs, AKo, AA; stacks in BB).
```

**Test:** Prompt renders correctly with variable substitution. Unit test only — no Claude call.

**Step 1:** Write system prompt
**Step 2:** Commit

### Task 2.4: Query Orchestration

The main flow: receive user question → call Claude with tools → handle tool calls → return response.

**Create:**
- `apps/api/src/services/query-service.ts`
- `apps/api/test/services/query-service.spec.ts`

**Flow:**

```typescript
async function handleQuery(question: string): Promise<QueryResponse> {
  // 1. Call Claude with system prompt + user question + tool definitions
  // 2. Claude may call tools — execute them against gto-service
  // 3. Return tool results to Claude
  // 4. Claude generates final response
  // 5. Return { answer, toolsUsed, confidence, tokensUsed }
}
```

**Tool call loop:** Claude's response may contain `tool_use` blocks. For each:
1. Parse tool name and input
2. Call the matching gto-service function
3. Collect results
4. Send tool results back to Claude as `tool_result` messages
5. Get Claude's final text response

**Test:** Mock the Anthropic SDK to simulate tool-use responses. Verify:
- Tool calls are dispatched to the correct gto-service function
- Tool results are formatted correctly for Claude
- Final response is extracted from Claude's message
- Token usage is tracked

**Step 1:** Write failing tests (mocked Claude)
**Step 2:** Implement query orchestration
**Step 3:** Tests pass
**Step 4:** Manual integration test with real Claude API
**Step 5:** Commit

### Task 2.5: Query Route

**Create:**
- `apps/api/src/routes/query.ts` — `POST /query`

**Endpoint:**

```
POST /query
Body: { question: string }
Response: {
  answer: string,
  confidence: "high" | "medium" | "low",
  toolsUsed: string[],
  tokensUsed: number,
  responseTimeMs: number
}
```

No auth required for Milestone 1. Add auth later.

**Test:** Integration test hitting the real route with a mocked Claude service.

**Step 1:** Write failing route test
**Step 2:** Implement route
**Step 3:** Register route in index.ts
**Step 4:** Tests pass
**Step 5:** Manual end-to-end test: `curl -X POST localhost:8080/query -d '{"question":"Should I open AKs from the CO at 25BB in a 6max tournament?"}'`
**Step 6:** Commit

---

## Phase 3: Expo Mobile App

Build the mobile frontend. Chat interface, Expo Router, web export for dev.

### Task 3.1: Expo Project Setup

**Create:**
- `apps/mobile/` — Expo project

**Setup:**
```bash
cd apps
npx create-expo-app mobile --template blank-typescript
```

**Configure:**
- Expo Router (file-based navigation)
- `@mako/shared` workspace dependency for shared types
- Web export enabled (for browser-based development)
- API client pointing to `http://localhost:8080`

**Screens (file-based routing):**
```
app/
├── _layout.tsx        (root layout)
├── index.tsx          (chat screen — main screen)
└── settings.tsx       (future: presets, account)
```

**Test:** App launches in web browser and iOS simulator. Shows placeholder text.

**Step 1:** Create Expo project
**Step 2:** Configure Expo Router
**Step 3:** Configure workspace dependency on @mako/shared
**Step 4:** Enable web export
**Step 5:** Verify launch in browser + simulator
**Step 6:** Commit

### Task 3.2: API Client

**Create:**
- `apps/mobile/src/api/client.ts` — HTTP client for the backend

**Functions:**

```typescript
async function askQuestion(question: string): Promise<QueryResponse>
// POST /query with the question, return parsed response
```

Keep it minimal. No auth, no token management yet.

**Test:** Mock fetch, verify request/response handling.

**Step 1:** Write API client
**Step 2:** Write test
**Step 3:** Commit

### Task 3.3: Chat Interface

The primary (and only) screen for Milestone 1.

**Create:**
- `apps/mobile/app/index.tsx` — chat screen
- `apps/mobile/src/components/ChatMessage.tsx` — message bubble
- `apps/mobile/src/components/ChatInput.tsx` — text input + send button

**UI:**
- `FlatList` of messages (user messages + assistant responses)
- Text input at the bottom with a send button
- Loading indicator while waiting for response
- Error display if query fails
- Clean, minimal design — no poker table, no fancy graphics

**Behavior:**
1. User types question, taps send
2. User message appears in chat
3. Loading indicator shows
4. API response arrives, assistant message appears
5. Scroll to bottom

**Test:** Component renders, sends message on submit, displays response.

**Step 1:** Build ChatMessage component
**Step 2:** Build ChatInput component
**Step 3:** Build chat screen with state management
**Step 4:** Connect to API client
**Step 5:** Test full flow in browser
**Step 6:** Test in iOS simulator
**Step 7:** Commit

### Task 3.4: Response Formatting

Format Claude's responses nicely in the chat.

**Create:**
- `apps/mobile/src/components/ResponseCard.tsx` — structured response display

**Display:**
- Recommendation prominently (e.g., "**3-bet all-in** (92% of the time)")
- Explanation text below
- Confidence badge (high/medium/low)
- Subtle metadata (response time, data source)

**Step 1:** Build ResponseCard component
**Step 2:** Integrate into chat flow
**Step 3:** Commit

---

## Phase 4: Auth & Session Presets

Layer on user accounts and game context persistence.

### Task 4.1: Mobile Auth

**Create:**
- `apps/mobile/app/login.tsx` — login/register screen
- `apps/mobile/src/api/auth.ts` — auth API calls
- `apps/mobile/src/stores/auth-store.ts` — token storage (expo-secure-store)

**Flow:**
- Launch → check for stored token → valid? go to chat : show login
- Login/register → store JWT → navigate to chat
- All API calls include `Authorization: Bearer <token>` header

Auth routes already exist in the backend (`POST /auth/register`, `/auth/login`, `GET /auth/me`).

**Step 1:** Build login screen
**Step 2:** Build auth store with secure token storage
**Step 3:** Add auth header to API client
**Step 4:** Add auth guard to chat screen
**Step 5:** Test full auth flow
**Step 6:** Commit

### Task 4.2: Session Presets

Let users configure game context once so every question inherits it.

**Backend:**

Add to schema:
```
sessionPresets
├── id (uuid, PK)
├── userId (uuid, FK → users)
├── name (varchar: "My Weekly MTT")
├── gameType (varchar: "tournament", "cash")
├── tableSize (varchar: "6max", "9max")
├── defaultStackBb (int, nullable)
├── isActive (boolean, default false)
├── createdAt (timestamp)
└── updatedAt (timestamp)
```

**Endpoints:**
- `POST /presets` — create preset
- `GET /presets` — list user's presets
- `PUT /presets/:id` — update
- `DELETE /presets/:id` — delete
- `POST /presets/:id/activate` — set as active

**Mobile:**
- Settings screen with preset management
- Active preset shown at top of chat screen
- Active preset context injected into Claude's system prompt:
  "The player is in a [tournament/cash] [6max/9max] game with a default stack of [X]BB."

**Step 1:** Add schema + migration
**Step 2:** Build preset service (TDD)
**Step 3:** Build preset routes (TDD)
**Step 4:** Build mobile preset UI
**Step 5:** Inject active preset into query flow
**Step 6:** Test end-to-end
**Step 7:** Commit

### Task 4.3: Query History

Persist past questions and answers.

**Backend:**

Add to schema:
```
queryHistory
├── id (uuid, PK)
├── userId (uuid, FK → users)
├── question (text)
├── answer (text)
├── confidence (varchar)
├── toolsUsed (jsonb)
├── tokensUsed (int)
├── responseTimeMs (int)
├── createdAt (timestamp)
└── bookmarked (boolean, default false)
```

**Endpoints:**
- `GET /history` — paginated list
- `POST /history/:id/bookmark` — toggle bookmark

**Mobile:**
- History tab or section in settings
- Tap to view full question + answer

**Step 1:** Add schema
**Step 2:** Save queries in query-service after successful response
**Step 3:** Build history routes (TDD)
**Step 4:** Build mobile history UI
**Step 5:** Commit

---

## Phase 5: Polish & Ship

### Task 5.1: Streaming Responses

Stream Claude's response for better perceived latency.

- Use Claude's streaming API (`stream: true`)
- SSE from backend to mobile
- Show text appearing word-by-word in the chat
- Target: first meaningful content in < 2 seconds

### Task 5.2: Error Handling

- Claude API failures → friendly error message + retry button
- Network errors → offline state indicator
- Unparseable questions → Claude handles gracefully (it's good at this)
- Rate limiting → free tier: 10 queries/day, display remaining

### Task 5.3: Expand Range Data

- Fill in remaining stack depths (all 9 buckets)
- Add more facing-open position combinations
- Add squeeze scenarios
- Add blind defense ranges
- Target: 500+ tables

### Task 5.4: Beta Testing

- TestFlight for iOS
- Internal Testing for Android
- Expo web deploy for browser testing
- Validate accuracy with real poker questions (50+ scenarios)
- Iterate on system prompt based on real usage

---

## Phase Order & Dependencies

```
Phase 1: GTO Data Foundation
  1.1 Schema ─────► 1.2 Seed Data ─────► 1.3 Lookup Service
                                                  │
Phase 2: Claude Integration                       │
  2.1 SDK Setup ──► 2.2 Tools ──► 2.3 Prompt ──► 2.4 Orchestration ──► 2.5 Route
                                                                            │
                                        ┌───────────────────────────────────┘
                                        │
Phase 3: Expo Mobile App               │
  3.1 Setup ──► 3.2 API Client ──► 3.3 Chat UI ──► 3.4 Response Card
                                        │
                              *** MILESTONE 1: End-to-end works ***
                                        │
Phase 4: Auth & Presets                 │
  4.1 Auth ──► 4.2 Presets ──► 4.3 History

Phase 5: Polish & Ship
  5.1 Streaming ──► 5.2 Errors ──► 5.3 More Data ──► 5.4 Beta
```

Phases 1 and 2 are sequential (2 depends on 1). Phase 3 can partially overlap with Phase 2 (mobile setup while Claude integration is being built). Phase 4 layers on top. Phase 5 is polish.

## Success Criteria

- [ ] Ask "Is AQo a 3-bet from the CO vs UTG open at 20BB in a tournament?" → correct, explained answer
- [ ] All numbers in the response come from the database, not hallucinated
- [ ] Response time < 5 seconds
- [ ] Works in browser (Expo web), iOS simulator, Android emulator
- [ ] Can save and switch session presets
- [ ] Handles the 50 most common preflop questions accurately

## Key Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Claude calls | Single call with tool use | Simpler, lower latency, less orchestration |
| GTO data source | Curated from public sources | Solver can't generate multi-player ranges; curated is faster and accurate enough |
| Initial data scope | ~200 tables (not 800) | Start small, validate, expand |
| Mobile framework | Expo with web export | Build mobile from day 1, use browser for fast dev |
| Two-call vs one-call | One call with tool use | Can split later if parse accuracy is a problem |
| Auth for Milestone 1 | Skip | Get the core loop working first |
| Streaming for Milestone 1 | Skip | Add in Phase 5 |

## Risks

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Claude hallucinates strategy numbers | Medium | High | System prompt is strict; tools provide all numbers; test with real queries |
| Curated data has errors | Low | High | Cross-reference multiple sources; start with well-known standard ranges |
| Claude misinterprets the question | Medium | Medium | Tool use forces structured lookups; can add parse validation later |
| Expo web doesn't match native feel | Low | Low | Web is for dev; native is the product |
| Claude API costs | Medium | Medium | Track tokens per query; optimize prompt length; cache if needed |

## Open Questions

- Model choice: Sonnet 4 (fast, cheap) vs Opus (better reasoning)? Start with Sonnet, upgrade if quality is insufficient.
- How to handle questions outside preflop scope? Claude should say "I only cover preflop strategy for now" gracefully.
- Conversation memory: Should Claude remember previous questions in a session? Start without, add if users expect it.
