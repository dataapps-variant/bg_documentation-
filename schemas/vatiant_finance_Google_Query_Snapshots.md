# Dataset: vatiant_finance_Google_Query_Snapshots
*Generated: 2025-11-29 13:28:55*
---
## Summary
- **Total Tables**: 0
- **Total Views**: 0
- **Total Rows**: 5,736,838
- **Total Size**: 935,718,869 bytes (0.87 GB)

---

# Tables & Views

- [Table: ad_performance-2025-09-11T13_45_57](#ad-performance-2025-09-11t13-45-57)
- [Table: ad_performance-2025-09-14T12_02_18](#ad-performance-2025-09-14t12-02-18)
- [Table: ad_performance-2025-09-20T18_24_12](#ad-performance-2025-09-20t18-24-12)
- [Table: ad_performance_snapshot](#ad-performance-snapshot)
- [Table: campaign_performance-2025-09-11T13_46_48](#campaign-performance-2025-09-11t13-46-48)
- [Table: campaign_performance-2025-09-14T12_03_21](#campaign-performance-2025-09-14t12-03-21)
- [Table: campaign_performance-2025-09-20T18_24_38](#campaign-performance-2025-09-20t18-24-38)
- [Table: campaign_performance_snapshot](#campaign-performance-snapshot)
- [Table: location_view-2025-09-11T13_46_27](#location-view-2025-09-11t13-46-27)
- [Table: location_view-2025-09-14T12_03_40](#location-view-2025-09-14t12-03-40)
- [Table: location_view-2025-09-20T18_24_50](#location-view-2025-09-20t18-24-50)
- [Table: location_view_snapshot](#location-view-snapshot)

## Table Name: ad_performance-2025-09-11T13_45_57 {#ad-performance-2025-09-11t13-45-57}
**Type**: SNAPSHOT  
**Rows**: 1,270,486  
**Size**: 206,635,325 bytes  
**Created**: 2025-09-11T08:16:15.521000+00:00  
**Modified**: 2025-09-11T08:16:15.521000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `ad_id` | INTEGER | REQUIRED |  |
| `adgroup_id` | INTEGER | REQUIRED |  |
| `event_date` | DATE | REQUIRED |  |
| `external_customer_id` | INTEGER | REQUIRED |  |
| `account_name` | STRING | NULLABLE |  |
| `campaign_id` | INTEGER | REQUIRED |  |
| `campaign_type` | STRING | NULLABLE |  |
| `final_url` | STRING | NULLABLE |  |
| `final_url_suffix` | STRING | NULLABLE |  |
| `cost` | FLOAT | NULLABLE |  |

---

## Table Name: ad_performance-2025-09-14T12_02_18 {#ad-performance-2025-09-14t12-02-18}
**Type**: SNAPSHOT  
**Rows**: 1,329,971  
**Size**: 216,521,344 bytes  
**Created**: 2025-09-14T06:33:15.548000+00:00  
**Modified**: 2025-09-14T06:33:15.548000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `ad_id` | INTEGER | REQUIRED |  |
| `adgroup_id` | INTEGER | REQUIRED |  |
| `event_date` | DATE | REQUIRED |  |
| `external_customer_id` | INTEGER | REQUIRED |  |
| `account_name` | STRING | NULLABLE |  |
| `campaign_id` | INTEGER | REQUIRED |  |
| `campaign_type` | STRING | NULLABLE |  |
| `final_url` | STRING | NULLABLE |  |
| `final_url_suffix` | STRING | NULLABLE |  |
| `cost` | FLOAT | NULLABLE |  |

---

## Table Name: ad_performance-2025-09-20T18_24_12 {#ad-performance-2025-09-20t18-24-12}
**Type**: SNAPSHOT  
**Rows**: 1,363,514  
**Size**: 222,054,771 bytes  
**Created**: 2025-09-20T12:54:37.075000+00:00  
**Modified**: 2025-09-20T12:54:37.075000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `ad_id` | INTEGER | REQUIRED |  |
| `adgroup_id` | INTEGER | REQUIRED |  |
| `event_date` | DATE | REQUIRED |  |
| `external_customer_id` | INTEGER | REQUIRED |  |
| `account_name` | STRING | NULLABLE |  |
| `campaign_id` | INTEGER | REQUIRED |  |
| `campaign_type` | STRING | NULLABLE |  |
| `final_url` | STRING | NULLABLE |  |
| `final_url_suffix` | STRING | NULLABLE |  |
| `cost` | FLOAT | NULLABLE |  |

---

## Table Name: ad_performance_snapshot {#ad-performance-snapshot}
**Type**: SNAPSHOT  
**Rows**: 1,755,698  
**Size**: 287,738,077 bytes  
**Created**: 2025-11-29T07:00:05.836000+00:00  
**Modified**: 2025-11-29T07:00:05.836000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `ad_id` | INTEGER | REQUIRED |  |
| `adgroup_id` | INTEGER | REQUIRED |  |
| `event_date` | DATE | REQUIRED |  |
| `external_customer_id` | INTEGER | REQUIRED |  |
| `account_name` | STRING | NULLABLE |  |
| `campaign_id` | INTEGER | REQUIRED |  |
| `campaign_type` | STRING | NULLABLE |  |
| `final_url` | STRING | NULLABLE |  |
| `final_url_suffix` | STRING | NULLABLE |  |
| `cost` | FLOAT | NULLABLE |  |

---

## Table Name: campaign_performance-2025-09-11T13_46_48 {#campaign-performance-2025-09-11t13-46-48}
**Type**: SNAPSHOT  
**Rows**: 3,812  
**Size**: 653,544 bytes  
**Created**: 2025-09-11T08:17:47.547000+00:00  
**Modified**: 2025-09-11T08:17:47.547000+00:00  
**Partitioned by**: event_date  
**Clustered by**: external_customer_id, campaign_id  

**Description**: Stores daily performance metrics for Google Ads asset groups, partitioned by day and clustered by customer and campaign.

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `event_date` | DATE | REQUIRED | The date of the metrics (YYYY-MM-DD). |
| `external_customer_id` | INTEGER | REQUIRED | The Google Ads customer ID. |
| `account_name` | STRING | NULLABLE | The descriptive name of the Google Ads account. |
| `campaign_id` | INTEGER | REQUIRED | The ID of the campaign containing the asset group. |
| `campaign_type` | STRING | NULLABLE | The advertising channel type of the campaign, e.g., 'PERFORMANCE_MAX'. |
| `final_url_suffix` | STRING | NULLABLE | The final URL suffix configured at the campaign level. |
| `asset_group_id` | INTEGER | REQUIRED | The ID of the asset group. |
| `asset_group_name` | STRING | NULLABLE | The name of the asset group. |
| `asset_group_final_urls` | STRING | NULLABLE | A list of final URLs specified in the asset group. |
| `cost` | FLOAT | NULLABLE | The total cost in the account's local currency. |

---

## Table Name: campaign_performance-2025-09-14T12_03_21 {#campaign-performance-2025-09-14t12-03-21}
**Type**: SNAPSHOT  
**Rows**: 3,872  
**Size**: 664,572 bytes  
**Created**: 2025-09-14T06:34:08.527000+00:00  
**Modified**: 2025-09-14T06:34:08.527000+00:00  
**Partitioned by**: event_date  
**Clustered by**: external_customer_id, campaign_id  

**Description**: Stores daily performance metrics for Google Ads asset groups, partitioned by day and clustered by customer and campaign.

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `event_date` | DATE | REQUIRED | The date of the metrics (YYYY-MM-DD). |
| `external_customer_id` | INTEGER | REQUIRED | The Google Ads customer ID. |
| `account_name` | STRING | NULLABLE | The descriptive name of the Google Ads account. |
| `campaign_id` | INTEGER | REQUIRED | The ID of the campaign containing the asset group. |
| `campaign_type` | STRING | NULLABLE | The advertising channel type of the campaign, e.g., 'PERFORMANCE_MAX'. |
| `final_url_suffix` | STRING | NULLABLE | The final URL suffix configured at the campaign level. |
| `asset_group_id` | INTEGER | REQUIRED | The ID of the asset group. |
| `asset_group_name` | STRING | NULLABLE | The name of the asset group. |
| `asset_group_final_urls` | STRING | NULLABLE | A list of final URLs specified in the asset group. |
| `cost` | FLOAT | NULLABLE | The total cost in the account's local currency. |

---

## Table Name: campaign_performance-2025-09-20T18_24_38 {#campaign-performance-2025-09-20t18-24-38}
**Type**: SNAPSHOT  
**Rows**: 3,907  
**Size**: 671,005 bytes  
**Created**: 2025-09-20T12:55:25.481000+00:00  
**Modified**: 2025-09-20T12:55:25.481000+00:00  
**Partitioned by**: event_date  
**Clustered by**: external_customer_id, campaign_id  

**Description**: Stores daily performance metrics for Google Ads asset groups, partitioned by day and clustered by customer and campaign.

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `event_date` | DATE | REQUIRED | The date of the metrics (YYYY-MM-DD). |
| `external_customer_id` | INTEGER | REQUIRED | The Google Ads customer ID. |
| `account_name` | STRING | NULLABLE | The descriptive name of the Google Ads account. |
| `campaign_id` | INTEGER | REQUIRED | The ID of the campaign containing the asset group. |
| `campaign_type` | STRING | NULLABLE | The advertising channel type of the campaign, e.g., 'PERFORMANCE_MAX'. |
| `final_url_suffix` | STRING | NULLABLE | The final URL suffix configured at the campaign level. |
| `asset_group_id` | INTEGER | REQUIRED | The ID of the asset group. |
| `asset_group_name` | STRING | NULLABLE | The name of the asset group. |
| `asset_group_final_urls` | STRING | NULLABLE | A list of final URLs specified in the asset group. |
| `cost` | FLOAT | NULLABLE | The total cost in the account's local currency. |

---

## Table Name: campaign_performance_snapshot {#campaign-performance-snapshot}
**Type**: SNAPSHOT  
**Rows**: 4,236  
**Size**: 732,605 bytes  
**Created**: 2025-11-29T07:00:55.794000+00:00  
**Modified**: 2025-11-29T07:00:55.794000+00:00  
**Partitioned by**: event_date  
**Clustered by**: external_customer_id, campaign_id  

**Description**: Stores daily performance metrics for Google Ads asset groups, partitioned by day and clustered by customer and campaign.

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `event_date` | DATE | REQUIRED | The date of the metrics (YYYY-MM-DD). |
| `external_customer_id` | INTEGER | REQUIRED | The Google Ads customer ID. |
| `account_name` | STRING | NULLABLE | The descriptive name of the Google Ads account. |
| `campaign_id` | INTEGER | REQUIRED | The ID of the campaign containing the asset group. |
| `campaign_type` | STRING | NULLABLE | The advertising channel type of the campaign, e.g., 'PERFORMANCE_MAX'. |
| `final_url_suffix` | STRING | NULLABLE | The final URL suffix configured at the campaign level. |
| `asset_group_id` | INTEGER | REQUIRED | The ID of the asset group. |
| `asset_group_name` | STRING | NULLABLE | The name of the asset group. |
| `asset_group_final_urls` | STRING | NULLABLE | A list of final URLs specified in the asset group. |
| `cost` | FLOAT | NULLABLE | The total cost in the account's local currency. |

---

## Table Name: location_view-2025-09-11T13_46_27 {#location-view-2025-09-11t13-46-27}
**Type**: SNAPSHOT  
**Rows**: 329  
**Size**: 11,689 bytes  
**Created**: 2025-09-11T08:16:35.494000+00:00  
**Modified**: 2025-09-11T08:16:35.494000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `external_customer_id` | INTEGER | NULLABLE |  |
| `account_name` | STRING | NULLABLE |  |
| `campaign_id` | INTEGER | NULLABLE |  |
| `targeted_location_id` | STRING | NULLABLE |  |

---

## Table Name: location_view-2025-09-14T12_03_40 {#location-view-2025-09-14t12-03-40}
**Type**: SNAPSHOT  
**Rows**: 329  
**Size**: 11,689 bytes  
**Created**: 2025-09-14T06:33:52.270000+00:00  
**Modified**: 2025-09-14T06:33:52.270000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `external_customer_id` | INTEGER | NULLABLE |  |
| `account_name` | STRING | NULLABLE |  |
| `campaign_id` | INTEGER | NULLABLE |  |
| `targeted_location_id` | STRING | NULLABLE |  |

---

## Table Name: location_view-2025-09-20T18_24_50 {#location-view-2025-09-20t18-24-50}
**Type**: SNAPSHOT  
**Rows**: 332  
**Size**: 11,796 bytes  
**Created**: 2025-09-20T12:55:10.893000+00:00  
**Modified**: 2025-09-20T12:55:10.893000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `external_customer_id` | INTEGER | NULLABLE |  |
| `account_name` | STRING | NULLABLE |  |
| `campaign_id` | INTEGER | NULLABLE |  |
| `targeted_location_id` | STRING | NULLABLE |  |

---

## Table Name: location_view_snapshot {#location-view-snapshot}
**Type**: SNAPSHOT  
**Rows**: 352  
**Size**: 12,452 bytes  
**Created**: 2025-11-29T07:00:59.674000+00:00  
**Modified**: 2025-11-29T07:00:59.674000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `external_customer_id` | INTEGER | NULLABLE |  |
| `account_name` | STRING | NULLABLE |  |
| `campaign_id` | INTEGER | NULLABLE |  |
| `targeted_location_id` | STRING | NULLABLE |  |

---

