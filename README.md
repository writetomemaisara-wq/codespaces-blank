# Spotify Song Clustering

This project uses K-means to group Spotify tracks by audio characteristics and ranks similar tracks within each group. The [HTML report](spotify_clustering.html) includes the preprocessing audit, exploratory plots, Pearson correlation heatmap, model evaluation, and cluster breakdowns by playlist genre, subgenre, and name. The [executed notebook](spotify_clustering.ipynb) contains the code and outputs.

## Data and method

The analysis uses the January 2020 [TidyTuesday Spotify Songs dataset](https://github.com/rfordatascience/tidytuesday/tree/master/data/2020/2020-01-21). The [Kaggle notebook](https://www.kaggle.com/code/sivarazadi/k-means-spotify-song-clustering) was the project reference. Its cells were unavailable, so the analysis uses the TidyTuesday CSV.

The source contains 32,833 rows. Preprocessing retains 28,356 unique Spotify track IDs for modeling and preserves playlist memberships for comparison. The model median-imputes missing values and standardizes ten numeric audio features. Playlist labels and popularity are used for interpretation. The notebook selects K using validation silhouette and reports silhouette on a separate test split before refitting the final model on the full catalog.

## Results

- **K = 2** had the highest validation silhouette among K values from 2 through 12. The validation silhouette was **0.180** and the held-out test silhouette was **0.175**, indicating substantial overlap.
- The more acoustic cluster contained **8,389 tracks**. The louder, higher-energy cluster contained **19,967 tracks** and covered **88.8%** of tracks in EDM playlists.
- Energy correlated positively with loudness (**r = 0.68**) and negatively with acousticness (**r = −0.55**).
- For **“Memories” by Maroon 5**, the nearest recommendation was **“New York” by Jake Isaac**. The ranking measures audio similarity. Listener relevance remains unmeasured.

## Run locally

Use Python 3.14, the version used to execute the notebook. Run these commands from the project directory.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace spotify_clustering.ipynb --ExecutePreprocessor.timeout=180
jupyter nbconvert --to html spotify_clustering.ipynb
```

The notebook downloads the CSV on execution. To run offline, save the [source CSV](https://raw.githubusercontent.com/rfordatascience/tidytuesday/master/data/2020/2020-01-21/spotify_songs.csv) as `spotify_songs.csv` beside the notebook before running it. Execution regenerates the files in `results/`.

## Reuse the outputs

| File | Contents |
| --- | --- |
| [Saved pipeline](results/spotify_kmeans.joblib) | Fitted median imputer, scaler, and K-means model |
| [Clustered track catalog](results/clustered_tracks.csv) | Track IDs, titles, artists, audio features, and cluster labels |
| [Example recommendations](results/example_recommendations.csv) | Ranked matches, audio distances, and Spotify track links |
| [Correlation matrix](results/correlation.csv) | Pearson correlations for numeric dataset fields |
| [Model selection](results/model_selection.csv) and [cluster profiles](results/cluster_profiles.csv) | Candidate scores, cluster sizes, and mean audio features |
| Cluster breakdowns by [genre](results/playlist_genre_cluster_shares.csv), [subgenre](results/playlist_subgenre_cluster_shares.csv), and [playlist name](results/playlist_name_cluster_shares.csv) | Complete share tables. Corresponding count tables are also in `results/`. |

To try a different seed track, run the notebook and call `recommend(track_id, limit=5)` with a Spotify track ID from the catalog. The function ranks tracks in the seed's cluster by Euclidean distance across standardized audio features and filters entries with the same title and artist as the seed.
