# YouTuber Financial Analysis System

A comprehensive system for analyzing financial YouTubers' stock recommendations and predicting their accuracy using AI-powered video analysis and sentiment analysis.

## 🎯 Project Overview

This system analyzes 337 videos from 4 financial YouTubers to extract stock recommendations, evaluate comment sentiment, and predict whether the stock price rises or falls over multiple time periods (1 month, 3 months, 6 months, 1 year, 2 years).

**Analyzed YouTubers:**
- Joseph Hogue (Let's Talk Money! with Joseph Hogue, CFA)
- Tom Nash
- Fin Tek
- Invest with Henry

## ✨ Key Features

### 1. AI-Powered Video Analysis
- **Gemini 3.1 Pro** integration for multi-stock detection per video
- Extracts 17 financial indicators including:
  - Video sentiment, financial ratios, celebrity mentions
  - Relevancy, long-term competitiveness, short-term focus
  - Stock price growth trend
- Supports multi-stock analysis (one video can discuss multiple stocks)

### 2. Comment Sentiment Analysis
- **VADER** sentiment analysis (free, no API costs)
- Analyzes top 50 comments per video
- Returns sentiment scores (-1 to +1)

### 3. Multi-Period Stock Return Tracking
- Calculates actual stock returns over 5 time periods
- Integrates with Yahoo Finance for historical prices
- Binary classification by the stock return from the publish date to the end of each period: positive return (1) or negative return (-1)

### 4. Time Series Data Export
- **20 Excel files** used in the final study (4 YouTubers × 5 periods)
  - The export script also covers Paul Thomas Investing, who is not part of the final study
- **80/20 train/test split** with no temporal overlap
- **12 input features + 1 target variable (class)**
  - Engagement metrics (likes, comments, views)
  - Sentiment scores (video + comments)
  - Financial indicators
- Z-score normalization for numerical features

## 📊 Dataset Statistics

| YouTuber | Videos (Train / Test) | Total Videos | Samples* | Unique Stocks | Train Period | Test Period |
|----------|-----------------------|--------------|----------|---------------|--------------|-------------|
| Joseph Hogue | 76 / 16 | 92 | 466 | 247 | 2022/12/13 - 2023/11/03 | 2023/11/08 - 2024/01/22 |
| Tom Nash | 66 / 11 | 77 | 123 | 32 | 2023/03/10 - 2023/11/09 | 2023/11/10 - 2024/01/26 |
| Fin Tek | 76 / 15 | 91 | 114 | 35 | 2023/11/23 - 2024/01/13 | 2024/01/13 - 2024/01/28 |
| Invest with Henry | 63 / 14 | 77 | 251 | 43 | 2023/04/24 - 2023/12/16 | 2023/12/16 - 2024/01/26 |
| **Total** | **281 / 56** | **337** | **954** | | | |

\* One video can discuss several stocks, and each video-stock pair is one sample. A few samples are missing in some periods (6-month Joseph Hogue: 464; 2-year Invest with Henry: 226).

## 🛠️ Installation

### Prerequisites
- Python 3.12+
- YouTube Data API v3 Key
- Google Cloud Project with Vertex AI (optional, for Gemini analysis)

### Setup

```bash
# Clone repository
git clone https://github.com/0Hothot0/youtuber_analysis.git
cd youtuber_analysis

# Install dependencies
pip install -r requirements.txt --user --break-system-packages

# Configure environment
cp .env.example .env
# Edit .env and add:
#   YOUTUBE_API_KEY=your_youtube_key
#   GOOGLE_CLOUD_PROJECT=your_gcp_project (optional)
#   GOOGLE_CLOUD_LOCATION=us-central1 (optional)
```

## 🚀 Usage

### Comment Sentiment Analysis (Free)

```bash
# Analyze all YouTubers
python3 scripts/analyze_comments_free.py --youtuber all

# Analyze specific YouTuber
python3 scripts/analyze_comments_free.py --youtuber joseph --period 1year

# Test mode (3 videos)
python3 scripts/analyze_comments_free.py --youtuber joseph --limit 3
```

### Create Multi-Period Databases

```bash
# Create databases for specific YouTuber
python3 scripts/create_multi_period_joseph.py
python3 scripts/create_multi_period_tom_nash.py
python3 scripts/create_multi_period_fintek.py
python3 scripts/create_multi_period_henry.py
python3 scripts/create_multi_period_paul.py      # not part of the final study
```

### Export to Excel

```bash
# Export all YouTubers with time series split
python3 scripts/export_all_5periods_complete.py
# Output: exports/all_5periods_timeseries/*.xlsx (25 files, including 5 for Paul Thomas)
```

## 📁 Project Structure

```
youtuber_analysis/
├── core/                           # Core modules
│   ├── db_manager.py              # Database operations
│   ├── youtube_search.py          # YouTube API integration
│   ├── gemini_analyzer.py         # Gemini AI video analysis
│   ├── stock_price_fetcher.py     # Yahoo Finance integration
│   └── comment_sentiment_analyzer.py
│
├── scripts/                        # Main scripts
│   ├── analyze_comments_free.py   # VADER sentiment analysis
│   ├── create_multi_period_*.py   # Database creation (5 YouTubers)
│   ├── export_all_5periods_complete.py  # Excel export
│   ├── update_*.py                # Database update utilities
│   ├── deprecated/                # Experimental scripts
│   └── utilities/                 # One-time utility scripts
│
├── docs/                          # Technical documentation
├── exports/                       # Excel output files (gitignored)
├── {youtuber}/                    # YouTuber databases (gitignored)
│   └── youtube_analysis_{period}_single_{name}.db
│
├── CLAUDE.md                      # Claude Code instructions
├── README.md                      # This file
├── requirements.txt               # Python dependencies
└── .gitignore                     # Git ignore rules
```

## 📈 Data Schema

### Excel Output Format

Each Excel file contains 2 sheets:
- **Training_Data** (80% - earlier videos)
- **Test_Data** (20% - later videos)

**12 Input Features:**
1. `like_number` - Video likes (standardized)
2. `comment_number` - Video comments (standardized)
3. `view_number` - Video views (standardized)
4. `text_type` - Content type classification
5. `video_sentiment` - AI-analyzed video sentiment (-1 to 1)
6. `comment_sentiment` - VADER sentiment score (-1 to 1)
7. `financial_ratio` - Financial metrics discussion
8. `celebrity` - Celebrity/influencer mentions
9. `relevancy` - Stock relevance to discussion
10. `long_term_competitiveness` - Long-term outlook
11. `short_term_focus` - Short-term focus indicator
12. `stock_price_growth_trend` - Price trend analysis

**Target Variable:**
- `class` - Stock return over the period (1=positive, -1=negative)

### Database Schema

**Primary Table:** `Youtuber_Financial_Data`
- 28 fields including video metadata, AI analysis, stock data
- Composite unique key: `(video_id, stock_ticker)`
- `video_uuid` for grouping multi-stock videos

## 🎓 Research Use Cases

This dataset is suitable for:
- **Machine Learning**: Binary classification of stock price direction (up or down)
- **Sentiment Analysis**: Correlation between sentiment and stock performance
- **Time Series Analysis**: Performance prediction across different periods
- **Natural Language Processing**: Video content analysis
- **Financial Analysis**: YouTuber recommendation patterns

## 📊 Key Findings

### SVM Accuracy by Period

Accuracy (%) of a soft-margin Support Vector Machine (SVM), shown as **train / test**. The best test result for each YouTuber is in bold.

| Dataset | 1 Month | 3 Months | 6 Months | 1 Year | 2 Years |
|---------|---------|----------|----------|--------|---------|
| Joseph Hogue | 69.09 / 68.09 | 70.70 / 67.02 | 62.10 / 58.06 | 68.82 / 72.34 | 76.34 / **84.04** |
| Tom Nash | 67.35 / 36.00 | 71.43 / 52.00 | 61.22 / 68.00 | 62.24 / 76.00 | 94.90 / **92.00** |
| Fin Tek | 62.64 / 52.17 | 69.23 / 52.17 | 72.53 / 39.13 | 76.92 / **78.26** | 75.82 / 73.91 |
| Invest with Henry | 58.16 / 72.55 | 72.00 / 76.00 | 74.00 / 76.00 | 81.50 / 84.31 | 92.00 / **88.24** |
| All four combined | 61.63 / 65.28 | 63.86 / 60.62 | 61.89 / 64.58 | 73.32 / **79.79** | 78.58 / 77.72 |

**Notable Insights:**
- Long-term predictions (1-2 years) are more accurate than short-term ones (1-6 months)
- Tom Nash (92.00%) and Invest with Henry (88.24%) have the highest 2-year test accuracy
- Accuracy alone can mislead when classes are imbalanced. The 2-year Tom Nash model predicts every sample as class 1 (TPR 100%, TNR 0%), while the 2-year Invest with Henry model is balanced (TPR 85.71%, TNR 83.33%)
- `video_sentiment` is the most influential feature at 1 year and 2 years for every YouTuber except Tom Nash (`long_term_focus` at 1 year, `comment_sentiment` at 2 years)

### Most Recommended Stocks

**Joseph Hogue:** TSLA (15), AAPL (12), SOFI (11)
**Tom Nash:** TSLA (39), PLTR (35), NVDA (8)
**Fin Tek:** SOFI (8), SNOW (8), CRWD (8)
**Invest with Henry:** TSLA (37), AAPL (26), SPY (23)

## 🔧 API Quota Considerations

**YouTube Data API v3:**
- Daily limit: 10,000 units (default)
- `search.list`: ~100 units per call
- Recommended delay: 0.5 seconds between requests

**Gemini API (optional):**
- Uses Gemini 3.1 Pro (experimental)
- Rate limits apply - use delays between calls
- Alternative: VADER for free sentiment analysis

## 📝 Documentation

Detailed documentation available in `/docs`:
- Database cleanup procedures
- Comment sentiment analysis guides
- Excel export methodologies
- YouTuber-specific reports

## 🤝 Contributing

This is a research project. For questions or collaboration:
1. Open an issue on GitHub
2. Review existing documentation in `/docs`
3. Check CLAUDE.md for project instructions

## ⚠️ Disclaimer

This project is for research and educational purposes only. Stock recommendations from YouTubers should not be considered financial advice. Past performance does not guarantee future results.

## 📜 License

This project is for academic and research use.

## 🙏 Acknowledgments

- YouTube Data API v3 for video metadata
- Google Vertex AI Gemini for video analysis
- VADER Sentiment for comment analysis
- Yahoo Finance for stock price data
- Claude Code (Anthropic) for development assistance

---

**Last Updated:** December 2026
**Repository:** https://github.com/0Hothot0/youtuber_analysis
**Branch:** main
