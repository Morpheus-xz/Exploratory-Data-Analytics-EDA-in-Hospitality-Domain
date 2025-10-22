# Exploratory Data Analysis (EDA): Hospitality Domain

## Project Overview
This repository contains an **Exploratory Data Analysis (EDA)** project focused on the **hospitality industry**.  
The primary goal was to **practice fundamental EDA techniques** using Python libraries on a sample hospitality dataset.  
The analysis was performed using **Pandas**, **NumPy**, and **Matplotlib** within a **Jupyter Notebook** environment.

---

## 🗂️ Datasets Used
The analysis is based on **five CSV files** representing a simplified dimensional model:

### 1. `dim_date.csv`
Contains date-related attributes.  
**Columns:** `date`, `mmm yy`, `week no`, `day_type`

### 2. `dim_hotels.csv`
Contains hotel property details.  
**Columns:** `property_id`, `property_name`, `category`, `city`

### 3. `dim_rooms.csv`
Contains room type information.  
**Columns:** `room_id`, `room_class`

### 4. `fact_aggregated_bookings.csv`
Contains aggregated daily booking metrics.  
**Columns:** `property_id`, `check_in_date`, `room_category`, `successful_bookings`, `capacity`

### 5. `fact_bookings.csv`
Contains detailed individual booking records.  
**Columns:**  
`booking_id`, `property_id`, `booking_date`, `check_in_date`, `checkout_date`,  
`no_guests`, `room_category`, `booking_platform`, `ratings_given`,  
`booking_status`, `revenue_generated`, `revenue_realized`

---

## Analysis Workflow

### 1. Data Import & Exploration
- Loaded CSVs into Pandas DataFrames using `pd.read_csv()`.  
- Performed initial data checks using `.head()`, `.info()`, `.shape()`, `.describe()`, and `.unique()`.

### 2. Data Cleaning
- Filtered out invalid guest counts using boolean indexing:  
  `df = df[df.no_guests > 0]`
- Removed outliers in `revenue_generated` using the **3-sigma rule**.  
- Checked for missing data using `.isnull().sum()`.

### 3. Data Transformation
- Created a new calculated column:  
  `occupancy_percentage = (successful_bookings / capacity) * 100`
- Merged multiple DataFrames using `pd.merge()` to enrich booking data with additional attributes (room class, city, day type).

### 4. Insight Generation & Visualization
- Used `.groupby()` and aggregation functions like `.mean()` to derive category-wise insights.  
- Visualized key patterns using **bar charts** and **pie charts** with `DataFrame.plot()`.

---

## Technical Learnings & Skills Practiced

### Pandas Fundamentals
- Loaded data with `pd.read_csv`  
- Inspected datasets using `.head()`, `.info()`, `.shape()`, `.describe()`  
- Explored unique values using `.unique()` and `.value_counts()`

### Data Cleaning Techniques
- Filtered rows with boolean indexing  
- Removed outliers using mean and standard deviation  
- Identified missing values using `.isnull().sum()`

### Data Transformation
- Created new calculated features  
- Merged datasets with `pd.merge` on common keys

### Data Aggregation
- Applied `.groupby()` with aggregate functions like `.mean()` and `.sum()` for summary statistics

### Basic Visualization
- Created bar and pie charts using Pandas’ built-in `.plot(kind='...')` for quick insights

### Jupyter Notebook Skills
- Documented analysis steps with Markdown  
- Visualized results inline  
- Maintained clean, sequential execution for reproducibility

---

## Tools Used
- **Python 3**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Jupyter Notebook**

---

## How to Run

1. Ensure **Python 3** and the following libraries are installed:  
   ```bash
   pip install pandas numpy matplotlib jupyter
