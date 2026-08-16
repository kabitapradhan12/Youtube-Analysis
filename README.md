# YouTube Influencer Engagement Analysis

Data analytics case study answering a real marketing budget question: should a beauty/skincare brand invest in macro-influencers or micro-influencers to maximize audience engagement?

## Business Question

Deciding whether to spend an influencer marketing budget on a few big-name creators or many smaller ones is a real, recurring decision — usually made on assumption rather than data. This project answers it with evidence: is there an actual, statistically meaningful difference in engagement and sentiment between macro and micro influencers in the beauty/skincare niche?

## Data Source

- **YouTube Data API v3** — live channel, video, and comment data
- **8 channels**: 3 macro (500K–1M subscribers), 5 micro (10K–100K subscribers)
- **80 videos** (10 most recent videos per channel)
- **1,800+ comments** analyzed for sentiment

## Methodology

- **Tier definition**: Macro = 500K–1M subscribers, Micro = 10K–100K subscribers. (Aligned with common industry classification, where 1M+ subscribers is typically categorized as "mega" tier rather than macro.)
- **Engagement rate** = (likes + comments) ÷ views × 100, calculated per video
- **Sentiment** scored per comment using VADER (a sentiment tool built for short, informal text), then averaged per video
- **Statistical significance** tested using an independent samples t-test (Welch's, unequal variance) comparing macro vs. micro on both engagement rate and sentiment

## Key Findings

| Metric | Macro | Micro | Statistically Significant? |
|---|---|---|---|
| Avg. engagement rate | 3.42% | 2.76% | No (p = 0.12) |
| Avg. sentiment score | 0.41 | 0.39 | No (p = 0.61) |

1. **No statistically significant difference** in engagement rate or sentiment between macro and micro influencer tiers in this sample — challenging the common assumption that bigger channels automatically perform better.
2. **Micro channels showed far more variability.** The single highest-engagement video in the entire dataset (9.62% engagement) came from a micro channel with only 239 views — outperforming every macro-tier video, at a fraction of the reach and cost.
3. **Macro channels were more consistent**, clustering tightly in the 2.7%–4.5% engagement range, while micro channels ranged from under 1% to over 9%.

## Business Recommendation

Influencer tier size alone is not a reliable predictor of engagement or audience sentiment in beauty/skincare. Macro influencers offer more predictable, consistent engagement — a safer bet for guaranteed reach. Micro influencers are higher-risk, higher-reward: some dramatically outperform macro channels at a fraction of the cost, but results vary widely.

**Recommendation:** evaluate micro-influencer candidates individually on historical engagement rather than assuming subscriber tier correlates with performance. A well-chosen micro-influencer partnership can outperform a costly macro deal.

## Bonus Feature: Live Channel Classifier

Beyond the fixed 8-channel comparison, this project includes a reusable Python function, `analyze_channel()`, that takes any public YouTube channel name or handle and:
- Classifies it into an influencer tier (Nano / Micro / Mid-tier / Macro / Mega) based on live subscriber count
- Calculates its actual engagement rate from recent videos
- Calculates average audience sentiment from recent comments

```python
analyze_channel("mkbhd")
```

## Dashboard

Interactive Power BI dashboard including KPI cards, macro vs. micro comparison charts, an engagement-vs-sentiment scatter plot by channel, and a sortable top-videos leaderboard.



## Tools & Technologies

- **Language:** Python
- **Data Source:** YouTube Data API v3
- **Libraries:** pandas, scipy, VADER (vaderSentiment), google-api-python-client, python-dotenv
- **Visualization:** Power BI, matplotlib, seaborn
- **Environment:** Jupyter Notebook (via VS Code)

## Project Structure

```
youtube-influencer-engagement-analysis/
├── analysis.ipynb              # Main notebook — full pipeline
├── channels.csv                # Macro + micro channel list with tier labels
├── videos_raw.csv              # Raw video-level stats pulled from API
├── comments_raw.csv            # Raw comment-level sentiment scores
├── final_analysis.csv          # Merged, analysis-ready dataset
├── macro_vs_micro_comparison.png  # Box plot comparison (Python/seaborn)
├── youtube_influencer_dashboard.pbix  # Power BI dashboard
├── .env                        # API key (not committed — see .gitignore)
└── README.md
```

## Limitations

- Small sample size (8 channels) limits statistical power — a non-significant result doesn't rule out a real effect existing at larger scale
- Data reflects a single point-in-time snapshot; subscriber counts and engagement naturally fluctuate
- Engagement rate is used as a proxy for value, since actual sponsorship cost and revenue data aren't public
- VADER is tuned for English text; sentiment accuracy may be lower on mixed-language (Hindi/English) comments common in Indian beauty content
- Analysis covers each channel's 10 most recent videos only, which may not represent long-term typical performance

## Future Improvements

- Scale to 30+ channels per tier for stronger statistical power
- Weight sentiment averages by comment volume rather than treating each video equally
- Incorporate actual campaign cost data (where available) to calculate true ROI instead of engagement rate as a proxy
- Extend the `analyze_channel()` tool with a simple interactive input loop for live demos

## How to Run

1. Clone this repo
2. Install dependencies: `pip install google-api-python-client pandas vaderSentiment scipy matplotlib seaborn python-dotenv`
3. Create a `.env` file with your own YouTube Data API key: `YOUTUBE_API_KEY=your_key_here`
4. Run `analysis.ipynb` cell by cell
