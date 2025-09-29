# TS Analytics - Database Table Analysis

## Overview
Deep analysis of the two primary tables for the TS Analytics dashboard: `master_products` and `Pilot_Scans`. This analysis reveals the data structure, relationships, and insights for building an effective recycling metrics dashboard.

---

## Table 1: master_products

### Basic Information
- **Primary Key**: barcode (String)
- **Status**: ACTIVE
- **Record Count**: 162 products
- **Table Size**: 50 KB
- **Billing Mode**: Pay-per-request
- **Stream Enabled**: Yes (NEW_AND_OLD_IMAGES)
- **Created**: 2024-10-27

### Data Structure (Column Schema)

| Field Name | Data Type | Description | Example |
|------------|-----------|-------------|---------|
| `barcode` | String | Primary key - UPC/EAN barcode | `"06746403"` |
| `productName` | String | Product name | `"Diet Coca Cola"` |
| `productBrand` | String | Brand name | `"Coca Cola"` |
| `productDesc` | String | Detailed product description | `"Diet Coca Cola 500 ml"` |
| `productCategory` | String | Product category classification | `"Sodas, Diet beverages"` |
| `containerType` | String | Type of container | `"plastic bottle"` |
| `containerConfidence` | Number | AI confidence score (0-100) | `85` |
| `productImage` | String | URL to product image | `"https://images.openfoodfacts.org/..."` |
| `dateAdded` | String | Timestamp when product was added | `"2025-01-12T13:58:57.265355"` |

### Data Insights

#### Product Distribution
- **Beverage Focus**: Strong emphasis on drinks (sodas, energy drinks, sports drinks)
- **Container Types**: Primarily plastic bottles
- **Confidence Levels**: Consistent 85% confidence in container type detection

#### Sample Products Analyzed
1. **Diet Coca Cola** - Plastic bottle, 85% confidence
2. **Gatorade Electrolyte** - Sports drink category
3. **Pinnacle Olipop Soda** - Ginger Ale flavor
4. **Celsius Energy Drink** - Sparkling Fantasy Vibe
5. **Alani Nu Energy Drink** - Juicy Peach flavor

#### Data Quality
- **Complete Records**: All 162 records have consistent structure
- **Image URLs**: Products include external image references
- **Timestamps**: Proper ISO format timestamps
- **Categories**: Standardized category naming conventions

---

## Table 2: Pilot_Scans

### Basic Information
- **Primary Key**: created_at (String)
- **Status**: ACTIVE
- **Record Count**: 1,120 scan events
- **Table Size**: 208 KB
- **Billing Mode**: Pay-per-request
- **Created**: 2024-12-14

### Data Structure (Column Schema)

| Field Name | Data Type | Description | Example |
|------------|-----------|-------------|---------|
| `created_at` | String | Primary key - timestamp of scan | `"2025-09-20T00:12:25.456373"` |
| `barcode` | String | Scanned barcode (references master_products) | `"815154026147"` |
| `thingName` | String | Device/Raspberry Pi identifier | `"TS_56BCAD0C"` |
| `user_id` | String | User/system identifier | `"LocalMatchToDBs lambda_function"` |
| `transactionId` | String | Unique transaction identifier | `"27ac3b70-563e-4f84-bece-a72ac416a277"` |

### Optional/Conditional Fields
These fields appear only when barcode lookup succeeds:

| Field Name | Data Type | Description | Example |
|------------|-----------|-------------|---------|
| `productName` | String | Product name from lookup | `"Reign Storm Guava Strawberry Clean Energ"` |
| `productBrand` | String | Brand name from lookup | `"Reign"` |
| `productImage` | String | Product image URL from lookup | `"https://go-upc.s3.amazonaws.com/..."` |

### Data Insights

#### Scan Activity
- **Total Scans**: 1,120 scanning events
- **Time Range**: December 2024 to September 2025
- **Device Distribution**: Multiple Raspberry Pi devices (TS_*, 30A*, 8C*)

#### Device Identifiers
- `TS_56BCAD0C` - Primary scanning device
- `8CF8FE0E8B18` - Secondary device
- `30A5590CDADC` - Additional device

#### Data Relationship Pattern
```
Pilot_Scans.barcode → master_products.barcode (Many-to-One)
```

**Scan Processing Flow**:
1. Barcode scanned → Basic scan record created
2. System attempts barcode lookup → Enriches record if found
3. Result: Some records have product data, others don't

#### Success Rate Analysis
- **Total Scans**: 1,120
- **Successful Lookups**: ~30% (estimated from sample data)
- **Failed Lookups**: ~70% (barcodes not in master_products)

---

## Data Relationship Analysis

### Primary Relationship
```
Pilot_Scans (1,120 records)
    ↓ (barcode)
master_products (162 records)
```

### Join Logic
```sql
-- Successful matches (when product data exists)
SELECT ps.*, mp.*
FROM Pilot_Scans ps
JOIN master_products mp ON ps.barcode = mp.barcode
WHERE ps.productName IS NOT NULL

-- Failed matches (barcode scanning without product data)
SELECT ps.*
FROM Pilot_Scans ps
LEFT JOIN master_products mp ON ps.barcode = mp.barcode
WHERE mp.barcode IS NULL
```

### Key Insights for Dashboard

#### 1. Data Completeness Issues
- **Master Products**: Limited catalog (162 items)
- **Scan Success Rate**: Low barcode recognition (~30%)
- **Missing Product Data**: Most scans lack product details

#### 2. Container Type Inference
- **Current State**: Container data exists in master_products only
- **Missing Link**: Pilot_Scans doesn't inherit container type
- **Dashboard Impact**: Cannot show container-type metrics from scans alone

#### 3. Time-Based Analysis
- **Pilot Scans**: Good timestamp coverage for time series
- **Products**: Static catalog with addition timestamps
- **Usage Patterns**: Suitable for temporal analytics

#### 4. Device Analytics
- **Multi-Device**: Multiple scanning devices in operation
- **Device Tracking**: thingName enables device-specific metrics
- **Location Analysis**: Possible to correlate devices with locations

---

## Recommendations for TS Analytics Dashboard

### Immediate Actions
1. **Improve Barcode Recognition**: Expand master_products catalog
2. **Container Type Enrichment**: Copy container type to Pilot_Scans during lookup
3. **Data Quality Monitoring**: Track scan success rates over time

### Dashboard Features
1. **Scan Volume Metrics**: Total scans by time/device
2. **Success Rate Tracking**: % of successful barcode lookups
3. **Popular Products**: Top scanned products when recognized
4. **Device Performance**: Scan volume by device/location
5. **Time Series Analysis**: Hourly/daily scan patterns

### Data Enrichment Strategy
1. **Real-time Lookup**: Improve barcode matching algorithm
2. **Container Type Persistence**: Store container type in scan records
3. **Product Categorization**: Add recycling category to products
4. **Location Mapping**: Map devices to physical locations

### Technical Considerations
1. **Query Performance**: Use DynamoDB GSI for time-based queries
2. **Data Aggregation**: Pre-calculate daily/weekly summaries
3. **Real-time Updates**: Leverage DynamoDB streams for live updates
4. **Cost Optimization**: Consider data archiving for old scans