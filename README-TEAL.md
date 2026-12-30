# Metabase Teal

A custom-branded fork of [Metabase](https://github.com/metabase/metabase) (OSS edition), maintained under the terms of the [AGPL v3 license](LICENSE-AGPL.txt).

Changes are limited to branding plus one additive scheduling option (see [Functional changes](#functional-changes)). All upstream features, connectors, and APIs are preserved as-is — nothing upstream offers is removed or altered.

---

## Branding

### Colour Palette

| Role | Hex | Used for |
|------|-----|----------|
| Primary brand | `#135756` | Buttons, links, interactive elements |
| Nav background | `#012D2C` | Top navigation and admin bar |
| Nav deep | `#001A19` | Inverse/depth nav backgrounds |
| Accent gold | `#E2B018` | Warnings and highlights |
| Accent cream | `#FDF0C8` | Warning backgrounds |

Brand-tinted colours in the UI derive from a single `--mb-color-core-brand` value, which upstream generates from the `brand` theme key — so overriding `brand` cascades through the whole brand ramp. Changing the theme files below (plus the font setting) is sufficient to retheme the entire application.

**Modified files:**
- `frontend/src/metabase/ui/colors/constants/themes/light.ts`
- `frontend/src/metabase/ui/colors/constants/themes/dark.ts`

### Theme colours are `hsla` literals

Upstream's `themes.unit.spec.ts` requires every theme colour that does not derive from the whitelabel brand to be an `hsla(...)` literal, because static viz parses theme colours server-side and cannot resolve hex-with-`color-mix` expressions. So the theme files hold the palette above as `hsla` values, converted from the original hex (each converts back to the same 8-bit RGB). If you ever need the original definitions again, they were:

| Original value | `hsla` literal in the theme files |
|----------------|-----------------------------------|
| `#135756` | `hsla(179.1, 64.2%, 20.8%, 1)` |
| `#012D2C` | `hsla(178.6, 95.7%, 9%, 1)` |
| `#001A19` | `hsla(177.7, 100%, 5.1%, 1)` |
| `#E2B018` | `hsla(45.15, 80.8%, 49.02%, 1)` |
| `#FDF0C8` | `hsla(45.3, 93%, 88.8%, 1)` |
| `color-mix(in srgb, #E2B018, white 70%)` | `hsla(45.1, 77.7%, 84.7%, 1)` |
| `color-mix(in srgb, #E2B018, black 70%)` | `hsla(45.1, 80.8%, 14.7%, 1)` |
| `color-mix(in srgb, #E2B018, black 50%)` | `hsla(45.1, 80.8%, 24.5%, 1)` |

### Font

The default UI font is **Poppins** (already bundled with Metabase upstream). Changed in:
- `src/metabase/appearance/settings.clj` — `:default "Poppins"`

### Emails and server-rendered output

The theme files above only feed the browser. Emails, the chart images inside them, and the PDF attachment are rendered on the server, which cannot read the frontend theme — so each resolves branding through its own path. Note that `application-colors` and `application-font` are gated behind the `whitelabel` premium feature, so on an OSS build the **defaults** are the only lever.

**Brand colour.** `metabase.appearance.settings/default-application-color` is the single backend source of the teal, and `application-color` falls back to it. That one value reaches email links, section headers, minibars, the dashboard/bell icon PNG, button styles and the OAuth consent page. Keep it in sync with the `core-brand` key in the theme files. The `application-colors` setting itself still calls it `brand`: that is a persisted contract upstream did not change.

**Font.** Poppins is used for email body text, rendered tables, chart labels and PDFs:

- `resources/fonts/pdf/Poppins-{Regular,Bold,Black}.ttf` — vendored next to the Noto faces and the Lato TrueType files upstream keeps there. The `.woff2` files in `frontend/fonts/Poppins` are for the browser; Java's AWT (`Font.createFont`) and PDFBox both need TrueType. Licensed OFL-1.1 (`frontend/fonts/Poppins/OFL.txt`).
- `src/metabase/channel/render/style.clj` — `font-style` and `register-fonts!`
- `src/metabase/channel/render/png.clj` — `wrap-non-brand-font-chars` and the body font
- `src/metabase/channel/render/pdf/font.clj` — `:brand-regular` / `:brand-bold`
- `src/metabase/channel/email/_dashsub_alert_header.hbs`, `_header.hbs` — webfont `@import` plus `font-family`
- `frontend/src/metabase/static-viz/constants/fonts.ts` — the one place static viz names the font

**Script coverage caveat.** Poppins covers Latin, Latin Extended and Devanagari, but **not** Cyrillic, Greek or Vietnamese, all of which Lato did. Those scripts now depend on fallbacks that already existed: `wrap-non-brand-font-chars` swaps the whole string to `sans-serif` for PNG rendering, and PDFBox falls back per glyph to Noto Sans. Worth checking if you add a locale.

**Chart label metrics.** Static viz renders in a headless GraalVM context and cannot measure text with a real font, so upstream ships a precomputed width table for Lato (`constants/char-sizes.ts`). Poppins is ~9% wider on average (~17% at bold), so reusing that table would under-measure every label and crowd axis margins, truncation and legend layout. We ship our own table instead:

- `frontend/src/metabase/static-viz/constants/poppins-char-widths.ts` — generated; do not hand-edit
- `dev/src/dev/static_viz_font_widths.clj` — the generator. Rerun after changing the Poppins asset:
  ```bash
  clj -M:dev -m dev.static-viz-font-widths
  ```
- `frontend/src/metabase/static-viz/lib/text.ts` prefers these widths and falls back to the Lato table per character for anything Poppins lacks.

Static viz hardcodes Poppins rather than following `application-font`, because the width table is font-specific. Upstream has the same limitation with Lato.

**Logo.** Upstream points the email logo at `http://static.metabase.com/email_logo.png` — a fixed blue PNG, fetched over plain HTTP. We rasterise the bundled `logo.svg` in the brand colour and embed it as an inline (`cid:`) attachment instead:
- `src/metabase/channel/render/js/svg.clj` — `branded-logo`
- `src/metabase/channel/email/logo.clj` — `logo-bundle`
- `src/metabase/channel/impl/email.clj` — `resolve-logo`, shared by the card, dashboard and system-event email paths

Any new send path whose template shows the logo must go through `logo-bundle` (or `messages/with-logo-attachment`, which writes the image into the per-send attachment directory its caller removes afterwards), or the `cid:` reference resolves to nothing and the recipient sees a broken image.

The PDF attachment's "Made with Metabase" badge is recoloured in `src/metabase/channel/render/pdf.clj` (`brand-svg-colors`) and `resources/fonts/pdf/metabase_logo_with_text.svg`. Its secondary tint `#ACC4C4` is the teal at the same 35%-over-white ratio that upstream's `#C2DAF0` was of its `#509EE3`, so the logo keeps its visual weight.

### Dark-mode sidebar legibility

Upstream colours the selected/hover sidebar item's text and icon with the brand colour itself. On our dark theme that is teal-on-teal (the background is a brand tint), so it fails contrast. We point the selected/hover **foreground** at the `text-selected` token (white in dark, neutral in light) while leaving the tinted background as-is. Both the main navigation links and the collection tree share one CSS module, which defines a `--sidebar-accent-color` custom property: `core-brand` normally, `text-selected` while a row is hovered or selected. The row text uses the same token, and the `.icon` and `.toggle` classes colour the icon and expand toggle from the property. They are classes rather than Mantine `c` props because `c` only accepts colour-token names. Patched in:
- `frontend/src/metabase/nav/sidebar-links.module.css`
- `frontend/src/metabase/nav/components/SidebarLink/SidebarLink.tsx`
- `frontend/src/metabase/nav/components/MainNavbar/CollectionTree/CollectionTreeNodeList/SidebarCollectionLink/SidebarCollectionLink.tsx`

These are shared upstream components (not isolated Teal files), so they can conflict on a sync if upstream restyles the navbar — see [Resolving a sync conflict](#resolving-a-sync-conflict).

---

## Functional changes

### Monthly subscriptions on any day of the month

Upstream's monthly schedule picker offers only three days of the month: **First**, **15th (Midpoint)**, and **Last**. We sync data and refresh dashboards on the 3rd of the month and notify clients a couple of days later, so we need to pick an arbitrary day. The picker now offers **every day from the 1st to the 28th**.

Days 29–31 are deliberately excluded: they don't occur in every month, so a subscription set to the 30th would silently skip February. Capping at 28 means a monthly subscription always fires.

**Wire format.** The existing `pulse_channel.schedule_frame` column carries a new family of values, `day-1` … `day-28`, alongside the upstream `first` / `mid` / `last`:

| `schedule_frame` | Meaning | Cron day-of-month |
|---|---|---|
| `first` | 1st, or "first \<weekday\>" when `schedule_day` is set | `1` or `<dow>#1` |
| `last` | Last day, or "last \<weekday\>" when `schedule_day` is set | `L` or `<dow>L` |
| `mid` | 15th | `15` |
| `day-5` | 5th | `5` |

`day-N` frames are mutually exclusive with `schedule_day` — a specific calendar day has no weekday — so selecting one hides the weekday dropdown, exactly as `mid` already did. The 15th keeps the `mid` value rather than gaining a duplicate `day-15`, so existing subscriptions are untouched. No database migration is needed: the column is already `varchar(32)`.

**Modified files:**
- `src/metabase/util/cron.clj` — the `schedule_frame` schema, and both directions of the cron conversion
- `src/metabase/pulse/schema.clj` — the frame names the API and model accept, and `schedule-fits-type?`, which rejects a weekday on a `day-N` frame. Built from `calendar-day-frames` in `cron.clj`, so the schemas and the cron conversion cannot drift apart
- `frontend/src/metabase/utils/schedule-frame.ts` — **new**, all of the shared frame logic
- `frontend/src/metabase-types/api/settings.ts` — `ScheduleFrameType`
- `frontend/src/metabase/utils/time-dayjs.ts` — `formatFrame`, the shared schedule label
- `frontend/src/metabase/notifications/pulse/subscription-formatting.ts` — the summary sentence, which reads "monthly on the 5th at 3:00 PM" for a `day-N` frame, and "15th" (not "15th (Midpoint)") for `mid`. Upstream also had a title variant, `formatSubscriptionSchedule`, which carried the same wording until 0.65.4 removed it as unused
- `frontend/src/metabase/common/components/Schedule/{Schedule.tsx,cron.ts,domain/schedule.ts}` — the schedule component. Upstream deleted its older `SchedulePicker` in 0.64 and moved dashboard subscriptions onto this one, so the day picker now lives here. `Schedule` takes an `allowCalendarDays` prop that adds days 1-28 to the monthly select; only the email and Slack subscription sidebars set it. Everywhere else (question alerts, transform jobs, database sync and cache schedules) it is off and the select keeps upstream's first, 15th and last. `cron.ts` and `domain/schedule.ts` handle `day-N` regardless of the prop, so such a value is converted to and from cron and never has a weekday attached.

Day labels are localized ordinals produced by dayjs' `Do` token, so they follow the user's locale. Locales whose dayjs build has no ordinal form fall back to the bare number.

> **⚠️ Before rolling back to an unpatched build**, clear the new values first:
> ```sql
> UPDATE pulse_channel SET schedule_frame = 'first' WHERE schedule_frame LIKE 'day-%';
> ```
> Unpatched code rejects `day-N` as an invalid frame while building Quartz triggers at startup, and that loop is not error-isolated — a single unrecognised row stops triggers being created for **all** dashboard subscriptions. This also applies if a sync conflict is ever resolved by dropping this commit.

---

## Versioning

This fork uses upstream version tags directly (e.g. `v0.64.14`) — there is no independent versioning scheme. An image's tag is the upstream version it was built on, so the image version always corresponds exactly to the underlying Metabase version. See [Release lines](#release-lines) for which ref produces which image.

---

## Upstream

`master` tracks the newest upstream Metabase release. Rather than *merging* upstream into `master`, it **rebases** the handful of Teal commits on top of each new upstream release tag, so `master` stays a clean, linear history:

```
<upstream release tag>  ──►  Apply Teal branding  ──►  <automation commits>   (master)
```

This is a **rebasing fork**: every sync rewrites `master` — our commits get new SHAs on top of the newer upstream base — and force-pushes it. That is expected and normal for this repo. Do not "fix" the history by merging upstream in; that is what created the tangled history this layout replaced.

---

## Release lines

Two kinds of ref produce images:

| Ref | Follows | Rebased | Image tags | Used for |
|-----|---------|---------|------------|----------|
| `master` | the newest upstream release | daily, automatically | `:vX.Y.Z` and `:latest` | trying the newest release |
| `teal-lts-vX.Y.Z` | one upstream LTS release line | daily, automatically, as a new branch per patch release | `:vX.Y.Z` only | production |

The newest upstream release is often not an LTS one. Upstream supports an LTS release for at least 14 months and other releases for about two (see [Metabase's version support](https://www.metabase.com/version-support)), and `master` moves to each new release as it ships. Production therefore pins an image built from a release-line branch, never `:latest`.

Each lane has its own daily sync: [`teal-sync-upstream-release.yml`](#upstream-sync--teal-sync-upstream-releaseyml) moves `master`, and [`teal-sync-upstream-lts.yml`](#lts-release-line-sync--teal-sync-upstream-ltsyml) moves the release line. The commands below are what the LTS sync does, for catching up by hand or finishing a conflict. From `vX.Y.A` to `vX.Y.B`:

```bash
git fetch origin && git fetch upstream tag vX.Y.B --no-tags
git checkout -b teal-lts-vX.Y.B origin/teal-lts-vX.Y.A
git rebase --onto vX.Y.B vX.Y.A
git range-diff vX.Y.A..origin/teal-lts-vX.Y.A vX.Y.B..HEAD   # every line should be "="
git push -u origin teal-lts-vX.Y.B
gh workflow run teal-docker-publish.yml --ref teal-lts-vX.Y.B -f version=vX.Y.B
```

A new branch per patch release leaves the previous release's branch intact, so its image can always be rebuilt. A conflict is resolved as under [Resolving a sync conflict](#resolving-a-sync-conflict).

The LTS sync stays on the one line set by `LTS_LINE`. The first release of the next LTS line restructures code we patch, so port it by hand (`master` is the natural starting point), cut the first `teal-lts-v<new line>.*` branch from the result, and only then change `LTS_LINE`.

---

## Automation

### Workflow Management — `teal-enforce-workflows.yml`

Metabase upstream ships ~100 GitHub Actions workflows. On a fork, all of them are inherited and enabled by default. The enforce workflow disables any workflow whose filename does not start with `teal-`, keeping only this fork's own automations active.

**Triggers:**
- Automatically on any push to `master` that touches `.github/workflows/` — catches new upstream workflows arriving via a sync
- Manual dispatch — use this for the **initial bulk disable** after first push

**Initial setup:** after pushing this repository for the first time, run the workflow manually via:
> Actions → Enforce Workflow Allowlist → Run workflow

### Upstream Sync — `teal-sync-upstream-release.yml`

Daily, rebases this fork's Teal commits on `master` onto the latest upstream release tag (see [Upstream](#upstream)). Release-line branches are handled by [`teal-sync-upstream-lts.yml`](#lts-release-line-sync--teal-sync-upstream-ltsyml) (see [Release lines](#release-lines)).

| Outcome | Result |
|---------|--------|
| Clean rebase | `master` is rebased and **force-pushed** automatically; that push to `master` triggers a Docker build |
| Conflicts | The rebase is aborted and the **job fails**, with a step-by-step resolution runbook in the job summary and an error annotation on the failure notification |

**Trigger:** Daily at 06:00 UTC, and available as a manual trigger.

**Requires:** A repository secret named `SYNC_TOKEN` — a fine-grained PAT scoped to this repo with **Contents** and **Workflows** read/write permissions. A PAT (rather than the default `GITHUB_TOKEN`) is required because pushes made with `GITHUB_TOKEN` do not trigger other workflows — the force-push to `master` needs to trigger the Docker build.

#### Why conflicts fail the job instead of opening a PR

This is non-standard, so it's worth stating plainly. Landing a sync **rewrites `master`** (rebase + force-push). GitHub's "Merge" button cannot do that: the rebased branch and `master` have diverged history, so GitHub reports the PR as conflicting, and merging it would *duplicate* the Teal commits. A PR from a sync branch is still a good review vehicle, but it is never merged with the button. Issues are disabled on this fork, so the conflict is surfaced by **failing the workflow** — the resolution runbook is written to the run summary — and you land the resolution with a force-push (below).

#### Resolving a sync conflict

The failed run's summary contains the exact commands for that specific release; the shape is always:

```bash
git fetch origin && git checkout master && git reset --hard origin/master
git remote add upstream https://github.com/metabase/metabase.git 2>/dev/null || true
git fetch upstream tag <TAG> --no-tags

# Replay our commits onto the new release (<OLD_BASE> is printed in the summary):
git rebase --onto <TAG> <OLD_BASE>
# ...resolve the conflicts (see below), then:
git add -A && git rebase --continue

# Push to a branch first, not master:
git push -u origin HEAD:teal-sync-<TAG>
```

Only files this fork also modifies can conflict — in practice the theme files, the sidebar stylesheet and components, and the email, render and scheduling files listed under [Branding](#branding) and [Functional changes](#functional-changes). Conflicts come in two kinds:

- **Textual** — upstream edited lines next to ours. Resolve key by key, as set out for the theme files below.
- **Structural** — upstream renamed tokens, or moved or deleted a file one of our commits modifies (git reports `modify/delete`, or the same hunk keeps conflicting). Picking a side either resurrects a dead file or silently drops the patch. Take upstream's version of the file and **re-implement what the patch was for** against the new structure; each section above says what its patch is meant to achieve. Where upstream has moved the code a patch lived in, extend the new shared definition rather than re-creating the old one (for example, schedule validation now lives in one shared schema, so `day-N` is added there).

Note the rollback warning under [Functional changes](#functional-changes) before ever considering dropping the scheduling commit.

**Test before landing.** Run the **Teal Tests** workflow against the branch (*Actions → Teal Tests → Run workflow*, or `gh workflow run teal-test.yml --ref teal-sync-<TAG>`; see [Tests](#tests--teal-testyml)). The tests render nothing, so also check by eye what they cannot: the dark-mode sidebar (selected and hovered rows) and a test subscription email.

**Land it.** Tag the old tip so it can be restored, then force-push the branch over `master`. The push triggers the Docker build:

```bash
git tag backup/master-<description> origin/master && git push origin backup/master-<description>
git push --force-with-lease=master:<current master sha> origin teal-sync-<TAG>:master
```

Squash any review fixes into the commit they belong to first (`git rebase -i --autosquash`), so the stack stays a short, well-named series, and keep the subject `Apply Teal branding` exactly: the sync finds the stack by it.

**Conflict resolution for the theme files:** `light.ts` and `dark.ts` are the files most likely to conflict, because Teal overrides individual colour values on lines next to ones upstream keeps changing. Resolve them key by key rather than taking either side wholesale:

- **Teal overrides the key** (`core-brand`, navbar, warning, focus and hover colours): keep the Teal value. Where upstream points a key at `baseColors.blue[...]`, use the matching `baseColors.brand[...]` step instead, because `brand` follows `--mb-color-core-brand` and `blue` is Metabase's own colour.
- **Teal has no opinion on the key** (everything else, including gold, `icon-*` and any new token): take upstream exactly. Do not revert it to the old form just because it sits beside a Teal line.
- **Check every new upstream key.** A new token built from `baseColors.blue[...]` needs a `brand` or Teal-literal equivalent. Tokens built from `brand` or the neutral `orion` scales need nothing.
- **Lint header:** Teal's hex literals require `/* eslint-disable metabase/no-color-literals */` at the top of both theme files. Upstream removes it from `light.ts` when it has no literals of its own, so re-add it if a sync drops it.
- **Verify:** `grep -n "blue\[" frontend/src/metabase/ui/colors/constants/themes/*.ts` should return nothing.

Two branding conflicts need more than picking a side. If upstream changes the Lato asset paths or adds a font weight, mirror the change onto the Poppins paths in `render/style.clj` and `render/pdf/font.clj` rather than reverting them. And if upstream regenerates `char-sizes.ts` or changes how `lib/text.ts` measures, re-run the width-table generator afterwards — a stale table shows up as crowded or clipped chart labels in emails, not as a test failure.

The next daily run (or a re-run) goes green once `<TAG>` is on `master`.

### LTS Release-Line Sync — `teal-sync-upstream-lts.yml`

Daily, keeps the release line production runs current. It finds the newest published upstream patch release on the line set by `LTS_LINE` at the top of the file (for example `0.64`), takes the newest `teal-lts-v<line>.*` branch, rebases its Teal commits onto that release and pushes the result as a **new** branch, `teal-lts-<tag>`. It then dispatches the publish workflow on the new branch, with the tag as the version. Only published, non-prerelease `v0.<line>.N` tags count; the Enterprise `v1.x` tags are ignored.

| Outcome | Result |
|---------|--------|
| A branch for the newest release already exists | Nothing to do |
| Clean rebase | `teal-lts-<tag>` is pushed (never force-pushed, so the previous branch stays intact) and the image build starts; `:latest` is not touched |
| Conflicts | The rebase is aborted and the **job fails**, with the commands to resolve it on the release-line branch in the job summary |
| Branch pushed but image build not started | The **job fails** with the dispatch command in the job summary. The next run sees the branch and treats it as synced, so run that command by hand |

**Trigger:** Daily at 06:30 UTC, half an hour after the latest-release sync, and available as a manual trigger.

**Requires:** The same `SYNC_TOKEN` as the latest-release sync. The Teal commits include workflow files, and only a token with **Workflows** permission may push those. The image build is started with the job's own token, because `workflow_dispatch` is one of the few events that `GITHUB_TOKEN` is allowed to trigger.

**It does not deploy.** Production changes only when `metabase_image` is bumped in `hjn-tf`; the sync only has the image ready.

An LTS conflict is resolved like any other (see [Resolving a sync conflict](#resolving-a-sync-conflict) for textual versus structural conflicts), but on the release-line branch: the job summary prints the commands, which push a new `teal-lts-<tag>` branch and dispatch the build. There is no force-push and no backup tag, because nothing existing is rewritten.

### Docker Publishing — `teal-docker-publish.yml`

Builds the Metabase OSS image from the root `Dockerfile` and publishes it to the GitHub Container Registry (GHCR).

```bash
docker pull ghcr.io/decode-development/metabase-teal:latest
docker pull ghcr.io/decode-development/metabase-teal:v0.64.14  # specific version
```

**Triggers:**
- Push to `master` — the clean-sync path force-pushes `master`, which fires this build. (We can't trigger on the release tag: GitHub only runs a workflow that exists at the pushed ref, and the upstream tag commit carries no Teal workflow files.)
- Manual dispatch — builds whichever ref it is dispatched on, labelled with the `version` input. The input is optional on `master` (it defaults to the latest upstream release) and **required on any other ref**, such as a release-line branch (see [Release lines](#release-lines)). The LTS sync dispatches it this way for each new release-line branch.

> **Note:** The image is always built from a branded, rebased tip — `master` on a push, or the dispatched ref — never from the upstream tag commit, because the tag itself carries no Teal branding. The `version` only labels the image; the content is that ref's tip. `:latest` moves only for `master`, so a release-line build never overwrites it.

> **Note:** The build compiles the full frontend and backend from source and takes roughly 15–20 minutes on a standard GitHub-hosted runner. Layer caching (`type=gha`) reduces this on subsequent builds where the system setup layers are warm.

### Tests — `teal-test.yml`

Runs the backend and frontend test suites that exercise this fork's own patches (scheduling, email and PDF rendering, the brand colour and font, theme and static-viz) against whichever ref you choose. It is **manual only**: nothing here fires on a push or on the daily sync.

> Actions → Teal Tests → Run workflow, then pick the branch.

The inputs let you narrow or widen the run: `backend` and `frontend` switch each job off, `backend-namespaces` and `frontend-specs` choose what runs, and `static-viz` builds the static-viz bundle first (it is enabled automatically for the namespace that needs it). GitHub only offers a manual run for workflows on the default branch, but a dispatch against another ref runs *that ref's* copy of the workflow. Upstream's own test workflows cannot be used here: they are `workflow_call` only, they need Actions variables this fork does not set, and the enforce workflow disables anything not named `teal-*`.
