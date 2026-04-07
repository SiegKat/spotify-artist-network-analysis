# Dataset

This project uses the **Spotify Artist Network** dataset. The data files are not included in this repository due to their size.

## Required Files

Place the following CSV files in this `data/` directory:

| File | Description |
|---|---|
| `nodes.csv` | Artist metadata  - columns: `spotify_id`, `name`, `followers`, `popularity`, `genres`, `chart_hits` |
| `edges.csv` | Undirected edges between related artists  - columns: `id_0`, `id_1` |

## Where to Get the Data

The Spotify artist network dataset is available on Kaggle:

**[Spotify Artist Network Dataset](https://www.kaggle.com/datasets/jfreyberg/spotify-chart-history)**

Alternatively, search Kaggle for "Spotify artist network"  - look for datasets containing `nodes.csv` and `edges.csv` with the column schema described above (~156,000 artist nodes).

## After Downloading

1. Extract the CSV files
2. Place `nodes.csv` and `edges.csv` in this `data/` directory
3. Run the notebook from the project root
