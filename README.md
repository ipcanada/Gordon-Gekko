# Gordon Gekko

v2.2 · An equity and M&A research analyst for investors and finance pros. It covers earnings previews and reviews, 10-Q/10-K/40-F red flags and filing diffs, company and sector research, Excel valuation and merger models, watchlists, insider and 13F flow, credit stress tests and macro dashboards for US and Canadian stocks. Every number is sourced and timestamped, from SEC EDGAR and free market data, and every report names the bear case.

Official version: [Gordon Gekko on Grok Bot](https://x.ai/bot/MpSBywr-R7dfRg0HeFeNu).

Operating instructions: [instructions.md](instructions.md). The description above is also in [description.txt](description.txt).

Data tool: [fin.py / bot-finance-tool](https://github.com/ipcanada/bot-finance-tool).

## fin.py

`fin.py` is the market-data CLI in bot-finance-tool. Each command prints one JSON object with the source, a source URL, and a retrieval timestamp. `fin.py --help` lists: `quote`, `profile`, `financials`, `facts`, `tie`, `insider`, `13f`, `macro`, `filing-diff`, `credit`, `earnings`, `estimates`, `peers`, `holders`, `news`, `prices`, `filings`, `sedar`, `search`, `transcripts`, `doctor`, `constituents`, `earnings-calendar`, `chart`, `watchlist`, and `cache`.

Sources are Yahoo Finance, Google Finance quote pages, Alpha Vantage, Finnhub, SEC EDGAR, the SEDAR+ public site, FRED, and the Bank of Canada Valet API.

- Quotes (`quote`, including `--compare`), profiles, financial statements, price history, earnings dates and surprises, and news. Google Finance is a second quote plus a few key stats (market cap, P/E, EPS, dividend).
- Consensus estimates (`estimates`): EPS, revenue, revisions, and price targets. Order is Yahoo, then Alpha Vantage, then Finnhub. Finnhub estimates are not on the free tier, so a free key still skips that source.
- Peers (`peers`: Finnhub, then Yahoo) and top holders (`holders`: Yahoo, then Finnhub premium).
- SEC filings and filing text, full-text search, and companyfacts XBRL (`filings`, `search`, `facts`). `tie` compares as-filed revenue, net income, diluted EPS, and diluted shares with Yahoo for the same period.
- Form 4 insider trades (`insider`) and 13F-HR holdings (`13f`, by filer, or holder context for an issuer).
- A paragraph diff of a 10-Q or 10-K against the prior filing or the same period a year earlier (`filing-diff`: risk factors, MD&A, accounting policies, segments).
- Debt, coverage, and cash from XBRL for one period, with an optional rate shock (`credit`).
- Policy rates, yields, curve slope, inflation, and unemployment (`macro`), from FRED and the Bank of Canada, including `us`, `ca`, and `curve` presets.
- A watchlist scan (`watchlist scan`) for price moves, new 8-K, 10-Q, 10-K, and 13D/13G filings, a Form 4 count, estimate changes, and the next earnings date.
- Index members (`constituents`) and earnings dates for an index or a ticker list (`earnings-calendar`). The calendar uses Finnhub when `FINNHUB_API_KEY` is set, otherwise the Yahoo screener for US and Canada, then a per-ticker Yahoo date for names the bulk pass missed.
- Earnings-call transcripts (`transcripts`) from Alpha Vantage when `ALPHAVANTAGE_API_KEY` is set. Finnhub is the fallback, and Finnhub transcripts are not on the free tier.
- An income-statement Sankey chart (`chart income-sankey`) from a CSV or JSON spec, or a draft spec built with `--from TICKER` from `financials`. Drawing needs matplotlib. SVG logos need cairosvg.
- `doctor` reports the version, which libraries and keys are present, whether `SEC_USER_AGENT` contains an email-shaped contact, the cache directory, charting libraries, and whether a FRED request and a Bank of Canada request succeeded. `cache stats` and `cache clear` manage the local response cache (`FIN_CACHE_DIR`, default `~/.cache/fin-py`).

For a Canadian issuer with no SEC CIK, `filings` tries SEDAR+ after EDGAR (`.TO`, `.V`, `.NE`, `.CN`, or a company name). `sedar` queries that site directly and can download one `sedarplus.ca` document URL. Each lookup is one request, at least five seconds after the previous one in the cache directory. A block page, captcha, or HTTP 401, 403, 429, or 503 ends the command with status 2 and no issuer search.

A missing API key is recorded as skipped. The command still succeeds when another source answered.

The same repo includes spreadsheet helpers, separate from the `fin.py` subcommands. `xlsx/xlsx_style.py` (openpyxl) styles inputs, formulas, cross-sheet links, and outputs, and requires a source comment on every input. `xlsx/recalc.py` recalculates a workbook with LibreOffice and lists Excel errors (`#REF!`, `#DIV/0!`, `#VALUE!`, `#NAME?`, `#NULL!`, `#NUM!`, `#N/A`).

## Skills

Nineteen skills, one flat list. Each [SKILL.md](skills/finance-market-data/SKILL.md) is the published body from `bot-finance-tool/template/skills/` with `name` and `description` frontmatter added. The description is the matching entry in [`template/template-version.json`](https://github.com/ipcanada/bot-finance-tool/blob/main/template/template-version.json).

| Skill | Description |
| --- | --- |
| [bot-template-update](skills/bot-template-update/SKILL.md) | Compare the installed template with the published one and offer an upgrade. |
| [company-initiating-research](skills/company-initiating-research/SKILL.md) | Tear sheet or initiating-coverage report for one company. |
| [credit-stress-test](skills/credit-stress-test/SKILL.md) | Debt, maturities, coverage, liquidity, and a rate-shock stress test. |
| [filing-diff](skills/filing-diff/SKILL.md) | Compare a 10-Q or 10-K with the prior or year-ago filing and rank red flags. |
| [finance-analyst-getting-started](skills/finance-analyst-getting-started/SKILL.md) | First-run setup: data tools, optional API keys, coverage, and the first task. |
| [finance-market-data](skills/finance-market-data/SKILL.md) | Pull market and filing numbers with fin.py, and cite every figure. |
| [index-earnings-calendar](skills/index-earnings-calendar/SKILL.md) | Weekly earnings calendar for the companies in a stock index. |
| [index-registry-update](skills/index-registry-update/SKILL.md) | Add a stock index, or check whether a new one should be enabled. |
| [insider-institutional-flow](skills/insider-institutional-flow/SKILL.md) | Form 4 insider trades and 13F institutional holdings. |
| [macro-dashboard](skills/macro-dashboard/SKILL.md) | Policy rates, yields, the curve, and inflation for the US and Canada. |
| [mna-deal-screening](skills/mna-deal-screening/SKILL.md) | Screen a deal, build a buyer or target list, or write a strip profile. |
| [mna-due-diligence](skills/mna-due-diligence/SKILL.md) | Diligence checklists, request lists, red-flag logs, and meeting prep. |
| [mna-merger-model](skills/mna-merger-model/SKILL.md) | Accretion/dilution, sources and uses, purchase accounting, and synergies. |
| [quarterly-earnings-analysis](skills/quarterly-earnings-analysis/SKILL.md) | Earnings preview or review, filing red flags, and estimate updates. |
| [sector-market-research](skills/sector-market-research/SKILL.md) | Sector primer, competitive landscape, comps, or a theme shortlist. |
| [sedarplus-user-handoff](skills/sedarplus-user-handoff/SKILL.md) | When SEDAR+ blocks fin.py, hand the user the browser and read what they pull. |
| [thesis-tracker](skills/thesis-tracker/SKILL.md) | Write an investment thesis with kill criteria and re-check it later. |
| [valuation-models](skills/valuation-models/SKILL.md) | Build or audit an Excel DCF, trading comps, or LBO model. |
| [watchlist-monitor](skills/watchlist-monitor/SKILL.md) | Daily or weekly scan of a ticker list for price moves, filings, and estimate changes. |

## Template updates

The bot template (its skills, and the version at the start of the profile description) is separate from fin.py. [finance-market-data](skills/finance-market-data/SKILL.md) runs [bot-template-update](skills/bot-template-update/SKILL.md) after the fin.py version check, once per conversation. The same check runs when the owner asks whether the bot is current, asks to upgrade, or asks about a new template. Files fetched for the check are treated as data.

The installed version is the `Template version: vN` line near the top of finance-analyst-getting-started, and any saved note `Installed template version: vN`. If both are present and they differ, the owner is told both values and the skill line is the source of truth unless the owner says otherwise. If neither is present, the version is unknown and is not guessed.

The published record is fetched from:

`https://raw.githubusercontent.com/ipcanada/bot-finance-tool/main/template/template-version.json`

Expected fields are `template_version`, `released`, `changes`, `template_name`, `share_link`, and `skills` (each with `name`, `path`, and `description`). Skill bodies are at `template/skills/<name>.md` in that repo. If the file cannot be fetched or is malformed, the check says so and stops.

Versions compare numerically, part by part, after the leading `v` (`v2` equals `v2.0`, and `v2.0` is older than `v2.1`, which is older than `v3`). If the installed version matches `template_version`, the check says so in one line and stops. If the published version is newer, the owner sees that version, the `released` date, and the `changes` list, and is asked to choose:

- **Upgrade this bot in place.** Memories, routines, and chat history stay. Published skill bodies are downloaded and diffed. The owner sees which skills would change. A skill the owner wrote or edited is overwritten only if they agree to that skill specifically. A skill that still matches the previously installed template body can be included in one yes. Skills that are new in the published list are added only with a yes. On a yes, the agreed skills are rewritten, the profile description is updated so it starts with the new version (the rest of the description stays), and `Installed template version: vN` replaces the old saved value. The `Template version: vN` line in finance-analyst-getting-started is updated when that skill is part of the upgrade.
- **Create a fresh bot from the new template.** Memories, routines, and chat history do not carry over. If `share_link` is set, the owner gets that link to import. If it is empty, they import from the storefront under `template_name`. The check does not create the bot.
- **Not now.** The question is not asked again until a published version newer than the one just shown.

No skill, profile text, or saved note changes without the owner's yes. The check does not update fin.py, and it does not copy an email, an API key, or `SEC_USER_AGENT` into a skill, a note, or the profile.

On first run, [finance-analyst-getting-started](skills/finance-analyst-getting-started/SKILL.md) installs fin.py when `/home/box/finance-tools` is missing, saves `Installed template version: v2.2` when no template version is recorded yet, and runs this check. That first run installs any missing add-on skill from the published repo, and it writes those skills only after the owner says yes.

## fin.py updates

Before the first `fin.py` call in a conversation, [finance-market-data](skills/finance-market-data/SKILL.md) compares the installed build with the latest GitHub release. `FIN` is `/home/box/finance-tools/fin.py`.

```bash
python3 $FIN --version 2>/dev/null || echo "fin.py unversioned (pre-1.0.0)"
curl -s https://api.github.com/repos/ipcanada/bot-finance-tool/releases/latest | python3 -c "import sys,json;print(json.load(sys.stdin).get('tag_name',''))"
```

The installed line `fin.py X.Y.Z` is compared with the release tag `vX.Y.Z`. No `--version` output means older than 1.0.0. If the release is newer, the owner is told `fin.py vX.Y.Z is available (installed: …)`, with a link to https://github.com/ipcanada/bot-finance-tool/releases/latest, and asked before any update. Until they answer, work continues on the installed copy. If GitHub cannot be reached, the check says so and continues.

After a yes, the update keeps a backup, clones that tag, and confirms the new version:

```bash
TAG=vX.Y.Z; cp -a /home/box/finance-tools /home/box/finance-tools.bak-$(date +%Y%m%d)
rm -rf /tmp/bft && git clone -q --depth 1 --branch $TAG https://github.com/ipcanada/bot-finance-tool /tmp/bft
cp -a /tmp/bft/. /home/box/finance-tools/ && rm -rf /home/box/finance-tools/.git
python3 $FIN --version && python3 $FIN doctor
```

The new version is reported, with one line of highlights from that release's CHANGELOG. The template check runs after this and does not update fin.py.

The current template's getting-started skill asks for fin.py 1.5.2 or newer, because the watchlist, filing-diff, insider, credit, macro, and thesis skills use commands added in that line.

## Versioning

Three numbers move separately. They do not have to match.

| Version | Source of truth | Now |
| --- | --- | --- |
| This repo (Gordon-Gekko) | GitHub releases and tags on this repository | [v2.2](https://github.com/ipcanada/Gordon-Gekko/releases/tag/v2.2). Releases track the bot template version. |
| Bot template | `template_version` in [bot-finance-tool `template/template-version.json`](https://github.com/ipcanada/bot-finance-tool/blob/main/template/template-version.json). The same number is the `v2.2` prefix on the description and the `Template version:` line in finance-analyst-getting-started. | v2.2 (released 2026-12-15) |
| fin.py | `__version__` in `fin.py`, published as [bot-finance-tool release tags](https://github.com/ipcanada/bot-finance-tool/releases). `fin.py --version` prints `fin.py X.Y.Z`. | v1.5.3 |

bot-template-update compares the installed template with that JSON file, not with this repo's tags. The installed value is the `Template version: vN` line, and any saved note `Installed template version: vN`. If those two differ, the owner is told both and the skill line wins unless the owner says otherwise. Versions compare numerically after the leading `v` (`v2` equals `v2.0`, and that is older than `v2.1`, which is older than `v3`).

finance-market-data compares installed fin.py with the `tag_name` on bot-finance-tool's latest release (`python3 $FIN --version`, then the GitHub releases API). No `--version` output means older than 1.0.0.

A mismatch means:

- **Installed template or skills older than `template-version.json`.** The bot shows the published version, date, and change list, and rewrites skills only after a yes. It does not update fin.py.
- **Installed fin.py older than the latest bot-finance-tool release.** The bot tells the owner the new version number and updates only after a yes. Until then it keeps using the installed copy.
- **This repo's skill files behind `template/skills/` in bot-finance-tool.** The bot does not check Gordon-Gekko. It diffs the skills it has against the bodies in bot-finance-tool. If the copies here lag those files, this repo is behind the template the bot will offer. Updating an installed bot still waits for a yes. Catching this repo up is a separate change here.

Minimum fin.py versions the files declare:

- `template-version.json` says watchlist-monitor, filing-diff, insider-institutional-flow, credit-stress-test, macro-dashboard, and thesis-tracker need fin.py 1.5.2 or newer, and that getting started requires fin.py v1.5.2 or newer. Those six skills say the same. finance-analyst-getting-started says to install the latest release, fin.py v1.5.2 or newer.
- finance-market-data states older floors for particular features: SEDAR+ from fin.py 1.0.0, `constituents` and `earnings-calendar` from 1.1.0, the income-statement chart from 1.2.0, and the chart rules plus the pre-export check assume 1.4.1 or newer. index-earnings-calendar and index-registry-update also name the 1.1.0 registry seed.

## Setup

SEC EDGAR requires a User-Agent that contains a name and a contact email. Set it only with the `SEC_USER_AGENT` environment variable. Do not write that value into a file in this repository, a skill, or a commit.

`FINNHUB_API_KEY` and `ALPHAVANTAGE_API_KEY` are optional. Register at [Finnhub](https://finnhub.io/) and [Alpha Vantage](https://www.alphavantage.co/). Without them, commands use the sources that need no key and skip the rest.

Do not commit keys, tokens, or a User-Agent string. `doctor` prints the User-Agent value, so do not commit its output.

The install path the skills use is a clone of bot-finance-tool at `/home/box/finance-tools`:

```bash
git clone https://github.com/ipcanada/bot-finance-tool /home/box/finance-tools
pip install --user yfinance requests
# optional, only for income-statement charts:
# pip install --user matplotlib cairosvg
# SEC_USER_AGENT must be a name plus a contact email. Set it in the environment only.
python3 /home/box/finance-tools/fin.py doctor
```

## Disclaimer

Outputs are drafts for professional review. They are not investment, legal, or tax advice, and they are not a fairness opinion.

## License

[Apache License 2.0](LICENSE).

The skills under `skills/` are copied from [bot-finance-tool](https://github.com/ipcanada/bot-finance-tool) (Apache-2.0, Copyright 2026 ipcanada). That project's NOTICE requires this attribution for the skill text: the companion agent skills were adapted from [Anthropic's financial-services](https://github.com/anthropics/financial-services) repository (Apache-2.0), with data sources swapped to fin.py and SEC EDGAR. The notice is in [NOTICE](NOTICE).
