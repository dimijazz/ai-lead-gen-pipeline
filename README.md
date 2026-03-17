# AI Lead Generation Pipeline

An end-to-end automated pipeline that finds businesses, qualifies them, builds personalized demos, and runs outreach — all powered by AI agents.

## Pipeline Overview

```
┌─────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌─────────────┐
│   DISCOVER  │───▶│   QUALIFY    │───▶│  PERSONALIZE │───▶│   OUTREACH   │───▶│  FOLLOW UP  │
│             │    │              │    │              │    │              │    │             │
│ Google Maps │    │ Score leads  │    │ Build custom │    │ Send email   │    │ Day 3: #2   │
│ LinkedIn    │    │ Check website│    │ demo site    │    │ with demo    │    │ Day 7: #3   │
│ Directories │    │ Rate quality │    │ for each     │    │ link         │    │ Day 14: #4  │
└─────────────┘    └──────────────┘    └──────────────┘    └──────────────┘    └─────────────┘
       │                  │                   │                   │                   │
       ▼                  ▼                   ▼                   ▼                   ▼
   CRM Entry         Lead Score          Demo URL           Email Sent         Track Opens
   (auto)            (0-100)             (auto-deploy)      (personalized)     & Replies
```

## What It Does

### 1. Discovery — Find Businesses That Need You
```python
# Scrape Google Maps for businesses by location + industry
leads = discover(
    query="plumber",
    location="Austin, TX",
    radius="50km",
    limit=100
)
# Returns: business name, phone, email, website, rating, reviews
```

### 2. Qualification — Score Every Lead
```python
# AI analyzes each business and scores them
scored = qualify(leads)
# Checks:
#   - Website quality (no site = high priority)
#   - Online reviews (low rating = needs help)
#   - Social media presence
#   - Tech stack (outdated = opportunity)
#   - Business size estimation
#   - Competition density
```

**Scoring Matrix:**

| Signal | Points | Why |
|--------|--------|-----|
| No website | +30 | Needs everything |
| Website but no chat/booking | +25 | Easy upsell |
| Poor Google rating (<3.5) | +20 | Needs reputation help |
| No social media | +15 | Needs visibility |
| High-revenue industry | +10 | Can afford services |
| Recently opened (<2 years) | +10 | Building their stack |

### 3. Personalization — Build Custom Demos
```python
# Auto-generate a personalized demo for top leads
demo = personalize(
    business_name="Smith's Plumbing",
    industry="home_services",
    services=["emergency repair", "installation", "maintenance"],
    phone="(512) 555-0123"
)
# Deploys to: smith-plumbing.demo.yourdomain.com
```

Each demo includes:
- AI chatbot trained on the business's services
- Appointment booking widget
- Service area information
- Custom branding (colors, logo if available)

### 4. Outreach — Personalized Email Campaigns
```python
# Send personalized email with their demo link
outreach(
    to="john@smithplumbing.com",
    template="initial_contact",
    variables={
        "owner_name": "John",
        "business_name": "Smith's Plumbing",
        "demo_url": "https://smith-plumbing.demo.yourdomain.com",
        "pain_point": "after-hours emergency calls"
    }
)
```

**Email Sequence:**
| Day | Email | Subject Line |
|-----|-------|-------------|
| 0 | Introduction + Demo | "I built an AI assistant for {business} — try it" |
| 3 | Follow-up | "Did you see what it can do for {business}?" |
| 7 | Case study | "How {similar_business} saves 20hrs/week" |
| 14 | Final touch | "Last chance to try your custom demo" |

### 5. Follow-up — Automated Nurturing
- Track email opens and link clicks
- Auto-notify you when a lead visits their demo
- Move engaged leads to "hot" status in CRM
- Schedule call reminders for high-interest leads

## Results

From a real campaign targeting home service businesses:

| Metric | Result |
|--------|--------|
| Leads scraped | 301 |
| Qualified (score > 60) | 87 |
| Demos built | 42 |
| Emails sent | 42 |
| Opens | 31 (73.8%) |
| Demo visits | 18 (42.8%) |
| Replies | 8 (19%) |
| Meetings booked | 4 (9.5%) |
| Closed deals | 2 (4.7%) |

**Cost:** ~$15 (API calls) + 4 hours of agent compute time
**Revenue from 2 deals:** $3,600/month recurring

## Supported Data Sources

| Source | Data Available | Method |
|--------|---------------|--------|
| Google Maps | Name, address, phone, website, rating, hours | API + scraping |
| LinkedIn | Name, title, company, connections | Browser automation |
| Yelp | Name, rating, reviews, category | API |
| Yellow Pages | Name, phone, address, category | Scraping |
| BBB | Name, rating, complaints, accreditation | Scraping |

## Tech Stack

- **Scraping:** Playwright, BeautifulSoup, Google Maps API
- **AI Scoring:** Claude Sonnet (qualification analysis)
- **Demo Builder:** Next.js templates, auto-deployed via Vercel/Cloudflare
- **Email:** Gmail API / SendGrid
- **CRM:** Custom + Google Sheets integration
- **Scheduling:** Cron-based with goal engine

## Quick Start

```bash
git clone https://github.com/dimijazz/ai-lead-gen-pipeline.git
cd ai-lead-gen-pipeline
pip install -r requirements.txt
cp .env.example .env
# Add API keys
python pipeline.py --industry "plumber" --location "Austin, TX" --limit 50
```

## Configuration

```yaml
# pipeline.yaml
discovery:
  sources: ["google_maps", "yelp"]
  industries: ["plumber", "hvac", "electrician", "dentist"]
  locations: ["Austin, TX", "Dallas, TX", "Houston, TX"]

qualification:
  min_score: 60
  model: "claude-sonnet-4-6"

demo:
  template: "home_services"
  domain: "demo.yourdomain.com"

outreach:
  sender: "your-email@domain.com"
  daily_limit: 30
  sequence: [0, 3, 7, 14]  # days between emails

crm:
  provider: "google_sheets"
  sheet_id: "your-sheet-id"
```

## Ethics & Compliance

- Respects robots.txt and rate limits
- CAN-SPAM compliant (unsubscribe link in every email)
- GDPR-friendly (no data stored without consent)
- No deceptive practices — emails clearly state who you are

## Author

**Dimitrios Giannopoulos** — AI Automation Engineer at [TodsAi](https://todsai.com)

- [Upwork](https://www.upwork.com/freelancers/~01bc5db9270123b7ac) — Top Rated, 100% Job Success
- [GitHub](https://github.com/dimijazz)

## License

MIT
