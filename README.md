# 🎬 Bollywood Movie Analysis | Python & Exploratory Data Analysis

## 📌 About the Project

Movies are not just about entertainment; there is a lot of data behind their success and failure.

In this project, I explored Bollywood movie data from 2013 to 2015 to understand how different factors influence movie performance. I worked with information such as movie genres, release dates, budgets, box-office collections, and YouTube audience engagement.

My main goal was to explore the dataset, identify interesting patterns, and find meaningful insights using Python.

## 🎯 What I Wanted to Explore

Through this project, I wanted to find answers to questions like:

- Which year had the highest number of Bollywood movie releases?
- Which movie genres were released more frequently?
- Does releasing a movie during a festive season or long weekend improve its ROI?
- Which movies performed poorly based on their return on investment?
- Is there any relationship between YouTube likes and box-office collections?
- Which movie genres received more YouTube views?
- How did movie budgets and collections vary across different genres?

## 📂 About the Dataset

The dataset contains information about 149 Bollywood movies released between 2013 and 2015, with 10 different attributes.

Some of the important columns include:

| Column | Description |
|---|---|
| SlNo | Movie identification number |
| Release Date | Date of movie release |
| MovieName | Name of the movie |
| ReleaseTime | Movie release period |
| Genre | Category of the movie |
| Budget | Movie production budget |
| BoxOfficeCollection | Total box-office collection |
| YoutubeViews | Number of trailer views |
| YoutubeLikes | Number of trailer likes |
| YoutubeDislikes | Number of trailer dislikes |

### Release Time Categories

- LW – Long Weekend
- FS – Festive Season
- HS – Holiday Season
- N – Normal Release

## 🛠️ Tools & Technologies

I used the following Python libraries to complete this analysis:

- **Python:** Main programming language.
- **Pandas:** For reading, cleaning, filtering, and analyzing data.
- **NumPy:** For numerical operations.
- **Matplotlib:** For creating graphs and charts.
- **Seaborn:** For statistical visualizations and understanding data patterns.

## 🔄 What I Did in This Project

I followed a step-by-step approach to understand and analyze the dataset.

1. Imported the required Python libraries.
2. Loaded the Bollywood movie dataset using Pandas.
3. Explored the dataset to understand its structure and columns.
4. Cleaned the Genre column by removing unnecessary spaces.
5. Converted the Release Date column into datetime format.
6. Extracted the release year from the date column.
7. Created a new ROI column to analyze movie profitability.
8. Performed Exploratory Data Analysis using Pandas.
9. Compared different variables using statistical methods.
10. Created visualizations to understand patterns and trends.
11. Summarized the findings from the analysis.

## 📊 Analysis & Questions Explored

I worked on 15 different questions to explore the dataset.

**1. Number of movie records**

Checked the total number of records available in the dataset.

**Finding:** There were 149 movies in total.

**2. Movies released during different release periods**

Compared the number of movies released during Normal, Holiday Season, Festive Season, and Long Weekend periods.

**Finding:** Most movies were released during normal periods, with 99 releases.

**3. Most common genres during the Festive Season**

Compared movie genres released during the festive season.

**Finding:** Thriller and Drama had the highest number of releases, with 4 movies each.

**4. Genre-wise movie releases across different periods**

Used cross-tabulation to understand how different genres were distributed across release periods.

**Finding:** Drama had the highest number of normal-period releases, with 24 movies.

**5. Year with the highest number of movie releases**

Analyzed movie releases between 2013 and 2015.

**Finding:** 2014 had the highest number of releases, with 70 movies.

**6. Months with the most high-budget movies**

Focused on movies with a budget of 30 crore or more.

**Finding:** February had the highest number of high-budget movie releases, with 8 movies.

**7. Top 10 movies with the lowest ROI**

Calculated Return on Investment using movie budgets and box-office collections.

**ROI Formula:**

ROI = (Box Office Collection - Budget) / Budget

The 10 movies with the lowest ROI were:

1. Gangoobai
2. Bandook
3. Sona Spa
4. Rajdhani Express
5. Kya Dilli Kya Lahore
6. Satya 2
7. Purani Jeans
8. Samrat and Co.
9. Heartless
10. Kaanchi

**8. ROI comparison across release periods**

Compared the average ROI of movies released during different periods.

**Finding:** Long Weekend releases had the highest average ROI, followed by Festive Season releases.

| Release Period | Average ROI |
|---|---:|
| Long Weekend | 1.127 |
| Festive Season | 0.974 |
| Holiday Season | 0.851 |
| Normal | 0.658 |

**9. Relationship between YouTube Likes and Box Office Collection**

Used correlation analysis to understand whether YouTube likes were related to movie collections.

**Finding:** Observed a moderate positive correlation of approximately 0.68.

**10. Genre-wise YouTube Views**

Compared YouTube trailer views across different movie genres using boxplots.

**Finding:** Action movies showed the highest YouTube views in the project's analysis.

**11. Correlation between numerical variables**

Compared Budget, BoxOfficeCollection, YoutubeViews, YoutubeLikes, and YoutubeDislikes using a correlation heatmap.

**Finding:** YouTube views, likes, and dislikes showed strong relationships with each other.

**12. Genre-wise Box Office Collection from 2013 to 2015**

Compared box-office collections across different genres and years using a barplot.

**13. Number of movie releases every year**

Analyzed yearly movie releases and represented them using a countplot.

| Year | Number of Movies |
|---|---:|
| 2013 | 67 |
| 2014 | 70 |
| 2015 | 12 |

**Finding:** 2014 had the highest number of movie releases.

**14. Distribution of movie budgets across genres**

Used KDE plots to understand how movie budgets were distributed across different genres.

**Finding:** Almost all genres showed right-skewed budget distributions.

**15. Year-wise YouTube Likes and Dislikes**

Compared the total YouTube likes and dislikes for movies released in each year.

| Year | YouTube Likes | YouTube Dislikes |
|---|---:|---:|
| 2013 | 324,180 | 58,156 |
| 2014 | 710,142 | 104,682 |
| 2015 | 139,431 | 17,127 |

**Finding:** 2014 had the highest total YouTube likes and dislikes.

## 📈 Key Takeaways

After completing the analysis, here are some of the interesting things I discovered:

- 2014 was the most active year in terms of movie releases.
- Normal release periods accounted for the majority of movie releases.
- Thriller and Drama were the leading genres during the Festive Season.
- February saw the highest number of high-budget movie releases.
- Movies released during Long Weekends showed the highest average ROI in this dataset.
- YouTube likes had a positive relationship with box-office collections.
- Action movies showed the highest YouTube views in the analysis.
- YouTube views, likes, and dislikes showed strong relationships with each other.

These findings helped me understand how data analysis can be used to explore trends and relationships in the entertainment industry.

## 📊 Visualization Techniques Used

To make the analysis easier to understand, I used:

- Countplots
- Barplots
- Boxplots
- Correlation Heatmaps
- KDE Plots
- Bar Charts

## 📚 What I Learned

Working on this project helped me improve my practical understanding of Python and Data Analysis.

Some of the things I learned include:

- How to work with real-world datasets using Pandas.
- How to clean and prepare data before analysis.
- How to filter and group data based on specific conditions.
- How to calculate ROI and interpret business metrics.
- How to find correlations between numerical variables.
- How to create meaningful visualizations using Seaborn and Matplotlib.
- How to convert raw data into understandable insights.

## 🚀 How to Run This Project

Follow these steps to run the project on your local machine.

**1. Clone the repository**

```bash
git clone https://github.com/YOUR-USERNAME/Bollywood-Movie-Analysis.git
```

**2. Open the project folder**

```bash
cd Bollywood-Movie-Analysis
```

**3. Install the required libraries**

```bash
pip install numpy pandas matplotlib seaborn jupyter
```

**4. Start Jupyter Notebook**

```bash
jupyter notebook
```

**5. Open the notebook**

Open `Bollywood_Movie_Analysis.ipynb` and run the cells.

Make sure the `bollywood.csv` dataset is available in the correct folder.

## 📁 Project Structure

```text
Bollywood-Movie-Analysis/
│
├── Dataset/
│   └── bollywood.csv
│
├── Bollywood_Movie_Analysis.ipynb
│
├── README.md
│
└── requirements.txt
```

## 👨‍💻 Project Details

- **Project Name:** Bollywood Movie Analysis
- **Domain:** Data Analytics
- **Project Type:** Exploratory Data Analysis (EDA)
- **Language:** Python
- **Tools:** Jupyter Notebook, Pandas, NumPy, Matplotlib, Seaborn
- **Dataset Period:** 2013–2015

## 🙌 Final Thoughts

This project was a great learning experience for me. It gave me an opportunity to work with movie-related data, practise Python, and understand how Exploratory Data Analysis works in a real-world scenario.

I enjoyed exploring different questions, working with visualizations, and finding patterns that were not immediately visible in the raw dataset.

I'm looking forward to applying these skills to more Data Analytics and Data Science projects.

---

⭐ If you find this project interesting, feel free to explore the repository!
