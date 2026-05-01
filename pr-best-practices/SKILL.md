---
name: pr-best-practices
description: Analyzes Pull Request reviews to extract engineering best practices and maintains a living BEST_PRACTICES.md guide in the repo with concrete before/after code examples and the engineering principles behind each change. Use this skill whenever the user wants to analyze PR review feedback, extract coding principles from code reviews, build or update a best practices guide from real PRs, document what reviewers care about, or improve team coding standards based on past review history. Invoke when the user mentions PR reviews, code review analysis, best practices extraction, learning from review comments, or wants to capture review patterns as reusable guidance.
---

# PR Best Practices Skill

This skill analyzes Pull Request review comments, extracts the engineering principles they reflect, and maintains a `BEST_PRACTICES.md` file in the repository as a living reference document.

## Workflow Overview

1. **Get the PR number** from the user (ask if not provided)
2. **Detect the repo** from the current git remote
3. **Fetch PR data** using GitHub MCP tools
4. **Analyze each review thread**: understand before/after code, deduce the principle
5. **Update BEST_PRACTICES.md** in the repo with new findings

---

## Step 1: Ask for the PR Number

If the user hasn't provided a PR number, ask:

> "Which PR number would you like me to analyze? (e.g., 42)"

---

## Step 2: Detect the Repository

Run this to get the GitHub owner/repo:

```bash
git remote get-url origin
```

Parse the output — it may be:
- SSH: `git@github.com:owner/repo.git` → extract `owner/repo`
- HTTPS: `https://github.com/owner/repo.git` → extract `owner/repo`
- HTTPS with token: `https://x-oauth-basic@github.com/owner/repo.git` → extract `owner/repo`

Strip `.git` suffix. If the remote isn't GitHub, tell the user this skill currently supports GitHub repos only.

---

## Step 3: Fetch PR Data

Use GitHub MCP tools to gather everything needed for analysis. Make these calls in parallel:

1. **PR details** — `github-mcp-server-pull_request_read` with method `get` — gets title, description, base branch, head branch, merge status
2. **PR diff** — `github-mcp-server-pull_request_read` with method `get_diff` — the full unified diff
3. **Review comments** — `github-mcp-server-pull_request_read` with method `get_review_comments` — inline code review threads
4. **Reviews** — `github-mcp-server-pull_request_read` with method `get_reviews` — overall review verdicts (APPROVED, CHANGES_REQUESTED, etc.)

---

## Step 4: Analyze Each Review Thread

For each review comment thread, perform a structured analysis. The goal is to understand: *what engineering principle does this feedback reflect?*

### 4a. Extract the "Before" Code

Each review comment includes a `diffHunk` field showing the surrounding diff context. The lines prefixed with `-` (red) are what was originally there. Lines with no prefix are context. Use this to reconstruct the "before" state of the relevant code.

Also look at the `path` and `line` fields to understand what file and location is being discussed.

### 4b. Identify the "After" Code

Look at the final diff (from Step 3) to find what the code looks like in the final committed state. You can also use:

```
github-mcp-server-get_file_contents with ref: refs/pull/<PR_NUMBER>/head
```

to get the file at the PR's head commit after all changes were applied. Focus on the specific function/block that was reviewed.

If the review comment was not acted on (no corresponding change in the diff), note this — the finding still has value as "reviewer expectation not yet met" and can still document the principle.

### 4c. Deduce the Engineering Principle

This is the heart of the analysis. Ask yourself: *why did the reviewer make this comment?*. Ignore any comments related to simple typos, spelling errors, or basic formatting. Focus EXCLUSIVELY on comments regarding logic, code flow, and architectural structure. Common patterns to look for:

- **Correctness** — the original code was buggy or could fail
- **Readability** — naming, structure, or formatting made the code harder to understand
- **Single Responsibility** — a function/class was doing too many things
- **Error Handling** — missing or insufficient handling of failure cases
- **Security** — exposed credentials, SQL injection risk, unsafe deserialization, etc.
- **Performance** — unnecessary allocations, N+1 queries, blocking I/O
- **Testability** — hard-coded dependencies, side effects that make unit testing hard
- **Consistency** — deviating from established patterns in the codebase
- **API Design** — leaky abstractions, poor encapsulation, unclear contracts
- **Duplication** — copy-pasted logic that should be a shared utility

State the principle concisely — one sentence that starts with a verb, e.g.:
- "Always validate user input before passing it to downstream services."
- "Prefer named constants over magic numbers to communicate intent."
- "Keep functions focused on a single responsibility and name them to reflect it."

### 4d. Write the Finding

Structure each finding as:

```
**Principle**: <one-sentence statement of the rule>
**Category**: <one of the categories above>
**Context**: <brief description of what the code does>
**What Not To Do**: <code block showing the original problematic code>
**What To Do**: <code block showing the improved code>
**Why**: <2-3 sentence explanation of the reasoning>
**Source**: PR #<number> — <PR title>
```

For code blocks, strip irrelevant context and focus on the essence of the change — you want someone reading this in 6 months to immediately understand the point, not wade through unrelated code.

---

## Step 5: Update BEST_PRACTICES.md

Look for `BEST_PRACTICES.md` at the root of the current working directory. If it doesn't exist, create it. If it exists, append new findings without duplicating principles that are already documented.

### Deduplication

Before adding a finding, check if a similar principle already exists in the file. If it does:
- If this new example is *better* (clearer, more representative), replace the example
- If it's *equally good*, add it as a second example under the same principle (up to 2 examples per principle)
- If the principle is already well-covered, skip it

### File Structure

Use this exact structure:

```markdown
# Engineering Best Practices

This guide is automatically maintained by the `pr-best-practices` skill. It captures
engineering principles distilled from real code review feedback in this repository.
Use it as a reference when writing new code or reviewing others' code.

> Last updated: <date>  
> Sources: <list of PR numbers analyzed, e.g., "PR #12, PR #34, PR #89">

---

## <Category Name>

### <Principle Title (imperative, e.g., "Validate inputs at system boundaries")>

> <One-sentence rule>

**Context:** <What kind of code this applies to>

**❌ Don't do this:**
```<language>
<bad code example>
```

**✅ Do this instead:**
```<language>
<good code example>
```

**Why:** <2-3 sentence explanation>

*Source: [PR #N](<github PR URL>)*

---
```

Group findings under their category. Within a category, order by importance (most impactful principles first).

If the file already exists and has findings, update the "Last updated" date and add the new PR number to the "Sources" list.

---

## Handling Edge Cases

**No review comments**: If the PR has no review comments, tell the user and offer to analyze a different PR.

**Comments that are nitpicks**: Very minor style comments (trailing whitespace, minor naming tweaks) may not reflect a meaningful engineering principle. Use judgment — if there's a meaningful lesson, include it; if it's truly trivial, skip it.

**Unresolved comments**: If a comment was made but no corresponding change was made (the PR merged without addressing it), still document the principle — note in the *Why* section: "Note: This was flagged in code review but was not addressed in this PR."

**Large PRs with many comments**: Prioritize comments where the fix was non-trivial and the principle is generalizable. Aim for quality over quantity.

**Comments that are questions, not critiques**: A comment asking "what does this do?" reveals a readability issue even if not phrased as a critique — extract the principle (e.g., "write code that is self-explanatory without needing inline explanation").

---

## Output Summary

After updating the file, tell the user:
- How many review threads you analyzed
- How many new principles were added
- How many were skipped (already covered or trivial)
- The path to `BEST_PRACTICES.md`

Example:
> Analyzed 7 review threads from PR #42 ("Refactor authentication module").  
> Added 4 new principles to `BEST_PRACTICES.md` under Error Handling (2) and API Design (2).  
> Skipped 3 threads: 2 already covered, 1 trivial style nit.  
> Best Practices guide updated at: `./BEST_PRACTICES.md`
