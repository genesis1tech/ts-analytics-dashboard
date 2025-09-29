# TS Analytics - AWS Resource Inventory

## MCP Configuration
This project uses Z.AI MCP servers as the default providers for vision and web searching capabilities:

### Z.AI MCP Servers
- **zai-mcp-server**: Vision and AI capabilities (Connected ✓)
- **web-search-prime**: Enhanced web searching (Connected ✓)

### Configuration Location
- Project-level: `claude_mcp.json`
- User-level: `~/.claude.json`

### Usage
The Z.AI servers are automatically prioritized for:
- Web search operations
- Vision/image analysis
- AI-powered features

## Overview
This document provides an inventory of current AWS resources for the TS Analytics dashboard project, focusing on DynamoDB tables and S3 buckets that contain recycling metrics and customer data.

## DynamoDB Tables

### Core Tables
1. **ProductionScans**
   - Primary Key: created_at (String)
   - Status: ACTIVE
   - Items: 3,369
   - Size: 456 KB
   - Stream Enabled: Yes (NEW_IMAGE)
   - Created: 2024-09-21
   - **Purpose**: Main production scanning data for recycling metrics

2. **master_products**
   - Primary Key: barcode (String)
   - Status: ACTIVE
   - Items: 162
   - Size: 50 KB
   - Billing Mode: Pay-per-request
   - Stream Enabled: Yes (NEW_AND_OLD_IMAGES)
   - Created: 2024-10-27
   - **Purpose**: Product catalog with barcode mappings

3. **master_devices**
   - Status: ACTIVE
   - **Purpose**: Device management and tracking

4. **master_barcode_repository**
   - Status: ACTIVE
   - **Purpose**: Central barcode repository

### Scanning Tables
5. **Scans**
   - Status: ACTIVE
   - **Purpose**: General scanning data

6. **Pilot_Scans**
   - Status: ACTIVE
   - **Purpose**: Pilot program scanning data

7. **Production_Scans_Dev**
   - Status: ACTIVE
   - **Purpose**: Development environment for production scans

### Exception Handling
8. **barcode_exceptions**
   - Status: ACTIVE
   - **Purpose**: Handling of unrecognized barcodes

### Session Management
9. **Sessions**
   - Status: ACTIVE
   - **Purpose**: User session tracking

10. **sessionId**
    - Status: ACTIVE
    - **Purpose**: Session identifier management

### Metadata
11. **Meta**
    - Status: ACTIVE
    - **Purpose**: System metadata and configuration

## S3 Buckets

### Primary Storage
1. **g1tech-website-images**
   - Created: 2025-01-19
   - Contents: Website images and assets
   - Notable: Contains marcus-wade.jpeg (2MB)

2. **topper-stopper-bucket**
   - Created: 2024-09-08
   - **Purpose**: Topper stopper product data

3. **topper-stopper-videos**
   - Created: 2025-09-28
   - **Purpose**: Video content for topper stopper products

### Other Services
4. **greengrassrpi**
   - Created: 2025-07-05
   - **Purpose**: AWS Greengrass resources for Raspberry Pi

5. **saltshakermusic**
   - Created: 2025-07-21
   - **Purpose**: Music service data

## Key Insights for TS Analytics Dashboard

### Primary Data Sources
- **ProductionScans**: Main source for recycling metrics with 3,369 records
- **master_products**: Product catalog for barcode lookups (162 products)
- **master_devices**: Device tracking for multi-location support

### Data Flow
1. Scanning data → ProductionScans table (stream enabled for real-time)
2. Product lookups → master_products table (barcode-based)
3. Device management → master_devices table
4. Exception handling → barcode_exceptions table

### Storage Strategy
- Hot data: DynamoDB tables for real-time access
- Cold data: S3 buckets for images, videos, and archived content
- Streaming: Enabled on key tables for real-time analytics

### Recommendations for Dashboard
1. **Primary Metrics**: Use ProductionScans table for main recycling metrics
2. **Product Analysis**: Join with master_products for product-level insights
3. **Device Analytics**: Leverage master_devices for location-based metrics
4. **Exception Tracking**: Monitor barcode_exceptions for system health
5. **Real-time Updates**: Utilize DynamoDB streams for live dashboard updates

## Next Steps
1. Analyze sample data from ProductionScans to understand data structure
2. Review master_products for product categorization
3. Assess current scanning volume and growth patterns
4. Design dashboard metrics based on available data fields
5. Plan data aggregation strategy for performance optimization