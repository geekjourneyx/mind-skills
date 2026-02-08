# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

---

## [1.0.0] - 2026-02-08

### Added

**Three stateless query skills for Claude Code:**

#### ai-daily
- Fetches AI industry news from smol.ai RSS feed
- Supports date queries: relative (yesterday, today) and absolute (YYYY-MM-DD)
- Returns date range availability
- Dependencies: `feedparser`, `requests`

#### trending-skills
- Fetches skills.sh trending rankings via Playwright
- Returns: rank, skill name, owner, installs, URL
- Optional detail fetching: usage description and rules (requires `beautifulsoup4`, `lxml`)
- Dependencies: `playwright` (required), `beautifulsoup4`, `lxml`, `requests` (optional for details)

#### github-topics
- Fetches GitHub topic trending repositories via GitHub API
- Supports custom topic search
- Returns: rank, repo name, stars, forks, language, URL
- Optional README fetching: extracts plain text summary
- Dependencies: `requests`
- Optional: `GH_TOKEN` environment variable for higher rate limits (5,000 vs 60 requests/hour)

### Architecture

**Design Philosophy**: Stateless skills following Unix principles
- Each skill does one thing: fetch data and return results
- No storage, no database, no trend analysis
- Composable with AI assistant's scheduled task layer for persistence

```
┌─────────────────────────────────────────────────┐
│              AI Assistant Layer                 │
│  (Scheduled tasks, persistence, analysis)       │
└─────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────┐
│              Stateless Skills                    │
│  ┌──────────┐  ┌───────────┐  ┌─────────────┐ │
│  │ ai-daily │  │ trending  │  │ github-topics│ │
│  │ RSS获取  │  │Playwright │  │ GitHub API  │ │
│  └──────────┘  └───────────┘  └─────────────┘ │
└─────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────┐
│              External Data Sources               │
│  smol.ai  │  skills.sh  │  GitHub               │
└─────────────────────────────────────────────────┘
```

### Project Structure

```
skills/
├── ai-daily/
│   ├── SKILL.md
│   ├── scripts/
│   │   └── fetch_news.py
│   └── references/
├── trending-skills/
│   ├── SKILL.md
│   └── src/
│       ├── config.py
│       ├── skills_fetcher.py
│       └── detail_fetcher.py
└── github-topics/
    ├── SKILL.md
    └── src/
        ├── config.py
        ├── github_fetcher.py
        └── readme_fetcher.py
```

### Installation

Each skill is independently installable via `npx skills add`.

**Dependencies by skill**:

| Skill | Required Packages | Optional Packages |
|-------|------------------|-------------------|
| ai-daily | `feedparser`, `requests` | - |
| fs-street | `feedparser`, `requests` | - |
| trending-skills | `playwright` | `beautifulsoup4`, `lxml`, `requests` (details) |
| github-topics | `requests` | - |

### Configuration

| Skill | Environment Variables |
|-------|---------------------|
| ai-daily | None required |
| fs-street | None required |
| trending-skills | None required |
| github-topics | `GH_TOKEN` (optional), `TOPIC` (default: claude-code) |

---

## Template for Future Releases

```markdown
## [X.Y.Z] - YYYY-MM-DD

### Added
- New features

### Changed
- Modifications to existing features

### Fixed
- Bug fixes

### Removed
- Removed features
```
