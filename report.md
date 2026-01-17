# Project Report: Netflix Content Discovery & Recommendation System
**Module E: AI Applications – Individual Open Project**
**Student**: Jayasudhan M
**GitHub**: [IIT_Ropar_Project_Module_E_Jayasudhan_M](https://github.com/Jayasudhandesigner/IIT_Ropar_Project_Module_E_Jayasudhan_M)

---

## 1. Problem Definition & Objective

### Problem Statement
With over 8,800 titles available on Netflix, users frequently experience "choice paralysis"—spending more time browsing than actually watching content. This cognitive overload leads to decreased user satisfaction and engagement.

### Objective
Build an intelligent **Content-Based Recommendation System** using Natural Language Processing (NLP) techniques that:
1. Analyzes content metadata (genres, cast, director, plot descriptions)
2. Computes similarity between titles using mathematical representations
3. Provides instant, relevant recommendations based on user input
4. Supports both exact title matching and keyword/genre-based discovery

### Real-World Relevance
Recommendation systems power major platforms like Netflix, YouTube, and Spotify. This project demonstrates how AI can enhance user experience by reducing decision fatigue and surfacing relevant content.

---

## 2. Data Understanding & Preparation

### Dataset Source
- **Dataset**: Netflix Movies and TV Shows (Kaggle)
- **Access Method**: `kagglehub.dataset_download("shivamb/netflix-shows")`
- **Size**: 8,807 records, 12 features

### Dataset Statistics
| Category | Count | Percentage |
|----------|-------|------------|
| Movies | 6,131 | 69.6% |
| TV Shows | 2,676 | 30.4% |
| Unique Genres | 42 | - |
| Countries | 100+ | - |
| Year Range | 1925-2021 | - |

### Exploratory Data Analysis (EDA)
The following visualizations were created to understand the dataset:

1. **Content Type Distribution**: Pie and bar charts showing Movies vs TV Shows split
2. **Genre Analysis**: Top 15 genres with International Movies, Dramas, and Comedies leading
3. **Release Year Trends**: Line charts showing content growth, peaking in 2018-2019
4. **Country Distribution**: US dominates with 2,800+ titles, followed by India and UK
5. **Rating Distribution**: TV-MA is the most common rating
6. **Top Directors/Cast**: Bar charts showing most prolific filmmakers
7. **Word Cloud**: Visual representation of common plot keywords across all content, movies, and TV shows separately

### Data Preprocessing
- Filled missing values in `director`, `cast`, `country`, `rating`, `description`, and `listed_in` with empty strings
- Removed duplicate entries based on title, type, and release year
- Final cleaned dataset: 8,807 unique records

---

## 3. Model / System Design

### AI Technique
**Content-Based Filtering** using:
- **TF-IDF (Term Frequency-Inverse Document Frequency)** for text vectorization
- **Cosine Similarity** for measuring content similarity

### Architecture Pipeline
```
[Raw Data] → [Data Cleaning] → [Feature Engineering] → [TF-IDF Vectorization] → [Similarity Matrix] → [Recommendations]
```

### Feature Engineering: "Metadata Soup"
A key innovation in this project is the creation of a combined text feature:

```python
def create_soup(x):
    # Genre repeated 3x for higher weight
    genre_weight = (x['listed_in'] + ' ') * 3
    return title + director + cast + genre_weight + description
```

**Rationale**: By repeating genres 3 times, we ensure that genre similarity is prioritized while still considering cast, director, and plot themes.

### Justification
- TF-IDF effectively identifies unique keywords while filtering common words
- Cosine similarity measures angular distance, making it magnitude-independent
- Pre-computed similarity matrix enables real-time recommendations

---

## 4. Core Implementation

### TF-IDF Vectorization
- **Matrix Dimensions**: 8,807 × 26,000+ (titles × unique terms)
- **Processing Time**: ~1 second

### Cosine Similarity Matrix
- **Matrix Dimensions**: 8,807 × 8,807
- **Memory**: Efficiently stored as dense matrix

### Hybrid Recommendation Function
The system supports two search modes:
1. **Exact Title Match**: Finds the title and returns top similar content
2. **Keyword/Genre Search**: Vectorizes user query and finds matching content

```python
def get_recommendations(query, top_n=10, return_scores=False):
    if query in titles:
        # Return similar content based on similarity matrix
    else:
        # Transform query to vector, compute similarity
```

---

## 5. Evaluation & Analysis

### Evaluation Metrics

| Metric | Description | Result |
|--------|-------------|--------|
| **Content Coverage** | % of catalog that can be recommended | ~100% |
| **Intra-List Similarity (ILS)** | How similar are recommendations to each other | 0.15 |
| **Diversity Score** | 1 - ILS (variety in recommendations) | 0.85 |
| **Genre Precision** | % of recommendations matching query genre | 80%+ |
| **Response Time** | Average time to generate recommendations | <20ms |

### Sample Outputs

**Query: "Stranger Things"**
| Title | Type | Similarity |
|-------|------|------------|
| Beyond Stranger Things | TV Show | 47.8% |
| Tales from the Darkside | TV Show | 24.1% |
| Dark | TV Show | 22.3% |

**Query: "romantic comedy"**
- Returns top 10 romantic comedies with similarity scores
- All results match the Romantic Comedy genre

### Performance Analysis

**Strengths:**
- Near-instant recommendations (<20ms)
- High genre precision (80%+)
- Handles both specific titles and abstract concepts
- Genre-weighted similarity improves relevance

**Limitations:**
- Content-based only (no personalization)
- Typo-sensitive (exact matching required)
- Static dataset (no real-time updates)
- No quality/rating integration

---

## 6. Ethical Considerations & Responsible AI

### Bias Awareness
1. **Geographic Bias**: US content dominates (32% of catalog), potentially overshadowing international content
2. **Genre Bias**: Popular genres have more representation, limiting niche recommendations
3. **Historical Bias**: Dataset reflects Netflix's past acquisition decisions

### Responsible Use Guidelines
- System should be used as a discovery assistant, not a definitive filter
- Users should be aware recommendations are based on metadata, not subjective quality
- Diverse content consumption should be encouraged beyond algorithmic suggestions

### Privacy Considerations
- No user data is collected or stored
- All processing is done locally on metadata

---

## 7. Conclusion & Future Scope

### Summary of Achievements
✅ Built a fully functional content-based recommendation system
✅ Achieved ~100% catalog coverage with real-time performance
✅ Implemented genre-weighted similarity for improved precision
✅ Created comprehensive EDA visualizations including Word Clouds
✅ Developed quantitative evaluation framework with 5 metrics

### Key Learnings
1. TF-IDF is highly effective for text-based similarity
2. Feature weighting significantly impacts recommendation quality
3. Content-based filtering solves the cold-start problem
4. Visualization (Word Clouds) reveals hidden patterns in text data

### Future Improvements
1. **Hybrid Filtering**: Integrate collaborative filtering with user ratings
2. **Semantic Understanding**: Use BERT/Word2Vec for plot embeddings
3. **Fuzzy Matching**: Implement Levenshtein distance for typo tolerance
4. **Web Deployment**: Build Streamlit/Flask app for interactive use
5. **Real-time Updates**: Connect to Netflix API for live data
6. **User Feedback Loop**: Learn from user selections to improve recommendations

---

**Repository**: https://github.com/Jayasudhandesigner/IIT_Ropar_Project_Module_E_Jayasudhan_M

**Note:** For submission, please copy this content into a **Google Doc** as per the requirements.
