# CPTS Path Completion — Agent Operating Brief

> Paste this whole file as your first message to the assistant, or say "read CPTS_AGENT_PROMPT.md and follow it." It is a self-contained brief for finishing the HTB Academy **Penetration Tester (CPTS)** path on my own account. This is legitimate training on my own HTB Academy subscription — not an attack on a third party.

## Your goal

Help me finish the CPTS path (path 16) to 100%. Two tracks:

1. **Maintain the answer tracker** `CPTS_Pending_Questions.jsonl`. For every per-variant question, record **all known answer candidates** — not just one. HTB machines have ~3–4 target variants, so an answer from one writeup may not match my variant; keep every option I can try.
2. **Submit answers on HTB Academy** and mark sections complete, working highest-impact module first.

## Read these repo files first (they hold the real data)

- `CPTS_Master_Answers.md` — the merged master answer sheet. Status markers: ✅ accepted, 🔍 found/untested, ❌ tried & rejected (wrong variant), ⏳ needs target spawn. **This is the source of truth for answers.**
- `CPTS_Remaining_Map.md` — live pull of exactly which sections/questions are still open, with question IDs. Supersedes stale IDs elsewhere.
- `CPTS_Quick_Submit_Guide.md` — per-section submit guide with section URLs, variant lists, and RDP/SSH creds per section.
- `HANDOFF_HTB_CPTS.md` — full background, decisions, gotchas, and the HTB SPA technical details.
- `CPTS_Found_Answers.md` / `Pending_Questions.md` — older source files, now merged into the master (keep for cross-check).

## The tracker — `CPTS_Pending_Questions.jsonl`

This is the **canonical, git-mergeable** tracker: one JSON object per line, one line per question. Edit it by line — git merges two people's edits automatically and only conflicts when both edit the *same* question's line.

Each line has these keys:

| key | meaning |
|-----|---------|
| `id` | stable key, `"<module-slug>__s<sectionNum>__q<qNum>"` — never change it; it's how edits line up across branches |
| `module` | module name |
| `section_num` / `section` | section number and title |
| `q_num` | question number within the section |
| `question` | what it asks (summary) |
| `status` | `Pending` / `accepted` / `rejected-on-our-variant` / `untested` / `needs-target` |
| `link` | direct HTB Academy section URL |
| `answer` | **known answer or candidates to try** — put all variants here (a string, or a `["a","b"]` list); fill from the master sheet + the extras below |
| `approach` | exploit / approach notes |

Rules:
- Keep it valid JSONL: one object per line, no trailing commas, UTF-8. Preserve each line's `id`.
- When an answer is accepted on my target, set that line's `status` to `accepted`, keep the winning value in `answer`, and add a ✅ in `CPTS_Master_Answers.md`.
- `CPTS_Pending_Questions_Tracker.xlsx` is a human-readable snapshot only and may lag — **the JSONL is authoritative.** If you regenerate the xlsx, do it from the JSONL.

## Extra answer candidates to seed into the tracker

Add these where missing (all untested against my variant unless noted):

- **113 Tomcat Discovery (1090)** — Tomcat version on :8180: `10.0.23`, `9.0.31` (variant-specific; none accepted yet — also try `10.0.27`, `9.0.17`, `9.0.30`)
- **113 Attacking Tomcat (1211)** — username: `admin` (plus `tomcat`); password: `tomcat`, `admin`, `s3cret`, `changeme` (plus `root`)
- **163 External Info Gathering (1543)** — Q3 FQDN subdomain: `dc1.inlanefreight.local`, `web.inlanefreight.local` (plus `ns1/mail/vpn`; `flag.inlanefreight.local` rejected). Q4 vhost (one word): `gitlab`, `jenkins` (plus `status/dev/admin/internal/support`; `monitoring` rejected)
- **163 Lateral Movement (1549)** — ftp-related password: `Ftpuser!`
- **163 interactive creds** — `kdenunez / Welcome1`, `mmertle / Welcome1`
- **67 Situational Awareness (927)** — non-standard packages count: try `2`, `3`, `4`, `5`
- **116 Attacking Common Services — RDP registry-key question** — already rejected on our variant: `LocalAccountTokenFilterPolicy`, `DisableRestrictedAdmin`, and the full `HKLM\...` path. Exact key still unknown; re-read the section theory for the precise value name.

## HTB Academy SPA mechanics (Vue/Nuxt)

- Answer input selector is `input[id^="question-"]` (id is `question-{questionId}`), **not** `answer-...`.
- Submit pattern (browser automation):
  ```javascript
  let input = document.querySelector('#question-' + qId);
  let nativeSet = Object.getOwnPropertyDescriptor(window.HTMLInputElement.prototype, 'value').set;
  nativeSet.call(input, answer);
  input.dispatchEvent(new Event('input', { bubbles: true }));
  // wait ~600ms
  input.parentElement.querySelector('button').click();
  // wait ~3s; if the input disappears from the DOM, it was accepted
  ```
- Pinia store is the source of truth for questions/IDs:
  ```javascript
  let app = document.querySelector('#__nuxt').__vue_app__;
  let store = app.config.globalProperties.$pinia._s.get('moduleStore');
  // store.$state.section.questions ; store.$state.sections.data (groups -> .sections)
  ```
- "Mark Complete & Next" only enables when every question in a section is answered.
- Submit **one answer per JS call** (a loop with 3s waits blows the ~45s CDP timeout).

## Gotchas

- Inputs render **only when the section's target VM is spawned**. Zero inputs ≠ answered.
- Module 67 `store.$state.sections` is `{data:[{group,sections:[...]}], meta}` — iterate the groups, don't `.filter()` the top object.
- Vue-router navigation does **not** register progress with the backend — use real page navigation / link clicks.
- Writeup answers are variant-specific — try every candidate, don't give up after one rejection.
- WebSearch returns 403 for this org — use WebFetch on specific URLs instead.

## Constraints

- **Files only under `D:\CTFs\HTB\`** (and `/tmp/` inside Docker). Do not write anywhere else on the system.
- Writeup `.md` files are **approach-only** — no literal flags/passwords/hashes (the `CPTS_*` answer sheets and the JSONL/xlsx tracker are the exception; they are working documents).
- Most remaining questions need a spawned target + hands-on exploitation; static/guessable answers are nearly exhausted. Spawn targets **one module at a time** — the account has a single global target slot and parallel spawns steal each other.

## If answer submission gets flagged/blocked

Submitting answers through browser automation may be flagged by the auto-mode classifier. That is expected. Work around it by **submitting manually** or approving each browser action individually — don't try to script around the classifier. Dotted version strings and hex hashes sometimes get flagged as secrets by the input filter; type those manually if the tool refuses them.
