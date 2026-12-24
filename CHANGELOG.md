# Changelog

## ProductCraft 1.14.0 (2026-12-24)

- The skill description now says when to load the skill instead of listing its contents. Over two runs of each of seven relevant requests, the skill loaded in 14 of 14 runs (3 of 14 before) and stayed out of an unrelated question.
- New `evals/` suite of eight cases that measures loading, module reads, and answer quality with and without the skill, plus `scripts/check_evals.py` (static check) and `scripts/eval_summary.py` (results summary). The static check and 16 tests run in CI.
- First with/without result: mean score 0.90 with the skill and 0.84 without, a difference too small to be conclusive at this sample size. Relevant requests cost about 3.4 times as much with the skill loaded.

## ProductCraft 1.13.3 (2026-11-16)

- New `modules/ui-distiller/references/precision-details.md`, a finishing pass on ten small CSS decisions, each with symptom, fix, code and check:
  - concentric corners;
  - translucent borders;
  - OKLCH palettes and OKLCH gradients;
  - icon stroke weight matched to text;
  - masked edges on scrolling rows;
  - blurred icon swaps;
  - depth in dark mode;
  - `dvh` and `svh` instead of `100vh`;
  - multiply-blended product photos.
- `tell_scan.py` 1.1.0 adds two rules:
  - `VIEWPORT-100VH`: `100vh` or `h-screen` with no dynamic-viewport value beside it.
  - `GREY-GRADIENT`: hues 90° or more apart interpolated in sRGB.
- 3 new tests; the suites hold 1351.

## ProductCraft 1.13.2 (2026-11-16)

- New `modules/engineering-practices/references/cache-invalidation.md`, a playbook for keeping cached data fresh. It covers:
  - **Fundamentals:** a staleness budget and blast radius per cache, and when to use expiry time versus delete on change (use both, with the TTL as a backstop).
  - **Correct deletes:** commit before deleting, delete rather than overwrite, close the slow-reader race (short TTL, delayed second delete, versioned compare-and-set, leases), and retry failed deletes durably.
  - **Invalidating from the data:** a transactional outbox or change data capture, plus versioned keys, tags and content-addressed keys.
  - **Other layers:** CDNs, browsers, regions and replicas, in-process caches and clients.
  - **Money and verification:** read prices and stock from the source of truth when charging, plus tests and staleness monitoring.
- Linked from the performance and Redis references and the Engineering Practices guide.

## ProductCraft 1.13.1 (2026-11-16)

- New `modules/engineering-workflow/references/session-brief.md`: a four-part brief for every coding-agent session.
  - **The parts:** role, context, rules and output, each with weak and strong examples.
  - **The rules:** why "plan before code" and "ask, don't assume" prevent most rework, and why the output should be a reviewable diff, not a rewrite.
  - **Upkeep:** keep the brief in `CLAUDE.md` or `AGENTS.md` rather than in memory, and watch for signs the brief needs work.
- New `assets/session-brief.template.md` to copy into a repository.
- The router row for agent work now includes the session brief.

## ProductCraft 1.13.0 (2026-11-14)

- **Delight:**
  - `ui-distiller/references/delight-details.md` covers seventeen families of in-product delight: press and hold, morphs and shared elements, sheets, physics, icon and number motion, skeuomorphic objects, sensors and tilt, status-area surfaces, cursor-aware effects, celebrations, deletion metaphors, launch and onboarding, empty, offline and error states, and data made tangible. It includes build numbers, a haptics table and frequency budgets.
  - `playful-moments.md` sets the rules for easter eggs, hidden games, seasonal modes, 404 pages, year-in-review and campaign sites.
- **Aesthetics:** `aesthetic-recipes.md` and `aesthetic-recipes-2.md` hold 65 original recipes, with palette roles measured for contrast, OFL type, shape, depth, motion, fit and failure modes. Other looks point to the existing style catalog.
- **Pages and surfaces:**
  - `landing-pages.md` gives page plans by business type, hero, proof, pricing, copy, a motion budget and redesign audits.
  - `conversion-surfaces.md` covers calculators, comparisons, quizzes, configurators, multi-step forms, lead magnets, upgrades, booking and decks.
  - `guided-product-surfaces.md` covers onboarding, tours, chatbot flows and AI-working indicators.
- **Effects:** `scroll-and-reveal-effects.md`, `css-craft-techniques.md` and `creative-media/references/webgl-backgrounds-and-3d.md`.
- **Brand, systems and research:**
  - Brand ideation, briefs, guidelines and audits.
  - Logos, banners, icon sets and stock imagery, and image to code.
  - Design-system operations, component specs and design QA, and animation runtime audits.
  - UX research, usability testing and UX writing.
  - Design capture workflows and reference-originality audits.
- **New checkers:**
  - `ui-distiller/scripts/landing_check.py` and `effect_guard.py`.
  - `builder-tools/scripts/reference_overlap.py`.
  - 38 new tests; the suites hold 1348.

## ProductCraft 1.12.2 (2026-11-09)

- New `modules/ui-distiller/references/generic-tells-and-fixes.md`:
  - **Tells:** twenty generic-UI tells with a fix for each, including decorative pills, italic accents, the fashionable serif, dividers and bordered boxes everywhere, fake-code eyebrows, section numbering, squircles, monospace and caps overuse, gradient backgrounds and periods in headlines.
  - **Fixes:** fifteen that lift any screen, including the real product, one call to action, one accent, concentric radii, balanced headline wrapping, optical alignment, tabular numerals, loading states and feedback motion.
  - **Makeovers:** a sign-in screen, a one-time-code screen (one input with `autocomplete="one-time-code"`, auto-submit, grouped digits) and an AI assistant chat (visible steps that really ran, origin-aware references, no layout shift, brushing and linking, confirm-then-undo actions).
  - **Motion:** twenty interface motion numbers (durations, stagger, press scale, transform origin, no bounce on everyday UI, direct tracking while held, masks, rubber banding, shared elements).
- New `modules/ui-distiller/scripts/tell_scan.py` finds the tells that show in code. 11 new tests; the suites hold 1310.

## ProductCraft 1.12.1 (2026-11-03)

- `directed-motion.md` tightened:
  - **Timing:** exits are 40-50% shorter than entrances; each sound hit lands exactly one frame after its picture.
  - **Motion blur:** 4 subframes across a 180-degree shutter by default, averaged in linear light.
  - **Contact sheets:** evenly spaced by default, key frames once the shots are known.
  - **Effort:** a medium reasoning-effort default for the agent, raised only for a named problem.
  - **Tools:** HyperFrames (Apache-2.0) and the community Blender MCP server named in the tools table; external design-audit plugins only after vetting.
  - **Posting limits:** dated MP4 and GIF limits for X.
- `motion_timing.py blur` prints subframe times for a shutter angle. 3 new tests; the suites hold 1299.

## ProductCraft 1.12.0 (2026-11-03)

- New `modules/creative-media/references/directed-motion.md` for studio-quality animation made in code:
  - **Render contract:** every frame is a pure function of time, with seeded randomness, seekable timelines, fonts loaded before frame 0, a frame hook, and loops rendered from frame 0 to N-1.
  - **Directed brief:** goal, output, time, look, motion, shots, a banned list that grows after each review, and QA frames, plus the one-hero rule.
  - **Default numbers:** easing, spring damping ratios, durations, stagger, reading holds, beat grid, parallax and per-frame accessibility.
  - **Review loop:** proof of determinism, contact sheets, onion skins and notes that name a frame and a cause.
  - **Delivery:** rendering with Playwright and FFmpeg, motion blur, sound placed on or after its frame, loudness targets, perfect loops, MP4 and GIF delivery.
  - **Tools by role:** each with its license caveats.
  - **Failures and fixes.**
- New `motion_contract_check.py`, a lint for wall-clock time, unseeded randomness, timers, delta clocks, autoplay, CSS transitions, unseeked GSAP, missing font waits and a missing frame hook.
- New `motion_timing.py`, which turns milliseconds, beats, loops, GIF delays and reading holds into whole frames.
- The two scripts add 33 tests, and the suites hold 1296 tests.

## ProductCraft 1.11.1 (2026-11-01)

- New `modules/code-security-review/scripts/rls_check.py`: replays PostgreSQL and Supabase migrations offline and lists row-level security leads for exposed schemas. It covers:
  - tables without RLS, or with it disabled later;
  - always-true policies, which are high for writes;
  - signed-in-only policies, and policies that trust `user_metadata`;
  - views without `security_invoker`, and materialized views;
  - `SECURITY DEFINER` functions that the API can call or that lack a fixed `search_path`;
  - service-role keys in client-bundled environment variables, reported by name only.

  The rules follow PostgreSQL's documented and tested behavior: policies default to `FOR ALL TO PUBLIC`; an update policy without `WITH CHECK` reuses `USING`; an insert policy without it admits nothing; a default view runs with its owner's rights. The script has 52 tests.
- LaunchGuard control 4 corrects its trap line: the leak is an always-true `USING` or `WITH CHECK`, a signed-in-only policy, a view without `security_invoker` or a service-role key in user requests, not a missing `WITH CHECK`. Its verification step starts with `rls_check.py`.
- The Supabase, PostgreSQL and vulnerability-class references point to the checker. The suites hold 1,266 tests.

## ProductCraft 1.11.0 (2026-11-01)

- Three new modules, each with a `GUIDE.md`, focused references and a tested helper:
  - **Agent engineering:** architecture audits, harness construction, loops with budgets, stop conditions, checkpoints and approval gates, agent evaluations, reviewer pairs and councils, context and cost, multi-agent orchestration, memory with consent, shared channels and spending controls. `run_plan_check.py` and `usage_cost.py`.
  - **Networking:** Cisco IOS, network automation, BGP diagnostics, configuration validation and drift, interface health, troubleshooting method, and homelab design, VLANs, firewalls, Pi-hole and WireGuard. Show first, and change only with approval and a rollback. `ios_config_lint.py`.
  - **Business operations:** freight, customs and trade, energy, inventory, scheduling, quality and CAPA, returns, billing, investors, brand and campaigns, publishing, email, product briefs, contracts and official translations, as general information with clear advice boundaries. `reorder_point.py`.
- Deeper existing modules:
  - **Stacks:** Quarkus, JVM persistence, Kotlin on the server, Android and Kotlin Multiplatform, Swift concurrency, SwiftUI testing, the on-device Apple language model, F#, Perl, Windows installers for Python apps, low-latency systems, build failures, React performance and testing, Vite and Bun, Laravel and Django security, Python testing, hexagonal architecture and house style.
  - **Code security review:** audit coverage tracking and stricter finding records (`audit_record.py`); desktop apps and local IPC, RPC and messaging, availability limits, tenant isolation and data lifecycle, HTTP caching and identity binding; bug bounty practice within scope; DeFi protocol security.
  - **Search visibility:** local search and map listings, e-commerce, images, SEO drift monitoring (`seo_drift.py`), search experience, planning, agentic browsing and data connectors. Facts updated with dates: FAQ rich results retired (May 2026), the 2 MB Googlebot fetch limit, the new crawler IP range location, the back-button-hijacking spam policy and the Content API for Shopping sunset.
  - **Builder tools and agent safety:** instruction-compliance testing (`grade_trace.py`), rules from corrections, skill inventory and portability, hook design, quality and gate hooks, workspace config audits, harness hardening and MCP config review (`audit_mcp_config.py`).
  - **Workflow and practices:** review lenses, change impact and regression selection (`affected_checks.py`), PRDs and roadmaps, Windows desktop E2E, accessibility audits, translation catalog sync (`i18n_sync.py`), and onboarding guides and code tours.
  - **Data, cloud and ML:** ClickHouse, Redis, Prisma, scheduled data collection under scraping rules, caching and throughput, canary analysis, production readiness, reproducible environments, small self-hosted clusters, safe terminal sessions, adding ML to a product, error analysis, PyTorch debugging, ranking pipelines and benchmarking (`bench_compare.py`).
  - **Life sciences, blockchain and research:** clinical decision support software, FHIR and HL7 v2 integration (`hl7v2_check.py`), HIPAA engineering controls, health software evaluation, EVM units and hashing (`evm_check.py`), trading-agent security, prediction-market signals without advice, open-source investigation of claims and organizations (never private individuals), and NLP for low-resource languages.
  - **Design and media:** motion engineering, design-system construction, interface polish, legible translucent materials and dashboard building in UI Distiller (`token_inventory.py`, `glass_contrast.py`); Manim explainers, video editing, media indexing, measuring a reference look, hosted media generation with labeling, UI demo videos, HTML slide decks, iOS app icons, Blender motion inspection and hosted document APIs in Creative media (`cut_rhythm.py`, `asset_catalog_check.py`).
- Excluded as unsound, vendor-only or harmful: lead scraping and people profiling, automated social outreach, persona gimmicks and single-vendor wrappers.
- 25 guided modules; the suites hold 1214 tests.

## ProductCraft 1.10.0 (2026-10-29)

- New **Search visibility** module (SEO and AI answers), with a `GUIDE.md`, 20 references and an offline checker:
  - **Technical:** a diagnose-before-changing workflow with an owner-approval list for `robots.txt`, `noindex`, canonical, redirect and migration changes. References cover crawl and index controls, rendering, facets and pagination, site migrations, `hreflang`, on-page elements, site structure and internal links, structured data and social cards with dated feature status, Search Console, analytics and log measurement, rank tracking and alerts, and links, authority and trust.
  - **Content:** keyword and topic research with every metric labeled by source, results-page and competitor analysis, content gaps, search briefs and people-first writing, refresh and consolidation decisions, and an original E-E-A-T and helpful-content review checklist.
  - **AI answers and entities:** a candid guide to AI answer engines that separates documented, reasonable and speculative claims and checks crawler controls against current provider docs; entity clarity and knowledge panels; programmatic pages gated by a unique-data test; and records for search projects that span sessions.
  - **No manipulation:** link schemes, cloaking, doorway pages, fake review markup, scaled low-value pages and site reputation abuse are excluded.
  - **Checker:** `seo_check.py` checks built pages, `robots.txt` and sitemaps offline, with 44 tests.
- `SKILL.md` routes to the module and adds a safety override for search changes that can remove pages; the Next.js, front-end, Shopify, performance and other references link to it. The suites hold 798 tests.

## ProductCraft 1.9.0 (2026-10-28)

- UI rulebook: 298 rules. Four new rules; existing IDs and text are unchanged.
  - CMP-34 encodes quantities by position or length, not area or radius: no nested circles or radial bars for comparing totals.
  - CMP-35 keeps live event feeds readable while they update: new events wait behind a button, with Pause, absolute timestamps and batched announcements.
  - SCR-27 shows which environment, account and scope a screen acts on, with production unmistakable and the scope restated in destructive actions.
  - SCR-28 shows what automation decided, the evidence, what was already done with Undo, and what still needs a person, with confidence only when it is calibrated.
- Reference screens grow to 49 pages with 170 screens. Five new dashboards:
  - v17, people operations: leave approvals with coverage against minimum staffing, and a payroll run that adds up.
  - v18, security operations: approvals with evidence and blast radius, and a live feed that holds new events.
  - v19, wind farm: lost energy by cause, and a power curve.
  - v20, small-business cash: accounts that sum to the total, and masked cards with freeze.
  - v21, smart-home wall panel: live watts with loads that sum, and direct device controls.
  - Every new page passes the contrast audit, and the README galleries show all 21 dashboards.

## ProductCraft 1.8.0 (2026-10-27)

- Ten new modules, each with a `GUIDE.md`, focused references and tested standard-library helpers, reached through the router only when a task needs them:
  - **Stacks:** guides for Python, Django, FastAPI, Go, Rust, Java and Spring, Kotlin, C# and .NET, C++, PHP and Laravel, Ruby and Rails, Swift, React, Next.js, Vue and Nuxt, Angular, NestJS, React Native and Expo, Flutter, GraphQL, realtime, WordPress, Shopify, HTML email, game engines, firmware, Salesforce and CLI tools, plus system design and legacy modernization. `detect_stack.py` reports stacks, versions and the project's own commands.
  - **Cloud infrastructure:** Terraform and OpenTofu, AWS CDK and serverless AWS, Azure modules, machine images, Kubernetes, containers, GPU and static hosting, pipelines, cost, architecture, SRE, monitoring and chaos engineering, under a plan-and-diff-only rule. `plan_review.py` reviews plan JSON.
  - **Data engineering:** SQL tuning, PostgreSQL, MySQL and SQL Server, safe database access, pandas, Polars, DuckDB, Dask and Spark, storage formats, EDA, charts and publication figures, geospatial and graph data, MATLAB interop, Kaggle and public statistics, filings and market data. `csv_profile.py` profiles delimited files offline.
  - **ML engineering:** leakage-safe evaluation, classical and deep learning, explainability, forecasting and time series, graph networks, fine-tuning, reinforcement learning, statistical inference and Bayesian models, MLOps, recommenders, RAG, prompts inside products and LLM evaluation. `split_check.py`, `compare_scores.py` and `rank_metrics.py`.
  - **Scientific computing:** solvers, time integration and stability, meshes, verification and convergence studies, parameter studies, Slurm and profiling, and scientific and quantum-computing libraries. `resource_check.py` and `convergence_order.py`.
  - **Life sciences:** sequences, variants, intervals, single-cell and bulk expression, phylogenetics, proteins, cheminformatics, mass spectrometry and metabolic models; public biological, chemical and clinical databases with their license terms; medical imaging, de-identification, physiological signals, EHR models, clinical document drafts, medical-device quality systems, lab automation and lab data platforms. `interval_check.py`, `counts_check.py`, `bio_id_check.py` and `dicom_phi_check.py`.
  - **Research writing:** literature search and systematic reviews, scholarly APIs, verified citations, appraisal, hypotheses, scientific papers and reporting checklists, peer review, grants, plan stress tests, diagrams, posters, talks, paper pages and everyday writing. `bib_check.py` checks BibTeX.
  - **Creative media:** generative art, posters, infographics, themes, reveal.js, programmatic video, prompting generation models with likeness and labeling rules, image enhancement, EPUB and file and invoice organization. `organize_plan.py` plans moves without touching files.
  - **Integrations:** OAuth and tokens, webhooks, reliability and contract tests, with Stripe, Plaid, Supabase, Google Workspace, Jira, Confluence, Linear, Outline and membership platforms. `integration_scan.py` finds risky integration code.
  - **Blockchain development:** Move on Aptos (language, objects and tokens, tests and the Move Prover, gas, CLI, SDK and wallets, indexer) and Solana RPC. `move_check.py` finds risky packages and key files.
- Engineering workflow: requirements workshops with acceptance criteria, complete deliverables without placeholder code, Markdown task boards, delegating tasks to hosted coding agents with outside-PR review, and grouping related test failures by root cause while debugging.
- Engineering practices: combinatorial and pairwise test design in the advanced-testing reference.
- Builder tools: linting agent configuration and finding, importing and updating skills safely.
- Code security review: authorized dynamic web testing and captured HTTP traffic, with `har_summary.py`, which never prints the values it finds.
- Codebase map: map-reduce over very large repositories with parallel helpers.
- Documents: converting documents to Markdown.
- The router, the package checker and CI cover all 21 guided modules; the suites hold 754 tests.

## ProductCraft 1.7.0 (2026-10-25)

- Code security review:
  - New references: entry points and context notes; static analysis (running Semgrep and CodeQL so results mean something, writing and testing rules and models); variant analysis; triage of outside reports and scanner leads; insecure defaults and misuse-prone APIs; supply-chain review (install-time code, dependency risk cards, compromise response, release integrity); CI workflows that run AI agents or react to outsiders; patch validation. Language pitfalls gain a C# and .NET section.
  - Domain guides, read only for matching code: C and C++ memory safety (bug classes, sanitizer builds, hardened compiler and linker flags and how to see them in a binary), Rust (`unsafe` soundness, FFI, panics, integer behavior, async cancellation), cryptographic implementation (home-made constructions, timing side channels, wiping secrets, randomness), smart contracts (invariants, token integration, upgradeable proxies, Foundry fuzz, invariant and fork tests, other chains), mobile apps and their backends (APK and IPA review, hardcoded keys, Firebase and Supabase rules with emulator tests, deep links) and defensive YARA rule authoring.
  - New helpers: `supply_chain.py` (GitHub Actions trust flows and agent steps, ten lockfile formats), `sarif_triage.py` (SARIF summary, baseline diff, leads in the findings format) and `firebase_rules.py` (open, test-mode, signed-in-only and unvalidated-write rules), with 58 tests.
- Engineering practices:
  - Advanced testing (property-based and model-based tests with shrinking and replay; mutation testing with mutmut, Stryker, cargo-mutants and PIT; differential and metamorphic checks; known-answer vectors), fuzzing parsers and native code (Go's built-in fuzzing, cargo-fuzz, Atheris, libFuzzer and AFL++ with sanitizers), and specification compliance and unit-of-measure checks.
  - Preparing a repository for public release, repository and issue hygiene, and `oss_readiness.py`, a read-only open-source readiness check with 33 tests.
  - A whole-repository health audit with proven, ranked findings and no code changes; design docs, specs and proposals written with the user; improving the project's setup after a session; request chains and component re-renders in the performance reference.
- Engineering workflow: a reference for reviewing someone else's change; long plans can run one fresh helper per step, with a review after each step and one whole-branch review; questions only a third party can answer go into a short questionnaire.
- Reports on consequential work end with up to three specific things for the user to double-check (an assumption, a fact that could not be confirmed, a check only the user can do), each with how to confirm it. `assets/review-template.md` gains the section, and lean output keeps it.
- Agent safety: isolating the agent in a devcontainer, container or VM (`references/isolation.md`) and guided setup scripts the user runs, so secret values never pass through the conversation (`references/guided-setup.md`). `guard_command.py` 1.1.0 checks literal commands inside awk `system()` calls and command pipes (new rule `AWK-EXEC` asks about commands built at runtime) and GNU `parallel` templates and command inputs.
- Codebase map: `map_codebase.py` 1.1.0 adds a repeatable `--exclude PATTERN`; the JSON `stats` gain `exclude` and `excluded_paths` (schema version unchanged). New query recipes: the import chain between two files and a directory-level Mermaid diagram.
- Documents: animated GIFs and short clips with Pillow and ffmpeg (`references/animated-media.md`), including size budgets, a flash-rate check and accessibility rules.
- Builder tools: skill descriptions without procedures, instructions written against the failure seen in a baseline run, pressure and missing-detail prompts, cheap wording samples with a no-instruction control, and a check for web fonts that failed to load before screenshots.
- Data surfaces: choose the chart form from the question it answers.
- Legal ready: an example offline end-to-end test that fails when a non-essential third party, cookie or storage key appears before consent or after "Reject all".
- The router reaches every new reference; the suites hold 342 tests in total.

## ProductCraft 1.6.0 (2026-10-25)

- UI rulebook: 294 rules (9 new), with 165 existing rules made more concrete or corrected. Existing rule IDs are unchanged; four titles were corrected (FBK-11, ICO-03, ICO-08, COP-08).
  - Concrete defaults throughout: one timing scale for feedback (about 100 ms, 300-400 ms, 1 s), press feedback within about 100 ms, spring damping guidance, hit-area math, contrast floors for inactive labels, icons, input borders and status text, and paired fill and text tokens.
  - Corrections include: password checklists cover only length and breached-password checks (NIST SP 800-63B); one-time codes prefer a single real input; dark-mode text tiers are white alpha over the surface; tooltips follow WCAG 1.4.13 and use long press or a toggletip on touch; optimistic updates are allowed for low-risk actions with visible rollback; top-level tabs switch instantly or fade through; numbers never count up from zero; sign-in errors use one generic message.
  - New rules: LAY-17 translation and right-to-left, NAV-18 keep the user's place in long lists, FBK-21 optimistic updates with rollback, FBK-22 lost connections and retry, FBK-23 time-limited decisions, CMP-33 drag and drop, ICO-12 no emoji as interface icons, SCR-26 inline AI output, MOT-21 flash limits (WCAG 2.3.1).
- Pattern library: all 69 patterns gain a "Specifics" list with default values, keyboard and screen-reader behavior, reduced-motion handling and edge cases; two patterns get corrected rule or guardrail text.

## ProductCraft 1.5.0 (2026-10-25)

- New modules, each with a `GUIDE.md`, focused references and tested standard-library scripts:
  - **Engineering workflow**: Quick, Standard and Deep tracks; done-when checks, planning, test-first, root-cause debugging, change discipline, verification, review, parallel work and finishing a branch. `diff_scope.py` self-checks a diff.
  - **Engineering practices**: API contracts, data and safe migrations, resilience, performance, observability, CI/CD and releases, dependencies, docs and ADRs, large refactors, TypeScript, git and pull requests, session handoff. `migration_check.py` flags risky SQL migrations.
  - **Code security review**: a multi-phase audit with threat modeling, vulnerability classes mapped to OWASP Top 10 and CWE, bugs typical of AI-written code, language pitfalls, secrets and dependencies, and fix-and-verify. `code_audit.py` ranks files, scans history for secrets without printing them and validates findings.
  - **Legal ready**: 20 launch legal-readiness items with concrete implementation steps, an owner questionnaire and a report template; general guidance, not legal advice. `legal_scan.py` checks a project for signals.
  - **Agent safety**: a stop-check before destructive commands, secrets by name only, and vetting of third-party skills, plugins, MCP servers and hooks. `guard_command.py` works as an opt-in pre-tool hook; `scan_skill.py` scans extensions before install.
  - **Codebase map**: `map_codebase.py` maps entry points, routes, the import graph, symbols and hotspots of an unfamiliar repository.
  - **Documents**: Word, Excel, PowerPoint and PDF work with open-source tools and render-based verification. `ooxml_inspect.py` checks Office files.
  - **Builder tools**: authoring and evaluating Agent Skills, designing and testing MCP servers, Playwright browser tests. `lint_skill.py` checks a skill folder.
  - **Lean output**: opt-in shorter answers that never shorten safety warnings, security findings, errors or legal caveats.
- UI Distiller gains taste detectors against generic generated-looking UI and a catalog of 14 visual directions with contrast-checked palettes and freely licensed font pairings.
- Reference screens grow to 44 pages with 165 screens: dashboards v4 to v16 (finance, CRM, learning, property, admin, credit, creator, fitness, smart home, logistics, energy, accounts payable, clinical monitoring), new landing, search, data table and menu/overlay pages, and v7 to v12 of cards, charts, buttons, form controls, sign-in and onboarding. The README galleries show all 16 dashboards in their own section.
- The example tokens move from a stock indigo to the Sora brand blues, and two purple gradients are replaced; every page still passes the contrast audit.
- `SKILL.md` routes to all new modules; the package checker requires every guided module, and CI runs every module's tests (231 tests in total).

## ProductCraft 1.4.0 (2026-10-24)

- Added reference screens in `examples/`: 21 original pages with 92 screens covering dashboards (three versions), sign-in and account access, verification codes and PINs, security settings, navigation, tab bars, charts, cards, calendars, buttons, form controls, feedback, commerce, pricing, mobile apps, messaging and assistants, onboarding and error states, and brand guidelines. Each page is self-contained HTML and CSS with shared `tokens.css`, cites the rule IDs it applies and passes a WCAG AA contrast check. `examples/README.md` indexes every version.
- The router and `modules/ui-rules.md` point agents at the matching reference screen as code to adapt with the project's own components and tokens, not as a theme to copy.
- `check_package.py` and a new test verify that every page is listed in the index, has `lang`, a title and a viewport, loads nothing external and cites only real rule IDs.
- The repository README and the ProductCraft README show a gallery of the screens. `scripts/screenshots.cjs` regenerates the screenshots in `docs/screens/`.

## ProductCraft 1.3.0 (2026-10-24)

- Expanded the UI rulebook to 285 rules in 18 categories. New categories: `MOT` motion and animation, `ENG` front-end engineering and `BRD` brand identity. Existing categories gained rules for one-time codes, sign-in fields, uploads, async button states, honest progress, KPI tiles, charts, tables, carousels, expandable search, collapsible sidebars, checkout, paywalls, error pages and more. Existing rule IDs are unchanged.
- Added `modules/language-choice.md`: for a new project, service or performance-critical component whose language is not fixed, ProductCraft asks once whether to use Rust, states the trade-offs (faster runtime, slower compiles, more AI tokens, no automatic page-load gain), and remembers the answer.

## ProductCraft 1.2.0 (2026-10-23)

- Added the UI rulebook: `modules/ui-rules.md` routes to 146 screen-level rules in 15 category files under `references/ui-rules/`, with a machine-readable index. Every rule has an ID (for example `BTN-02`), why it matters, what to do and what to avoid.
- The router sends screen-level visual work (spacing, type, color, dark mode, buttons, form fields, navigation, icons, microcopy, settings, dashboards) to the matching rule categories, and change reports cite UI rule IDs.
- `check_package.py` validates the rulebook (unique, consecutive IDs, required fields, every rule present in its category file).

## ProductCraft 1.1.0 (2026-10-23)

- Added the LaunchGuard 20-control security baseline (`modules/launchguard/references/security-baseline.md`). Each control lists its gate, what to do, the common trap and how to verify it.
- The router now runs a scoped check of the matching baseline controls when a change touches API routes, data access, queries, uploads, cookies, headers or dependencies, without a full launch review.
- The LaunchGuard report template and release checklist include a status table for all 20 controls.
- Scanner 1.1.0 adds two rules, `INSECURE_COOKIE_FLAG` and `WEAK_PASSWORD_HASH`, with tests.

## ProductCraft 1.0.0 (2026-10-23)

- First release: router, six design and UX modules, UI/UX pattern library, and the UI Distiller, Credential Shield and LaunchGuard modules.
- Released under the MIT License.
