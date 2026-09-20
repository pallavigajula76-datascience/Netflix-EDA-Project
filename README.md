# 🎬 Netflix Movies & TV Shows — Exploratory Data Analysis

## 📌 Project Overview

This project performs **Exploratory Data Analysis (EDA)** on the Netflix Movies and TV Shows dataset using Python.

The main goal of this project is to explore Netflix's content library and identify patterns and trends based on **content type, release year, country, genre, rating, and movie duration**.

The analysis includes data cleaning, data exploration, visualization, and extraction of meaningful insights from the dataset.

---

## 🎯 Objectives

The main objectives of this project are:

* Analyze the distribution of **Movies and TV Shows** on Netflix.
* Identify the countries producing the most Netflix content.
* Analyze how Netflix content has changed over the years.
* Identify the most common **genres** available on Netflix.
* Analyze the distribution of **content ratings**.
* Study the **duration of movies**.
* Find useful patterns and insights from the dataset using data visualization.

---

## 📊 Dataset

The dataset contains information about Netflix Movies and TV Shows.

Each row represents a movie or TV show and contains information such as:

| Column         | Description                                 |
| -------------- | ------------------------------------------- |
| `show_id`      | Unique ID of the title                      |
| `type`         | Movie or TV Show                            |
| `title`        | Name of the movie or TV show                |
| `director`     | Director of the title                       |
| `cast`         | Main cast members                           |
| `country`      | Country/countries associated with the title |
| `date_added`   | Date when the title was added to Netflix    |
| `release_year` | Original release year                       |
| `rating`       | Content rating                              |
| `duration`     | Movie duration or number of seasons         |
| `listed_in`    | Genres/categories                           |
| `description`  | Short description of the title              |

---

## 🛠️ Technologies Used

* **Python**
* **Pandas** — Data manipulation and analysis
* **NumPy** — Numerical operations
* **Matplotlib** — Data visualization
* **Seaborn** — Statistical data visualization
* **Google Colab / Jupyter Notebook** — Development environment

---

## 🔍 Data Cleaning & Preprocessing

Before performing the analysis, the dataset was examined and prepared for analysis.

The preprocessing steps included:

* Checking the structure and shape of the dataset.
* Identifying missing values.
* Checking for duplicate records.
* Handling missing or inconsistent data where required.
* Converting columns into appropriate data types.
* Extracting useful information from columns such as `date_added` and `duration`.
* Processing multi-value columns such as `country` and `listed_in` when required for analysis.

---

## 📈 Exploratory Data Analysis

The following questions were explored during the analysis:

### 1. Movies vs TV Shows

How many Movies and TV Shows are available in the dataset?

This analysis helps understand the distribution of different types of content on Netflix.

### 2. Content by Country

Which countries are associated with the largest number of Netflix titles?

The country information was analyzed to understand the geographical distribution of Netflix content.

### 3. Content Added Over Time

How has the amount of content added to Netflix changed over the years?

This helps identify trends in Netflix's content library.

### 4. Genre Analysis

Which genres appear most frequently in the Netflix dataset?

The `listed_in` column was analyzed to identify popular content categories.

### 5. Rating Analysis

What are the most common content ratings on Netflix?

This analysis helps understand the target audience and content classification.

### 6. Movie Duration

What is the typical duration of Netflix movies?

The `duration` column was analyzed to understand the distribution of movie lengths.

---

## 📊 Visualizations

The project uses different visualizations to communicate the results clearly, including:

* Bar charts
* Count plots
* Histograms
* Distribution plots
* Line charts
* Pie charts where appropriate

These visualizations make it easier to identify trends and patterns in the dataset.

---

## 💡 Key Insights

Some important observations from the analysis include:

* Netflix contains both **Movies and TV Shows**, with Movies representing a significant portion of the dataset.
* The **United States and India** are among the countries strongly represented in the dataset.
* A large portion of the titles in the dataset were added to Netflix in more recent years.
* **Drama and Comedy** are among the frequently occurring genres.
* Netflix movies generally have durations concentrated around approximately **90–120 minutes**.

> **Note:** These observations are based on the dataset used for this project and should not be interpreted as representing Netflix's complete current catalog.

---

## 📁 Project Structure

```text
Netflix-EDA-Project/
│
├── Netflix_EDA.ipynb
├── Netflix EDA Project - Pallavi.pdf
├── netflix_titles.csv.zip
├── README.md
└── images/
    ├── content_type.png
    ├── country_analysis.png
    ├── genre_analysis.png
    └── duration_analysis.png
```

---

## ▶️ How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/pallavigajula76-datascience/Netflix-EDA-Project.git
```

### 2. Open the project

Open the notebook:

```text
Netflix_EDA.ipynb
```

using **Jupyter Notebook** or **Google Colab**.

### 3. Install the required libraries

```bash
pip install pandas numpy matplotlib seaborn
```

### 4. Load the dataset

Extract the dataset from:

```text
netflix_titles.csv.zip
```

and load it into the notebook.

### 5. Run the notebook

Execute the notebook cells step by step to reproduce the analysis and visualizations.

---

## 🚀 Future Improvements

This project can be extended by:

* Performing deeper analysis of Netflix content trends.
* Building an interactive dashboard using **Power BI** or **Tableau**.
* Analyzing relationships between ratings, genres, and countries.
* Performing text analysis on movie and TV show descriptions.
* Building a recommendation system based on genres and other attributes.
* Adding interactive visualizations using Plotly.

---

## 📄 Project Report

A detailed project report containing the analysis and visualizations is included in this repository.

**Report:** `Netflix EDA Project - Pallavi.pdf`

---

## 👩‍💻 Author

**Pallavi Gajula**

B.Tech — Computer Science & Engineering (Data Science)

### 🔗 Connect with me

* GitHub: [Pallavi Gajula](https://github.com/pallavigajula76-datascience)
* LinkedIn: https://www.linkedin.com/in/gajula-pallavi/

---

## ⭐ Conclusion

This project demonstrates the basic **Exploratory Data Analysis workflow**, including understanding a dataset, cleaning data, analyzing different features, creating visualizations, and communicating insights.

It helped strengthen my practical understanding of **Python, Pandas, data visualization, and data analysis**.
