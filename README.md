# How to Become Reddit Famous: Reddit Engagement Analysis

**Second-place team project | Statistics Datathon**  
**Team:** Ctrl+Alt+Defeat  
**Contributors:** Abigail Rodriguez, Angela Luo, and Briana Waters

## Project overview

This project explores patterns associated with Reddit post engagement and translates the analysis into practical recommendations for a hypothetical user seeking to increase the reach of their posts.

The team examined engagement across subreddits, posting times, post formats, and the language and sentiment of post titles and body text. The analysis combined exploratory data analysis, feature engineering, statistical comparisons, and visualizations.

The project received **second place** in the Statistics Datathon.

## Research questions

- How does engagement differ across subreddits?
- How does engagement vary by hour and day of the week?
- Are some post formats associated with more upvotes or comments?
- How are title and body-text sentiment related to engagement?
- What words and topics appear frequently among highly engaged posts?
- Which characteristics might help explain variation in post engagement?

## Methods and tools

The submitted analysis notebook uses Python and includes:

- **Data preparation:** duplicate removal, missing-value handling in selected analyses, and creation of derived engagement measures.
- **Feature engineering:** estimated upvotes/downvotes and total interaction measures; extraction of posting hour and weekday from timestamps.
- **Exploratory analysis:** group summaries, distributions, correlations, and comparisons across subreddits and post formats.
- **Outlier analysis:** interquartile-range (IQR)-based filtering and comparisons of results with and without extreme engagement values.
- **Text analysis:** VADER and TextBlob sentiment scoring, word-frequency analysis, word clouds, and Latent Dirichlet Allocation (LDA) topic exploration.
- **Statistical analysis:** one-way ANOVA and an independent-samples t-test in selected comparisons.
- **Predictive modeling exploration:** Random Forest regression with a train/test split and mean absolute error evaluation.
- **Visualization:** Matplotlib, Seaborn, and Plotly.

### Libraries

`pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `scipy`, `plotly`, `vaderSentiment`, `textblob`, `wordcloud`, and `transformers`.

## Selected findings presented by the team

The final presentation highlighted several patterns in the analyzed dataset:

- Average engagement differed substantially across subreddits.
- The presentation identified periods of comparatively high activity around **12–3 p.m.** and **9 a.m.–1 p.m.** in the respective audience time zones discussed.
- The weekday analysis suggested higher engagement near the beginning and end of the week; Saturday data was missing from the analysis.
- Neutral title sentiment and neutral-to-positive body-text sentiment were presented as associated with stronger interaction patterns.
- Hosted video was the most common post type in the dataset (68.9%), while average upvotes and average comments varied by post type. The presentation emphasized that the most common format was not necessarily the strongest on every engagement measure.

These are descriptive patterns from the analyzed data, not universal rules about Reddit or evidence that changing one feature will cause a post to become popular.

## Repository contents

```text
reddit-virality-datathon/
├── README.md
├── .gitignore
├── requirements.txt
├── notebooks/
│   └── reddit_engagement_analysis.ipynb
└── presentation/
    └── final_presentation.pptx
```

## How to explore the project

1. Open `notebooks/reddit_engagement_analysis.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab.
2. Install the packages listed in `requirements.txt`.
3. Update the data-loading cell to point to a local copy of the dataset that you are authorized to use.
4. Run the notebook from top to bottom, checking intermediate outputs and adapting any environment-specific paths.

**Important:** The submitted notebook currently loads data from a Google Drive file ID and contains Google Colab-specific mounting code. The underlying dataset is not included in this repository. As a result, the notebook will not run end-to-end until an authorized dataset file is supplied and the data-loading cell is updated. Some exploratory cells also rely on variables created earlier in the notebook.

## Limitations and interpretation

- The dataset's collection period, sampling procedure, and source documentation should be added here if available.
- Saturday observations were missing from the weekday analysis.
- Engagement is highly skewed; outliers can materially affect averages and visual comparisons.
- The notebook explores associations and predictive relationships, not causal effects.
- Some engagement variables are derived from Reddit score and upvote-ratio fields. Those estimates depend on the assumptions in the notebook and should not be treated as directly observed vote counts.
- Results may not generalize to other time periods, communities, or Reddit users.

## Acknowledgments

This project was created by **Ctrl+Alt+Defeat** for a Statistics Datathon. The final presentation was titled *How to Become Reddit Famous*.

