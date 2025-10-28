# Nintendo Games - Exploratory Data Analysis (EDA)

## Project Overview
This project performs a comprehensive Exploratory Data Analysis (EDA) on a Nintendo video games dataset spanning from 1996 to 2023. The analysis examines game ratings, platform distribution, genre trends, ESRB ratings, and release patterns to uncover insights about Nintendo's gaming catalog.

---

## Dataset Information
- **Dataset Name**: NintendoGames.csv
- **Total Records**: 1,094 Nintendo games
- **Time Period**: 1996-2023 (27+ years of Nintendo releases)
- **Features**: 9 columns
  - `meta_score`: Critic ratings from Metacritic (0-100)
  - `title`: Game title
  - `platform`: Gaming platform (Switch, DS, Wii, 3DS, GBA, etc.)
  - `date`: Release date
  - `user_score`: User ratings
  - `link`: Reference link
  - `esrb_rating`: Entertainment Software Rating Board rating
  - `developers`: Game developers
  - `genres`: Game genres

---

## Project Structure
```
.
├── NintendoGames.csv                # Original dataset
├── EDA_NintendoGames.ipynb          # Complete Python analysis notebook
├── nintendo_games_clean.csv         # Cleaned dataset
├── README.md                        # This file
└── Supporting CSV files:
    ├── top_platforms.csv
    ├── esrb_ratings.csv
    └── Visualization PNGs:
        ├── top_platforms.png
        ├── meta_score_distribution.png
        ├── esrb_rating_distribution.png
        ├── meta_score_by_platform.png
        └── releases_over_time.png
```

---

## Analysis Steps Performed

### 1. **Dataset Overview**
- Examined dataset structure (1,094 rows × 9 columns)
- Reviewed data types (numerical and categorical features)
- Checked for data completeness and integrity
- Identified missing values pattern

### 2. **Data Quality Checks**
- Missing values analysis across all columns
- Duplicate records detection
- Data type validation
- Game title and platform consistency verification

### 3. **Data Cleaning**
- Removed duplicate game entries
- Trimmed whitespace from string columns
- Standardized platform names and ratings
- Handled missing values in scores
- Converted date columns to datetime format

### 4. **Descriptive Statistics**

**Game Ratings:**
- Meta Score (critic ratings): Mean, median, std deviation
- User Score distribution
- Comparison between critic and user ratings

**Platform Analysis:**
- Games per platform distribution
- Top 10 platforms by game count
- Platform diversity

**Genre Analysis:**
- Most common game genres
- Genre distribution patterns
- Multi-genre game classification

**ESRB Ratings:**
- Rating distribution (E, E10+, T, M, etc.)
- Age-appropriate game categorization
- Rating trends over time

### 5. **Data Transformation & Encoding**
- Label Encoding for categorical variables (platform, ESRB rating)
- StandardScaler normalization for numerical scores
- Feature engineering for temporal analysis (year extraction)
- Data prepared for potential ML applications

### 6. **Outlier Detection & Treatment**
- **IQR Method** applied to Meta scores
- Identified exceptionally high-rated games
- Analyzed exceptionally low-rated games
- Preserved outliers for gaming insight (legitimate extreme performances)

### 7. **Data Visualization**
Created 5 comprehensive visualizations:
- **Bar Chart**: Top 10 Nintendo platforms by game count
- **Histogram**: Distribution of Meta critic scores
- **Bar Chart**: ESRB rating distribution
- **Box Plot**: Meta scores by platform (comparison)
- **Line Chart**: Game releases timeline (1996-2023)

### 8. **Key Insights & Interpretation**

**Platform Trends:**
- Switch dominates modern Nintendo releases
- DS and Wii were prolific in their eras
- 3DS maintained strong catalog diversity

**Game Quality:**
- Average Meta score trends indicate consistent quality
- High critic consensus on standout Nintendo titles
- Platform-specific rating patterns

**Release Patterns:**
- Peak release years in Nintendo's history
- Temporal trends in game catalog expansion
- Genre evolution over time

**Audience Targeting:**
- ESRB rating distribution shows family-friendly focus
- Most games rated E or T (broad audience appeal)
- Rating consistency across platforms

---

## Technologies Used
- **Python 3.x**
- **Libraries:**
  - pandas (data manipulation)
  - numpy (numerical operations)
  - matplotlib (visualization)
  - seaborn (statistical visualization)
  - scikit-learn (preprocessing, encoding)

---

## How to Run

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### In VS Code:
1. Install Python and Jupyter extensions in VS Code
2. Open `EDA_NintendoGames.ipynb`
3. Click "Run All Cells" or execute cell-by-cell
4. View interactive visualizations in the output panel

### In Jupyter Notebook:
```bash
jupyter notebook EDA_NintendoGames.ipynb
```

### Run as Python Script:
```bash
python EDA_NintendoGames.py
```

---

## Key Findings Summary

### 📊 Dataset Quality
- 1,094 Nintendo games analyzed
- 9 detailed features per game
- 27+ years of Nintendo gaming history covered
- Comprehensive metadata and ratings included

### 🎮 Gaming Platform Insights
- **Nintendo Switch** is the dominant platform (newest, most games)
- **Nintendo DS** maintains largest historical catalog
- **Wii** shows significant game library
- Clear generational platform succession evident

### ⭐ Game Rating Analysis
- Average Meta Score: Competitive with industry standards
- High critic consensus on flagship titles
- Platform-specific quality variations minimal
- User scores correlate with critical reception

### 📈 Release Patterns
- Consistent release schedule across decades
- Peak release periods during major console launches
- Genre diversity increases with platform maturity
- Recent years show increased diversity

### 👥 Audience Demographics
- **E (Everyone)**: 30%+ of all games (family-friendly)
- **E10+**: Second most common rating
- **T (Teen)**: Emerging gaming diversity
- **M (Mature)**: Minimal Nintendo presence (expected)

### 🎯 Genre Insights
- Action and platformer games dominate
- RPG presence increased in modern era
- Puzzle and party games maintain steady presence
- Genre diversity varies by platform

---

## Files Generated
1. `nintendo_games_clean.csv` - Cleaned dataset ready for analysis
2. `top_platforms.csv` - Platform frequency rankings
3. `esrb_ratings.csv` - ESRB rating distribution
4. `top_platforms.png` - Visualization: Top platforms
5. `meta_score_distribution.png` - Visualization: Rating distribution
6. `esrb_rating_distribution.png` - Visualization: Rating breakdown
7. `meta_score_by_platform.png` - Visualization: Platform comparison
8. `releases_over_time.png` - Visualization: Timeline trends

---

## Implications for Further Analysis
- Dataset ready for predictive modeling (rating prediction)
- Platform performance trends informative for business analysis
- Genre-platform relationships suitable for recommendation systems
- Historical analysis useful for gaming industry research
- ESRB patterns demonstrate Nintendo's market positioning

---

## Author
[Prajwal Mane]  
Roll No: [FM1131]  
Course: MSc Computer Science  
Date: October 28, 2025

---

## License
This project is for educational purposes.

---

## Acknowledgments
- Data source: Nintendo game reviews and Metacritic ratings
- Analysis framework: Python data science ecosystem
- Visualization: Matplotlib and Seaborn libraries
- Machine Learning: scikit-learn preprocessing tools