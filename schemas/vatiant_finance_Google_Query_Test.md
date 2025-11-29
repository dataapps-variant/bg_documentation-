# Dataset: vatiant_finance_Google_Query_Test
*Generated: 2025-11-29 13:28:56*
---
## Summary
- **Total Tables**: 3
- **Total Views**: 3
- **Total Rows**: 1,760,286
- **Total Size**: 288,483,134 bytes (0.27 GB)

---

# Tables & Views

- [View: Google_Ads_final_spend](#google-ads-final-spend)
- [View: Google_campaigns_final_spend](#google-campaigns-final-spend)
- [View: Google_merged_final_spend](#google-merged-final-spend)
- [Table: ad_performance](#ad-performance)
- [Table: campaign_performance](#campaign-performance)
- [Table: location_view](#location-view)

## View Name: Google_Ads_final_spend {#google-ads-final-spend}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-09T06:09:49.419000+00:00  
**Modified**: 2025-09-09T06:09:49.419000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Channel_name` | STRING | NULLABLE |  |
| `Date` | DATE | NULLABLE |  |
| `Channel_type` | STRING | NULLABLE |  |
| `Channel_code` | STRING | NULLABLE |  |
| `App_name` | STRING | NULLABLE |  |
| `Final_URL_suffix_AFID` | STRING | NULLABLE |  |
| `Country` | STRING | NULLABLE |  |
| `Amount` | FLOAT | NULLABLE |  |
| `Source` | STRING | NULLABLE |  |

---

## View Name: Google_campaigns_final_spend {#google-campaigns-final-spend}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-10-03T12:00:32.953000+00:00  
**Modified**: 2025-10-03T12:00:32.953000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Channel_name` | STRING | NULLABLE |  |
| `Date` | DATE | NULLABLE |  |
| `Channel_type` | STRING | NULLABLE |  |
| `Channel_code` | STRING | NULLABLE |  |
| `App_name` | STRING | NULLABLE |  |
| `Final_URL_suffix_AFID` | STRING | NULLABLE |  |
| `Country` | STRING | NULLABLE |  |
| `Amount` | FLOAT | NULLABLE |  |
| `Source` | STRING | NULLABLE |  |

---

## View Name: Google_merged_final_spend {#google-merged-final-spend}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-01T05:38:47.866000+00:00  
**Modified**: 2025-09-01T05:38:47.866000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Channel_name` | STRING | NULLABLE |  |
| `Date` | DATE | NULLABLE |  |
| `Channel_type` | STRING | NULLABLE |  |
| `Channel_code` | STRING | NULLABLE |  |
| `App_name` | STRING | NULLABLE |  |
| `Final_URL_suffix_AFID` | STRING | NULLABLE |  |
| `Country` | STRING | NULLABLE |  |
| `Amount` | FLOAT | NULLABLE |  |
| `Source` | STRING | NULLABLE |  |

---

## Table Name: ad_performance {#ad-performance}
**Type**: TABLE  
**Rows**: 1,755,698  
**Size**: 287,738,077 bytes  
**Created**: 2025-09-02T09:20:49.988000+00:00  
**Modified**: 2025-11-29T05:30:13.463000+00:00  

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

## Table Name: campaign_performance {#campaign-performance}
**Type**: TABLE  
**Rows**: 4,236  
**Size**: 732,605 bytes  
**Created**: 2025-09-01T17:58:28.770000+00:00  
**Modified**: 2025-11-29T05:30:31.173000+00:00  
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

## Table Name: location_view {#location-view}
**Type**: TABLE  
**Rows**: 352  
**Size**: 12,452 bytes  
**Created**: 2025-08-31T13:32:59.888000+00:00  
**Modified**: 2025-11-29T05:30:27.714000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `external_customer_id` | INTEGER | NULLABLE |  |
| `account_name` | STRING | NULLABLE |  |
| `campaign_id` | INTEGER | NULLABLE |  |
| `targeted_location_id` | STRING | NULLABLE |  |

---

