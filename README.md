# **5-Minute Crafts: Decoding the Clickbait Strategy**

This project is an analysis of the prolific YouTube channel, [5-Minute Crafts](https://www.youtube.com/@5MinuteCraftsYouTube), a DIY-style YouTube channel that features compilations of various crafts, life hacks, and experiments. It has drawn attention for its bizarre and often nonsensical content but is particularly notorious for its use of [**clickbait**](https://en.wikipedia.org/wiki/Clickbait) to gain astronomical viewership. However, the term "clickbait" itself is broad and can describe various stylistic and emotional strategies.

The problem this analysis seeks to solve is to move beyond the generic label of "clickbait" and identify which specific titling strategies are actually effective for this channel. This leads to our central research question:

**Is the success of 5-Minute Crafts' videos driven more by *structural* title cues (like formatting and punctuation) or by *emotional* cues (like sentiment ratings)?**

---
## Introducing the Data

* **Source**: The data was sourced from the ["5-Minute Crafts: Video Clickbait Titles?" Kaggle dataset](https://www.kaggle.com/datasets/datasnaek/5-minute-crafts-video-clickbait-titles).
* **Content**: The dataset contains metadata for 4,978 videos from the channel.
* **Key Features**: For this analysis, we focused on the following features:
    * **Identifiers**: `video_id`, `title`
    * **Video Fundamentals**: `active_since_days` (age), `duration_seconds` (length).
    * **Performance Metric**: `total_views` (raw view count).
    * **Structural Cues**: Raw data used to analyze title structure, such as `num_words`, `num_words_uppercase`, and `num_punctuation`.
    * **Emotional Cue**: `title_sentiment`, a pre-calculated score representing the title's emotional tone.

---
## Preparing the Data

To ensure a fair and accurate analysis, several data preparation and feature engineering steps were performed:

* **Normalized Performance (`views_per_day`)**: Raw view counts are misleading, as older videos have had more time to accumulate views. We created `views_per_day` (`total_views` / `active_since_days`) to create a standardized metric for a video's daily performance.
* **Log Transformations**: Viewership and duration data are often heavily skewed by extreme values (viral hits). We applied a log transformation to manage this skew, which helps make underlying patterns more visible in visualizations.
* **Ratio Features**: To measure stylistic choices, we created features like `uppercase_ratio`. This measures the *proportion* of a title that is capitalized, making the metric independent of title length.
* **Categorical Tiers**: We grouped videos into 'Bottom', 'Mid', and 'Top' performers using their `views_per_day` score. This allows for a direct comparison between the most and least successful videos.

---
## Visualizing and Understanding the Data

Our visual analysis began with a high-level overview and progressively drilled down to answer our key question.

![Correlation Heatmap](./img/correlation_heatmap.png)
![Pairplot](./img/pairplot.png)

An initial correlation heatmap and pairplot revealed a surprising insight: **no single title feature had a strong, simple relationship with video performance**. This finding prompted a deeper, more targeted comparison between our performance tiers.

![Title Sentiment Boxplot](./img/title_sentiment_boxplot.png)

When comparing sentiment across performance tiers, the distributions were nearly identical. This provided strong evidence that a title's emotional tone has little to no effect on viewership.

In contrast, the structural features told a different story:

![Uppercase Ratio Boxplot](./img/uppercase_ratio_boxplot.png)
![Exclamation Indicator Barplot](./img/exclamation_indicator_barplot.png)

**Key Findings:**
* A title's positive or negative **sentiment is not a factor** in its performance.
* A simple structural cue, the **presence of an exclamation mark, is clearly associated** with top-tier videos.
* The use of **ALL CAPS is more nuanced**. Success is not achieved by simply using more capitalization but by being stylistically unconventional (either very high or very low).

---
## Storytelling

We began by asking if the emotional tone of a title was the key to 5-Minute Crafts' success. The data quickly and consistently answered with a definitive **no**.

The real story lies in the structure of the titles. Our analysis shows that the channel’s effective clickbait strategy relies on stylistic, attention-grabbing elements rather than emotional manipulation.
* **Direct tactics work**: A simple action like adding an exclamation mark is a reliable indicator of a top-performing video.
* **Being unconventional works**: Top-performing videos don't follow a single rule for capitalization. Instead, they stand out by being different—either shouting with ALL CAPS or using a surprisingly minimalist approach.

The main takeaway is that the clickbait of 5-Minute Crafts is a game of visual distinction, not emotional resonance.

---
## Impact and Limitations

* **Potential Risks**: The finding that formulaic, low-effort structural tactics are effective could encourage creators to prioritize shallow optimization over creativity, potentially leading to more homogenous content across platforms.
* **Limitations**: This analysis is strictly limited to title metadata. The most powerful factors driving viewership, such as **thumbnails, video topics, and the YouTube recommendation algorithm**, are not included in this dataset and likely have a far greater impact.

---
## References

* **Dataset**: [Kaggle - "5-Minute Crafts: Video Clickbait Titles?"](https://www.kaggle.com/datasets/datasnaek/5-minute-crafts-video-clickbait-titles)
* **Tools**: Python with Pandas, NumPy, Matplotlib, and Seaborn. See `requirements.txt` for setup.
* **Definitions**: [Clickbait on Wikipedia](https://en.wikipedia.org/wiki/Clickbait)

---
## Code

The full analysis is documented in the accompanying Jupyter Notebook, available in this repository. Please see the accompanying detailed tree structure for navigation:

5-Minute-Crafts-Decoding-the-Clickbait-Strategy

├── `img/` - all visualizations generated during the analysis

│   ├── `correlation_heatmap.png` - shows the linear relationships between key numerical features

│   ├── `exclamation_indicator_barplot.png` - compares the proportion of videos using exclamation marks across performance tiers

│   ├── `pairplot.png` - displays pairwise relationships for a curated set of features to spot complex patterns

│   ├── `title_sentiment_boxplot.png` - compares the distribution of title sentiment scores across performance tiers

│   └── `uppercase_ratio_boxplot.png` - compares the distribution of title sentiment scores across performance tiers

├── `5-Minute Crafts.csv` - the raw dataset used for this analysis, containing metadata from the 5-Minute Crafts YouTube channel

├── `project-notebook.ipynb` - the main Jupyter Notebook that contains all Python code for data cleaning, feature engineering, exploratory data analysis, and visualization.

└── `README.md` - this documentation, explaining the project's goals, methodology, findings, and repository structure.