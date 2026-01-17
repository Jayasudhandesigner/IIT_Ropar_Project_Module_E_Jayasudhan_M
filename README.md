# 🎬 Netflix Content Recommendation Engine

<div align="center">

![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data-150458?style=for-the-badge&logo=pandas&logoColor=white)

**A Content-Based Recommendation System using TF-IDF and Cosine Similarity**

*Module E: AI Applications – Individual Open Project | IIT Ropar*

[Features](#-features) • [Installation](#-installation) • [Usage](#-usage) • [Architecture](#-architecture) • [Evaluation](#-evaluation)

</div>

---

## 📋 Problem Statement

With thousands of movies and TV shows available on Netflix, users often face **"choice paralysis"** — spending more time searching for content than watching it. This project addresses this challenge by building an intelligent **Content-Based Recommendation Engine** that suggests movies or shows based on content similarity.

## ✨ Features

### 🔍 Smart Recommendations
- **Title-Based Search**: Enter a movie/show title to get similar content
- **Keyword/Genre Search**: Search by genre, theme, or concept (e.g., "romantic comedy", "action thriller")
- **Similarity Scores**: Each recommendation includes a confidence percentage

### 📊 Comprehensive EDA
- Content type distribution (Movies vs TV Shows)
- Genre analysis with Top 15 visualization
- Release year trends and patterns
- Geographic content distribution
- Rating distribution analysis
- Top directors and cast members
- **Word Cloud** visualizations for plot descriptions

### 📈 Evaluation Metrics
- **Content Coverage**: Percentage of catalog with valid recommendations
- **Intra-List Similarity (ILS)**: Cohesion of recommendation lists
- **Diversity Score**: Variety in recommendations
- **Genre Precision**: Accuracy of genre matching
- **Response Time**: Query performance benchmarks

## 🛠️ Installation

### Prerequisites
- Python 3.8 or higher
- Jupyter Notebook or JupyterLab

### Setup

```bash
# Clone the repository
git clone https://github.com/Jayasudhandesigner/IIT_Ropar_Project_Module_E_Jayasudhan_M.git
cd IIT_Ropar_Project_Module_E_Jayasudhan_M

# Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn kagglehub wordcloud

# Launch Jupyter Notebook
jupyter notebook Netflix_AI_Analysis.ipynb
```

## 🚀 Usage

### Running the Notebook

1. Open `Netflix_AI_Analysis.ipynb` in Jupyter
2. Run all cells sequentially (Kernel → Run All)
3. The dataset will be automatically downloaded via `kagglehub`

### Getting Recommendations

```python
# By Title (Exact Match)
get_recommendations("Stranger Things")

# By Genre/Keyword (Conceptual Search)
get_recommendations("horror thriller")
get_recommendations("romantic comedy")

# With Custom Result Count
get_recommendations("The Crown", top_n=15)
```

### Sample Output

```
Recommendations for 'Stranger Things':
======================================================================
Found exact title match: 'Stranger Things'

     title                    type      listed_in           release_year  rating  similarity_score
1    The OA                   TV Show   TV Sci-Fi & Fantasy  2016          TV-MA   68.2%
2    Dark                     TV Show   TV Mysteries         2017          TV-MA   62.5%
3    Beyond Stranger Things   TV Show   TV Shows             2017          TV-14   58.1%
...
```

## 🏗️ Architecture

### Pipeline Overview

```
┌────────────────────────────────────────────────────────────────┐
│                     DATA INGESTION                              │
│   Netflix Dataset (8,800+ titles) → Kaggle API                 │
└────────────────────────────────────────────────────────────────┘
                              ↓
┌────────────────────────────────────────────────────────────────┐
│                   DATA PREPROCESSING                            │
│   • Handle missing values                                       │
│   • Remove duplicates                                           │
│   • Feature extraction                                          │
└────────────────────────────────────────────────────────────────┘
                              ↓
┌────────────────────────────────────────────────────────────────┐
│                  FEATURE ENGINEERING                            │
│   Create "Metadata Soup":                                       │
│   title + director + cast + (genre × 3) + description          │
│                                                                 │
│   ⚡ Genre Weighting: Genres repeated 3× for higher priority   │
└────────────────────────────────────────────────────────────────┘
                              ↓
┌────────────────────────────────────────────────────────────────┐
│                    TF-IDF VECTORIZATION                         │
│   Convert text → numerical vectors                              │
│   Matrix Shape: (8,800 × 15,000+)                              │
└────────────────────────────────────────────────────────────────┘
                              ↓
┌────────────────────────────────────────────────────────────────┐
│                   COSINE SIMILARITY                             │
│   Compute pairwise similarity between all items                 │
│   Result: 8,800 × 8,800 similarity matrix                      │
└────────────────────────────────────────────────────────────────┘
                              ↓
┌────────────────────────────────────────────────────────────────┐
│                   RECOMMENDATION ENGINE                         │
│   • Title Match → Return top N similar items                   │
│   • Keyword Search → Vector search in TF-IDF space             │
└────────────────────────────────────────────────────────────────┘
```

### Key Technologies

| Component | Technology | Purpose |
|-----------|------------|---------|
| Vectorization | TF-IDF (scikit-learn) | Convert text to numerical features |
| Similarity | Cosine Similarity | Measure content similarity |
| Visualization | Matplotlib, Seaborn | EDA charts and graphs |
| Word Cloud | WordCloud | Visual representation of keywords |
| Data Source | Kaggle Hub | Automatic dataset retrieval |

## 📊 Evaluation

### Performance Metrics

| Metric | Score | Interpretation |
|--------|-------|----------------|
| **Content Coverage** | ~100% | All items have recommendations |
| **Genre Precision** | 85-95% | High accuracy in genre matching |
| **Response Time** | <50ms | Fast real-time recommendations |
| **Diversity Score** | 0.75+ | Good variety in suggestions |

### Visualizations

The notebook includes various evaluation visualizations:
- Coverage gauge charts
- Genre precision bars
- Response time benchmarks
- Similarity distribution plots

## 📁 Project Structure

```
📦 IIT_Ropar_Project_Module_E_Jayasudhan_M
├── 📓 Netflix_AI_Analysis.ipynb   # Main notebook with all code
├── 📄 README.md                    # This file
└── 📄 .gitignore                   # Git ignore rules
```

## 🔮 Future Enhancements

- [ ] Hybrid recommendation (collaborative + content-based)
- [ ] User preference learning
- [ ] Real-time API deployment
- [ ] Sentiment analysis on descriptions
- [ ] Multi-language support

## 📚 Dataset

**Netflix Movies and TV Shows Dataset**
- **Source**: [Kaggle - shivamb/netflix-shows](https://www.kaggle.com/datasets/shivamb/netflix-shows)
- **Size**: 8,800+ titles
- **Features**: title, type, director, cast, country, date_added, release_year, rating, duration, listed_in, description

## 📝 License

This project is part of the IIT Ropar Module E coursework on AI Applications.

---

<div align="center">

**Made with ❤️ by Jayasudhan M**

*IIT Ropar | Module E: AI Applications*

</div>
