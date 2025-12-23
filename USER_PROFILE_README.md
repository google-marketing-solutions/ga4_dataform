# User Profile 360 Implementation

## Overview

This implementation extends the GA4 Dataform project with comprehensive user profiling capabilities, combining GA4 behavioral data with CRM data to create a 360-degree view of each customer.

## New Tables Created

### 1. **src_crm_customers** (Source Layer)
- **Location**: `definitions/sources/src_crm_customers.sqlx`
- **Type**: Table with test data
- **Description**: CRM customer master data including membership tiers, demographics, and contact information
- **Key Fields**:
  - user_id, user_pseudo_id (for joining with GA4 data)
  - membership_tier, membership_level
  - email, customer_name, phone_number
  - date_of_birth, gender, preferred_language
  - loyalty_points, customer_since_date

### 2. **int_user_aggregation** (Intermediate Layer)
- **Location**: `definitions/intermediate/int_user_aggregation.sqlx`
- **Type**: Table
- **Description**: User event aggregation with unified user ID
- **Key Feature**: Creates `unified_user_id` by coalescing logged-in `user_id` with anonymous `user_pseudo_id`
- **Logic**: Uses `LAST_VALUE(user_id IGNORE NULLS) OVER (PARTITION BY user_pseudo_id ORDER BY event_timestamp)` to propagate authenticated user IDs across anonymous sessions

### 3. **int_user_behavior_metrics** (Intermediate Layer)
- **Location**: `definitions/intermediate/int_user_behavior_metrics.sqlx`
- **Type**: Table
- **Description**: Comprehensive behavioral metrics for each user
- **Metrics Included**:
  - **Purchase Behavior**: Total purchases, revenue, AOV, repeat customer status
  - **Cart Behavior**: Add to cart frequency
  - **Browsing Patterns**: Sessions, page views, engagement time
  - **Product Preferences**: Most viewed/purchased items and categories
  - **Page Preferences**: Top visited pages and landing pages
  - **Traffic Sources**: First, last, and most common acquisition sources
  - **Device & Geography**: Device types, browsers, countries, cities
  - **Visit Frequency**: Days since last visit, average days between visits

### 4. **int_user_rfm_analysis** (Intermediate Layer)
- **Location**: `definitions/intermediate/int_user_rfm_analysis.sqlx`
- **Type**: Table
- **Description**: RFM (Recency, Frequency, Monetary) analysis with customer segmentation
- **RFM Scores**: 1-4 scale for each dimension
- **Segments**:
  - **Champions**: High R, F, M - Best customers
  - **Loyal Customers**: High frequency, regular purchasers
  - **Potential Loyalists**: Recent with good potential
  - **New Customers**: Recent but low frequency
  - **Promising**: Recent moderate spenders
  - **Need Attention**: Average across dimensions
  - **About to Sleep**: Below average engagement
  - **At Risk**: Previously high value, now disengaged
  - **Cannot Lose Them**: Highest value customers at risk
  - **Hibernating**: Low engagement across board
  - **Lost**: Lowest scores, likely churned
- **Additional Classifications**:
  - Customer Value Tier (high/medium/low)
  - Lifecycle Stage (new/growing/active_high_value/at_risk/dormant/churned)
  - Price Sensitivity (high/medium/low)

### 5. **user_profile_360** (Output Layer)
- **Location**: `definitions/output/user_profile_360.sqlx`
- **Type**: Table
- **Description**: Complete 360-degree user profile combining all data sources
- **Sections**:

#### Basic Attributes
- CRM demographics (age, gender, membership tier)
- Geographic location (country, region, city)
- Device information (type, brand, OS, browser)

#### Traffic Source & Attribution
- First touch attribution (source, medium, campaign)
- Last touch attribution
- Most common traffic patterns

#### Behavioral Characteristics
- Visit behavior (sessions, engagement time, pages viewed)
- Visit recency and frequency metrics
- Purchase behavior (count, revenue, AOV, repeat status)
- Add to cart behavior
- Conversion metrics (purchase rate, cart-to-purchase rate)

#### Product & Content Preferences
- Recently viewed and purchased items
- Top product categories
- Most visited pages and landing pages
- Average product price preferences

#### Value Segmentation (RFM)
- RFM scores and metrics
- Customer segment classification
- Value tier assignment
- Segment descriptions

#### Lifecycle Stage
- Current lifecycle stage
- Stage-specific descriptions
- Churn risk indicators

#### Price Sensitivity
- Price sensitivity classification
- Behavioral patterns around pricing

#### Recommended Actions
- Segment-specific marketing recommendations
- Personalized engagement strategies

#### Data Quality & Metadata
- Profile completeness score (0-100)
- Data source indicators
- Last updated timestamp

## Usage

### Running the Models

1. **Update Configuration**:
   ```javascript
   // In includes/constants.js
   const SOURCE_DATASET = "your_ga4_dataset";
   const OUTPUT_DATASET = "ga4_dataform_output";
   ```

2. **Execute in Dataform**:
   ```
   Run All Actions with Full Refresh
   ```

3. **Execution Order** (automatic via dependencies):
   - src_crm_customers (test data generation)
   - int_user_aggregation (user ID unification)
   - int_user_behavior_metrics (behavioral analysis)
   - int_user_rfm_analysis (RFM segmentation)
   - user_profile_360 (final profile assembly)

### Sample Queries

#### Get High-Value Champions
```sql
SELECT
  unified_user_id,
  customer_name,
  email,
  total_revenue,
  total_purchases,
  rfm_segment,
  recommended_marketing_action
FROM `project.ga4_dataform_output.user_profile_360`
WHERE rfm_segment = 'champions'
  AND customer_value_tier = 'high_value'
ORDER BY total_revenue DESC
LIMIT 100;
```

#### Find At-Risk Customers
```sql
SELECT
  unified_user_id,
  customer_name,
  email,
  days_since_last_visit,
  total_revenue,
  lifecycle_stage,
  recommended_marketing_action
FROM `project.ga4_dataform_output.user_profile_360`
WHERE lifecycle_stage IN ('at_risk', 'dormant')
  AND total_revenue > 500
ORDER BY total_revenue DESC;
```

#### Analyze by Geographic Segment
```sql
SELECT
  most_common_country,
  rfm_segment,
  COUNT(*) AS user_count,
  AVG(total_revenue) AS avg_revenue,
  AVG(total_purchases) AS avg_purchases
FROM `project.ga4_dataform_output.user_profile_360`
GROUP BY most_common_country, rfm_segment
ORDER BY user_count DESC;
```

#### Product Category Analysis by Segment
```sql
SELECT
  unified_user_id,
  rfm_segment,
  top_purchased_categories,
  price_sensitivity,
  total_revenue
FROM `project.ga4_dataform_output.user_profile_360`
WHERE ARRAY_LENGTH(top_purchased_categories) > 0
ORDER BY total_revenue DESC
LIMIT 100;
```

## Data Schema

### GA4 BigQuery Export Schema Compatibility
This implementation uses the latest GA4 BigQuery export schema including:
- Native `session_traffic_source_last_click` struct
- `collected_traffic_source` with enhanced campaign tracking
- Cross-channel attribution fields
- Enhanced ecommerce fields (`ecommerce.purchase_revenue`, `items` array)
- Device and geo structs with detailed breakdowns

### CRM Integration
The `src_crm_customers` table generates test data. In production:
1. Replace this table with your actual CRM data source
2. Ensure `user_pseudo_id` or `user_id` fields exist for joining
3. Adapt the schema to match your CRM system

## Extensibility

### Adding Custom Metrics
To add custom behavioral metrics:

1. Edit `int_user_behavior_metrics.sqlx`
2. Add new CTE for your metric calculation
3. Include in final SELECT statement
4. Update `user_profile_360.sqlx` to include the new fields

### Adding Custom Segments
To add custom RFM segments:

1. Edit `int_user_rfm_analysis.sqlx`
2. Modify the CASE statement in `rfm_segments` CTE
3. Add new segment descriptions
4. Update recommended actions in `user_profile_360.sqlx`

## Best Practices

1. **Incremental Updates**: Consider converting output tables to incremental for better performance
2. **Date Filters**: Adjust the 365-day lookback window in `int_user_aggregation` based on your needs
3. **CRM Sync**: Schedule regular CRM data updates to keep profiles fresh
4. **Partitioning**: Tables are optimized with appropriate partitioning and clustering
5. **Profile Completeness**: Monitor `profile_completeness_score` to identify data gaps

## Performance Considerations

- **Clustering**: All tables are clustered by `unified_user_id` for efficient queries
- **Partitioning**: Event-based tables use date partitioning
- **Lookback Windows**: Default 365 days; adjust based on data volume and requirements
- **Array Aggregations**: Limited to top 10 items to control output size

## Maintenance

### Regular Tasks
1. Monitor profile_completeness_score trends
2. Validate CRM data join rates
3. Review segment distributions
4. Update RFM thresholds based on business changes
5. Refresh test CRM data as needed

### Troubleshooting
- **Low join rates**: Check user_pseudo_id matching between GA4 and CRM
- **Empty segments**: Verify purchase events are being captured
- **Performance issues**: Consider reducing lookback windows or adding date filters

## License
Copyright 2024 Google LLC - Licensed under Apache 2.0
