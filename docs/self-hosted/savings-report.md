---
sidebar_position: 2
title: The savings report
---

# The savings report

Desnarl keeps a plain Markdown report of what it has done for each workspace it has served. It is a local file, regenerated after every tool call, so you can open it at any time without running anything.

**Despite its name, the report states no saving.** It counts calls, and marks each tool's saving as "not yet measured". It shows no token or dollar figure.

:::note[Scope of this page]
This page covers only the savings report. It does not describe the rest of the files Desnarl keeps on disk. The report's own file name, `savings-audit-report.md`, is the only name you need here.
:::

## Where the report is

The report is `savings-audit-report.md`, in the instance's **state directory**.

**The server prints that directory on stderr every time it starts**, as a line beginning `crossrepograph: state directory:`. That is the quickest way to find it. Run the server from a terminal and read the line, or look in your MCP client's server log if it keeps one.

Many MCP clients do not show a server's stderr. If yours does not, make the location a fixed one you chose: set `CROSSREPOGRAPH_STATE_DIR` to an absolute path in the `env` block of the server's MCP configuration, next to the license key, and the report will be at `<that path>/savings-audit-report.md`.

```json
"env": {
  "CROSSREPOGRAPH_LICENSE_KEY": "crg_your-license-key",
  "CROSSREPOGRAPH_STATE_DIR": "/absolute/path/to/desnarl-state"
}
```

If you do not set it, Desnarl picks a per-workspace default under your operating system's user-data directory, so two workspaces never share one report:

| OS | Default location |
|---|---|
| macOS | `~/Library/Application Support/crossrepograph/<workspace-name>-<hash>/` |
| Linux | `$XDG_STATE_HOME/crossrepograph/<workspace-name>-<hash>/`, or `~/.local/state/crossrepograph/<workspace-name>-<hash>/` when `XDG_STATE_HOME` is unset |
| Windows | `%LOCALAPPDATA%\crossrepograph\<workspace-name>-<hash>\` |

`<hash>` is derived from the workspace's real path, so you cannot work it out by hand. List the parent directory and look for the folder that starts with your workspace's name. Moving or renaming a workspace changes its hash and starts a new, empty report. In the Docker image the state directory is `/state`, which the image declares as a volume; mount it to keep the report.

## What a report contains

A report opens with a **Summary** (calls to `crossrepo_impact`, `crossrepo_consumers` and `crossrepo_schema_refs`), then a **Raw data** section (the same calls grouped by result size, with empty and errored calls), then one block per workspace. The workspace block is the part to read first.

```markdown
## Workspace: my-workspace (e32208a3c0ab)

Status: Active

Edges by kind:
- importExport: 3 (exported symbols with consumers)
- schema: not measured
- deployment: not measured
- cicd: not measured
- topic: not measured
- route: not measured

Repos by language:
- typescript: 3

Time saved: not available

Calls by tool:
- crossrepo_impact: 1 call(s), saving not yet measured
- Empty, confident: 0
- Empty, unconfirmed: 0
Total calls: 1
```

The block title is the workspace's folder name and a short hash of its path. Each block carries:

1. **Edges by kind.** How many cross-repo links Desnarl found, split into import/export, schema, deployment, CI, topic and route. Each kind counts a different thing, named in brackets after its figure, so the figures are not one total. Route links are candidate couplings, unverified, and are not comparable with the other kinds.
2. **Repos by language.** How many repos in the workspace use each language.
3. **Time saved**, which reads "not available" (see [below](#time-saved)).
4. **Calls made**, per tool, each marked "saving not yet measured", then the number of empty answers and the total. A tool with no calls is not listed.

### Reading the status line

The `Status` line says whether a low or zero call count is a problem.

| Status | What it means |
|---|---|
| **Not applicable: no cross-repo edges** | The workspace has no cross-repo links, so there is nothing for an AI coding agent to look up. Few or no calls is expected, not a fault. |
| **Applicable but unused** | The workspace has cross-repo links but no calls have been made. Your agent is not reaching for the tools. Check that its instructions mention them. |
| **Active** | There are cross-repo links and calls have been made. |
| **Unknown: edges not measured** | Desnarl has not yet recorded an edge count for this workspace, so it cannot tell which of the above applies. |

### Not measured is not zero

An edge kind that reads **not measured** has not been counted yet. It does not mean there are none. Each kind is counted by its own tool, as a by-product of a call: `crossrepo_impact` and `crossrepo_consumers` record import/export, and `crossrepo_schema_refs`, `crossrepo_deployment_refs`, `crossrepo_cicd_refs`, `crossrepo_topic_refs` and `crossrepo_route_refs` record schema, deployment, CI, topic and route. A kind stays "not measured" until its tool has been called in that workspace.

### Empty results are counted separately

A call that finds nothing still counts toward **Total calls**. The report separates two cases:

- **Empty, confident.** Nothing was found and every sibling repo was read.
- **Empty, unconfirmed.** Nothing was found, but some sibling repos were missing or could not be resolved, so the answer may be incomplete.

### "Saving not yet measured"

Every tool with calls carries this phrase:

```markdown
- crossrepo_route_refs: 2 call(s), saving not yet measured
```

It does not mean the saving is 0, and it does not mean there is one. It means Desnarl has no measured figure to give you, so it gives none. A call count is not evidence of a saving.

## Time saved

**Time saved currently reads "not available" in every report.** Desnarl does not yet have a source for it, so do not treat the report as evidence of time saved.

## Our own figures

We publish call counts from our own use. How they are counted is on [How the public results page is made](./results-methodology.md).

## Privacy

The report is written to your own disk and reading it needs no network access. It contains repo names and counts, so treat it like any other file from your workspace before you share it.
