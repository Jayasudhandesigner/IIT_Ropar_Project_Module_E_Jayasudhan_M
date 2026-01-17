# Video Demo Script: Netflix AI Recommendation System
**Target Duration:** 5–8 Minutes
**Student**: Jayasudhan M
**Project**: IIT Ropar Module E - AI Applications

---

## Part 1: Introduction (0:00 - 1:00)

**Visual:** Show your camera/face and the Title Slide from your PPT.

**Script:**
"Hello everyone! My name is Jayasudhan M, and today I'm presenting my AI Applications project for IIT Ropar's Online Degree Program.

I've built a Netflix Content Discovery and Recommendation System. With over 8,800 movies and TV shows available, users often experience 'choice paralysis' - spending more time browsing than watching. My AI engine solves this by understanding the DNA of content and suggesting similar titles instantly."

---

## Part 2: Dataset & EDA (1:00 - 2:30)

**Visual:** Switch to the notebook and scroll to the **Data Understanding** section. Show the EDA visualizations.

**Script:**
"Let me walk you through my dataset. I'm using the Kaggle Netflix dataset, which I fetch directly using kagglehub. It contains 8,807 titles - about 70% movies and 30% TV shows.

[Show Content Distribution Pie Chart]
Here's the content split - 6,131 movies and 2,676 TV shows.

[Show Genre Distribution]
The top genres are International Movies, Dramas, and Comedies. There are 42 unique genres in total.

[Show Word Cloud]
I also created Word Clouds to visualize common plot themes. Words like 'family', 'love', 'friends', and 'mysterious' appear frequently across Netflix content. This gives us insight into the storytelling patterns."

---

## Part 3: System Design & Feature Engineering (2:30 - 4:00)

**Visual:** Scroll to **Section 3 (Model Design)** and **Section 4 (Core Implementation)**.

**Script:**
"The heart of my system is Content-Based Filtering using NLP.

Here's my approach:
1. First, I clean the data - handling missing values in director, cast, and description fields
2. Then I create what I call a 'Metadata Soup' - combining title, director, cast, genres, and description into one text block

[Highlight the create_soup function]
Notice something important here - I repeat the genre field THREE times. This is feature weighting - it ensures that genre similarity is prioritized while still considering other factors.

3. Next, I apply TF-IDF Vectorization. This converts my text soup into a mathematical representation - a matrix of 8,807 titles by 26,000+ unique terms.

4. Finally, I compute Cosine Similarity between all titles. This creates an 8,807 × 8,807 matrix where each cell represents how similar two titles are."

---

## Part 4: Live Demo (4:00 - 6:00)

**Visual:** Run the recommendation cells in the notebook. Show multiple queries.

**Script:**
"Let's see the AI in action!

[Type 'Stranger Things']
I'll search for 'Stranger Things'. The system finds an exact match and returns the top 10 most similar titles. You can see shows like 'Beyond Stranger Things', 'Dark', and 'Tales from the Darkside' - all sharing supernatural and mystery themes.

[Point to similarity scores]
Notice the similarity scores - they show exactly how close each recommendation is to our query.

[Type 'romantic comedy']
Now let's try a keyword search. If I type 'romantic comedy', the system doesn't find an exact title match, so it searches for content related to that concept. It returns actual romantic comedies from the catalog.

[Type 'The Conjuring']
One more - 'The Conjuring'. The AI recommends horror titles like 'Annabelle' and 'Insidious' - movies with similar themes and even the same creators.

[Show response time metrics]
The average response time is under 20 milliseconds - that's near-instant!"

---

## Part 5: Evaluation Metrics & Analysis (6:00 - 7:00)

**Visual:** Scroll to the **Evaluation Metrics** section. Show the charts and statistics.

**Script:**
"Let me show you how I evaluated my system with quantitative metrics.

[Show evaluation summary visualization]
1. Content Coverage: Nearly 100% of the catalog can be recommended
2. Genre Precision: 80% or higher - meaning most recommendations match the query's genre
3. Response Time: Under 20 milliseconds on average
4. Diversity Score: 0.85 - showing good variety in recommendations

[Show Intra-List Similarity]
I also calculated Intra-List Similarity to measure how cohesive the recommendations are. A balanced score means we're not just showing identical content, but related yet diverse options.

[Show Similarity Distribution charts]
These histograms show how similarity scores are distributed across recommendations."

---

## Part 6: Ethics & Limitations (7:00 - 7:30)

**Visual:** Scroll to the **Ethical Considerations** section.

**Script:**
"For Responsible AI, I've identified some important considerations:

First, Geographic Bias - US content makes up 32% of the catalog, which could overshadow international content.

Second, this is content-based only - there's no personalization based on user behavior. This actually solves the cold-start problem but limits how tailored recommendations can be.

Third, the system is typo-sensitive and uses static data."

---

## Part 7: Conclusion & Future Scope (7:30 - 8:00)

**Visual:** Show the **Conclusion** slide or the last section of the notebook.

**Script:**
"In conclusion, I successfully built a content-based recommendation system that:
- Covers 100% of Netflix's catalog
- Achieves 80%+ genre precision
- Responds in under 20 milliseconds

For future improvements, I plan to:
1. Add BERT embeddings for semantic understanding
2. Integrate collaborative filtering for personalization
3. Build a Streamlit web app for interactive use

The complete code is available on GitHub. Thank you for watching!"

[Show GitHub URL]

---

## Recording Tips

1. **Before Recording:**
   - Restart kernel and run all cells to ensure no errors
   - Clear any personal data from screen
   - Have all visualizations ready (Word Clouds, charts, etc.)

2. **During Recording:**
   - Use Zoom/OBS to record screen + webcam
   - Speak clearly and at a moderate pace
   - Pause briefly on important visuals

3. **After Recording:**
   - Upload MP4 to Google Drive
   - Set sharing to "Anyone with the link"
   - Verify video plays correctly before submission

---

**GitHub Repository**: https://github.com/Jayasudhandesigner/IIT_Ropar_Project_Module_E_Jayasudhan_M
