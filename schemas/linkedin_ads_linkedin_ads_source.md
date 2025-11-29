# Dataset: linkedin_ads_linkedin_ads_source
*Generated: 2025-11-29 13:28:42*
---
## Summary
- **Total Tables**: 5
- **Total Views**: 5
- **Total Rows**: 9,577
- **Total Size**: 849,007 bytes (0.00 GB)

---

# Tables & Views

- [Table: stg_linkedin_ads__account_history](#stg-linkedin-ads--account-history)
- [View: stg_linkedin_ads__account_history_tmp](#stg-linkedin-ads--account-history-tmp)
- [Table: stg_linkedin_ads__ad_analytics_by_creative](#stg-linkedin-ads--ad-analytics-by-creative)
- [View: stg_linkedin_ads__ad_analytics_by_creative_tmp](#stg-linkedin-ads--ad-analytics-by-creative-tmp)
- [Table: stg_linkedin_ads__campaign_group_history](#stg-linkedin-ads--campaign-group-history)
- [View: stg_linkedin_ads__campaign_group_history_tmp](#stg-linkedin-ads--campaign-group-history-tmp)
- [Table: stg_linkedin_ads__campaign_history](#stg-linkedin-ads--campaign-history)
- [View: stg_linkedin_ads__campaign_history_tmp](#stg-linkedin-ads--campaign-history-tmp)
- [Table: stg_linkedin_ads__creative_history](#stg-linkedin-ads--creative-history)
- [View: stg_linkedin_ads__creative_history_tmp](#stg-linkedin-ads--creative-history-tmp)

## Table Name: stg_linkedin_ads__account_history {#stg-linkedin-ads--account-history}
**Type**: TABLE  
**Rows**: 1  
**Size**: 77 bytes  
**Created**: 2025-10-01T08:13:21.958000+00:00  
**Modified**: 2025-10-01T08:13:21.959000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `source_relation` | STRING | NULLABLE |  |
| `account_id` | INTEGER | NULLABLE |  |
| `account_name` | STRING | NULLABLE |  |
| `currency` | STRING | NULLABLE |  |
| `version_tag` | NUMERIC | NULLABLE |  |
| `status` | STRING | NULLABLE |  |
| `type` | STRING | NULLABLE |  |
| `last_modified_at` | TIMESTAMP | NULLABLE |  |
| `created_at` | TIMESTAMP | NULLABLE |  |
| `is_latest_version` | BOOLEAN | NULLABLE |  |

---

## View Name: stg_linkedin_ads__account_history_tmp {#stg-linkedin-ads--account-history-tmp}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-10-01T08:13:18.352000+00:00  
**Modified**: 2025-10-01T08:13:18.352000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `id` | INTEGER | NULLABLE |  |
| `last_modified_time` | TIMESTAMP | NULLABLE |  |
| `created_time` | TIMESTAMP | NULLABLE |  |
| `notified_on_creative_approval` | BOOLEAN | NULLABLE |  |
| `notified_on_creative_rejection` | BOOLEAN | NULLABLE |  |
| `notified_on_campaign_optimization` | BOOLEAN | NULLABLE |  |
| `notified_on_end_of_campaign` | BOOLEAN | NULLABLE |  |
| `reference` | STRING | NULLABLE |  |
| `name` | STRING | NULLABLE |  |
| `currency` | STRING | NULLABLE |  |
| `status` | STRING | NULLABLE |  |
| `type` | STRING | NULLABLE |  |
| `version_tag` | STRING | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: stg_linkedin_ads__ad_analytics_by_creative {#stg-linkedin-ads--ad-analytics-by-creative}
**Type**: TABLE  
**Rows**: 9,503  
**Size**: 838,870 bytes  
**Created**: 2025-10-01T08:13:22.715000+00:00  
**Modified**: 2025-10-01T08:13:22.716000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `source_relation` | STRING | NULLABLE |  |
| `date_day` | TIMESTAMP | NULLABLE |  |
| `creative_id` | INTEGER | NULLABLE |  |
| `clicks` | INTEGER | NULLABLE |  |
| `impressions` | INTEGER | NULLABLE |  |
| `cost` | BIGNUMERIC | NULLABLE |  |
| `conversion_value_in_local_currency` | FLOAT | NULLABLE |  |
| `external_website_conversions` | INTEGER | NULLABLE |  |
| `one_click_leads` | INTEGER | NULLABLE |  |

---

## View Name: stg_linkedin_ads__ad_analytics_by_creative_tmp {#stg-linkedin-ads--ad-analytics-by-creative-tmp}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-10-01T08:13:18.460000+00:00  
**Modified**: 2025-10-01T08:13:18.460000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `creative_id` | INTEGER | NULLABLE |  |
| `day` | TIMESTAMP | NULLABLE |  |
| `action_clicks` | INTEGER | NULLABLE |  |
| `ad_unit_clicks` | INTEGER | NULLABLE |  |
| `approximate_member_reach` | INTEGER | NULLABLE |  |
| `card_clicks` | INTEGER | NULLABLE |  |
| `card_impressions` | INTEGER | NULLABLE |  |
| `clicks` | INTEGER | NULLABLE |  |
| `comment_likes` | INTEGER | NULLABLE |  |
| `comments` | INTEGER | NULLABLE |  |
| `company_page_clicks` | INTEGER | NULLABLE |  |
| `conversion_value_in_local_currency` | BIGNUMERIC | NULLABLE |  |
| `cost_in_local_currency` | BIGNUMERIC | NULLABLE |  |
| `cost_in_usd` | BIGNUMERIC | NULLABLE |  |
| `external_website_conversions` | INTEGER | NULLABLE |  |
| `external_website_post_click_conversions` | INTEGER | NULLABLE |  |
| `external_website_post_view_conversions` | INTEGER | NULLABLE |  |
| `follows` | INTEGER | NULLABLE |  |
| `full_screen_plays` | INTEGER | NULLABLE |  |
| `impressions` | INTEGER | NULLABLE |  |
| `landing_page_clicks` | INTEGER | NULLABLE |  |
| `lead_generation_mail_contact_info_shares` | INTEGER | NULLABLE |  |
| `lead_generation_mail_interested_clicks` | INTEGER | NULLABLE |  |
| `likes` | INTEGER | NULLABLE |  |
| `one_click_lead_form_opens` | INTEGER | NULLABLE |  |
| `one_click_leads` | INTEGER | NULLABLE |  |
| `opens` | INTEGER | NULLABLE |  |
| `other_engagements` | INTEGER | NULLABLE |  |
| `sends` | INTEGER | NULLABLE |  |
| `shares` | INTEGER | NULLABLE |  |
| `text_url_clicks` | INTEGER | NULLABLE |  |
| `total_engagements` | INTEGER | NULLABLE |  |
| `video_completions` | INTEGER | NULLABLE |  |
| `video_first_quartile_completions` | INTEGER | NULLABLE |  |
| `video_midpoint_completions` | INTEGER | NULLABLE |  |
| `video_third_quartile_completions` | INTEGER | NULLABLE |  |
| `video_starts` | INTEGER | NULLABLE |  |
| `video_views` | INTEGER | NULLABLE |  |
| `viral_card_clicks` | INTEGER | NULLABLE |  |
| `viral_card_impressions` | INTEGER | NULLABLE |  |
| `viral_clicks` | INTEGER | NULLABLE |  |
| `viral_comment_likes` | INTEGER | NULLABLE |  |
| `viral_comments` | INTEGER | NULLABLE |  |
| `viral_company_page_clicks` | INTEGER | NULLABLE |  |
| `viral_external_website_conversions` | INTEGER | NULLABLE |  |
| `viral_external_website_post_click_conversions` | INTEGER | NULLABLE |  |
| `viral_external_website_post_view_conversions` | INTEGER | NULLABLE |  |
| `viral_follows` | INTEGER | NULLABLE |  |
| `viral_full_screen_plays` | INTEGER | NULLABLE |  |
| `viral_impressions` | INTEGER | NULLABLE |  |
| `viral_landing_page_clicks` | INTEGER | NULLABLE |  |
| `viral_likes` | INTEGER | NULLABLE |  |
| `viral_one_click_lead_form_opens` | INTEGER | NULLABLE |  |
| `viral_one_click_leads` | INTEGER | NULLABLE |  |
| `viral_other_engagements` | INTEGER | NULLABLE |  |
| `viral_shares` | INTEGER | NULLABLE |  |
| `viral_total_engagements` | INTEGER | NULLABLE |  |
| `viral_video_completions` | INTEGER | NULLABLE |  |
| `viral_video_first_quartile_completions` | INTEGER | NULLABLE |  |
| `viral_video_midpoint_completions` | INTEGER | NULLABLE |  |
| `viral_video_starts` | INTEGER | NULLABLE |  |
| `viral_video_third_quartile_completions` | INTEGER | NULLABLE |  |
| `viral_video_views` | INTEGER | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: stg_linkedin_ads__campaign_group_history {#stg-linkedin-ads--campaign-group-history}
**Type**: TABLE  
**Rows**: 3  
**Size**: 239 bytes  
**Created**: 2025-10-01T08:13:22.450000+00:00  
**Modified**: 2025-10-01T08:13:22.451000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `source_relation` | STRING | NULLABLE |  |
| `campaign_group_id` | INTEGER | NULLABLE |  |
| `campaign_group_name` | STRING | NULLABLE |  |
| `account_id` | INTEGER | NULLABLE |  |
| `status` | STRING | NULLABLE |  |
| `is_backfilled` | BOOLEAN | NULLABLE |  |
| `run_schedule_start_at` | TIMESTAMP | NULLABLE |  |
| `run_schedule_end_at` | TIMESTAMP | NULLABLE |  |
| `last_modified_at` | TIMESTAMP | NULLABLE |  |
| `created_at` | TIMESTAMP | NULLABLE |  |
| `is_latest_version` | BOOLEAN | NULLABLE |  |

---

## View Name: stg_linkedin_ads__campaign_group_history_tmp {#stg-linkedin-ads--campaign-group-history-tmp}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-10-01T08:13:18.380000+00:00  
**Modified**: 2025-10-01T08:13:18.380000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `id` | INTEGER | NULLABLE |  |
| `last_modified_time` | TIMESTAMP | NULLABLE |  |
| `created_time` | TIMESTAMP | NULLABLE |  |
| `name` | STRING | NULLABLE |  |
| `backfilled` | BOOLEAN | NULLABLE |  |
| `status` | STRING | NULLABLE |  |
| `run_schedule_start` | TIMESTAMP | NULLABLE |  |
| `run_schedule_end` | TIMESTAMP | NULLABLE |  |
| `account_id` | INTEGER | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: stg_linkedin_ads__campaign_history {#stg-linkedin-ads--campaign-history}
**Type**: TABLE  
**Rows**: 35  
**Size**: 8,316 bytes  
**Created**: 2025-10-01T08:13:23.185000+00:00  
**Modified**: 2025-10-01T08:13:23.186000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `source_relation` | STRING | NULLABLE |  |
| `campaign_id` | INTEGER | NULLABLE |  |
| `campaign_name` | STRING | NULLABLE |  |
| `version_tag` | NUMERIC | NULLABLE |  |
| `campaign_group_id` | INTEGER | NULLABLE |  |
| `account_id` | INTEGER | NULLABLE |  |
| `status` | STRING | NULLABLE |  |
| `type` | STRING | NULLABLE |  |
| `cost_type` | STRING | NULLABLE |  |
| `creative_selection` | STRING | NULLABLE |  |
| `daily_budget_amount` | FLOAT | NULLABLE |  |
| `daily_budget_currency_code` | STRING | NULLABLE |  |
| `unit_cost_amount` | FLOAT | NULLABLE |  |
| `unit_cost_currency_code` | STRING | NULLABLE |  |
| `format` | STRING | NULLABLE |  |
| `locale_country` | STRING | NULLABLE |  |
| `locale_language` | STRING | NULLABLE |  |
| `objective_type` | STRING | NULLABLE |  |
| `optimization_target_type` | STRING | NULLABLE |  |
| `is_audience_expansion_enabled` | BOOLEAN | NULLABLE |  |
| `is_offsite_delivery_enabled` | BOOLEAN | NULLABLE |  |
| `run_schedule_start_at` | TIMESTAMP | NULLABLE |  |
| `run_schedule_end_at` | TIMESTAMP | NULLABLE |  |
| `last_modified_at` | TIMESTAMP | NULLABLE |  |
| `created_at` | TIMESTAMP | NULLABLE |  |
| `is_latest_version` | BOOLEAN | NULLABLE |  |

---

## View Name: stg_linkedin_ads__campaign_history_tmp {#stg-linkedin-ads--campaign-history-tmp}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-10-01T08:13:18.441000+00:00  
**Modified**: 2025-10-01T08:13:18.441000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `id` | INTEGER | NULLABLE |  |
| `last_modified_time` | TIMESTAMP | NULLABLE |  |
| `created_time` | TIMESTAMP | NULLABLE |  |
| `type` | STRING | NULLABLE |  |
| `objective_type` | STRING | NULLABLE |  |
| `associated_entity` | STRING | NULLABLE |  |
| `optimization_target_type` | STRING | NULLABLE |  |
| `cost_type` | STRING | NULLABLE |  |
| `creative_selection` | STRING | NULLABLE |  |
| `name` | STRING | NULLABLE |  |
| `offsite_delivery_enabled` | BOOLEAN | NULLABLE |  |
| `audience_expansion_enabled` | BOOLEAN | NULLABLE |  |
| `status` | STRING | NULLABLE |  |
| `format` | STRING | NULLABLE |  |
| `locale_country` | STRING | NULLABLE |  |
| `locale_language` | STRING | NULLABLE |  |
| `run_schedule_start` | TIMESTAMP | NULLABLE |  |
| `run_schedule_end` | TIMESTAMP | NULLABLE |  |
| `version_tag` | STRING | NULLABLE |  |
| `daily_budget_amount` | FLOAT | NULLABLE |  |
| `daily_budget_currency_code` | STRING | NULLABLE |  |
| `unit_cost_amount` | FLOAT | NULLABLE |  |
| `unit_cost_currency_code` | STRING | NULLABLE |  |
| `campaign_group_id` | INTEGER | NULLABLE |  |
| `account_id` | INTEGER | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: stg_linkedin_ads__creative_history {#stg-linkedin-ads--creative-history}
**Type**: TABLE  
**Rows**: 35  
**Size**: 1,505 bytes  
**Created**: 2025-10-01T08:13:28.237000+00:00  
**Modified**: 2025-10-01T08:13:28.238000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `source_relation` | STRING | NULLABLE |  |
| `creative_id` | INTEGER | NULLABLE |  |
| `campaign_id` | INTEGER | NULLABLE |  |
| `status` | STRING | NULLABLE |  |
| `click_uri` | STRING | NULLABLE |  |
| `last_modified_at` | TIMESTAMP | NULLABLE |  |
| `created_at` | TIMESTAMP | NULLABLE |  |
| `click_uri_type` | STRING | NULLABLE |  |
| `is_latest_version` | BOOLEAN | NULLABLE |  |
| `base_url` | STRING | NULLABLE |  |
| `url_host` | STRING | NULLABLE |  |
| `url_path` | STRING | NULLABLE |  |
| `utm_source` | STRING | NULLABLE |  |
| `utm_medium` | STRING | NULLABLE |  |
| `utm_campaign` | STRING | NULLABLE |  |
| `utm_content` | STRING | NULLABLE |  |
| `utm_term` | STRING | NULLABLE |  |

---

## View Name: stg_linkedin_ads__creative_history_tmp {#stg-linkedin-ads--creative-history-tmp}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-10-01T08:13:20.198000+00:00  
**Modified**: 2025-10-01T08:13:20.198000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `id` | INTEGER | NULLABLE |  |
| `last_modified_at` | TIMESTAMP | NULLABLE |  |
| `name` | STRING | NULLABLE |  |
| `reference` | STRING | NULLABLE |  |
| `follower_logo` | STRING | NULLABLE |  |
| `follower_show_member_profile_photo` | BOOLEAN | NULLABLE |  |
| `follower_organization_name` | STRING | NULLABLE |  |
| `follower_call_to_action` | STRING | NULLABLE |  |
| `text_ad_description` | STRING | NULLABLE |  |
| `text_ad_headline` | STRING | NULLABLE |  |
| `text_ad_image` | STRING | NULLABLE |  |
| `text_ad_landing_page` | STRING | NULLABLE |  |
| `jobs_organization_name` | STRING | NULLABLE |  |
| `jobs_logo` | STRING | NULLABLE |  |
| `jobs_show_member_profile_photo` | BOOLEAN | NULLABLE |  |
| `spotlight_call_to_action` | STRING | NULLABLE |  |
| `spotlight_description` | STRING | NULLABLE |  |
| `spotlight_headline` | STRING | NULLABLE |  |
| `spotlight_landing_page` | STRING | NULLABLE |  |
| `spotlight_logo` | STRING | NULLABLE |  |
| `spotlight_organization_name` | STRING | NULLABLE |  |
| `spotlight_show_member_profile_photo` | BOOLEAN | NULLABLE |  |
| `document_ad_reference` | STRING | NULLABLE |  |
| `document_ad_gated_leadgen_preview_page_count` | INTEGER | NULLABLE |  |
| `event_ad_post` | STRING | NULLABLE |  |
| `event_ad_direct_sponsored_content` | BOOLEAN | NULLABLE |  |
| `event_ad_event` | INTEGER | NULLABLE |  |
| `event_ad_hide_preview_video` | BOOLEAN | NULLABLE |  |
| `created_at` | TIMESTAMP | NULLABLE |  |
| `created_by` | STRING | NULLABLE |  |
| `intended_status` | STRING | NULLABLE |  |
| `inline_content` | STRING | NULLABLE |  |
| `is_serving` | BOOLEAN | NULLABLE |  |
| `last_modified_by` | STRING | NULLABLE |  |
| `review_status` | STRING | NULLABLE |  |
| `campaign_id` | INTEGER | NULLABLE |  |
| `account_id` | INTEGER | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

