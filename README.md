# Verify Before Publish

A shareable AI skill that verifies claims, pull requests, badges and project metrics against live primary sources before you publish them in a CV, portfolio, README, application or post. Use it when a rough achievement claim needs to become wording a reader can check.

The skill itself is in [`verify-before-publish/SKILL.md`](verify-before-publish/SKILL.md).

## Example: messy input in, publishable wording out

**Input**

> I contributed to Kubernetes, ported Duktape with about 95% of tests passing, and I am Google certified in AI.

**Output after checking live sources on 11 December 2026**

| Claim | Status | Evidence | Publishable wording |
|---|---|---|---|
| Contributed to Kubernetes | Corrected | [kubernetes/website PR #59578](https://github.com/kubernetes/website/pull/59578) and [PR #59960](https://github.com/kubernetes/website/pull/59960), both shown as merged | Merged two documentation fixes into kubernetes/website: corrected 404 `kubectl apply` URLs (#59578) and fixed an OpenAPI anchor (#59960). |
| Ported Duktape, about 95% tests passing | Corrected | [omollohzack/duktape-qnx](https://github.com/omollohzack/duktape-qnx) | Cross-compiled Duktape 2.7.0 for QNX 8.0; 1,093/1,152 runnable test-suite cases passed on a QEMU guest. |
| Google certified in AI | Unverified in this run | No official badge URL was supplied with the input | Omit until the exact earned badge name and official badge link are provided. |

**Publishable version**

- Merged two documentation fixes into kubernetes/website: corrected 404 `kubectl apply` URLs (#59578) and fixed an OpenAPI anchor (#59960).
- Cross-compiled Duktape 2.7.0 for QNX 8.0; 1,093/1,152 runnable test-suite cases passed on a QEMU guest.

**Do not publish yet**

- Any Google credential claim until the exact badge name and official link are checked. A skill badge is not the same as a broader certification.

## What testing changed

The skill was tested on the three claims above, which were not used to write the first draft. Testing added two rules to `SKILL.md`: keep the denominator and scope on every metric instead of rounding to a percentage, and check status words exactly — merged is not approved, and earned is not enrolled.

## Install / use it

- **Claude Code / Codex / Cursor / Copilot-style tools:** copy the `verify-before-publish` folder into your tool's skills directory, restart the tool if it only scans skills on startup, then ask it to check a claim. The name and description in `SKILL.md` tell the tool when to load it.
- **Any other AI chat:** paste the contents of `verify-before-publish/SKILL.md` into a fresh chat, then paste the claim you want checked and ask the tool to follow the file exactly.
- **Try it now:** give it a sentence such as “Check this CV bullet against live sources before I publish it: …” and include links to the pull request, badge or repository behind the claim.

## Author

Built by Odiwuor Zacharia Omollo, AI Engineer & Full-Stack Developer based in Nairobi, Kenya. Portfolio: https://omollohzack.github.io · GitHub: https://github.com/omollohzack · LinkedIn: https://www.linkedin.com/in/odiwuor-zacharia
