# Netflix Data Analysis Project

A comprehensive data analysis project that explores Netflix's content catalog using Python and SQL Server. This project demonstrates ETL processes, data cleaning, normalization, and advanced SQL analytics on Netflix's movies and TV shows dataset.

## 📊 Project Overview

This project analyzes Netflix's content library to uncover insights about directors, genres, countries, and content trends. The analysis pipeline includes data extraction, transformation, and complex SQL queries to answer key business questions.

## 🎯 Key Features

- **Data Extraction**: Automated CSV to SQL Server data pipeline using Python
- **Data Cleaning**: Handles duplicates, foreign characters, and missing values
- **Data Normalization**: Splits comma-separated values into separate relational tables
- **Advanced Analytics**: Complex SQL queries with CTEs, window functions, and aggregations
- **Comprehensive Analysis**: 5+ analytical queries covering directors, genres, countries, and trends

## 🛠️ Technologies Used

- **Python 3.x**
  - pandas
  - sqlalchemy
  - pyodbc
- **SQL Server**
- **Jupyter Notebook**

## 📁 Project Structure

```
Netflix-data-analysis-project/
│
├── netflix_titles.csv           # Raw Netflix dataset
├── extract.ipynb                # Python script for data extraction and loading
├── table_type.sql              # SQL table schema definition
├── transformation_query.sql    # Data transformation and analysis queries
└── README.md                   # Project documentation
```

## 📋 Dataset Information

The Netflix dataset contains **8,807 records** with the following attributes:

| Column | Description |
|--------|-------------|
| show_id | Unique identifier for each title |
| type | Movie or TV Show |
| title | Name of the content |
| director | Director(s) of the content |
| cast | Main cast members |
| country | Country/countries of production |
| date_added | Date added to Netflix |
| release_year | Original release year |
| rating | Content rating (PG-13, TV-MA, etc.) |
| duration | Duration in minutes (movies) or seasons (TV shows) |
| listed_in | Genre categories |
| description | Brief synopsis |

## 🚀 Getting Started

### Prerequisites

```bash
# Install required Python packages
pip install pandas sqlalchemy pyodbc
```

### Database Setup

1. Ensure SQL Server is installed and running
2. Create a database (e.g., `master` or create a new database)
3. Update the connection string in `extract.ipynb`:

```python
engine = sal.create_engine(
    'mssql+pyodbc://YOUR_SERVER/YOUR_DATABASE?driver=ODBC+Driver+17+for+SQL+Server',
    fast_executemany=True
)
```

### Running the Project

1. **Create the table schema**:
   ```sql
   -- Run table_type.sql in SQL Server Management Studio
   ```

2. **Extract and load data**:
   ```bash
   # Open and run extract.ipynb in Jupyter Notebook
   jupyter notebook extract.ipynb
   ```

3. **Transform and analyze data**:
   ```sql
   -- Run transformation_query.sql in SQL Server Management Studio
   ```

## 🔍 Data Transformation Process

### 1. Data Cleaning
- Remove duplicate records using `ROW_NUMBER()` window function
- Handle foreign characters in titles
- Populate missing values in country and duration columns

### 2. Data Normalization
Creates separate tables for many-to-many relationships:
- `netflix_director` - Directors per show
- `netflix_country` - Countries per show
- `netflix_cast` - Cast members per show
- `netflix_listed_in` - Genres per show

### 3. Data Type Conversions
- Convert `date_added` to proper DATE format
- Handle NULL values with appropriate defaults

## 📈 Analytical Queries

### 1. Director Productivity Analysis
Counts the number of movies and TV shows created by each director who has worked on both formats.

```sql
-- Directors with both movies and TV shows
SELECT director, 
       COUNT(DISTINCT CASE WHEN type='Movie' THEN show_id END) as no_of_movies,
       COUNT(DISTINCT CASE WHEN type='TV Show' THEN show_id END) as no_of_tvshow
FROM netflix n
INNER JOIN netflix_director nd ON n.show_id=nd.show_id
GROUP BY director
HAVING COUNT(DISTINCT type) > 1
```

### 2. Comedy Movies by Country
Identifies which country produces the most comedy movies on Netflix.

### 3. Top Directors by Year
Finds the director with the maximum number of movie releases for each year (based on date added to Netflix).

### 4. Average Movie Duration by Genre
Calculates the average duration of movies across different genres.

### 5. Multi-Genre Directors
Lists directors who have created both horror and comedy movies, with counts for each genre.

## 💡 Key Insights

Based on the analysis, this project can answer questions such as:
- Which directors are most versatile (working on both movies and TV shows)?
- Which countries dominate specific genres?
- How has content addition to Netflix trended over the years?
- What is the typical duration for different movie genres?
- Which directors specialize in multiple genres?

## 🔧 Technical Highlights

- **Window Functions**: Used `ROW_NUMBER()` for deduplication and ranking
- **CTEs**: Multiple Common Table Expressions for complex query logic
- **String Operations**: `STRING_SPLIT()` and `TRIM()` for data normalization
- **Conditional Aggregation**: `CASE` statements within `COUNT()` for pivot-like analysis
- **Data Type Handling**: `CAST()` and `REPLACE()` for type conversions

## 📝 Future Enhancements

- [ ] Add data visualization using Matplotlib/Seaborn
- [ ] Create interactive dashboards with Power BI or Tableau
- [ ] Implement time-series analysis of content additions
- [ ] Add sentiment analysis on descriptions
- [ ] Expand analysis to include viewer ratings (if available)
- [ ] Automate the entire ETL pipeline with scheduling

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

**Daniyal Aneeq**

## 🙏 Acknowledgments

- Dataset source: Netflix content catalog
- Inspired by real-world data engineering and analytics workflows

---

⭐ If you found this project helpful, please consider giving it a star!
