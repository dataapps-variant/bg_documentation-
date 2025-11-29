# Dataset: linkedin_ads_linkedin_ads
*Generated: 2025-11-29 13:28:41*
---
## Summary
- **Total Tables**: 2
- **Total Views**: 0
- **Total Rows**: 9,503
- **Total Size**: 2,234,820 bytes (0.00 GB)

---

# Tables & Views

- [Table: linkedin_ads__creative_report](#linkedin-ads--creative-report)
- [Table: linkedin_ads__url_report](#linkedin-ads--url-report)

## Table Name: linkedin_ads__creative_report {#linkedin-ads--creative-report}
**Type**: TABLE  
**Rows**: 9,503  
**Size**: 2,234,820 bytes  
**Created**: 2025-10-01T08:13:31.649000+00:00  
**Modified**: 2025-10-01T08:13:31.650000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `source_relation` | STRING | NULLABLE |  |
| `date_day` | TIMESTAMP | NULLABLE |  |
| `creative_id` | INTEGER | NULLABLE |  |
| `campaign_id` | INTEGER | NULLABLE |  |
| `campaign_name` | STRING | NULLABLE |  |
| `campaign_group_id` | INTEGER | NULLABLE |  |
| `campaign_group_name` | STRING | NULLABLE |  |
| `account_id` | INTEGER | NULLABLE |  |
| `account_name` | STRING | NULLABLE |  |
| `click_uri` | STRING | NULLABLE |  |
| `click_uri_type` | STRING | NULLABLE |  |
| `creative_status` | STRING | NULLABLE |  |
| `campaign_status` | STRING | NULLABLE |  |
| `campaign_group_status` | STRING | NULLABLE |  |
| `currency` | STRING | NULLABLE |  |
| `last_modified_at` | TIMESTAMP | NULLABLE |  |
| `created_at` | TIMESTAMP | NULLABLE |  |
| `total_conversions` | INTEGER | NULLABLE |  |
| `clicks` | INTEGER | NULLABLE |  |
| `impressions` | INTEGER | NULLABLE |  |
| `cost` | BIGNUMERIC | NULLABLE |  |
| `conversion_value_in_local_currency` | FLOAT | NULLABLE |  |
| `external_website_conversions` | INTEGER | NULLABLE |  |
| `one_click_leads` | INTEGER | NULLABLE |  |

---

## Table Name: linkedin_ads__url_report {#linkedin-ads--url-report}
**Type**: TABLE  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-10-01T08:13:39.314000+00:00  
**Modified**: 2025-10-01T08:13:39.315000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `source_relation` | STRING | NULLABLE |  |
| `date_day` | TIMESTAMP | NULLABLE |  |
| `click_uri` | STRING | NULLABLE |  |
| `click_uri_type` | STRING | NULLABLE |  |
| `base_url` | STRING | NULLABLE |  |
| `url_host` | STRING | NULLABLE |  |
| `url_path` | STRING | NULLABLE |  |
| `utm_source` | STRING | NULLABLE |  |
| `utm_medium` | STRING | NULLABLE |  |
| `utm_campaign` | STRING | NULLABLE |  |
| `utm_content` | STRING | NULLABLE |  |
| `utm_term` | STRING | NULLABLE |  |
| `creative_id` | INTEGER | NULLABLE |  |
| `campaign_id` | INTEGER | NULLABLE |  |
| `campaign_name` | STRING | NULLABLE |  |
| `campaign_group_id` | INTEGER | NULLABLE |  |
| `campaign_group_name` | STRING | NULLABLE |  |
| `account_id` | INTEGER | NULLABLE |  |
| `account_name` | STRING | NULLABLE |  |
| `currency` | STRING | NULLABLE |  |
| `total_conversions` | INTEGER | NULLABLE |  |
| `clicks` | INTEGER | NULLABLE |  |
| `impressions` | INTEGER | NULLABLE |  |
| `cost` | BIGNUMERIC | NULLABLE |  |
| `conversion_value_in_local_currency` | FLOAT | NULLABLE |  |
| `external_website_conversions` | INTEGER | NULLABLE |  |
| `one_click_leads` | INTEGER | NULLABLE |  |

---

