# 🏨 Hotel Bookings — Cancellation, Arrival Trends, Pricing & Lead Time Analysis


## 📌 Project Overview
This project performs data cleaning, feature engineering, and exploratory analysis on the **Hotel Bookings dataset** (`hotel_bookings.csv`). The goal is to understand cancellation behavior across hotel types, market segments, and booking lead times, and to study monthly arrival trends and average daily rate (ADR) fluctuations.

---

## 📂 Dataset Summary
* **Source:** `hotel_bookings.csv`
* **Notebook:** `task14.ipynb`

### 🔑 Key Columns
| Feature | Description |
| :--- | :--- |
| `hotel` | Hotel type |
| `is_canceled` | Booking cancellation indicator (1 = canceled, 0 = not canceled) |
| `lead_time` | Number of days between booking and arrival |
| `adr` | Average daily rate |
| `market_segment` | Market segment the booking came from |
| `arrival_date_year` / `arrival_date_month` / `arrival_date_day_of_month` | Arrival date components |
| `stays_in_week_nights` / `stays_in_weekend_nights` | Number of week nights and weekend nights booked |
| `adults` / `children` / `babies` | Number of guests in each category |
| `country` / `agent` / `company` | Guest country, booking agent ID, and company ID |

---

## 🛠️ Data Cleaning & Feature Engineering
The following steps were applied in `task14.ipynb`:

1. **🔍 Data Inspection:**
   * Viewed the first rows with `head()`.
   * Checked data types, shape, and summary statistics using `info()`, `shape`, and `describe()`.
2. **🧹 Missing Value Handling:**
   * Missing values in `country`, `agent`, and `company` are filled with `'Unknown'`.
   * Missing values in `children` are filled with `0`.
3. **🛏️ Total Stay (`total_stay`):**
   * Calculated as `stays_in_week_nights + stays_in_weekend_nights`.
4. **👨‍👩‍👧 Total Guests (`total_guests`):**
   * Calculated as `adults + children + babies`.
5. **📅 Arrival Date Features:**
   * Built `arrival_date` from the year, month name, and day columns.
   * Extracted `arrival_year` and `arrival_month`.
6. **🏷️ Booking Status Label (`booking_status`):**
   * Mapped `is_canceled` to `Not Cancelled` (0) and `Cancelled` (1).
7. **⏳ Lead Time Categories (`lead_time_category`):**
   * Binned `lead_time` into: `0-7 Days`, `8-30 Days`, `31-90 Days`, `91-180 Days`, `181-365 Days`, and `Above 365 Days`.

---

## 🔎 Outlier Detection
A reusable function `detect_outliers(data, column)` was defined using the **IQR method**:

| Step | Rule |
| :--- | :--- |
| **IQR** | `Q3 − Q1` |
| **Lower Bound** | `Q1 − 1.5 × IQR` |
| **Upper Bound** | `Q3 + 1.5 × IQR` |
| **Outlier** | Any value below the lower bound or above the upper bound |

It was applied to `lead_time` and `adr`, printing Q1, Q3, IQR, both bounds, and the number of outliers.

---

## 📊 Visualizations & Key Insights

### 1. Cancellation Rate by Hotel Type
Grouped by `hotel` to calculate the cancellation percentage for each hotel type.

---

### 2. Cancellation Rates Across Market Segments and Hotel Types
A grouped bar chart comparing cancellation rates for each market segment, split by hotel type.

<img width="1330" height="636" alt="image" src="https://github.com/user-attachments/assets/7437fe9f-c7f6-4dd6-b2e6-61edf3afa73a" />


---

### 3. Monthly Hotel Arrival Trends
A line plot of total bookings per month and year.

<img width="1332" height="558" alt="image" src="https://github.com/user-attachments/assets/a2a12341-ddd6-40f4-a367-d05fa33c4772" />


---

### 4. Monthly Average Daily Rate (ADR) Fluctuations
A line plot of average ADR per month, using only non-canceled bookings with non-negative ADR.

<img width="1327" height="550" alt="image" src="https://github.com/user-attachments/assets/99357176-3784-465a-a09c-de0e430a6461" />


---

### 5. Monthly Arrivals by Hotel Type
A line plot of actual (non-canceled) arrivals per month, split by hotel type.

<img width="1328" height="555" alt="image" src="https://github.com/user-attachments/assets/072ad778-4867-474d-b2ae-493bd4417b1f" />


---

### 6. Lead Time: Cancelled vs Non-Cancelled
A box plot comparing lead time distributions, plus a summary table with count, mean, median, min, and max for each booking status.

<img width="1307" height="701" alt="image" src="https://github.com/user-attachments/assets/40561915-ac12-405d-b3a5-e52c06ad0f49" />


---

### 7. Cancellation Rate by Booking Lead Time
A bar chart showing the cancellation rate for each lead time category.

<img width="1328" height="587" alt="image" src="https://github.com/user-attachments/assets/4f33116f-8c9d-4f5c-b264-44ce2d5ab0c7" />


---

## 🚀 How to Run the Notebook
1. Clone this repository or open `task14.ipynb` in **Google Colab** / **Jupyter Notebook**.
2. Ensure the dataset `/content/hotel_bookings.csv` is uploaded to your working directory.
3. Install the required dependencies if running locally:
   ```bash
   pip install pandas numpy matplotlib seaborn
   ```
4. Run all cells in order to generate the cleaned data, summaries, and plots.
