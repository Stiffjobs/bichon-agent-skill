# Changelog

Versions are identified by the `last-updated` date in `skills/bichon/SKILL.md`.
Run `npx skills update bichon` to get the latest.

## 0.29.0 (2026-12-07)

- `creative:revise` also takes a creative still `submitted` (no decision
  yet), with `basedOnRevision` set to its current `revision`. It stays in
  review and the new version replaces the one the reviewer would have judged.
  An approved creative is refused until a reviewer resets the decision.
- Needs the matching app deploy (bichon-ai PR #227).

## 0.28.0 (2026-12-06)

- `ad-book` returns the brand's `foundation`: colours, fonts and ad sizes as
  DTCG tokens (the BDS `brandFoundation` schema), the logo and dark-background
  logo, imagery notes and a version. Null until a manager sets it.
- `ad-foundation:set --file foundation.json [--dry-run]` sets it with a
  `bichon-ad-foundation/v1` bundle. The app checks the tokens (400 names the
  path) and refuses a stale `expectedVersion` (409).
- Creative agents take colours, fonts, sizes and the logo from the foundation.
- Needs the matching app deploy (bichon-ai `ad-book-foundations`).

## 0.27.0 (2026-12-02)

- `creative:iteration:stage --to live [--dry-run]` moves a creative-testing
  round from `ready` to `live`, the one stage move an agent makes, and only
  when the manager says the round's ads are running. It starts nothing on
  Meta. It runs the app's own move: `liveAt` the first time, the pack's
  review item, an audit entry under the key. 409 `conflict` when the round is
  not `ready` (`details.status`), has no linked ad, or for a target other
  than `live`; a round already `live` answers 200 `unchanged`.
- Needs the matching app deploy (bichon-ai PR #222).

## 0.26.0 (2026-12-02)

- Pack day-7 read: a `new_hooks` next step (a format led) now asks for both
  tests in the next pack, three new hooks in `keepFormat` and `keepHook` in
  three other formats, not hooks alone.
- No app deploy needed for the skill text; the app's read wording changes
  with the matching deploy.

## 0.25.0 (2026-12-01)

- `ads:monitor` reads what Bichon's ad monitor last judged for an ad
  account: each ad's standing (`testing`, `running`, `winner`, `closer`,
  `iterate`, `cut`, `off`), lifetime counts and linked review creative, the
  signals it holds, the brand's targets and rules. `--standing` filters the
  ads (off ads only when asked for); `--out` writes the payload to a file. It
  reads only what the last sync stored and makes no Meta call.
- Ad roadmap: plan work on a winner, a cut or an iterate from `ads:monitor`
  instead of judging ads from `ads:insights`.
- Needs the matching app deploy.

## 0.24.0 (2026-11-27)

- The day-7 review of a pack. `creative:pack:read` returns the pack as the ad
  monitor has it: whether it is tested (live the brand's test days and spent
  that many target CPAs), each variant group ranked by CPA with its leader,
  a suggested verdict per creative and a suggested next step. A leader on
  fewer than three purchases is flagged; nothing is called significant.
- `creative:review:draft` takes `next`: `keep_running`, `new_hooks`,
  `new_formats` or `new_angle`, with `keepHook`, `keepFormat` and a note.
  `stop` is the manager's alone, and the agent still never concludes.
- `creative:learnings` and the round reads return `next`, so the next pack is
  built on it (`basedOnIterationId`, the kept hook as its main hook).
- A pack that goes live gets a review item on the ad roadmap, due after the
  brand's test days.
- Needs the matching app deploy.

## 0.23.0 (2026-11-27)

- Avatars: `avatar:list` and `avatar:upsert` keep the brand's avatars (who
  she is, her situation, her problem, what she tried, evidence). An agent
  drafts; a manager confirms in Bichon, and a confirmed avatar is refused
  unless the content is identical.
- Packs: `creative:iteration:create` takes `pack` (a confirmed avatar's key,
  the angle, the main hook and the copy its creatives share: primary text and
  headline at least); `creative:iteration:update` changes it while the round
  is open. Avatar, angle and main hook lock once a creative stands under
  them; the copy locks once an ad is linked.
- Variants: in a pack `creative:submit` takes `variant`: `format` (the main
  hook in a format no other format variant uses) or `hook` (another hook, all
  hook variants in one format). The target is three of each. A clash is
  refused and names the creative.
- The creative reads and `creative:learnings` return the pack and each
  variant. `creative:iterations` without `--product` lists the newest 300
  rounds (was 500).
- Needs the matching app deploy.

## 0.22.0 (2026-11-27)

- Roadmap notes: an item in `roadmap:sync` and the body of
  `roadmap:item:update` take `notes: [{ date?, text }]`, the discussion behind
  a task. Notes are appended; the same note on the same day is added once.
  `date` defaults to today in the ad account's time zone.
- `roadmap:item --brand --key` reads one item with its notes.
- Bounds: 20 notes per item in one bundle and 20 across one sync, 2,000
  characters each; an item keeps its newest 100.
- Needs the matching app deploy.

## 0.21.0 (2026-11-27)

- Ad roadmap. `roadmap` reads a brand's events and the work items planned
  around them; `roadmap:sync` upserts both by `key`; `roadmap:item:update`
  reports work done locally on one item.
- An item is due on a fixed `dueDate` or `offsetDays` from its event's
  `startDate` (negative is before), so moving the event moves the item. The
  read returns the resulting `due` day and `prepTemplate`, the standard
  preparation ahead of an event (brief 14 days before, creatives 7, review
  approved 3, uploaded paused 1).
- A sync never overwrites the assignee, status or completion day people set
  in Bichon unless the item carries a `working` block. With `--prune` it
  removes only events and items an agent created; ones added in Bichon stay.
- Bounds: 50 events and 200 items per brand.
- Needs the matching app deploy: an older one has none of these routes.

## 0.20.0 (2026-11-23)

- Creative testing. A round of creatives now has a stage in the app (`open`,
  `ready`, `live`, `concluded` or `closed`); creatives and revisions are
  accepted only while it is `open`, and only a manager moves the stage.
- An ad is tied to the reviewed creative it runs: `ads:create --kind ad` takes
  `reviewCreativeId` with `reviewCreativeRevision` (the revision the ad was
  built from), and `creative:ad:link` / `creative:ad:unlink` do the same for
  an ad that already exists. A creative with linked ads is frozen until they
  are unlinked.
- When Meta accepted an ad but a later step failed, `ads:create` still returns
  the ad id, lists the `incomplete` steps and prints `next`: the exact
  `creative:ad:link` to run, or why not to link. Do not create the ad twice.
- `creative:review:draft` drafts a live round's verdicts (`winner`, `iterate`,
  `cut`, `inconclusive`, each with the creative's `revision`) and its review
  (what worked, what did not, what the next round should do). The numbers
  come from Meta through the app and the manager concludes; the agent sets
  neither.
- `creative:learnings --product` reads what earlier rounds concluded, without
  numbers. A new round and a new creative can name what they build on with
  `basedOnIterationId` and `basedOnCreativeId`.
- SEO: a keyword takes `targetNote` (200 chars) when no single page is the
  target, and each keyword-stats row takes `currentUrl`, the page it ranks
  with now.
- Needs the matching app deploy: an older one has none of these routes and
  refuses the new fields.

## 0.19.0 (2026-11-19)

- `seo:plan:sync` says why each keyword and AI question is tracked:
  `rationale` (what it does for the brand, in words the client reads),
  `evidence` (what it was picked on, as of the sync) and `evidenceTypes`
  (up to 8 source names). Keywords also take `product`; questions take
  `group`, `intent` and `expected` (what a correct answer says or names, which
  the reviewer marks accuracy by). The app shows them in a side sheet per
  row, and `seo:plan` reads them back.
- Like the other plan fields, a sync that leaves one of these out clears it.
- Needs the matching app deploy: an older one refuses the new fields.

## 0.18.0 (2026-11-18)

- SEO / GEO plan. `seo:plan:sync` creates or updates a brand's plan (phases
  in dates with their weeks, scorecard dimensions) and upserts tasks,
  keywords and AI questions by key; `--prune` removes what a complete list
  leaves out, otherwise missing rows are kept. Tasks carry `number`,
  `doneCriteria`, `owner` (agency, brand or both), `order` and dated `notes`.
- A sync never changes a task's assignee, status or delivery unless the task
  carries a `working` block. `seo:task:update` reports work done locally
  (status, assignee by email or user id, delivery, completion day, a note);
  `seo:plan` and `seo:task` read the working state people set back.
- `seo:metrics:push` (daily impressions, clicks and average position),
  `seo:keywords:push` (rank, with `null` for "not in the top N"),
  `seo:questions:check` (mentioned, cited, cited URL and accuracy per engine)
  and `seo:scorecard:push` (monthly scores per dimension).
- `seo:analytics:push` sends daily GA4 numbers, kept apart from Search
  Console's: organic search, AI-assistant and content-page sessions and
  revenue, each optional but at least one per day. `plan.currency` (ISO 4217)
  says what the revenue is in; `seo:plan` returns the GA4 rows as
  `analytics` beside `metrics`.
- Needs the matching app deploy: these commands 404 on an older one.

## 0.17.0 (2026-11-10)

- `creative:submit` and `creative:revise` take `ruleFlags: [{ ruleId, note }]`:
  the brand-book rules this version may break and why. The reviewer sees them
  inside the creative's review instead of in the round note. `creative:list`,
  `creative:get` and `creative:regions` return them.
- Needs the matching app deploy: an older one refuses the field.

## 0.16.0 (2026-11-09)

- Paid-ad creative review. `ad-book` reads a brand's products, cutouts and
  rules; `ad-product:import`, `ad-product:update`, `ad-product:cutout`,
  `ad-rule:import` and `ad-rule:update` write them.
- `creative:iteration:create` and `creative:iterations` manage a product's
  rounds; `creative:submit --image <file>` uploads a generated image and
  submits it for review; `creative:list` and `creative:get` pull the comments
  on the current revision with each region in normalized and pixel
  coordinates; `creative:revise` sends the next version with a response note.
- `creative:regions --out <dir>` writes the reviewed image, an overlay with
  every box numbered, a crop per box and `regions.json`, so a revise run can
  change exactly the marked areas and keep the rest. PNGs need nothing else;
  JPEG and WebP use macOS `sips` or ImageMagick.
- Needs the matching app deploy: these commands 404 on an older one.

## 0.15.0 (2026-10-30)

- `ads:accounts --brand <id>` lists the brand's connected ad accounts, and
  every ads command takes `--account <accountId>`, which a brand with
  several accounts needs.
- `ads:insights` takes `--sort <metric> [--order asc|desc]`, several
  comma-separated ids in `--campaign` and `--adset`, `--compare` (adds
  `totals` and the previous period's `previous: { range, totals }`) and
  `--table` (adds a ranked Markdown `table`, with the period comparison
  under `--compare`).
- SKILL.md lists the row metrics the Ads Manager columns brought (results,
  cost per result, link CTR and CPC, the purchase funnel, purchase value and
  ROAS, video plays) and how to report them.

## 0.14.0 (2026-10-28)

- `ideas`, `reviews` and `draft:get` return each post's `plannedDate` and
  `reviewDate`: the `YYYY-MM-DD` day the campaign review lists it on, in the
  campaign's time zone (a booked slot, else the draft's plan slot, else the
  plan's date, else `plannedDate`). `post:date` returns both too, so a move
  can be checked against what the review shows.
- `post:title --idea <ideaId> --title <text>` renames a stored post (at most
  200 characters). An imported plan's post keeps its title (409).
- `draft:title --id <draftId> [--title <text>] [--variant-note <text>]`
  renames a draft or rewrites its variant note in any status, approved
  included, without touching its caption, media, revision or approval
  (`--variant-note ''` clears it). Refused (409) on an imported plan's post,
  for a new title on a draft with planned images, and while its pre-review
  runs.

## 0.13.0 (2026-10-26)

- A post in `posts:submit` may carry `plannedDate` (`YYYY-MM-DD`), the day
  of the content calendar it belongs to. The campaign review lists posts by
  that day, top to bottom, however they were submitted; nothing is
  scheduled from it. The CLI rejects dates that do not exist.
- `post:date --idea <ideaId> (--date YYYY-MM-DD | --clear)` sets or clears
  the planned date of a post already stored. An imported plan's post keeps
  its plan date (409).

## 0.12.0 (2026-10-21)

- `publications --brand <id> (--month YYYY-MM | --since --until)` lists what
  Bichon scheduled or published in a window of up to 62 days, across
  campaigns: each row's `status`, `method`, `permalink`, `lastError`,
  `attempts`, and for published rows `reads.at24h` / `reads.at7d` (`verified`,
  `unverified`, `not_due` or `missing`, with views, likes, comments, reposts,
  quotes, shares). Days are read in the machine's time zone; `--out` writes
  the rows and prints counts.
- SKILL.md gains a Publications section: permalink is the only join key to
  platform posts, compare only `verified` reads of the same checkpoint, and
  the reads are for reports to the manager, never captions.
- Every `YYYY-MM-DD` option (`publications`, `ads:insights`) now rejects
  dates that do not exist, such as `2026-02-30`, instead of rolling them
  over to the next month.

## 0.11.0 (2026-10-14)

- Threads follow-up replies: a Threads entry in `posts:submit` or
  `drafts:submit` may carry `followUps`, up to 10 texts of at most 500
  characters, published right after the post as replies to it, in order.
  The CLI checks the list shape locally (at most 10, each 1 to 1000
  characters); the server counts the 500 characters and refuses the field
  on any non-Threads account (400). On a rewrite, omitting `followUps`
  keeps the stored ones and `[]` removes them.
- `draft:get` and `reviews` return `followUps`.
- SKILL.md gains a Follow-ups paragraph in the Drafts section: use them for
  "question first, answers as replies" posts.

## 0.10.0 (2026-10-02)

- `research:pending` batches come nearest the brief first. The result (and
  the `--out` summary) carries `order`: `similarity` for items ranked
  against the campaign's brief and personas, best first, or `recency` for
  items the server could not rank (imported Threads posts, or no ranking
  available), newest first.
- `research:submit` returns `useful`: how many stored analyses are useful and
  on-topic.
- SKILL.md gains a Nearest first section: analyze every `recency` batch, and
  stop leasing `similarity` batches once two rounds in a row come back less
  than a third useful.
- Older servers return neither field; the skill then analyzes everything, as
  before.

## 0.9.0 (2026-10-02)

- Every ad carries a `brief`, what the ad tests: `ads:create --kind ad`
  requires it and checks it locally (`angle` and `hook` required, ≤ 300
  chars each; optional `personaKey` ≤ 80, `offer` ≤ 200, `coreMessage`
  ≤ 500, `ideaId`; no other keys). Bichon stores it with a snapshot of the
  creative's copy and never sends it to Meta.
- `ads:update --kind ad` takes an optional `brief` that replaces the stored
  one; a file holding only `brief` is valid and changes nothing on Meta. An
  ad built in Ads Manager gets a record once it is briefed this way.
  `brief` on a campaign, ad set or creative is rejected.
- `ads:records --brand <id> [--campaign <id>] [--adset <id>] [--limit
  1..200]` lists each ad's brief, source idea, creative and copy, newest
  first (`GET /agent/v1/brands/:id/ads/records`).
- SKILL.md explains the brief, how to vary one thing per ad set, and how to
  read `ads:records` with `ads:insights --level ad`.
- Needs the Bichon server release with ad records; older servers reject the
  `brief` field and have no `ads:records` route.

## 0.8.0 (2026-10-02)

- Ads commands, all under `--brand <id>` and backed by
  `/agent/v1/brands/:brandId/ads`:
  - `ads:account`: the connected Meta ad account (`currency`,
    `timezoneName`, `budgetUnitsPerCurrency`), its Pages with linked
    Instagram accounts, and pixels.
  - `ads:insights [--level account|campaign|adset|ad] [--range <preset>]
    [--since YYYY-MM-DD --until YYYY-MM-DD] [--daily] [--breakdown <b>]
    [--campaign|--adset|--ad <id>] [--limit 1..500]`: performance rows;
    `--range` with `--since`/`--until`, or only one of the two dates, is
    rejected locally.
  - `ads:list --kind campaigns|adsets|ads|creatives [--campaign <id>]
    [--adset <id>] [--limit 1..200]`.
  - `ads:create --kind campaign|adset|creative|ad --file params.json
    [--dry-run]` and `ads:update --kind campaign|adset|ad --id <metaId>
    --file patch.json [--dry-run]`: Meta Marketing API fields, checked
    locally against the server's allowlist (unknown or missing fields, a
    `status` other than `PAUSED`, money that is not a positive integer,
    fields fixed at creation).
  - `ads:media:add --file <jpg|png|mp4|mov> [--name <name>]`: images up to
    8 MB, videos up to 200 MB, uploaded the way `draft:media:add` uploads;
    `ads:media [--kind image|video] [--limit 1..200]` lists them.
  - `ads:targeting --type interest|geo|locale --q <text>`.
- Meta ids (`--campaign`, `--adset`, `--ad`, `--id`) must be digit strings.
- Storage uploads (`draft:media:add` too) now time out after 10 minutes
  instead of 2, for large videos.
- SKILL.md gains an Ads section: the prerequisite connection, reading and
  reporting performance, the build order with one example per kind, and the
  rules (everything paused, only a manager activates, money in the smallest
  currency unit, new creative instead of an edit, Taiwan and EU advertiser
  identity, `meta_rejected`). The skill also triggers for ads work.
- SKILL.md documents two server defaults: a campaign with no budget of its
  own (budget on the ad sets) gets `is_adset_budget_sharing_enabled: false`
  unless set, and a new ad set without `targeting.targeting_automation` gets
  `{ advantage_audience: 0 }`, so the targeting is used as written. Params
  target Meta Marketing API v25.0.
- Needs the Bichon server release that has the `/brands/:brandId/ads`
  routes; older servers have no route for the `ads:*` commands.

## 0.7.0 (2026-10-01)

- `research:add --campaign <id> --file captures.json [--dry-run]` hands in
  pages and posts the agent read itself (`bichon-research-captures/v1`,
  `schema --bundle captures`): at most 25 items per call and 300 per
  campaign, each with `kind`, `url` and the verbatim `text`; posts also need
  `username`. It posts to `POST /agent/v1/campaigns/:id/research/captures`
  and returns `{ added, updated, unchanged, rejected, captured, limit }`.
- Captured items are pending research like collected ones: lease them with
  `research:pending`, analyze, `research:submit`, then cite the `signalId`
  and `versionId` that `evidence` returns.
- SKILL.md gains a Capture section and the `research:add` rejection codes.
- `posts:submit` documents the duplicate check: `plan.near_duplicate`
  rejections and the `plan.possible_duplicate` / `plan.duplicate_unchecked`
  warnings on accepted posts.
- Needs the Bichon server release that has
  `POST /campaigns/:id/research/captures`; older servers have no route for
  `research:add`.

## 0.6.0 (2026-10-01)

- `posts:submit --campaign <id> --file posts.json [--dry-run]` replaces
  `ideas:submit`: one call stores the run, each accepted post's brief and its
  captions, and voice-checks the drafts. It posts to
  `POST /agent/v1/campaigns/:id/posts`; `--dry-run` reports
  `bundle: 'posts'` with `posts` and `drafts` counts.
- The bundle is `bichon-posts/v1` (`schema --bundle posts`): `posts[]`, at
  most 5, each post is the old idea fields plus an optional `reviewNote`
  (at most 300 chars, what the manager should check) and `drafts[]` (1–10,
  one caption per target account). A `bichon-ideation-run/v1` bundle is
  refused with a hint to use `posts:submit`; `noIdeasReason` is now
  `noPostsReason`.
- `drafts:submit --idea` rewrites a stored post's drafts or adds drafts for
  accounts it has none for. `run:get` and `ideas` stay.
- `context.limits.maxIdeas` is now `maxPosts`.
- The `assigned` idea status is gone; `ideas --status assigned` is rejected.
- A rejected draft is final: it can no longer be rewritten or resubmitted.
  The post is discarded once every account's draft is rejected.
- `reviews` returns at most 50 drafts, as the server does.
- Breaking: needs the Bichon server release that has
  `POST /campaigns/:id/posts`; older servers have no route for
  `posts:submit`.

## 0.5.0 (2026-10-01)

- `draft:media:add --id <draftId> --file <image>` uploads a JPEG, PNG or
  WebP (at most 8 MB) and attaches it as the draft's next image;
  `draft:media:remove --id <draftId> --media <mediaId>` removes one.
- `draft:get` returns each image's `mediaId`, `contentType` and
  `errorMessage` next to `kind`, `status` and `order`.
- The workflow attaches an `image` post's images before hand-over, and the
  review loop replaces an image a request asks to change. The studio is gone:
  images come from the agent.

## 0.4.0 (2026-09-30)

- `reviews --campaign <id> [--status changes_requested|submitted|approved|all]
  [--history]` lists the campaign's drafts under review (default
  `changes_requested`, at most 50) with `revision`, `reviewNote` and
  `requests`: the manager's and client's comments on the current revision
  (`--history` for every revision), with decision and expiring image URLs.
- `draft:get` also returns `revision` and `requests`.
- DraftsBundle entries accept an optional `responseNote` (at most 1000
  chars): what the rewrite changed, stored on the draft's next revision.
- SKILL.md gains a Review loop step after Hand over: read every request and
  its images, rewrite the caption, add a `responseNote`, `drafts:submit`
  (withdraws a submitted draft), then `draft:submit` for the next revision;
  two rounds per session. Approved drafts cannot be rewritten (409
  `draft_status`).
- `threads` returns `{ keywords, items, pendingCount }`; Threads findings
  are gone.

## 0.3.0 (2026-09-29)

- The account playbook is part of the server's channel analysis.
  `analysis:request --brand <id> --profile <socialProfileId>` replaces
  `playbook:request`; there is no approval step.
- Context accounts carry `analysisStatus`, `analysis` (formats with
  `skeleton`, `openers` and `modelPosts`, `rules`, `fingerprintLine`),
  `voice` and `managerNotes`. `playbook`, `playbookStatus`, `usage`,
  `recentPosts`, `audience` and post metrics are gone.
- SKILL.md: `layoutModelPostId` must be one of the format's
  `modelPosts[].externalId`; captions follow the format's skeleton and model
  post and `analysis.rules`, with `managerNotes` first; drafts are
  voice-checked when the account has a ready analysis.
- Local research analysis: `research:collect`, `research:runs`,
  `research:pending` (`--out` writes the leased batch to a file),
  `research:submit` and `research:sources`. ResearchAnalysisBundle files are
  validated locally (`--dry-run` validates only; `schema --bundle research`).
- SKILL.md gains a Research section: collect, lease batches, one Opus analyst
  subagent per batch in parallel (sequential without subagents), submit until
  nothing is pending. It carries the analyst brief as a template and a
  validated ResearchAnalysisBundle example.
- `evidence`, `threads` and `competitors` return analyzed items only;
  `evidence --kind` filters by item kind, and `context --out` reports the
  research counts.
- Ideation: evidence entries cite `{ signalId, versionId?, reason, excerpt? }`
  or `{ discoveryId, reason }`; unanalyzed items are rejected
  (`evidence_not_analyzed`). `active_discussion` replaces
  `growing_discussion`, which is rejected; `competitor_performance` needs a
  cited competitor post with an engagement read. No trend claims.

## 0.2.0 (2026-09-29)

- Campaign intake: `brand:context`, `personas:draft`, `personas:set`,
  `campaigns:create`, `campaigns:update` (`--impact-key`) and `threads`.
- CampaignSetup and personas files are validated locally against the API
  bounds (`--dry-run` validates only); `schema --bundle setup|personas`
  prints their JSON Schemas.
- A 409 `impact_confirmation` from `campaigns:update` is printed unchanged
  (with `impactKey` and `impact`) so the agent can confirm with the manager
  and resubmit.
- `playbook:request` asks the server to build an account playbook; SKILL.md
  checks every target account's playbook after loading context and points the
  manager to the Connections page to approve it. Without an approved playbook
  the account keeps `voice` and `recentPosts`, and its `formatPlan` entries
  are ignored.
- SKILL.md gains an Intake section: fill the gaps of an existing campaign, or
  interview the manager for a new one against the brand's data and create it
  after a confirmed summary.

## 0.1.0 (2026-09-28)

- First release against the Bichon agent API v1 (`/agent/v1`).
- Commands: `setup`, `config`, `health`, `brands`, `campaigns`, `context`
  (`--out` to a file), `evidence` (semantic `--q`), `competitors`, `ideas`,
  `ideas:submit`, `run:get`, `drafts:submit`, `draft:get`, `draft:submit`,
  `schema`.
- `ideas:submit` and `drafts:submit` validate bundles locally against the API
  bounds before sending and report every offending path; `--dry-run` validates
  only.
- SKILL.md carries the ideation discipline (persona → reader POV → core
  message → format plan, claim and why-now rules) and the caption rules
  (playbook skeleton and model post, channel voice, content language, voice
  check repair loop).
- Config resolution: `BICHON_AGENT_API_KEY`, `--config` / `BICHON_CONFIG_PATH`,
  nearest `.bichon/config.json`, `~/.config/bichon/config.json`. Base URL from
  `BICHON_AGENT_BASE_URL`, `setup --base-url`, or the production default.
