---
name: verify-before-publish
description: Verify claims, pull requests, badges, metrics and project statements against live primary sources before publishing them in a CV, portfolio, README, application or post. Use when asked to check, fact-check, tighten or publish achievement claims.
---

# Verify Before Publish

Turn a rough claim into publishable wording that a reader can check. Never upgrade a claim beyond its evidence.

## Workflow

1. **Split the input into atomic claims.** Separate who did what, where, when, the exact number, and the current status. One sentence may contain several claims.
2. **Find the live primary source for each claim.** Prefer the merged pull request, official badge page, repository, release, test run or employer/project page over a summary, screenshot or memory. Record the source URL and the date checked.
3. **Check status words exactly.** Distinguish merged from approved, open, closed or merely submitted; earned from enrolled or in progress; deployed from built locally; and current role from past role. If the source does not say it, do not say it.
4. **Check numbers with their denominator and scope.** Keep results such as `1,093/1,152 tests` in that form. Add a percentage only if it is calculated correctly and the denominator stays visible. State the platform, version or test suite when it limits the result.
5. **Check names exactly.** Use the official project, badge, role and organisation names shown by the source. Do not shorten a badge or product name into a broader credential.
6. **Remove private data.** Never publish home addresses, phone numbers, personal email addresses, tokens, private repository details or anything from a private document. Public GitHub, LinkedIn and portfolio links are fine when the owner has approved them.
7. **Flag what cannot be verified.** Mark it `UNVERIFIED`, say what source is missing, and either omit it from the publishable version or soften it to what the evidence supports. Do not fill gaps with plausible detail.
8. **Write the final wording last.** Lead with the action and result, keep it specific, and link the strongest evidence. Prefer one accurate sentence over three inflated ones.

## Output format

Return a table with these columns: Claim | Status | Evidence | Publishable wording. Status is Verified, Corrected or Unverified. Evidence is the live primary-source URL and date checked.

Then give a clean **Publishable version** containing only verified or corrected claims, followed by **Do not publish yet** for anything unverified or private.

## Quality checks before finishing

- Could a stranger open each link and find the claim without asking the author?
- Does every number still have its denominator, version and scope?
- Is every status word — merged, earned, deployed, current — exactly what the source says?
- Have private details and unsupported superlatives been removed?
- If a correction was needed, did you change the claim itself, not just add a footnote?
