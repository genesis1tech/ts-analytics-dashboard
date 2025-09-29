# TS Analytics Dashboard - Content Requirements

## Overview
This document outlines the content requirements for the TS Analytics dashboard based on the DynamoDB table analysis (master_products and Pilot_Scans). The dashboard will display recycling metrics and customer data insights.

---

## Page 1: Overview Dashboard

### Key Metrics Cards
**Top Row - Primary KPIs**
- **Total Scans**: 1,120 (from Pilot_Scans table)
- **Unique Products**: 162 (from master_products table)
- **Scan Success Rate**: ~30% (successful barcode lookups)
- **Active Devices**: 3+ (TS_56BCAD0C, 8CF8FE0E8B18, 30A5590CDADC)

**Secondary Metrics**
- **Average Scans per Day**: Calculate from date range
- **Top Device**: Most active scanning device
- **Recent Scans**: Last 24 hours activity
- **Failed Lookups**: Scans without product matches

### Time Series Charts
**Scan Volume Over Time**
- **Chart Type**: Line chart or area chart
- **X-Axis**: Date/Time (from Pilot_Scans.created_at)
- **Y-Axis**: Number of scans
- **Granularity**: Daily/Weekly/Monthly views
- **Data Source**: Pilot_Scans table

**Success Rate Trend**
- **Chart Type**: Line chart with percentage
- **X-Axis**: Date/Time
- **Y-Axis**: Success rate percentage
- **Calculation**: (Successful lookups / Total scans) * 100

### Device Performance
**Device Activity Breakdown**
- **Chart Type**: Bar chart or pie chart
- **Data**: Scan volume by device (thingName)
- **Metrics**:
  - Total scans per device
  - Success rate per device
  - Last activity timestamp

**Device Details Table**
| Device ID | Total Scans | Success Rate | Last Activity | Status |
|-----------|-------------|---------------|---------------|--------|
| TS_56BCAD0C | [count] | [percentage] | [timestamp] | Active |
| 8CF8FE0E8B18 | [count] | [percentage] | [timestamp] | Active |
| 30A5590CDADC | [count] | [percentage] | [timestamp] | Active |

---

## Page 2: Product Analytics

### Product Catalog Overview
**Master Products Summary**
- **Total Products**: 162
- **Container Types**: Plastic bottles (primary)
- **Top Brands**: Coca Cola, Gatorade, Reign, Celsius, Alani Nu
- **Product Categories**: Sodas, Energy Drinks, Sports Drinks

### Popular Products
**Top Scanned Products**
- **Chart Type**: Horizontal bar chart
- **Data**: Products by scan frequency
- **Display**: Top 10-20 products
- **Source**: Pilot_Scans joined with master_products

**Product Details Table**
| Product Name | Brand | Category | Container | Scans | Last Scanned | Image |
|--------------|-------|----------|-----------|-------|--------------|-------|
| Diet Coca Cola | Coca Cola | Sodas | Plastic Bottle | [count] | [timestamp] | [URL] |
| Gatorade Electrolyte | Gatorade | Sports Drinks | Plastic Bottle | [count] | [timestamp] | [URL] |
| Reign Energy | Reign | Energy Drinks | Plastic Bottle | [count] | [timestamp] | [URL] |

### Brand Performance
**Brand Distribution**
- **Chart Type**: Pie chart or donut chart
- **Data**: Scan volume by brand
- **Insights**: Market share of different brands

**Brand Success Rates**
- **Chart Type**: Bar chart
- **Data**: Success rate by brand
- **Purpose**: Identify brands with better barcode recognition

### Container Type Analysis
**Container Distribution**
- **Chart Type**: Pie chart
- **Data**: Scan volume by container type
- **Note**: Currently limited to plastic bottles from master_products

**Container Success Rates**
- **Chart Type**: Bar chart
- **Data**: Success rate by container type
- **Insight**: Performance by container category

---

## Page 3: Operational Insights

### Scan Pattern Analysis
**Hourly Scan Patterns**
- **Chart Type**: Heat map or line chart
- **X-Axis**: Hour of day (0-23)
- **Y-Axis**: Day of week
- **Color**: Scan volume intensity
- **Purpose**: Identify peak usage times

**Daily/Weekly Trends**
- **Chart Type**: Line chart with trend lines
- **Data**: Scan volume over time
- **Features**:
  - Moving averages
  - Week-over-week comparisons
  - Seasonal trends

### Data Quality Metrics
**Lookup Success Analysis**
- **Chart Type**: Gauge or progress indicator
- **Current Rate**: ~30%
- **Target Rate**: [set target]
- **Trend**: Improving/declining over time

**Missing Product Data**
- **Metric**: Count of scans without product matches
- **Trend**: Over time
- **Impact**: On overall analytics quality

### Barcode Recognition Issues
**Failed Lookup Analysis**
- **Chart Type**: Bar chart
- **Data**: Failed lookups by device/time
- **Purpose**: Identify systematic issues

**Product Gap Analysis**
- **Metric**: Number of unique barcodes not in catalog
- **Trend**: Growth rate of new barcodes
- **Recommendation**: Catalog expansion priorities

### System Performance
**Device Health Monitoring**
- **Metrics**:
  - Device uptime/activity
  - Scan frequency consistency
  - Error rates by device
  - Response times

**Data Processing Metrics**
- **Volume**: Scans processed per hour/day
- **Latency**: Time from scan to data availability
- **Accuracy**: Data validation success rates

---

## Data Sources and Calculations

### Primary Data Sources
1. **Pilot_Scans Table**
   - Field: created_at (timestamp)
   - Field: barcode (UPC/EAN)
   - Field: thingName (device ID)
   - Field: transactionId (unique identifier)
   - Field: user_id (system identifier)
   - Optional Fields: productName, productBrand, productImage

2. **master_products Table**
   - Field: barcode (primary key)
   - Field: productName
   - Field: productBrand
   - Field: productDesc
   - Field: productCategory
   - Field: containerType
   - Field: containerConfidence
   - Field: productImage
   - Field: dateAdded

### Key Calculations
```sql
-- Success Rate Calculation
SELECT
    COUNT(*) as total_scans,
    COUNT(CASE WHEN productName IS NOT NULL THEN 1 END) as successful_lookups,
    (COUNT(CASE WHEN productName IS NOT NULL THEN 1 END) * 100.0 / COUNT(*)) as success_rate
FROM Pilot_Scans

-- Device Performance
SELECT
    thingName,
    COUNT(*) as scan_count,
    COUNT(CASE WHEN productName IS NOT NULL THEN 1 END) as successful_lookups,
    (COUNT(CASE WHEN productName IS NOT NULL THEN 1 END) * 100.0 / COUNT(*)) as success_rate,
    MAX(created_at) as last_activity
FROM Pilot_Scans
GROUP BY thingName

-- Popular Products
SELECT
    mp.productName,
    mp.productBrand,
    mp.productCategory,
    COUNT(*) as scan_count,
    MAX(ps.created_at) as last_scanned
FROM Pilot_Scans ps
JOIN master_products mp ON ps.barcode = mp.barcode
WHERE ps.productName IS NOT NULL
GROUP BY mp.productName, mp.productBrand, mp.productCategory
ORDER BY scan_count DESC
LIMIT 20
```

### Time-based Analytics
- **Daily Scans**: GROUP BY DATE(created_at)
- **Hourly Patterns**: GROUP BY HOUR(created_at), DAYOFWEEK(created_at)
- **Trend Analysis**: Moving averages over 7/30 day periods
- **Growth Metrics**: Week-over-week, month-over-month comparisons

---

## Real-time Requirements

### Live Data Updates
- **Scan Counter**: Real-time update of total scans
- **Device Status**: Live device activity monitoring
- **Recent Scans**: Live feed of recent scan events
- **Alert System**: Notifications for unusual activity

### Data Freshness
- **Refresh Rate**: Near real-time (leverage DynamoDB streams)
- **Latency Target**: < 5 seconds from scan to dashboard
- **Update Frequency**: Continuous for counters, periodic for charts

---

## User Experience Features

### Interactive Elements
- **Date Range Picker**: Filter data by custom date ranges
- **Device Filter**: Select specific devices to analyze
- **Product Search**: Search and filter by product/brand
- **Export Functionality**: Download data as CSV/Excel
- **Dashboard Sharing**: Share views with team members

### Responsive Design
- **Mobile Support**: View metrics on mobile devices
- **Print Layout**: Optimized for printing reports
- **Full Screen Mode**: Immersive dashboard experience

### Accessibility
- **Screen Reader Support**: ARIA labels and descriptions
- **Keyboard Navigation**: Full keyboard accessibility
- **Color Contrast**: WCAG compliant color schemes
- **Text Alternatives**: Alt text for all images and charts