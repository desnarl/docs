---
sidebar_position: 7
title: How the public results page is made
---

# How the public results page is made

The [results page on desnarl.com](https://desnarl.com/results) shows how often we call Desnarl on our own code. It states no saving in tokens or dollars, because the saving is not yet measured. This page is the method behind the figures it does show. It says what each number is, how it is counted, and what it is not.

The results page is **our own use, not customer data**. Desnarl does not send us your tool calls. Your own report, described on [the savings report page](./savings-report.md), stays on your disk and counts calls the same way.

## What is measured

The figures on the results page are counts: calls per tool per day, how each call ended, and edges by kind. They are counted from the records Desnarl writes as it answers calls.

**The saving is not yet measured.** An earlier version of the results page showed estimated tokens and dollars saved. We removed those figures because they were not measured on any call. We will not state a saving until we have measured one.

## How a call is counted

One call is one request to one Desnarl tool on our own workspace. Every call is counted, whatever its outcome, and every tool is counted the same way.

Each call ends in one of four outcomes:

| Outcome | Meaning |
|---|---|
| Answered | The tool returned a non-empty answer |
| Empty, confident | Nothing was found, and every sibling repo was read |
| Empty, unconfirmed | Nothing was found, but some sibling repos were missing or could not be resolved, so the answer may be incomplete |
| Errored | The query threw an error |

An outcome says how the call ended. It does not say whether the answer was useful or what it saved.

## Route couplings

Some links between repos are found by matching an HTTP route in one repo to a call to it in another. The results page labels these **candidate couplings, unverified**. They are not part of any figure on the results page and are not added into any total. They have not been checked. This stays so until the route questions have been measured.

Calls to a route tool are counted like calls to any other tool.

## What is left out

- **Other workspaces.** The results page covers only our own Desnarl workspace.
- **Calls with no date.** Calls recorded before October 2026 have no date. They are shown on their own line and are not in any day or in any other figure.
- **Names.** The post holds totals only: dates, calls per tool, outcome counts, edges by kind, and some fixed values left from the old estimate, which the page does not show. It has no repo names, paths or file names.

## Days with no post

Our own machine posts the totals once a day.

- A day on which it ran and found no calls shows **0**.
- A day on which no post arrived is a **gap**. We do not know what happened, and we never fill it in.
- If the last post is more than 36 hours old, the page says so and shows the date it was last updated.

## What the results page does not say

- It is one team's own use. It is not a rate for any other workspace and is not extrapolated to yours.
- We built Desnarl, so the questions we ask are the ones it was designed for.
- It does not say that using Desnarl saves tokens, money or time. A count of calls is not evidence of a saving.
- The number of calls is small. Read it as a record of what happened, not as a rate.

## A separate check: accuracy on curated workspaces

The results page also quotes one accuracy result. It is not a rate for the calls above, and it is quoted in these exact words with all its caveats:

> On one run of 10 questions over 8 curated workspaces (67 repos), a script found 58 of 62 expected consumer repos listed as consumers, counting a repo once for each question that expects it; 2 more were reported as declared-only, and the other 2 no longer exist upstream; 2 extra repos were listed that the expected answers had left out (they import the package only in example modules); the expected answers were written by our own team and not independently reviewed; this is not a general accuracy rate.

"Declared-only" repos are the ones Desnarl lists under `declaredOnlyRepos`: repos whose manifest declares the package but where no import was found. That is not proof the dependency is unused.

How that result was made:

- **The run.** One run on 2026-11-11, on a development build from before v0.2.0. It asked 10 questions about 8 workspaces of public open-source repos at pinned commits: 8 to `crossrepo_consumers` and 2 to `crossrepo_impact`. It has not been repeated on the release build.
- **The expected answers.** They were written before the run, on 2026-10-07, from the `package.json` and `go.mod` files and import lines in those repos, not from Desnarl's output. The team that builds Desnarl wrote them, and they have not been independently reviewed.
- **The comparison.** A script compared repo names in Desnarl's answers with the expected ones. No AI model answered the questions or scored the answers.
- **What the 62 counts.** It adds up the expected repos for each question. Two workspaces were asked two questions each, so some repos are counted twice.
- **The 4 not listed as consumers.** 2 declare the package, but Desnarl found no import of it. The other 2 are Stripe repos that no longer exist upstream, so they could not be fetched.
- **The 2 extra repos.** Separate example modules inside them import the package. The expected answers had left such modules out.
