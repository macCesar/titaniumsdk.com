# Modernizing the legacy Titanium guides

**Proposal for review, December 13, 2026.** Recover useful tasks, examples and troubleshooting
advice from the old guides. Start with WebViews. Use the [review inventory](legacy-guide-review.csv)
to account for every source and record what a reader can actually do after each change.

The inventory is complete. The editorial review, device tests and guide changes are still ahead.
This proposal makes no changes to published pages, navigation or redirects.

## Source register

| Material                              | Fixed baseline                                                                                                                                                                                                                                        | How to use it                                                                                                                                          |
| ------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Original guides and associated images | [tidev/titanium-docs, docs/guide at 173db79](https://github.com/tidev/titanium-docs/tree/173db79fde34670d77a9836eb7c279d9fe6cfcd4/docs/guide)                                                                                                         | Read the original task, assumptions, examples and captions. Resolve each CSV path relative to this directory.                                          |
| Initial migration review              | [TiDev audit](legacy-guide-audit.md) and [per-page findings](legacy-guide-audit.json)                                                                                                                                                                 | Inspect the original verdict and reasons. A broken link can coexist with a useful technique.                                                           |
| Current guides at intake              | [tidev/titaniumsdk.com, content/docs at ba46bba](https://github.com/tidev/titaniumsdk.com/tree/ba46bba44b3c9037849bdba3d1134d30cb22be3d/content/docs) and [redirect map](../src/lib/docs/legacy-guide-redirects.json)                                 | Use the redirect as a starting point. Search other sections and the API reference before calling a task missing. Recheck the live tree before editing. |
| SDK baseline                          | [14.0.1.GA](https://github.com/tidev/titanium-sdk/releases/tag/14_0_1_GA), [registry metadata](../registry/sdk/14.0.1/metadata.json) and [SDK source at 7eed5a4](https://github.com/tidev/titanium-sdk/tree/7eed5a4a8a46254c605c9b18648b6bf7b369c09a) | Compare the versioned API, release notes, source and observed behavior. Record the exact GA tested.                                                    |
| Editorial and visual requirements     | [Writing guides](writing-guides.md), [image inventory](image-inventory.md) and [guide versions](../content/doc-versions.json)                                                                                                                         | Apply the site's current conventions. Work in the current major, v14 at intake. Keep archived guides separate.                                         |

To read an original without switching branches or copying a repository, run this in the existing
`titanium-docs` checkout. Substitute any `source_path` from the inventory.

```sh
source_path='Titanium_SDK/Titanium_SDK_How-tos/Integrating_Web_Content/Communication_Between_WebViews_and_Titanium.md'
git show "173db79fde34670d77a9836eb7c279d9fe6cfcd4:docs/guide/$source_path"
```

## What the counts mean

The original tree has 336 Markdown pages. The audit classified 121 for rewriting, 121 for merging,
two for keeping and 92 for archiving. Of those 92, 91 are release-note pages or indexes and one
covers Atom. Leave release history in its existing records. Keep Atom in the review so the decision
about editor support is explicit.

The remaining **245 sources** comprise 206 SDK, 31 Alloy and eight editor pages. They include
indexes, contributor material and tutorials. The current tree has **39 guide pages** including
indexes, plus seven reusable partials. The generated API reference is counted separately.
Several old pages can support one new task, and a single page can contain several tasks.
Subtracting the two totals cannot tell us how many tutorials are missing.

## Phase 1. Review coverage by task

Start with the five pilot sources. Apply the same review to every batch. Prioritize a broken
instruction readers still encounter, then a missing common task, then improvements to working
examples. The batches organize source material and can be split into smaller contributions.

| Batch       | Sources | Flagged | First questions                                                                                                                             |
| ----------- | ------: | ------: | ------------------------------------------------------------------------------------------------------------------------------------------- |
| pilot       |       5 |       1 | Can a reader exchange a message between a WebView and a native control on both platforms?                                                   |
| data        |      19 |       7 | Can they choose a store, query SQLite, handle network failures and transfer files? Which permissions or privacy settings apply?             |
| app         |      36 |      13 | Can they build accessible layouts, navigate, handle events, localize text and release resources? Check lists, gestures and animations.      |
| device      |      34 |       8 | How do camera, media, location, notifications and background tasks behave when permissions change or a device lacks a capability?           |
| alloy       |      32 |       6 | Can they connect views, controllers, models, collections and widgets, style them and clean up listeners?                                    |
| tools       |      48 |       6 | Can they debug, profile, extend, automate, sign and distribute an app? Check CLI, native modules and Hyperloop against maintained versions. |
| orientation |      49 |       7 | Which setup, editor, configuration, starter and framework instructions still lead to a working first app?                                   |
| contribute  |      22 |       4 | Which platform development and contribution procedures belong in contributor or SDK documentation?                                          |
| **Total**   | **245** |  **52** |                                                                                                                                             |

"Flagged" counts the original audit's `wrong` field among these 245 sources. Inspect the reason
before deciding what to keep. The audit's 69 flagged pages span all 336 sources.

### How to update the inventory

Keep one row per original path. Preserve `source_path`, `redirect`, `original_verdict` and
`original_wrong` as intake evidence. The redirect records the destination at the pinned site
revision. Record a proposed destination separately in `action`.

1. Set `status` to `reviewing`. Read the complete page, including examples and image captions.
   List each task and its expected result. Follow links to related pages and check for duplicates.
2. Record the current guide heading, API member, release or implementation evidence in `evidence`.
   For an apparent gap, record where you looked and the missing step. Use a linked topic note
   for multiple tasks with different outcomes. Record a decision for each task in that note.
3. Set `decision` to `covered`, `partial`, `missing`, `superseded`, `obsolete` or `mixed`.
   Set `action` to the exact section to extend, new page to propose, replacement to link,
   or reason to retain the existing coverage or retire the instructions.
4. Mark the row `reviewed` once evidence and action are present. Use `blocked` for an unresolved
   conflict and state the missing test or decision. Keep unexamined rows `pending`.
5. Use `verified` only after recording the resulting section, test results or documented
   no-change rationale in `verification`. For mixed pages close every task first.

Report sources reviewed, unresolved tasks, examples run on each platform and verified outcomes
separately. Keep every still-valid detail when merging overlapping guides. Compare the proposed
text with the old examples and the current page before removing anything.

## Phase 2. Build a WebView pilot

All five sources point to the [UI introduction](../content/docs/build/ui/index.md). The
[WebView API reference](https://titaniumsdk.com/docs/sdk/Titanium.UI.WebView) already explains
local and remote contexts and messaging. Test whether a reader can assemble a working example
from those resources. Use the following questions to draft a single end-to-end walkthrough.

| Historical source                                | What to review                                                                                                                                               |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `Integrating_Web_Content/README.md`              | Identify the reader's goal and the prerequisites worth preserving.                                                                                           |
| `The_WebView_Component.md`                       | Load a bundled HTML file, show loading and error states and remove any Studio-specific setup.                                                                |
| `Communication_Between_WebViews_and_Titanium.md` | Send a message from a button in the page, show it in a native control and send a reply. Verify the applicable event or script handler APIs on each platform. |
| `WebView_Use_Cases.md`                           | Select a useful scenario that works without third-party accounts or discontinued services.                                                                   |
| `WKWebView.md`                                   | Separate current iOS behavior from migration steps for older engines. Verify any platform-specific instructions.                                             |

Use controlled local content for the first example. Explain the trust boundary for remote
content separately. Check origins and message shape before acting on input. Avoid exposing
native capabilities to arbitrary pages. Test load failure, reload and closing and reopening
the window. One tap should produce one response after every reopening.

Deliver a runnable example, a short walkthrough, evidence from iOS and Android, and a reasoned
choice of location. Prefer a focused addition to an existing page where it fits. Discuss a new
page with maintainers before changing [the navigation structure](../src/lib/docs/ia.ts).
Check the five redirects against the chosen destination. Use the pilot review to refine the
remaining batches before repeating the process.

## Phase 3. Modernize the examples

- Write in English. Lead with the outcome, list prerequisites, name the files and show how
  to recognize success and recover from common failures.
- Use the supported stable SDK at the time of review. Record SDK, CLI, Alloy where applicable,
  OS and device versions. If the reference, release notes and implementation disagree, preserve
  the evidence and test the affected platform before stating a minimum version.
- Use modern JavaScript supported by the target. Prefer `const`, scoped `let`, template
  literals and destructuring where useful. Check optional chaining against the build pipeline.
  Use `async/await` for promises. Preserve event lifetimes, callback context and error handling.
- Show Alloy XML, TSS and controller files when the task depends on Alloy. Include Classic
  when the setup or behavior differs. Use localized strings for fixed app text.
- Keep runnable snippets short. Put a longer example in a maintained sample project and link
  the exact revision. Replace obsolete services, images and credentials with reproducible
  inputs. Verify reuse rights before bringing over historical assets.
- Run the example from a clean app on each supported platform. Check success, failure,
  permission denial where relevant and cleanup. Record platform limits and use real hardware
  for features an emulator cannot demonstrate.

## Phase 4. Capture the result

Use the site's [screenshot conventions](writing-guides.md#screenshot-conventions) and
[existing capture tool](../scripts/capture-screenshots.ts) through `pnpm capture:shots`.
Capture the actual running example when the image teaches a step or makes a result clear.
At intake the standard is the Hello app, light theme, iPhone 17 Pro Max and Pixel 10 emulator,
with a consistent status bar. Check the conventions again before shooting.

Store reviewed images under `public/docs/guides/`. Label platform comparisons, supply useful
alt text and describe the result in prose. Record the reproduction steps and screen state
in the image inventory. Inspect crops, translations and legibility. Exclude personal data,
credentials and signing details. Keep written instructions usable if an editor changes.

## Phase 5. Validate and contribute

1. Group changes by one reader task per pull request. Include source paths, the gap, tested
   versions, screenshots where helpful and the disposition of any omitted material.
2. For guide changes, run `pnpm check:docs` and the tests required by the
   [contribution checklist](writing-guides.md#before-you-open-a-pull-request). Use `pnpm dev`
   to review the rendered page, code tabs, narrow layouts, image captions and links.
   Check the Markdown output and any affected redirects.
3. Confirm that every changed example runs as printed and each platform claim has evidence.
   Record the review result and resulting contribution link in the inventory.
4. Repeat by topic. Finish when every source has a supported disposition, all retained tasks
   have an accessible destination and there are no unresolved examples or review blockers.

## Optional maintainer tooling

After the pilot, evaluate a local `titanium-docs-modernizer` skill for repeatable source checks,
example builds, captures and inventory updates. Keep editorial decisions with the reviewer.
The separate TiTools auditor can check downstream skill references once guides are accepted.
Neither tool is a prerequisite for contributing to this site.
