# 5-Minute Crafts: Video Views — Visualization Report

## Visual analysis of view and engagement patterns in 5-Minute Crafts videos

---

### Introduction

The goal of this report is to analyze engagement patterns in the YouTube channel **5-Minute Crafts**, with a focus on whether video title features correlate with view counts. In this initial phase, we focus on **feature correlations** through a heatmap.

Key question:  
- Which video features have the strongest relationship to viewership?

---

### Introducing the data

**Source**  
- Kaggle dataset: ["5-Minute Crafts: Video Clickbait Titles?"](https://www.kaggle.com/datasets/shivamb/5minute-crafts-video-views-dataset)

**Content**  
- 4978 videos from the 5-Minute Crafts channel  
- Columns include:  
  - `video_id`, `title`  
  - `active_since_days`, `duration_seconds`, `total_views`  
  - Title features: `num_chars`, `num_words`, `num_punctuation`, `num_words_uppercase`, `num_stopwords`, `title_sentiment`  
- **Feature engineering** added: normalized views (`views_per_day`, `views_per_second`), title ratios (`uppercase_ratio`, `punctuation_per_word`), sentiment buckets, and outlier flags.

---

### Pre-processing

1. **Load and inspect.** Verified dataset size (4978 videos), no missing values.  
2. **Cleanup.** Confirmed uniqueness of `video_id`, removed no duplicates.  
3. **Feature engineering.** Created normalized metrics and ratios to make comparisons fair across time and video length.  
4. **Reorganization.** Grouped columns into categories (ID, time, video, title, performance, sentiment).  

---

### Data Understanding and Visualization

#### Correlation Heatmap

<img src="heatmap.png" width="700" height="450" alt="heatmap">

**What it shows:**  
Pairwise correlations across numerical features, including video age, duration, view metrics, title structure, and sentiment.  

**Why it matters:**  
The heatmap highlights which features cluster together and which directly associate with views. This is crucial for identifying signals of potential clickbait or structural effects.  

**Insights (to be filled in):**  
- Duration and views_per_second relationship  
- Title length vs. efficiency measures  
- Sentiment vs. performance (weak correlation)  

**Takeaway:**  
Normalized engagement features (views_per_day, views_per_word) explain more variation in performance than raw totals. Title sentiment shows minimal direct correlation, while structural markers (length, ratios) group together but are secondary to exposure-based metrics.

---

### Storytelling

1. **Hook.** The correlation heatmap reveals which title and video attributes truly connect to performance.  
2. **Evidence.** Normalized measures are more predictive than raw counts.  
3. **Counterpoint.** Sentiment and some stylistic cues appear weakly related to performance.  
4. **Final takeaway.** Exposure time and efficiency metrics explain far more about viewership than sentiment.  

---

### Impact and Ethics

- **Harms.** Emphasizing clickbait-like markers (digits, punctuation) may encourage manipulative content strategies.  
- **Missing factors.** Thumbnails, algorithm placement, and audience demographics are not included.  
- **Broader impact.** This analysis may guide both creators and platforms in balancing authentic engagement against shallow optimization.  

---

### References  

- Kaggle Dataset: ["5-Minute Crafts: Video Clickbait Titles?"](https://www.kaggle.com/datasets/shivamb/5minute-crafts-video-views-dataset)  
- Seaborn, Pandas, Matplotlib documentation  

---

### Code  

Notebook available. Key visualization: correlation heatmap using Seaborn.  