# 📊 Comprehensive Yelp Dataset Analysis: NLP, Geospatial Mapping & Social Network Insights

<div align="center">
  <img src="https://diablogym.net/wp-content/uploads/2018/01/yelp-logo-22.png" width="400">
  <br>
  <em>Leveraging user-generated content to uncover business performance patterns and community dynamics</em>
</div>

## 🎯 Project Overview

This project conducts a comprehensive data analysis on the Yelp dataset, focusing on **NLP techniques, geospatial mapping, and social network analysis** to uncover insights on business performance, user behavior, and community structure. We go beyond surface-level EDA to explore how user-generated content—particularly **review text and reactions (useful, funny, cool)**—can inform **rating optimization, platform governance, and community strategy**.

**Goal:** Analyze Yelp reviews and user behavior to extract actionable insights for platform operators, businesses, and users through advanced data science techniques.

**Tech Stack:** Python, TextBlob, NetworkX, Folium, Cartopy, Pandas, Matplotlib, Seaborn

**Models:** Sentiment Analysis (TextBlob), Community Detection (Louvain Algorithm), Geospatial Clustering

**Result:** Uncovered key behavioral patterns including the counterintuitive finding that negative, detailed reviews receive the most "useful" votes; identified elite user sentiment patterns; and revealed sparse social network structures with meaningful local clusters.

---

## 🔍 Key Research Questions

This analysis addresses five core questions critical to understanding platform dynamics:

1. **What drives differences in business ratings?**
2. **How do reaction metrics (useful/funny/cool) relate to sentiment and review quality?**
3. **Can we extract reliable signals from free-text reviews for fraud detection or risk segmentation?**
4. **What are the spatial and temporal patterns in business activity and user behavior?**
5. **How does the user friendship network inform influence, community, or engagement clusters?**

---

## 👥 Stakeholder Perspectives

### Platform Operators
- Analyze review credibility and elite user influence
- Understand geographic trends for rating governance
- Develop community growth and monetization strategies

### Users (Reviewers & Readers)
- Understand sentiment patterns across elite vs. regular users
- Improve recommendation algorithms and trust signals
- Enhance user experience through better content surfacing

### Businesses
- Identify operational insights from review feedback
- Understand customer engagement patterns
- Optimize location planning and service hours

---

## 📁 Dataset Description

The project leverages five core datasets from Yelp's public data release:

| Dataset | Description | Key Fields |
|---------|-------------|------------|
| `yelp_business.csv` | Business metadata | name, category, location, star rating, review count |
| `yelp_user.csv` | User attributes | review count, average stars, elite status, compliments |
| `yelp_review.csv` | Full-text reviews | star ratings, reaction counts (useful, funny, cool) |
| `yelp_tip.csv` | Short user tips | business suggestions and recommendations |
| `yelp_checkin.csv` | Check-in logs | timestamped business activity patterns |

**Data Scale:** ~170,000 businesses and ~1 million reviews across multiple U.S. and Canadian cities

---

## 🚀 Key Findings & Insights

### 📈 Business Rating Patterns
- **Center-skewed distribution** peaking between 3.5-4.5 stars
- **15% of businesses** have perfect 5.0 ratings (potential sampling bias)
- **Restaurants, Shopping, and Food** dominate categories (60%+ of tags)

### 💡 Review Quality Paradox
**Counter-intuitive Discovery:** Reviews with high "useful" votes tend to be:
- **Lower-rated** (negative experiences)
- **Longer and more detailed**
- **Rare but highly influential**

> *Implication: Negative, detailed reviews carry disproportionate influence and should be prioritized in content ranking*

### 👑 Elite vs. Regular Users
- **Elite users** show more balanced, moderate sentiment
- **Regular users** exhibit wider sentiment spreads with more extremes
- Elite users serve as **emotionally calibrated content anchors**

### 🌍 Geographic Insights
- **North America dominates** business distribution
- **Urban-centric** concentration in metropolitan areas
- **No spatial clustering** of high/low-rated businesses (rating ≠ location)

### 🕸️ Social Network Structure
- **Extremely sparse** global friendship network
- **Meaningful local clusters** emerge in city-specific analysis
- **Limited role** of social connections in platform interaction

---

## 🛠️ Technical Implementation

### Data Processing & Analysis
```python
# Core libraries used
import pandas as pd
import numpy as np
import networkx as nx
import folium
from textblob import TextBlob
import matplotlib.pyplot as plt
import seaborn as sns
```

### NLP Sentiment Analysis
- **TextBlob** for polarity scoring (-1 to +1)
- **Word cloud generation** for extreme sentiment interpretation
- **Elite vs. regular user** sentiment comparison

### Geospatial Visualization
- **Folium** for interactive heatmaps
- **Cartopy** for global business distribution
- **Animated temporal heatmaps** for rating patterns

### Social Network Analysis
- **NetworkX** for graph construction
- **Louvain algorithm** for community detection
- **Degree centrality** for influencer identification

---

## 📊 Visualizations & Results

### Business Distribution Analysis
![Business Rating Distribution](https://drive.google.com/thumbnail?id=16cHRzuvIc9ISnveizHdv7ylou8n4r29W&sz=s4000)

### Geographic Patterns
![Global Business Distribution](https://drive.google.com/thumbnail?id=1MCROYKAmi0JHXq33IlPa1kD1sOBduZSs&sz=s4000)

### Animated Heatmaps
![Las Vegas Rating Heatmap](https://github.com/ZzClaude/DS-Portfolio/blob/main/04-NLP-Review-Analysis/yelp_10.gif?raw=true)

### User Behavior Tracking
![Top User Activity](https://github.com/ZzClaude/DS-Portfolio/blob/main/04-NLP-Review-Analysis/yelp_12.gif?raw=true)

### Sentiment Analysis
![Elite vs Regular Users](https://drive.google.com/thumbnail?id=1GRB1ZGp9eKXwe_DH4Z1KMgUgct1dZd2u&sz=s4000)

### Social Network Structure
![Stuttgart User Network](https://drive.google.com/thumbnail?id=1PMqGoAHXXUM3W5hraY-pcrs1o7PQFZVh&sz=s4000)

---

## 💼 Strategic Recommendations

### For Platform Operators
1. **Surface High-Impact Reviews:** Prioritize low-rating, high-useful reviews in feeds
2. **Elite User Retention:** Focus on onboarding and retaining balanced content creators
3. **Temporal Engagement:** Schedule platform activities during peak user hours

### For Businesses
1. **Monitor Sentiment Trends:** Set up alerts for negative sentiment spikes
2. **Optimize Operations:** Use check-in patterns for staffing decisions
3. **Regional Strategy:** Customize approaches based on local user behavior

### For Data Scientists
1. **Avoid Social-Based Recommendations:** Limited friendship network connectivity
2. **Multi-Signal Fraud Detection:** Combine sentiment, interaction, and textual features
3. **Quality Metrics:** Use "useful" vote density as content quality proxy

---

## 📂 Project Structure

```
04-NLP-Review-Analysis/
├── data/
│   ├── yelp_business.csv
│   ├── yelp_user.csv
│   ├── yelp_review.csv
│   ├── yelp_tip.csv
│   └── yelp_checkin.csv
├── notebooks/
│   ├── 01_exploratory_analysis.ipynb
│   ├── 02_sentiment_analysis.ipynb
│   ├── 03_geospatial_mapping.ipynb
│   └── 04_social_network_analysis.ipynb
├── src/
│   ├── data_preprocessing.py
│   ├── sentiment_analyzer.py
│   ├── geo_visualizer.py
│   └── network_analyzer.py
├── visualizations/
│   ├── rating_distribution.png
│   ├── geographic_heatmaps/
│   ├── sentiment_analysis/
│   └── network_graphs/
├── results/
│   └── strategic_insights.md
└── README.md
```

---

## 🔄 Future Work

### Enhanced NLP Analysis
- **Advanced sentiment models** (BERT, RoBERTa)
- **Topic modeling** for category-specific insights
- **Aspect-based sentiment analysis** for granular feedback

### Predictive Modeling
- **Business success prediction** based on early reviews
- **User churn prediction** using engagement patterns
- **Review helpfulness scoring** algorithms

### Real-Time Applications
- **Live sentiment monitoring** dashboards
- **Dynamic recommendation systems**
- **Automated business alert systems**

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

---


## 🙏 Acknowledgments

- **Yelp** for providing the public dataset
- **TextBlob** team for sentiment analysis tools
- **NetworkX** community for graph analysis capabilities
- **Folium** developers for interactive mapping solutions

---

<div align="center">
  <sub>Built with ❤️ for data-driven insights into platform dynamics</sub>
</div>
