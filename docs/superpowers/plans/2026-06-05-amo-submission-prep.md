# AMO Submission Prep Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make the extension review-ready for the Firefox Add-ons (AMO) submission by fixing the one real reliability bug (malformed-JSON extraction), giving the deterministic search plumbing a fast regression net, and writing the reviewer-facing materials.

**Architecture:** Extract the pure CourtListener cascade helpers out of `background.js` into a new `search.js` module that loads as a classic script in the extension *and* is `require()`-able by Node's built-in test runner (dual-mode export shim). With that net in place, delete the dead duplicate `buildCLSearchURL` and convert `extractCaseInfo` from prompt-engineered JSON to Anthropic forced tool use (read the parsed `tool_use.input` block instead of `JSON.parse`-ing model text). Then settle the `<all_urls>` permission question and write the reviewer notes + privacy policy.

**Tech stack:** Firefox WebExtension MV2, plain JavaScript, **no build step, no package manager**. Tests use Node's built-in `node --test` runner and `node:assert` — zero dependencies, no `package.json` required. Claude is called via raw `fetch` to `api.anthropic.com` (no SDK).

---

## Why this plan deviates from the skill's default TDD-with-a-runner

`CLAUDE.md` states this project has **no build step, no package manager, no tests**, and verifies changes by **manual runs against the `docs/TESTS.md` corpus** (real-world articles, live Claude + live CourtListener). Project instructions override the skill's default. So:

- For the **pure search helpers** (`buildCLSearchURL`, `buildSearchPlan`, `rerankByDate`) we *do* introduce real automated tests via `node --test` — these are pure functions and the net is high-value and zero-dependency.
- For everything that touches the **network, the model, or the browser** (extraction accuracy, the search cascade end-to-end, message passing), verification stays manual via `docs/TESTS.md`. Those are eval/integration concerns that unit tests can't meaningfully cover, and faking them would only test the fakes.

DOM extraction (`content.js`), popup rendering, and message-passing tests are explicitly **out of scope** for this plan — that code isn't otherwise changing this cycle. See "Deferred" at the end.

---

## File structure

| File | Change | Responsibility after this plan |
| --- | --- | --- |
| `search.js` | **Create** | Pure CourtListener query construction: `CL_BASE`, `buildCLSearchURL`, `buildSearchPlan`, `rerankByDate`. Dual-mode: classic script in the extension, CommonJS module in Node. |
| `tests/search.test.js` | **Create** | `node --test` assertions over the pure helpers. |
| `background.js` | **Modify** | Loses `CL_BASE`, both `buildCLSearchURL` defs, and `rerankByDate` (moved to `search.js`). `searchCourtListener` becomes a thin I/O loop over `buildSearchPlan(info)`. `extractCaseInfo` switches to forced tool use. |
| `manifest.json` | **Modify** | `background.scripts` → `["search.js", "background.js"]`; version bump. |
| `docs/SUBMISSION.md` | **Create** | Reviewer notes: test steps, known-good URL, data-flow statement, permission justification. |
| `PRIVACY.md` | **Create** | Short privacy policy (data goes only to Anthropic + CourtListener; key local-only; no telemetry). |
| `docs/TESTS.md` | **Modify** | Update "Last observed" lines for the Fivehouse entry after the tool-use refactor. |

---

## Task 0: Preflight — start from a known state

**Files:**
- Inspect: `background.js` (uncommitted change present per `git status`)

- [ ] **Step 1: Review the uncommitted change**

Run: `git -C /Users/fordon.4/Projects/the-missing-link diff background.js`
Expected: see what the working-tree `M background.js` contains so the refactor builds on a understood base.

- [ ] **Step 2: Decide commit-or-keep**

If the diff is a finished, sensible change, commit it on a branch before starting:

```bash
git -C /Users/fordon.4/Projects/the-missing-link checkout -b amo-submission-prep
git -C /Users/fordon.4/Projects/the-missing-link add background.js
git -C /Users/fordon.4/Projects/the-missing-link commit -m "wip: pre-submission baseline for background.js"
```

If it's incomplete, integrate or stash it before proceeding. Do **not** start Task 1 with an unexplained dirty tree.

- [ ] **Step 3: Confirm Node is available for the test runner**

Run: `node --version`
Expected: `v18.x` or newer (built-in `node --test` and `node:test`). If absent, install Node before Task 2 (the extension itself does not depend on Node — this is dev-only).

---

## Task 1: Extract pure search helpers into `search.js` (behavior-preserving) + delete dead code

This task **also accomplishes the dead-`buildCLSearchURL` deletion**: we move only the second (real, `strategy`-aware) definition into `search.js`; the first (dead) definition is simply not carried over.

**Files:**
- Create: `search.js`
- Modify: `background.js:9` (remove `CL_BASE`), `background.js:105-185` (remove both `buildCLSearchURL`), `background.js:197-220` (remove `rerankByDate`), `background.js:222-283` (rewrite `searchCourtListener`)
- Modify: `manifest.json:33-36` (`background.scripts`)

- [ ] **Step 1: Create `search.js`**

```javascript
// Pure CourtListener query construction, factored out of background.js so it
// can be unit-tested under Node (node --test) without the browser or network.
//
// Dual-mode: in the extension this loads as a classic background script (its
// top-level `const`/`function` declarations join the shared background global
// scope, so background.js — loaded AFTER this file — can call them directly).
// Under Node the `module.exports` block at the bottom makes the same functions
// require()-able. The `module` guard is never truthy in the browser.

const CL_BASE = "https://www.courtlistener.com";

function buildCLSearchURL(info, type, strategy = "strict") {
  // type: "o" (opinions) or "r" (RECAP dockets)
  // strategy:
  //   "strict"             — case_name + court + docket + citation
  //   "loose"              — drop the court filter (in case court_id is wrong)
  //   "appellate_freetext" — opinions only: free-text q from parties +
  //                          query_hints, plus court and date filters.
  //                          Catches consolidated cases where the appellate
  //                          caption differs from the article's framing
  //                          (e.g., "Las Americas v. Paxton" → "United
  //                          States v. State of Texas" on appeal).
  //   "free"               — free-text q= only, last-ditch
  // Returns null when the strategy has no useful query to build (caller
  // skips null URLs).
  const params = new URLSearchParams();
  params.set("type", type);
  params.set("order_by", "score desc");

  if (strategy === "free") {
    const q =
      info.case_name ||
      (info.query_hints && info.query_hints[0]) ||
      (info.parties || []).join(" ");
    if (q) params.set("q", q);
    return `${CL_BASE}/api/rest/v4/search/?${params.toString()}`;
  }

  if (strategy === "appellate_freetext") {
    const queryParts = [];
    if (info.parties && info.parties.length > 0) queryParts.push(...info.parties.slice(0, 4));
    if (info.query_hints && info.query_hints.length > 0) queryParts.push(...info.query_hints.slice(0, 2));
    if (queryParts.length === 0 && info.case_name) queryParts.push(info.case_name);
    if (queryParts.length === 0) return null;
    params.set("q", queryParts.join(" "));
    if (info.court_id) params.set("court", info.court_id);
    // Date filter: prefer the explicit decision date (tight window),
    // else fall back to the year hint (looser).
    if (info.date_decided) {
      const d = new Date(info.date_decided);
      if (!isNaN(d.getTime())) {
        d.setDate(d.getDate() - 30);
        params.set("filed_after", d.toISOString().slice(0, 10));
      }
    } else if (info.date_filed_year) {
      params.set("filed_after", `${info.date_filed_year - 1}-01-01`);
    }
    return `${CL_BASE}/api/rest/v4/search/?${params.toString()}`;
  }

  if (info.case_name) params.set("case_name", info.case_name);
  if (info.docket_number) params.set("docket_number", info.docket_number);
  if (strategy === "strict" && info.court_id) params.set("court", info.court_id);
  if (info.citation && type === "o") params.set("citation", info.citation);

  // If nothing structured landed in params beyond type/order_by, fall back to q.
  const keys = [...params.keys()];
  if (!keys.includes("case_name") && !keys.includes("docket_number") && !keys.includes("citation")) {
    const q = (info.query_hints && info.query_hints[0]) || (info.parties || []).join(" ");
    if (q) params.set("q", q);
  }
  return `${CL_BASE}/api/rest/v4/search/?${params.toString()}`;
}

function buildSearchPlan(info) {
  // Pure planning step extracted from searchCourtListener. Returns the ordered,
  // de-duplicated list of { type, strategy, url } the caller should try in
  // order until one returns results.
  //
  // type order: RECAP-first when Claude flagged a trial-court matter (or a
  // docket number is present), opinions-first otherwise.
  // strategy axis within each type: strict (court filter) → loose (no court
  // filter, in case court_id was guessed wrong) → free-text last-ditch; plus an
  // opinions-only appellate free-text pass for consolidated-caption cases.
  const prefersRecap =
    info.document_type === "docket" ||
    info.document_type === "order" ||
    info.document_type === "complaint" ||
    Boolean(info.docket_number);
  const typeOrder = prefersRecap ? ["r", "o"] : ["o", "r"];

  const attempts = [];
  for (const t of typeOrder) {
    for (const s of ["strict", "loose"]) {
      attempts.push({ type: t, strategy: s });
    }
    if (t === "o") {
      attempts.push({ type: "o", strategy: "appellate_freetext" });
    }
  }
  attempts.push({ type: "r", strategy: "free" });
  attempts.push({ type: "o", strategy: "free" });

  // Build URLs, skipping strategies that produced nothing useful, and dedup
  // identical URLs (strict/loose collapse when court_id is null).
  const seen = new Set();
  const plan = [];
  for (const { type, strategy } of attempts) {
    const url = buildCLSearchURL(info, type, strategy);
    if (!url) continue;
    if (seen.has(url)) continue;
    seen.add(url);
    plan.push({ type, strategy, url });
  }
  return plan;
}

function rerankByDate(results, year) {
  // Why: CourtListener's BM25 ranks by text relevance, so an old docket with
  // a similar caption and lots of activity can outrank the newly-filed case
  // an article is actually about. Re-rank by year proximity to the article's
  // hint, breaking ties with original BM25 order. Cases at or after the
  // article's year are preferred (suits get coverage near filing); older
  // cases get a per-year-distance penalty. Pure re-rank, no exclusion — if
  // the hint is wrong we degrade to the original order rather than miss.
  if (!year || !Array.isArray(results) || results.length < 2) return results;
  const scored = results.map((r, i) => {
    const filedYear = r.dateFiled ? parseInt(r.dateFiled.slice(0, 4), 10) : null;
    let distance;
    if (filedYear === null || Number.isNaN(filedYear)) {
      distance = Number.POSITIVE_INFINITY;
    } else if (filedYear >= year) {
      distance = filedYear - year;
    } else {
      distance = (year - filedYear) * 2 + 0.5;
    }
    return { r, distance, originalIndex: i };
  });
  scored.sort((a, b) => a.distance - b.distance || a.originalIndex - b.originalIndex);
  return scored.map((s) => s.r);
}

// Node-only: expose the helpers to the test runner. Never truthy in the browser.
if (typeof module !== "undefined" && module.exports) {
  module.exports = { CL_BASE, buildCLSearchURL, buildSearchPlan, rerankByDate };
}
```

- [ ] **Step 2: Remove `CL_BASE` from `background.js`**

Delete line 9:

```javascript
const CL_BASE = "https://www.courtlistener.com";
```

(`CL_BASE` now lives in `search.js`, which loads first and shares the background global scope. Re-declaring it here with `const` would throw a redeclaration `SyntaxError`.)

- [ ] **Step 3: Remove both `buildCLSearchURL` definitions from `background.js`**

Delete the entire block from the first definition's comment header (line 105, `function buildCLSearchURL(info, type) {`) through the close of the second definition (line 185). Both are gone — the second moved to `search.js`, the first was dead code.

- [ ] **Step 4: Remove `rerankByDate` from `background.js`**

Delete lines 197-220 (the whole `function rerankByDate(...) { ... }`). It now lives in `search.js`.

- [ ] **Step 5: Rewrite `searchCourtListener` in `background.js` to use the plan**

Replace the entire `searchCourtListener` function body (lines 222-283) with:

```javascript
async function searchCourtListener(info) {
  // Try the planned (type, strategy) URLs in order until one returns results.
  // The ordering/dedup logic lives in buildSearchPlan (pure, unit-tested);
  // this function is just the I/O loop. `tried` counts URLs actually fetched,
  // matching the old triedURLs.length the popup renders ("across N tries").
  const plan = buildSearchPlan(info);
  let tried = 0;
  for (const { type, strategy, url } of plan) {
    tried++;
    const data = await fetchCLSearch(url);
    if (data && data.results && data.results.length > 0) {
      // Re-rank RECAP by year proximity (skip for opinions — old opinions are
      // routinely discussed in articles long after they come down).
      const ranked =
        type === "r" ? rerankByDate(data.results, info.date_filed_year) : data.results;
      return { type, strategy, results: ranked.slice(0, 5), query_url: url, tried };
    }
  }
  return { type: null, strategy: null, results: [], query_url: null, tried };
}
```

(`fetchCLSearch` stays in `background.js` — it does network I/O and isn't unit-tested.)

- [ ] **Step 6: Add `search.js` to the manifest, ahead of `background.js`**

In `manifest.json`, change the `background` block (lines 33-36):

```json
  "background": {
    "scripts": ["search.js", "background.js"],
    "persistent": false
  },
```

- [ ] **Step 7: Reload and verify behavior is unchanged (manual)**

1. `about:debugging#/runtime/this-firefox` → **Reload** the extension (manifest + background changed → full reload required).
2. Open the background console via the **Inspect** link; confirm **no load errors** (a redeclaration error here means Step 2 wasn't done).
3. Run the **Dean Blundell / Loomer v. Maher** entry from `docs/TESTS.md` (whole page, click the toolbar button). Expected: same SDNY RECAP result as before — this is the "if this regresses, something fundamental broke" canary.
4. Run the **Guardian / Louisiana v. Callais** entry (opinions-index control). Expected: the correct SCOTUS opinion.

Expected: both behave exactly as the pre-refactor build. This is a behavior-preserving move; the tests in Task 2 lock it in.

- [ ] **Step 8: Commit**

```bash
git -C /Users/fordon.4/Projects/the-missing-link add search.js background.js manifest.json
git -C /Users/fordon.4/Projects/the-missing-link commit -m "Extract pure CL search helpers into search.js; drop dead buildCLSearchURL

Co-Authored-By: Claude Opus 4.8 (1M context) <noreply@anthropic.com>"
```

---

## Task 2: Add a `node --test` suite over the pure helpers

**Files:**
- Create: `tests/search.test.js`

- [ ] **Step 1: Write the test file**

```javascript
const { test } = require("node:test");
const assert = require("node:assert/strict");
const { buildCLSearchURL, buildSearchPlan, rerankByDate, CL_BASE } = require("../search.js");

function paramsOf(url) {
  return new URL(url).searchParams;
}

// ---- buildCLSearchURL ----

test("strict uses case_name + court filter + docket", () => {
  const url = buildCLSearchURL(
    { case_name: "Loomer v. Maher", court_id: "nysd", docket_number: "1:24-cv-01" },
    "r",
    "strict"
  );
  const p = paramsOf(url);
  assert.equal(p.get("type"), "r");
  assert.equal(p.get("case_name"), "Loomer v. Maher");
  assert.equal(p.get("court"), "nysd");
  assert.equal(p.get("docket_number"), "1:24-cv-01");
});

test("loose drops the court filter", () => {
  const info = { case_name: "Loomer v. Maher", court_id: "nysd" };
  assert.equal(paramsOf(buildCLSearchURL(info, "r", "loose")).has("court"), false);
  assert.equal(paramsOf(buildCLSearchURL(info, "r", "strict")).get("court"), "nysd");
});

test("citation is only applied to the opinions index", () => {
  const info = { case_name: "X v. Y", citation: "600 U.S. 123" };
  assert.equal(paramsOf(buildCLSearchURL(info, "o", "strict")).get("citation"), "600 U.S. 123");
  assert.equal(paramsOf(buildCLSearchURL(info, "r", "strict")).has("citation"), false);
});

test("free falls back to q= from case_name/hints/parties", () => {
  const p = paramsOf(buildCLSearchURL({ parties: ["Alice", "Bob"] }, "r", "free"));
  assert.equal(p.get("q"), "Alice Bob");
});

test("appellate_freetext returns null when there is nothing to query", () => {
  assert.equal(buildCLSearchURL({}, "o", "appellate_freetext"), null);
});

test("appellate_freetext builds q from parties + hints and adds a date floor", () => {
  const url = buildCLSearchURL(
    { parties: ["United States", "State of Texas"], query_hints: ["SB4"], date_filed_year: 2024 },
    "o",
    "appellate_freetext"
  );
  const p = paramsOf(url);
  assert.match(p.get("q"), /United States/);
  assert.equal(p.get("filed_after"), "2023-01-01");
});

// ---- buildSearchPlan ----

test("a docket number forces RECAP-first ordering", () => {
  const plan = buildSearchPlan({ case_name: "X v. Y", docket_number: "1:24-cv-01" });
  assert.equal(plan[0].type, "r");
});

test("an opinion routes opinions-first", () => {
  const plan = buildSearchPlan({ case_name: "X v. Y", document_type: "opinion" });
  assert.equal(plan[0].type, "o");
});

test("appellate_freetext only appears for the opinions index", () => {
  const plan = buildSearchPlan({ case_name: "X v. Y", document_type: "opinion" });
  for (const step of plan) {
    if (step.strategy === "appellate_freetext") assert.equal(step.type, "o");
  }
});

test("identical URLs are de-duplicated (strict/loose collapse when court_id is null)", () => {
  const plan = buildSearchPlan({ case_name: "X v. Y", document_type: "opinion" });
  const urls = plan.map((s) => s.url);
  assert.equal(urls.length, new Set(urls).size);
});

// ---- rerankByDate ----

test("fewer than two results passes through untouched", () => {
  const one = [{ dateFiled: "2018-01-01" }];
  assert.deepEqual(rerankByDate(one, 2024), one);
});

test("a case at/after the hint year outranks an older one", () => {
  const ranked = rerankByDate(
    [{ dateFiled: "2018-01-01" }, { dateFiled: "2024-01-01" }],
    2024
  );
  assert.equal(ranked[0].dateFiled, "2024-01-01");
});
```

- [ ] **Step 2: Run the suite**

Run: `cd /Users/fordon.4/Projects/the-missing-link && node --test`
Expected: all tests pass (e.g. `# pass 12`, `# fail 0`). No dependencies installed, no `package.json` created.

- [ ] **Step 3: Commit**

```bash
git -C /Users/fordon.4/Projects/the-missing-link add tests/search.test.js
git -C /Users/fordon.4/Projects/the-missing-link commit -m "Add node --test suite over pure CL search helpers

Co-Authored-By: Claude Opus 4.8 (1M context) <noreply@anthropic.com>"
```

---

## Task 3: Convert `extractCaseInfo` to Anthropic forced tool use

This is BACKLOG #3 — the one real pre-submission reliability fix. We stop `JSON.parse`-ing model text and instead read the already-parsed `tool_use.input` block, which structurally eliminates the unquoted-enum / code-fence / parser-explosion failure class. We use **non-strict** forced tool use (`tool_choice` only, no `strict: true`) so it works identically across the three user-selectable models (Haiku 4.5 / Sonnet 4.6 / Opus 4.7) and avoids the strict-schema-subset constraints.

**Files:**
- Modify: `background.js:15-44` (`EXTRACT_SYSTEM` — slim it), `background.js:46-101` (`extractCaseInfo` — tool use)

- [ ] **Step 1: Replace `EXTRACT_SYSTEM` with a slimmed behavioral prompt**

The field-shape and per-field rules migrate into the tool's `input_schema` (Step 2). The system prompt keeps only the behavioral rules. Replace lines 15-44 with:

```javascript
const EXTRACT_SYSTEM = `You identify U.S. court cases discussed in news articles, blog posts, or other web pages.

Call the record_case_extraction tool exactly once with the identifiers you extract from the page text. Provide every field; use null where a value is genuinely unavailable.

ROUTING RULE (most consequential field): document_type controls which CourtListener index is searched (RECAP vs. Opinions), so get it right.
  - "opinion" ONLY for appellate or supreme-court published opinions (SCOTUS, circuit courts, state supreme courts).
  - "docket" / "order" / "complaint" for anything at a DISTRICT COURT or TRIAL level — including summary judgment rulings, orders, filings, and news stories about active litigation. If the judge is a district judge, it is NOT "opinion".
  - "unknown" if you genuinely can't tell.

If the page isn't about a specific case (a general news roundup, an opinion piece about the law in general, a marketing page), set is_case=false and leave the other fields null.

FOCUS PASSAGE: If the user message contains a "FOCUS PASSAGE" section in addition to "PAGE TEXT", the user has highlighted the specific passage they want resolved. The page may discuss multiple cases or orders; identify the ONE case the focus passage is about, not the page's most prominent case. Use the rest of the page as context to fill in details the focus passage leaves out (docket number, court, exact caption), but the case you identify must be the one the focus is describing. If the focus passage describes a different case than the page's main subject, go with the focus.`;
```

- [ ] **Step 2: Add the tool definition** (immediately after `EXTRACT_SYSTEM`, before `extractCaseInfo`)

```javascript
// Tool schema mirrors the old EXTRACT_SYSTEM JSON shape. Downstream code reads
// these field names as load-bearing (see CLAUDE.md). Forced tool use means the
// API returns this as a parsed object in a tool_use block — no text parsing,
// so malformed-JSON / unquoted-enum / code-fence failures are impossible.
const EXTRACT_TOOL = {
  name: "record_case_extraction",
  description: "Record the identifiers for the U.S. court case discussed on the page.",
  input_schema: {
    type: "object",
    properties: {
      is_case: { type: "boolean", description: "true if the page discusses a specific, identifiable court case" },
      confidence: { type: "string", enum: ["high", "medium", "low"] },
      case_name: {
        type: ["string", "null"],
        description: "Short CourtListener-style caption: \"Loomer v. Maher\", NOT \"Loomer v. Maher and HBO\". Use the two lead parties. If only one side is named, that's fine (\"United States v. Smith\"). When a government sues a government (U.S. v. a state, state v. U.S., one state v. another), use the entity name, NOT an individual official — \"United States v. State of New Jersey\", not \"United States v. Sherrill\" even if Governor Sherrill is a named co-defendant. Your best guess is better than null.",
      },
      parties: {
        type: ["array", "null"],
        items: { type: "string" },
        description: "all named parties: [\"Laura Loomer\", \"Bill Maher\", \"HBO\"]",
      },
      court: { type: ["string", "null"], description: "human form: \"M.D. Fla.\", \"S.D.N.Y.\", \"9th Cir.\", \"SCOTUS\"" },
      court_id: {
        type: ["string", "null"],
        description: "CourtListener court id, ONLY if you're confident. Leave null if unsure — a wrong court_id produces zero results. Examples: \"flmd\" (M.D. Fla.), \"nysd\" (S.D.N.Y.), \"cacd\" (C.D. Cal.), \"ca9\" (9th Cir.), \"scotus\" (SCOTUS).",
      },
      docket_number: { type: ["string", "null"], description: "e.g. \"5:24-cv-00625\" or \"23-1234\"" },
      citation: { type: ["string", "null"], description: "reporter citation like \"600 U.S. 123\" if given" },
      date_filed_year: { type: ["number", "null"] },
      date_decided: { type: ["string", "null"], description: "YYYY-MM-DD if the page states a ruling date" },
      judge: { type: ["string", "null"] },
      document_type: {
        type: "string",
        enum: ["opinion", "docket", "complaint", "order", "unknown"],
        description: "\"opinion\" ONLY for appellate/supreme-court published opinions. District/trial-court anything (orders, summary judgment, filings, active-litigation news) is docket/order/complaint, NOT opinion. \"unknown\" if unsure. Controls RECAP-vs-Opinions routing.",
      },
      query_hints: {
        type: "array",
        items: { type: "string" },
        description: "2-4 short strings you'd type into a legal search box to find this case",
      },
    },
    required: [
      "is_case", "confidence", "case_name", "parties", "court", "court_id",
      "docket_number", "citation", "date_filed_year", "date_decided", "judge",
      "document_type", "query_hints",
    ],
  },
};
```

- [ ] **Step 3: Rewrite the request + response handling in `extractCaseInfo`**

Keep the `userContent` construction (lines 51-64) unchanged. Replace the `fetch` body and the response-parsing block (lines 66-100) with:

```javascript
  const res = await fetch(ANTHROPIC_URL, {
    method: "POST",
    headers: {
      "content-type": "application/json",
      "x-api-key": apiKey,
      "anthropic-version": "2023-06-01",
      // Required for direct browser calls to the Anthropic API.
      "anthropic-dangerous-direct-browser-access": "true",
    },
    body: JSON.stringify({
      model,
      max_tokens: 1500,
      system: EXTRACT_SYSTEM,
      tools: [EXTRACT_TOOL],
      // Force the model to answer via the tool. The result arrives as a parsed
      // object in a tool_use block — we never JSON.parse model text.
      tool_choice: { type: "tool", name: "record_case_extraction" },
      messages: [{ role: "user", content: userContent }],
    }),
  });

  if (!res.ok) {
    const body = await res.text();
    throw new Error(`Claude API ${res.status}: ${body.slice(0, 300)}`);
  }
  const data = await res.json();
  const toolUse = (data.content || []).find(
    (b) => b.type === "tool_use" && b.name === "record_case_extraction"
  );
  if (!toolUse || !toolUse.input) {
    throw new Error(
      `Claude did not return a record_case_extraction tool call (stop_reason=${data.stop_reason})`
    );
  }
  return toolUse.input;
```

> Note: do **not** add `strict: true` to `EXTRACT_TOOL`. Forced `tool_choice` already returns valid parsed JSON (fixing the bug); `strict` adds a schema-subset constraint and per-model support variance we don't need and don't want to debug right before submission. If a future hardening pass wants guaranteed enum/required validation, evaluate `strict` then, against all three model tiers.

- [ ] **Step 4: Reload and verify the repro case is fixed (manual)**

This is BACKLOG #3's named repro. Per `docs/TESTS.md` → "Courthouse News — Fivehouse v. DoD":

1. Reload the extension (background changed).
2. Options → set model to **Haiku 4.5**.
3. Open `https://www.courthousenews.com/judge-rebukes-ex-doj-attorney-for-ai-generated-brief/`, select the focus passage `"A federal magistrate judge officially reprimanded a former federal prosecutor Tuesday for an error-filled brief he admitted to using generative artificial intelligence on."`, click the toolbar button.
4. Open the background console. Expected: **no** `Claude returned non-JSON` / `Claude did not return a tool call` error; the popup shows the E.D.N.C. *Fivehouse v. U.S. Department of Defense* docket (not "Something went wrong").

- [ ] **Step 5: Regression sweep across all three models (manual)**

Repeat the relevant `docs/TESTS.md` entries on **Haiku 4.5, Sonnet 4.6, and Opus 4.7**, switching the model in options between runs:

- **Guardian / Louisiana v. Callais** (opinions routing) → correct SCOTUS opinion.
- **Dean Blundell / Loomer** (RECAP routing) → SDNY docket.
- **Washington Post / Surgeon General nominee** (non-case) → `is_case=false` "No case detected" empty state.

Expected: each model returns a structured result with no extraction errors. (Accuracy differences between models on thin articles are pre-existing model-capability gaps, not regressions — see the Tangier entry; don't treat those as failures of this change.)

- [ ] **Step 6: Update `docs/TESTS.md`**

In the Fivehouse entry's **Last observed** list, add a dated line recording that after the tool-use refactor the unquoted-enum / parse-error failure mode no longer occurs on Haiku (and Sonnet/Opus), with today's date.

- [ ] **Step 7: Commit**

```bash
git -C /Users/fordon.4/Projects/the-missing-link add background.js docs/TESTS.md
git -C /Users/fordon.4/Projects/the-missing-link commit -m "Use Anthropic forced tool use for case extraction (kills malformed-JSON failures)

Co-Authored-By: Claude Opus 4.8 (1M context) <noreply@anthropic.com>"
```

---

## Task 4: Settle the `<all_urls>` content-script question (decision + justification)

**Recommendation: keep `<all_urls>`; do not narrow it.** Rationale, to be recorded for the reviewer:

`content.js` is registered declaratively at `<all_urls>` / `document_idle` **specifically because** it maintains the `lastSelection` cache via a `selectionchange` listener that must be live *before* the popup opens. Firefox's popup-open focus shuffle wipes `window.getSelection()` on some sites; the persistent listener is the only fallback. Narrowing to `activeTab` + programmatic injection would inject only at click time — after the focus shuffle may already have cleared the selection — regressing the toolbar-button-with-selection path on exactly those sites, with no automated test to catch it. For an imminent submission that trade is not worth it; the declarative content script has a legitimate technical justification, which is what reviewers want to see.

**Files:**
- (No code change.) This task produces the justification text consumed by Task 5.

- [ ] **Step 1: Confirm the analysis still holds**

Re-read `content.js:53-69` (the `lastSelection` cache + `selectionchange`/`mousedown` listeners) and `popup.js:296` (`tabs.sendMessage(GRAB_PAGE)`). Confirm the cache is the reason for declarative injection. If a future change has already removed the cache, revisit the narrow-it option; otherwise proceed with "keep + justify".

- [ ] **Step 2: Record the decision**

No file of its own — the justification paragraph above goes into `docs/SUBMISSION.md` (Task 5, Step 1, "Permissions" section). This task is just the explicit decision so it isn't silently skipped.

---

## Task 5: Write reviewer notes + privacy policy

**Files:**
- Create: `docs/SUBMISSION.md`
- Create: `PRIVACY.md`

- [ ] **Step 1: Create `docs/SUBMISSION.md`**

```markdown
# AMO submission — reviewer notes

Paste the "Notes for reviewer" section into the AMO submission form. The rest is
internal checklist.

## Notes for reviewer

This extension identifies the U.S. court case discussed on the current web page
(using the Anthropic Claude API) and links the user straight to it on
CourtListener. It cannot be exercised without an Anthropic API key.

**Test credentials:** A temporary Anthropic API key is provided in the private
reviewer field / below. Paste it into the extension's options page (toolbar icon
→ gear, or right-click the icon → Manage Extension → Preferences), choose any
model, and save. (We will revoke this key after review.)

**Steps to test:**
1. Install and open the options page; paste the provided API key; pick a model; save.
2. Open this known-good article (it names a case in plain text):
   https://www.theguardian.com/commentisfree/2026/apr/30/supreme-court-voting-rights-act-ruling
3. Click the toolbar icon ("Find on CourtListener").
4. The popup identifies the case and links to it on courtlistener.com.

(Some pages — e.g. video-led or heavily JavaScript-rendered pages — may show
"Page is empty"; that's expected and not a malfunction. The article above reads
cleanly.)

**Data flow (privacy):**
- The visible page text (capped at 20,000 chars) and any user text selection are
  sent ONLY to `api.anthropic.com`, to identify the case.
- The resulting case identifiers (name, docket number, court, citation) are sent
  ONLY to `www.courtlistener.com`, to find the matching record.
- The user's Anthropic API key is stored in `browser.storage.local` and is sent
  ONLY to `api.anthropic.com`. It is never sent to CourtListener or anywhere else,
  and never logged.
- There is no analytics, telemetry, or backend of any kind.

**Permissions:**
- `https://api.anthropic.com/*`, `https://www.courtlistener.com/*` — the only two
  hosts the extension contacts (declared so the background `fetch` calls are
  CORS-clean).
- `activeTab`, `storage`, `contextMenus` — read the current tab's text on user
  action, store the API key + model choice, and offer a right-click "Find on
  CourtListener" on selected text (the only path that works inside Firefox's PDF
  viewer).
- The `<all_urls>` content script: it extracts the article text on demand and
  maintains a small cache of the user's most recent text selection. The cache
  must be populated by a `selectionchange` listener that is live *before* the
  toolbar popup opens — Firefox's popup-open focus change clears
  `window.getSelection()` on some sites, and the cache is the only fallback. That
  is why the content script is declarative rather than injected on click. It reads
  only visible text and the selection; it sends nothing anywhere (all network
  calls happen in the background script, to the two hosts above).

## Internal pre-submission checklist
- [ ] Source uses no minifier/bundler/transpiler → answer "No" to the
      "do you use build tools?" question (skips the source-upload requirement).
- [ ] `node --test` passes.
- [ ] Fivehouse repro + 3-model regression sweep done (see docs/TESTS.md).
- [ ] Generate a throwaway, low-limit Anthropic key for the reviewer; paste into
      the AMO reviewer field; calendar a reminder to revoke after approval.
- [ ] Privacy policy (PRIVACY.md) linked in the AMO privacy field.
- [ ] At least one screenshot (popup with a found case).
```

- [ ] **Step 2: Create `PRIVACY.md`**

```markdown
# Privacy Policy — The Missing Link

_Last updated: 2026-06-05_

The Missing Link is a Firefox extension that identifies the U.S. court case
discussed on a web page and links to it on CourtListener. It has no backend,
no account system, and collects no analytics or telemetry.

## What data is processed, and where it goes

- **Page text and text selections.** When you click the toolbar button (or use
  the right-click "Find on CourtListener" menu), the visible text of the current
  page (capped at 20,000 characters) and your current text selection are sent to
  the Anthropic Claude API (`api.anthropic.com`) for the sole purpose of
  identifying the case discussed. This text is not sent anywhere else and is not
  stored by the extension.

- **Case identifiers.** The case name, docket number, court, and citation that
  Claude returns are sent to CourtListener (`www.courtlistener.com`) to find the
  matching record. No page text is sent to CourtListener.

- **Your Anthropic API key.** The key you enter is stored locally in your browser
  (`browser.storage.local`) and is transmitted only to `api.anthropic.com` to
  authenticate your requests. It is never sent to CourtListener, never sent to any
  other party, and never logged.

## What we do not do

- No analytics, tracking, advertising, or telemetry.
- No data is sent to the developer or any server we control (there is no such
  server).
- No data is shared or sold.

## Third parties

Your use of the Anthropic API and CourtListener is subject to their respective
privacy policies:
- Anthropic: https://www.anthropic.com/legal/privacy
- CourtListener (Free Law Project): https://www.courtlistener.com/terms/

## Contact

Questions: open an issue at https://github.com/rlfordon/the-missing-link
```

- [ ] **Step 3: Commit**

```bash
git -C /Users/fordon.4/Projects/the-missing-link add docs/SUBMISSION.md PRIVACY.md
git -C /Users/fordon.4/Projects/the-missing-link commit -m "Add reviewer notes and privacy policy for AMO submission

Co-Authored-By: Claude Opus 4.8 (1M context) <noreply@anthropic.com>"
```

---

## Task 6: Version bump, package, and lint

**Files:**
- Modify: `manifest.json` (`version`)

- [ ] **Step 1: Bump the version**

In `manifest.json`, change `"version": "0.4.0"` to `"version": "0.5.0"` (marks the first AMO submission; tool-use + module extraction is a meaningful internal change). AMO rejects re-uploads of an already-seen version, so this must be a fresh number.

- [ ] **Step 2: Build the package (excluding dev-only files)**

```bash
cd /Users/fordon.4/Projects/the-missing-link && \
zip -r -FS the-missing-link-0.5.0.zip \
  manifest.json search.js background.js content.js \
  popup.html popup.js popup.css options.html options.js icons/ \
  -x '*.DS_Store'
```

Deliberately excluded: `tests/`, `docs/`, `PRIVACY.md`, `README.md`, `CHANGELOG.md`, `CLAUDE.md`, `LICENSE`, `.git/`. Note `search.js` **is** included (the extension loads it); `tests/` is **not**.

- [ ] **Step 3: Verify the zip layout**

Run: `unzip -l /Users/fordon.4/Projects/the-missing-link/the-missing-link-0.5.0.zip`
Expected: `manifest.json` and `search.js` at the **top level** (not nested under a folder); no `tests/`, no `.git`.

- [ ] **Step 4: Run Mozilla's linter**

Run: `cd /Users/fordon.4/Projects/the-missing-link && npx addons-linter the-missing-link-0.5.0.zip`
Expected: 0 errors. Warnings about `<all_urls>` are acceptable and are pre-justified in `docs/SUBMISSION.md`.

- [ ] **Step 5: Commit the version bump**

```bash
git -C /Users/fordon.4/Projects/the-missing-link add manifest.json
git -C /Users/fordon.4/Projects/the-missing-link commit -m "Bump version to 0.5.0 for AMO submission

Co-Authored-By: Claude Opus 4.8 (1M context) <noreply@anthropic.com>"
```

(The `.zip` is a build artifact — don't commit it; add to `.gitignore` if desired.)

---

## Handoff: the actual submission (manual, external)

After Task 6, the remaining steps are manual and happen on addons.mozilla.org — they are not part of this plan because they can't be scripted here:
1. Sign in at the AMO Developer Hub → Submit a New Add-on → "On this site".
2. Upload `the-missing-link-0.5.0.zip`; answer "No" to build tools.
3. Paste the reviewer notes from `docs/SUBMISSION.md`, including a freshly-minted throwaway Anthropic key.
4. Fill listing metadata (summary, screenshot, categories, support URL), link `PRIVACY.md`.
5. Submit; respond to any reviewer follow-ups in the same thread. Revoke the throwaway key after approval.

---

## Deferred (genuine follow-up, NOT pre-submission)

These broaden the test net into code we are **not** otherwise changing this cycle; doing them now would be scope creep with no submission benefit. Do as a separate post-submission PR:

- `content.js` DOM extraction (`pickRoot` / `extractText`) tests — would need jsdom (a dependency), so weigh against the no-package-manager principle first.
- `popup.js` pure helpers (`formatCaption`, `esc`, the `recapPdfMatch` regex) — extract and unit-test like the search helpers.
- Any end-to-end / message-passing harness.
- BACKLOG #1, #2, #4, #5, #6, #7, #8 (extraction accuracy and UI improvements) — ship as `0.5.x`/`0.6.0` updates after the extension is listed.

---

## Self-review notes

- **Spec coverage:** All four items the user approved are covered — module extraction + tests (Tasks 1-2), dead-`buildCLSearchURL` deletion (folded into Task 1, Step 3), tool-use refactor / BACKLOG #3 (Task 3), `<all_urls>` decision (Task 4), reviewer notes + known-good URL + privacy policy (Task 5). Packaging (Task 6) is the natural endpoint.
- **Behavior preservation:** Task 1 is a pure move; `buildSearchPlan` + the rewritten `searchCourtListener` reproduce the original ordering, dedup, null-skip, RECAP-only rerank, and `tried` count. Task 2's tests lock that in before Task 3 changes the upstream extraction.
- **Type/name consistency:** `buildSearchPlan` returns `{ type, strategy, url }`; `searchCourtListener` destructures exactly those. `EXTRACT_TOOL.name` (`record_case_extraction`) matches the `tool_choice` and the response `.find(b => b.name === ...)`. All 13 extraction fields consumed by `popup.js`/`background.js` remain in the tool schema `required` list.
- **No new dependencies / no build:** `node --test` is built-in; the extension gains one plain JS file. The no-build, no-package-manager invariant holds.
