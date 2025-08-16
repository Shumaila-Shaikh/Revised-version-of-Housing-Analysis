# Revised-version-of-Housing-Analysis
🏡 StoryTelling_HousingAnalysis
Storytelling Assignment: Exploring Housing Prices Dataset with Pandas

This project presents insights from a housing prices dataset through data storytelling. Using Pandas, Matplotlib, and Seaborn, we uncover patterns in property prices, area sizes, and bedroom counts to better understand the dynamics of the housing market.

📁 Project Structure

Housing.csv → Dataset containing property listings

Shumaila_HousingAnalysis.ipynb → Google Colab notebook with cleaning, exploration, and storytelling

README.md → Project overview and narrative summary

Colab Link → Housing_Analysis

🎯 Objective

The aim of this project is to:

Use Pandas for data manipulation and exploration

Apply statistics to summarize market patterns

Create visualizations for better insights

Build a story-driven analysis of housing market trends

⚙️ Setup Instructions

Clone the repository:

git clone https://github.com/your-username/storytelling-housing-prices.git
cd storytelling-housing-prices


Install dependencies:

pip install pandas numpy matplotlib seaborn


Run the notebook:

jupyter notebook Shumaila_HousingAnalysis.ipynb

📊 Data Overview

The dataset contains 545 property listings with the following features:

price → Property price in USD

area → Size in square feet

bedrooms → Number of bedrooms

Other features → bathrooms, stories, parking, and amenities

🔍 Statistical Summary

Price

Mean: $4.77M

Median: $4.34M

Range: $1.75M – $13.3M

Std. Dev: $1.87M

Skewness: 1.21 → right-skewed

Kurtosis: 1.96 → presence of outliers

Area

Mean: 5,150 sq. ft

Median: 4,600 sq. ft

Range: 1,650 – 16,200 sq. ft

Std. Dev: 2,170 sq. ft

Skewness: 1.32

Kurtosis: 2.75

📈 Visualizations

Box Plots → Outliers and spread of price/area

Histograms → Frequency distribution & skewness

Scatter Plot → Price vs Area (colored by bedrooms)

Bar Chart → Avg. price per bedroom category

Correlation Heatmap → Using pd.get_dummies() for categorical encoding

Pair Plots → Exploring relationships among features

All plots built using Seaborn & Matplotlib for clarity.

🧠 Key Insights

Price Variation → Market is skewed; luxury listings raise the mean.

Outliers → Both affordable and premium properties exist.

Area Patterns → Most homes are moderately sized; some very large.

Furnishing Impact → Fully furnished homes show higher prices.

Feature Relationships → Pair plots and heatmaps reveal strong correlations.

📌 Future Work

Add location-based analysis (e.g., neighborhood trends)

Explore amenities vs pricing

Build an interactive dashboard using Streamlit

🙏 Acknowledgments

Special thanks to:

Dataset provider (Kaggle)

Open-source community for Python libraries

Miss Aqsa Moiz for guidance and knowledge

S.M.I.T for providing a learning platform

✍️ Prepared by: Shumaila Shaikh
