# E-Bike Data Analysis Dashboard

Comprehensive analytics dashboard for bike share system with deep insights across operations, temporal patterns, and user behavior.

## 📊 Dashboard Overview

A 3-page Lakeview dashboard providing end-to-end analytics for bike share operations:

* **Page 1**: Overview & Key Metrics
* **Page 2**: Temporal & User Analytics  
* **Page 3**: Route & Operational Insights

## 📁 Data Sources

### Primary Tables
* **`dbacademy.default.silver_bike_events`** - Core bike share transaction data
  * Fields: `ride_date`, `start_time`, `end_time`, `bike_id`, `user_type`, `start_station_id`, `end_station_id`, `ride_revenue`
  
* **`dbacademy.default.ev_insights_summary`** - EV insights and summary metrics

### Local Copies
Exported Delta tables stored in this workspace directory:
* `silver_bike_events/` - Local copy of bike events data
* `ev_insights_summary/` - Local copy of EV insights

## 📈 Dashboard Structure

### Page 1: Overview & Key Metrics
High-level KPIs and revenue analysis

**Widgets:**
* Header text introducing the dashboard
* **Total Revenue** counter - Aggregate revenue across all rides
* **Total Trips** counter - Total number of bike trips
* **Average Fare** counter - Mean revenue per trip
* **Top Stations by Revenue** (Bar chart) - Highest earning stations
* **Daily Revenue by Rider Type** (Line chart) - Revenue trends segmented by user type

### Page 2: Temporal & User Analytics
Deep dive into usage patterns across time dimensions and user segments

**Widgets:**
* Header text for temporal analytics section
* **Day of Week Patterns** (Bar chart) - Trip volume and revenue by weekday
* **Hourly Patterns** (Line chart) - Hourly usage trends throughout the day
* **User Type Comparison** (Table) - Comprehensive metrics by subscriber vs. casual users
* **Trip Duration Distribution** (Bar chart) - Histogram of ride lengths (6 duration buckets)
* **Monthly Trends** (Line chart) - Long-term trends with multi-metric analysis

### Page 3: Route & Operational Insights
Fleet utilization and popular route analysis

**Widgets:**
* Header text for operational analytics section
* **Top 20 Popular Routes** (Table) - Most frequently used start-to-end station pairs
* **Top 30 Station Pairs** (Table) - Detailed origin-destination flow analysis

## 🔢 Datasets Created

### Analytical Datasets

1. **`datasets/dow_analysis`** (Day of Week Analysis)
   * Aggregates by `DAYOFWEEK(ride_date)`
   * Metrics: Total Trips, Revenue, Avg Fare, Avg Duration

2. **`datasets/user_analysis`** (User Type Analysis)  
   * Groups by `user_type`
   * Metrics: Total Trips, Revenue, Avg Fare, Avg Duration, Revenue per Trip, Unique Bikes Used

3. **`datasets/duration_dist`** (Trip Duration Distribution)
   * Buckets trips into 6 ranges:
     * 0-15 min
     * 15-30 min  
     * 30-60 min
     * 1-2 hours
     * 2-4 hours
     * 4+ hours

4. **`datasets/popular_routes`** (Popular Routes)
   * Top 20 routes by trip count
   * Format: `start_station_id → end_station_id`
   * Excludes same-station trips (round trips)

5. **`datasets/bike_utilization`** (Bike Utilization)
   * Top 50 bikes by usage
   * Metrics: Total Trips, Revenue, Total Hours Used, Days Active

6. **`datasets/hourly_patterns`** (Hourly Patterns)
   * Aggregates by `HOUR(start_time)`
   * Tracks usage patterns throughout the day

7. **`datasets/station_pairs`** (Station Pair Flows)
   * Top 30 origin-destination pairs using CTE
   * Excludes round trips (same start/end station)

8. **`datasets/monthly_trends`** (Monthly Trends)
   * Uses `DATE_TRUNC('MONTH', ride_date)` aggregation
   * Includes Active Bikes count

### Retained Base Datasets
* `datasets/229916a9` - Total trips count
* `datasets/a9d2e743` - Station revenue aggregation
* `datasets/918cc0fb` - Summary statistics
* `datasets/fe349463` - Daily revenue by user type
* `datasets/0f96f896` - Filtered daily revenue

## 🚀 Getting Started

### Exporting Source Data

Use the **Export Tables to Workspace** notebook to create local copies:

```python
# Run the export notebook at:
# /Users/moeedk1@gmail.com/Bike Share Dash/Export Tables to Workspace
```

The notebook will copy both tables to this directory as Delta format.

### Accessing the Dashboard

Navigate to the Lakeview dashboard in your workspace to explore the visualizations and insights.

## 📝 Development Notes

### Status
* ✅ Page 1: Complete (6 widgets)
* ✅ Page 2: Complete (6 widgets)  
* ⏳ Page 3: Partial (3 widgets)

### Future Enhancements
Page 3 can be extended with:
* Bike utilization visualizations (using `datasets/bike_utilization`)
* Operational KPIs (average trip duration by route type)
* Bike turnover rate analysis
* Revenue per hour/bike efficiency metrics
* Fleet health and maintenance indicators

## 🔧 Technical Details

**Dashboard Type:** Databricks Lakeview Dashboard  
**Query Engine:** Databricks SQL  
**Data Format:** Delta Lake  
**Visualization Types:** Counters, Bar charts, Line charts, Tables

---

*Last Updated: January 2025*
