# Spamlist — public abuse data feed

**Spamlist is a free public service maintained by the [FreeDns](https://freedns.my) organization.** This repository is the git-friendly copy of its public blocklist for **email addresses, IP addresses, and domains**, plus the inbox for approved contributor submissions.

- Website & live lookup: **https://spamlist.my**
- API documentation: **https://spamlist.my/docs**
- Apply to add data: **https://spamlist.my/dashboard/contributor**
- Administrator / abuse contact: **master@freedns.my**

> **This is a data repository, not the Spamlist application source.** The Spamlist platform code is private and is not published here. Only blocklist data, format documentation, and contribution metadata belong in this repository. The data is free to use for abuse prevention — see [Data use & attribution](#data-use--attribution).

---

## Pull the list

Use whichever channel fits your stack. Both serve the same **currently listed, real** records; the API is real-time and the git repository is updated by a server sync about every 10 minutes when something changes.

### Raw files (no auth)

| List | Raw URL |
|---|---|
| Emails (one per line) | `https://raw.githubusercontent.com/freedns-my/spamlist/main/data/emails.txt` |
| IPs (one per line) | `https://raw.githubusercontent.com/freedns-my/spamlist/main/data/ips.txt` |
| Domains (one per line) | `https://raw.githubusercontent.com/freedns-my/spamlist/main/data/domains.txt` |
| Full metadata (JSON) | `https://raw.githubusercontent.com/freedns-my/spamlist/main/data/listed.json` |
| Counts / freshness (JSON) | `https://raw.githubusercontent.com/freedns-my/spamlist/main/data/meta.json` |

```bash
# example: refresh a local mirror
curl -fsSL https://raw.githubusercontent.com/freedns-my/spamlist/main/data/emails.txt -o emails.txt
curl -fsSL https://raw.githubusercontent.com/freedns-my/spamlist/main/data/ips.txt    -o ips.txt
curl -fsSL https://raw.githubusercontent.com/freedns-my/spamlist/main/data/domains.txt -o domains.txt
curl -fsSL https://raw.githubusercontent.com/freedns-my/spamlist/main/data/listed.json -o listed.json
```

```bash
# or clone / pull with git
git clone https://github.com/freedns-my/spamlist.git
git -C spamlist pull --ff-only
```

### API (real-time, read key or public lookup)

- `GET https://spamlist.my/api/v1/abuse?status=listed&limit=1000` — cursor-paginated unified list (`next_cursor` in the response; use `limit` up to 1000).
- `GET https://spamlist.my/api/v1/abuse?type=email|ip|domain` — filter by type; also supports `category`, `severity`, `since`, `status`.
- Public lookup: `https://spamlist.my/lookup?q=<email|ip|domain|url>`.
- Read-only API keys are free and issued instantly at **https://spamlist.my/dashboard/keys**. Read endpoints also work for the public list with a read key; see the docs for auth and rate limits.

### What is in the feed

- **Only `status=listed` entities that have at least one real (non-sample), moderator-confirmed report.** Pending/unreviewed reports, rejected reports, cleared entities and the seeded **Sample** demo records are excluded. Every item was verified by a moderator before publication.
- `emails.txt`, `ips.txt`, `domains.txt`: plain text, one canonical value per line, sorted, trailing newline when non-empty; empty file when there are no records of that type.
- `listed.json`:

```json
{
  "schema_version": 1,
  "generated_at": "2026-12-22T10:00:00Z",
  "count": 2,
  "items": [
    {
      "object": "entity",
      "id": "ent_...",
      "type": "domain",
      "value": "bad.example",
      "status": "listed",
      "risk_score": 85,
      "risk_level": "critical",
      "report_count": 2,
      "categories": ["phishing", "scam"],
      "first_seen_at": "2026-12-22T09:00:00Z",
      "last_seen_at": "2026-12-22T09:30:00Z",
      "listed_at": "2026-12-22T09:00:00Z",
      "updated_at": "2026-12-22T09:30:00Z"
    }
  ]
}
```

- `meta.json`: `schema_version`, `generated_at`, `source`, `api`, `status: "listed"`, `includes_sample: false`, `counts` (`total`, `emails`, `ips`, `domains`) and `files`.
- `risk_score` (0–100) and `risk_level` (`low`, `elevated`, `high`, `critical`) are prioritisation signals, not legal findings. `report_count`, `categories`, `risk_score` and the timestamps are calculated only from moderator-confirmed real reports. Legacy Sample demo rows are excluded from this feed. `id` is Spamlist's public entity id. Times are UTC ISO-8601.
- `generated_at` only moves when the listed data changes. A sync runs every ~10 minutes; if nothing changed, no commit is made. GitHub raw/CDN caching can add a few minutes — use the API when you need the latest state right now.
- The feed excludes **cleared** entities (for example after a successful appeal). If you need cleared/historical records, use `GET /api/v1/abuse?status=cleared` or `status=all` with an API key. Sample entries are never exported.

---

## Add data (contributors)

Adding is **approval-gated** on both channels. Anyone can read; only approved contributors can add through the Spamlist API/dashboard **or** through pull requests to this repository.

1. Create/sign in to a free Spamlist account: **https://spamlist.my/register**.
2. Apply for contributor access at **https://spamlist.my/dashboard/contributor**. Tell us your website, how you will use the data, and your **GitHub username**. An administrator reviews every application.
3. Once approved, you can:
   - request a **write-enabled Developer API key** at https://spamlist.my/dashboard/keys (Developer keys with `abuse:write` are only available to approved contributors; read-only keys stay instant); **or**
   - submit data here by pull request from the **same GitHub account** whose username was approved.
4. **All new reports are pre-moderated — nothing is public until a moderator confirms it.**
   - **At least one evidence item is required** for every report on every channel. An evidence-free report is rejected with a validation error.
   - API, dashboard and imported GitHub reports all start as `unreviewed` (pending). A new target entity stays `pending` (hidden from lookup, API and the GitHub feed) with 0 risk. Pending reports are not counted and are not exported.
   - A moderator verifies the evidence and **confirms** the report. Only then does a pending entity become `listed` (or, if the entity was already listed, the confirmed report starts counting toward `report_count`, categories and risk). Rejected reports never count.
   - GitHub PRs are reviewed and merged by the administrator; the merged file is imported within ~10 minutes as an `unreviewed` report. **Merge is a gate for import, not publication:** a moderator must still confirm each imported report before it appears in the public record or `data/` feed.
   - Only **confirmed real** reports are exported to `data/`; pending/unreviewed and rejected reports are never exported.
   - **Trusted API keys (admin-managed):** an administrator may mark a specific active API key as trusted. Future reports submitted with that key (API or dashboard) are automatically confirmed and published immediately; auth, scopes, contributor access, validation and mandatory evidence still apply, and cleared entities are never auto-relisted. Trust only affects future writes — existing pending reports and GitHub imports still require moderator confirmation.
5. If a contributor later loses access (revoked), their GitHub submissions and write imports stop, their active write-scoped API keys are revoked, and their still-pending reports are rejected automatically. Already-confirmed reports are not silently deleted; they remain subject to separate moderator review/clear. Read access remains public.

Unapproved GitHub users, and submission files from anyone not on the approved list, are **not imported**. Invalid files are rejected with an error recorded in the admin console; a PR being merged does not bypass validation.

### PR submission format

- Put your file under **`submissions/<your-github-username>/<YYYY-MM-DD>-<slug>.json`** — exactly two directory levels, lower-case GitHub username as the folder, filename `[a-z0-9][a-z0-9._-]{0,80}.json`.
- Open the PR from the GitHub account whose username matches the folder and was approved in your Spamlist contributor application. The importer checks the folder username against the approved list, and the administrator also verifies that the PR author is that same account.
- One file can contain 1–25 submissions; keep each file ≤ 256 KiB. Don't edit a file after it has been merged — add a new file for further submissions.
- Copy **`templates/submission.example.json`** and adjust it:

```json
{
  "schema_version": 1,
  "submissions": [
    {
      "target": "billing@phishing-demo.example",
      "category": "phishing",
      "severity": "high",
      "description": "Credential-harvesting page impersonating our billing portal; submits card details after login.",
      "evidence": ["https://example.com/evidence/landing-page.png"],
      "observed_at": "2026-12-22T09:00:00Z"
    }
  ]
}
```

| Field | Rules |
|---|---|
| `schema_version` | Must be the integer `1`. |
| `submissions` | Array of 1–25 objects. |
| `target` | Email address, IP address (v4/v6), domain, or URL (URLs are normalised to their domain). Required. |
| `category` | One of `phishing`, `malware`, `scam`, `spam`, `botnet`, `fraud`, `other`. |
| `severity` | Optional; one of `low`, `medium`, `high`, `critical`. Defaults to `medium` if omitted — set it explicitly to reflect what you observed. |
| `description` | What you observed; 10–4000 characters; no secrets or other people's private data. |
| `evidence` | **Required** array of 1–20 non-empty strings (URLs/screenshots/log references), each ≤ 1000 characters. Reports without evidence are rejected (whole file, atomically). |
| `observed_at` | Optional ISO-8601 date-time (UTC recommended), not before 2000-01-01 and not more than 5 minutes in the future. Defaults to import time. |

`source` is filled automatically (`GitHub PR · <path>`). Do not include credentials, API keys, passwords, or sensitive personal data. Reports are public: target, description, evidence, and your GitHub username will be public. Read **https://spamlist.my/acceptable-use** before submitting.

A submission example lives in [`templates/submission.example.json`](templates/submission.example.json). Only approved contributors' PRs are merged. See [CONTRIBUTING.md](CONTRIBUTING.md) for the PR checklist and review process.

Prefer the API? `POST https://spamlist.my/api/v1/abuse` with an approved write key — same fields (`target`, `category`, `severity`, `description`, `evidence`, `observed_at`), documented at https://spamlist.my/docs. The API supports `Idempotency-Key`; it is real-time, while GitHub updates arrive on the next sync.

---

## Repository layout

```
data/        current confirmed-and-listed feed: emails.txt, ips.txt, domains.txt, listed.json, meta.json
submissions/ contributor PR inbox — submissions/<github-username>/<file>.json
templates/   submission.example.json
```

## Data use & attribution

- **Data only, no source code.** This repository is a distribution feed and submission inbox. The Spamlist application is proprietary to the FreeDns organization and is not licensed or published here. No source-code license is granted by this repository.
- **Free to use for abuse prevention.** You may pull, cache, and apply these records to block, filter, or assess abuse on systems you operate, and use them in security research and reporting. Attribution to **Spamlist / FreeDns** is appreciated; if you republish a materially complete copy, credit `Spamlist (spamlist.my) — a free public service maintained by FreeDns` and link back to https://spamlist.my.
- **No resale / no standalone commercial data product.** Do not sell the dataset, bundle it into a paid data product, or republish it as your own blocklist. For commercial or high-volume use, use the API under the same terms and contact **master@freedns.my**.
- **No warranty.** Listings are reported claims, not legal findings. The data is provided “as is”, without warranty of completeness, accuracy, or fitness for a particular purpose. Corroborate before making decisions that significantly affect a person or organisation. See https://spamlist.my/terms and https://spamlist.my/privacy.
- **Abuse / removal:** false or abusive reports can be reported to **master@freedns.my**; owners of a listed asset can use the appeal process at https://spamlist.my/appeal. Cleared entities leave this feed on the next sync. Pending reports are never published; rejection keeps them out of the feed. Pending reports are never published; rejection keeps them out of the feed.
- No tracking pixels, no analytics, no API keys are required to read the raw feed. Never commit API keys, passwords, or private evidence to this repository.

## 中文速览

- Spamlist 是由 **FreeDns** 组织维护的公共免费滥用情报服务，官网 https://spamlist.my。
- 本仓库**不是 Spamlist 源码**，只包含公开榜单数据和投稿入口；源码保持私有，未开源。
- 拉取：`data/emails.txt`、`data/ips.txt`、`data/domains.txt`、`data/listed.json`、`data/meta.json`。只包含**已上架、且至少有一条管理员已确认真实举报的记录**；**不含 Sample 演示数据、已清除记录、待审核（unreviewed/pending）和被驳回的数据**。`report_count`、`categories`、`risk_score` 也只按已确认的真实举报计算。每约 10 分钟自动同步，数据变化才产生提交。需要实时数据用 `https://spamlist.my/api/v1/abuse`。
- 添加：先注册 Spamlist 账号 → 在 https://spamlist.my/dashboard/contributor 申请贡献者权限（填网站、用途、GitHub 用户名）→ 管理员审核批准 → 可在 `/dashboard/keys` 申请带 `abuse:write` 的 Developer Key，或用已批准的 GitHub 账号向本仓库 `submissions/<你的GitHub用户名>/<日期>-<slug>.json` 提 PR。**每条举报都必须填写至少 1 条证据（evidence 必填）**。**每条举报都必须填写至少 1 条证据（evidence 必填）**。
- 只有审核通过的贡献者才能提交。**默认所有渠道均为先审后发**：API/控制台/GitHub 导入的举报都先进入 `unreviewed`（待审）状态，不公开、不计分、不导出；只有管理员核验证据并确认（confirm）后才上架、计入 API/lookup 与 GitHub 导出。**例外：**管理员可在后台将某个启用中的 API Key 设为「可信」；以后用该 Key 提交的真实举报会自动确认并立即上架（证据、权限、贡献者审批与校验仍然生效；已清除实体不会自动重上架）。可信只影响之后的写入，不会自动通过已有的待审记录，GitHub 导入仍需管理员确认。PR 合并后约 10 分钟内自动导入，但导入后仍需管理员确认。未批准账号、格式错误/缺证据的文件整文件拒绝、不导入。合并后的投稿文件不可修改，追加内容请新建文件。撤销贡献者会吊销写 Key、停止导入，并自动驳回其仍待审的举报。
- 联系管理员：**master@freedns.my** · 申请与规则：https://spamlist.my/dashboard/contributor · 数据使用条款见上。
