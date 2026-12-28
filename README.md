# Spotify Popularity Analysis

**Team 3 Capstone Project**
**Team members:** Tehreem Ahmad, Rabbia Khan

## Goal
To work out whether a song's measurable audio features actually predict its popularity and how do genres differ. 

## Dataset
[Spotify Tracks Dataset] (https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset)  ~114,000 tracks across 114 genres

## What's in This Repository
| File | What it is |
|---|---|
| `spotify_popularity_analysis_datacamp.ipynb` | Full analysis notebook containing data cleaning, feature exploration, genre comparisons, popularity correlation analysis, and classifier. Designed to run from start-to-finish. | 
| `summary_spotify_popularity_analysis.pdf` | 3-page written summary of findings and conclusions. |
| `dataset.csv` | The raw dataset. |
| `cleaned_unique_tracks.csv` | One row per song; used for popularity analysis and classifier. |
| `cleaned_with_genre_dupes.csv` | One row per genre; used for genre comparisons.| 

## Summary of Findings

- **Data-Cleaning:** The raw 114,000 rows contained only 89583 unique tracks (24,417 genre-tagged repeats), plus 450 fully duplicated rows, 1 missing-text/zero-duration row, and 157 tempo == 0 rows. After cleaning: 113,392 rows kept for (cleaned_with_genre_dupes) file (for genre comparisons) and 89,583 unique tracks for (cleaned_unique_tracks) file for popularity and classifier work.

- **Genres:** Energy and acousticness move as mirror images across genres (metal at one extreme, classical/ambient at the other), and valence follows its own pattern

- **Audio features are weak predictors of popularity:** The strongest single correlation is only -0.13 (instrumentalness), and a linear regression using all 14 features together explains only about 3% of the variation in popularity (R² ≈ 0.03); the other 97% is unexplained.

- **Classifier:** A Random Forest classifier reaches 66% accuracy predicting high vs. low popularity (compared with 50% from random guessing) it was biased towards predicting the popular tracks and it leaned on the same weak signals from correlation, confirming that popularity is driven mainly by factors outside this dataset (artist fame, promotion, playlist placement, timing), and not by how a song sounds.

## Requirements
- Python 3.9+
- Jupyter Notebook, JupyterLab, or Google Colab
  
## How to Run It

1. Install the required packages:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn

2. The dataset is included in the repo as dataset.csv; alternatively, download it from the Kaggle link above and place it in the same folder as the notebook.
3. Open spotify_popularity_analysis_datacamp.ipynb in Jupyter Notebook, JupyterLab, or Google Colab.
4. Run all cells top to bottom (Kernel → Restart & Run All).

## License
Educational / course capstone project not for commercial use.
