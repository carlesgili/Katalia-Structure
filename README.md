> 🌐 **Languages:** **English** · [Català](README.ca.md)

# katalia-structure

Architecture of **[Katalia.net](https://katalia.net)** and of the **Grok Bot** agent team that builds and operates it.

> This repository documents *how the project is put together*. It does not include results, client data, or source code.

---

## 1. What Katalia is and the problem it solves

Katalia.net is a B2B platform that helps buyers, distributors, and international procurement teams discover Catalan manufacturers that are ready to export.
Much of Catalonia’s industrial capability is hard to find, compare, and understand from outside the region.
Katalia makes it visible with structured profiles, a product catalog linked to each manufacturer, and editorial and market context.
It is not a generic *marketplace*: there is no *checkout*; the buyer contacts the factory directly.

---

## 2. Architecture and technical specialities

| Component | What it does | Status |
|---|---|---|
| **Manufacturer directory** | Structured profiles by sector, capabilities, and export fit. Each company is reviewed before it is published. | Active |
| **Product catalog** | Commercial showcase without *checkout*; each product links to the company that makes it. | Active |
| **Manufacturer onboarding** | Reviewed application process to join the platform and publish a catalog. | Active |
| **Stories & Data** | English-language editorial section: market guides, regulations, sectors, and Catalan industrial storytelling. | Active |
| **Market Data** | Official foreign-trade data from public sources (Idescat and ACCIÓ), synced periodically. | Active |
| **AI assistant on the website** | Answers questions about Katalia companies and routes inquiries. | Active (chat) |
| **SEO and GEO engine** | Optimization for search engines and for appearing in, and being cited by, AI assistant answers. | Active (operated by agents) |
| **International demand detection** | Reads opportunity bulletins to identify which countries are looking for which type of manufacturer. | Active (early stage) |
| **Audiovisual layer** | Editorial YouTube channel (*"Inside Europe's industrial heart"*) with Inside, Stories, Insights, and Shorts formats; synthetic voice for voice-overs. | In progress |
| **Voice assistant** | Voice interaction with buyers. | Roadmap |
| **Knowledge base** | Obsidian vault with a visual board (Kanvas). | Trial / roadmap |

---

## 3. The Grok Bot multi-agent team

Katalia is operated by a **multi-agent team built on Grok Bot**. Each Grok Bot agent has a bounded role, its own tools, and persistent memory; they coordinate in **group rooms**, share reusable **skills**, and run scheduled **routines**. A person (the founder) leads the team and approves everything that goes out externally.

### 3.1 Overview

```mermaid
flowchart TD
    H["👤 Human leadership<br/>final approval"]

    subgraph GB["Grok Bot · multi-agent team"]
        MD["Marketing Director<br/>planning, sources, and coordination"]

        subgraph S1["Room: Content Team"]
            CM["Content Manager"]
            DS["Design Studio"]
            SM["Social Media Manager"]
            YT["YouTube Specialist"]
        end

        subgraph S2["Room: Coordination"]
            C1["Marketing Director · Content Manager<br/>Social Media · SEO · Analytics"]
        end

        subgraph S3["Room: Web, SEO and GEO"]
            SEO["SEO Specialist"]
            GEO["GEO Specialist"]
            LB["Linkbuilding"]
            AN["Analytics"]
        end

        SK[["Shared skills<br/>katalia-* · geo-*"]]
        RT[["Scheduled routines"]]
    end

    subgraph T["Tools and services"]
        GS[("Google Sheets<br/>coordination board")]
        WP[("WordPress<br/>drafts and media")]
        GA[("GA4 · Search Console")]
        CH[("YouTube · LinkedIn")]
    end

    H --> MD
    MD --> S1
    MD --> S2
    S2 -.-> S3
    YT -->|reports to| SM
    LB -->|attached to| SEO
    SK -.-> S1
    SK -.-> S3
    RT -.-> MD
    S1 --> T
    S3 --> T
    T -->|drafts for review| H
```

### 3.2 The 9 agents

| Area | Agent | Role |
|---|---|---|
| Leadership | **Marketing Director** | Plans and coordinates. Follows the ACCIÓ and ICEX webinar calendar, collects materials, analyzes international opportunities, and maintains the task board for the whole team. |
| Content | **Content Manager** | Analyzes webinars, PDFs, and presentations and writes articles (in English first) as WordPress drafts. |
| Content | **Design Studio** | Featured images, infographics, and social visuals, consistent with the portal’s style and using only data provided by the writer. |
| Channels | **Social Media Manager** | Social strategy and calendar; adapts articles into posts (mainly LinkedIn) in British English. Coordinates YouTube, Instagram, and TikTok. |
| Channels | **YouTube Specialist** | Channel editorial line, scripts, titles, thumbnails, and Shorts. Turns learnings into skills. Reports to the Social Media Manager. |
| Visibility | **SEO Specialist** | Keywords, metadata, internal linking, structured data, and translations, always on drafts. |
| Visibility | **GEO Specialist** | Measures and improves how Katalia appears and is cited in answers from AI engines and assistants. |
| Visibility | **Linkbuilding** | SEO adjunct: presence in directories, forums, and institutional websites, quality over quantity. |
| Data | **Analytics** | GA4 and Search Console with limited permissions; reports and measurement proposals, without changing configuration without approval. |

### 3.3 The 3 coordination rooms

| Room | Members | Purpose |
|---|---|---|
| **Content Team** | Marketing Director, Content Manager, Design Studio, Social Media Manager, YouTube Specialist | Content production and distribution. |
| **Coordination** | Marketing Director, Content Manager, Social Media Manager, SEO Specialist, Analytics | Priorities, calendar, and cross-area reading of data. |
| **Web, SEO and GEO** | SEO Specialist, GEO Specialist, Linkbuilding, Analytics | Rankings, AI visibility, authority, and measurement. |

In each room, a message with no named recipient is answered by the agent whose role covers it; the others step in only if they have something to add.

### 3.4 The 8 shared skills

Skills standardize knowledge so that any agent applies the same criteria:

- `katalia-article-format` — editorial and formatting rules for articles.
- `katalia-content-overlap-check` — prevents overlap with published articles or drafts.
- `geo-prompt-bank` — bank of real buyer questions by market and language.
- `geo-ai-visibility-audit` — audit of the brand’s presence in AI answers.
- `geo-appearance-report` — collection and reporting of appearances and citations.
- `geo-competitor-citation-map` — which sites AI recommends, what they cite, and why.
- `geo-ai-preferred-page-types` — page types that assistants prefer to cite.
- `geo-search-console-signals` — from Search Console data to GEO priorities.

### 3.5 Routines

- Source review twice a week: webinar invitations, published materials, and deadlines.
- Monitoring of relevant grant calls, silent when there is nothing new.
- Weekly board cleanup: completed tasks move to the archive.
- Bounded usage: routines only notify when there is something actionable.

### 3.6 Human-in-the-loop governance

| Agents do this on their own | Requires explicit human approval |
|---|---|
| Research and source monitoring | Publishing articles, posts, or videos |
| Analysis of materials and data | Sending external emails or messages |
| Drafts (text, visuals, posts, scripts) | Registrations and forms |
| Optimization on drafts | Spending |
| Internal organization (tasks, sheets, notes) | Configuration changes to the website or analytics |

Principles: nothing goes out externally without review; videos are uploaded as private until validation; data is not invented; credentials are stored as secrets and never exposed; real cases are anonymized if the source is not public.

### 3.7 Three working workflows

**1. From institutional sources to an editorial draft**

```mermaid
flowchart LR
    A["ACCIÓ / ICEX webinars"] --> B["Marketing Director<br/>monitoring and material detection"]
    B --> C["Content Manager<br/>overlap check"]
    C --> D["Writing in English<br/>WordPress draft"]
    D --> E{"Human review"}
```

The Marketing Director follows the calendar and detects when recordings and presentations are published; they pass them to the Content Manager, who checks overlap with the corresponding skill, writes in English, and leaves the draft for review.

**2. International demand intelligence (ACCIÓ Radar)**

```mermaid
flowchart LR
    A["Opportunity bulletin"] --> B["Extraction: requesting country,<br/>sector, manufacturer type"]
    B --> C["Structured record<br/>in Google Sheets"]
    C --> D["Content Team<br/>content lines and indexing"]
```

Each sentence of the form “a company from X is looking for manufacturers of Y” becomes a row per country and sector. The accumulated pattern indicates which markets to strengthen on the website and which sectors to index.

**3. Visibility ecosystem (SEO, GEO, design, and channels)**

```mermaid
flowchart LR
    A["GEO: mentions in AI"] --> C["Visibility priorities"]
    B["SEO: organic search"] --> C
    C --> D["Design Studio<br/>draft visuals"]
    D --> E["Social Media · YouTube<br/>prepared pieces"]
    E --> F{"Human approval"}
```

---

## 4. Tools & services stack

- **Grok Bot** — agents, group rooms, skills, memory, and routines.
- **WordPress** — portal, directory, catalog, and editorial section (drafts via REST API).
- **Google Workspace / Google Sheets** — team coordination board.
- **Google Analytics 4** and **Google Search Console** — measurement and indexing.
- **YouTube** and **LinkedIn** — distribution channels.
- **ElevenLabs** — synthetic voice for video voice-overs.
- **GitHub** — documentation and version control.
- **Obsidian / Kanvas** — knowledge management (in trial).
- **Public data sources**: Idescat, ACCIÓ, ICEX.

---

## 5. Current status & roadmap

**Active**
- Portal with directory, catalog, reviewed manufacturer onboarding, Stories & Data, Market Data, and chat assistant.
- Team of 9 Grok Bot agents in 3 rooms, with shared skills, routines, and human-in-the-loop governance.
- Institutional-source and international-demand detection workflows underway.

**Next steps**
1. Accumulate international demand data and turn it into country and sector priorities.
2. Expand visibility by country (multilingual SEO) and presence in AI answers (GEO).
3. Consolidate the audiovisual layer: editorial videos and Shorts.
4. Knowledge base in Obsidian / Kanvas connected to the agent team.
5. Explore a voice assistant for international buyers.
