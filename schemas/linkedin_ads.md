# Dataset: linkedin_ads
*Generated: 2025-11-29 13:28:39*
---
## Summary
- **Total Tables**: 34
- **Total Views**: 0
- **Total Rows**: 255,553
- **Total Size**: 71,039,397 bytes (0.07 GB)

---

# Tables & Views

- [Table: account_history](#account-history)
- [Table: account_serving_status_history](#account-serving-status-history)
- [Table: account_user_history](#account-user-history)
- [Table: ad_analytics_by_campaign](#ad-analytics-by-campaign)
- [Table: ad_analytics_by_creative](#ad-analytics-by-creative)
- [Table: ad_analytics_by_creative_with_conversion_breakdown](#ad-analytics-by-creative-with-conversion-breakdown)
- [Table: ads_url](#ads-url)
- [Table: campaign_group_history](#campaign-group-history)
- [Table: campaign_group_serving_status_history](#campaign-group-serving-status-history)
- [Table: campaign_history](#campaign-history)
- [Table: campaign_serving_status_history](#campaign-serving-status-history)
- [Table: carousel_card](#carousel-card)
- [Table: content](#content)
- [Table: conversion_associated_campaign](#conversion-associated-campaign)
- [Table: conversion_history](#conversion-history)
- [Table: creative_history](#creative-history)
- [Table: creative_serving_status_history](#creative-serving-status-history)
- [Table: function](#function)
- [Table: geo](#geo)
- [Table: in_mail_content_history](#in-mail-content-history)
- [Table: industry](#industry)
- [Table: monthly_ad_analytics_by_member_company](#monthly-ad-analytics-by-member-company)
- [Table: monthly_ad_analytics_by_member_company_size](#monthly-ad-analytics-by-member-company-size)
- [Table: monthly_ad_analytics_by_member_country](#monthly-ad-analytics-by-member-country)
- [Table: monthly_ad_analytics_by_member_industry](#monthly-ad-analytics-by-member-industry)
- [Table: monthly_ad_analytics_by_member_job_function](#monthly-ad-analytics-by-member-job-function)
- [Table: monthly_ad_analytics_by_member_job_title](#monthly-ad-analytics-by-member-job-title)
- [Table: monthly_ad_analytics_by_member_region](#monthly-ad-analytics-by-member-region)
- [Table: monthly_ad_analytics_by_member_seniority](#monthly-ad-analytics-by-member-seniority)
- [Table: organization](#organization)
- [Table: post_history](#post-history)
- [Table: seniority](#seniority)
- [Table: targeting_criteria_include_history](#targeting-criteria-include-history)
- [Table: title](#title)

## Table Name: account_history {#account-history}
**Type**: TABLE  
**Rows**: 1  
**Size**: 104 bytes  
**Created**: 2025-09-19T07:19:37.333000+00:00  
**Modified**: 2025-10-01T08:12:16.584000+00:00  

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

## Table Name: account_serving_status_history {#account-serving-status-history}
**Type**: TABLE  
**Rows**: 1  
**Size**: 34 bytes  
**Created**: 2025-09-19T07:19:37.770000+00:00  
**Modified**: 2025-10-01T08:12:21.131000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `account_id` | INTEGER | NULLABLE |  |
| `account_last_modified_time` | TIMESTAMP | NULLABLE |  |
| `status` | STRING | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: account_user_history {#account-user-history}
**Type**: TABLE  
**Rows**: 1  
**Size**: 61 bytes  
**Created**: 2025-09-19T07:19:37.819000+00:00  
**Modified**: 2025-10-01T08:12:17.857000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `account_id` | INTEGER | NULLABLE |  |
| `id` | STRING | NULLABLE |  |
| `last_modified_time` | TIMESTAMP | NULLABLE |  |
| `role` | STRING | NULLABLE |  |
| `created_time` | TIMESTAMP | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: ad_analytics_by_campaign {#ad-analytics-by-campaign}
**Type**: TABLE  
**Rows**: 1,274  
**Size**: 653,784 bytes  
**Created**: 2025-09-19T07:19:31.136000+00:00  
**Modified**: 2025-10-01T08:12:18.275000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `campaign_id` | INTEGER | NULLABLE |  |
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

## Table Name: ad_analytics_by_creative {#ad-analytics-by-creative}
**Type**: TABLE  
**Rows**: 9,503  
**Size**: 4,062,608 bytes  
**Created**: 2025-09-19T07:19:30.334000+00:00  
**Modified**: 2025-10-01T08:12:15.451000+00:00  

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

## Table Name: ad_analytics_by_creative_with_conversion_breakdown {#ad-analytics-by-creative-with-conversion-breakdown}
**Type**: TABLE  
**Rows**: 4,175  
**Size**: 372,424 bytes  
**Created**: 2025-09-19T07:19:31.187000+00:00  
**Modified**: 2025-10-01T08:12:15.407000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `conversion_id` | INTEGER | NULLABLE |  |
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

## Table Name: ads_url {#ads-url}
**Type**: TABLE  
**Rows**: 35  
**Size**: 2,928 bytes  
**Created**: 2025-09-21T13:17:54.612000+00:00  
**Modified**: 2025-09-21T13:17:56.471000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `id` | INTEGER | NULLABLE |  |
| `name` | STRING | NULLABLE |  |
| `reference` | STRING | NULLABLE |  |
| `url` | STRING | NULLABLE |  |

---

## Table Name: campaign_group_history {#campaign-group-history}
**Type**: TABLE  
**Rows**: 3  
**Size**: 254 bytes  
**Created**: 2025-09-19T07:19:36.119000+00:00  
**Modified**: 2025-10-01T08:12:15.942000+00:00  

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

## Table Name: campaign_group_serving_status_history {#campaign-group-serving-status-history}
**Type**: TABLE  
**Rows**: 3  
**Size**: 102 bytes  
**Created**: 2025-09-19T07:19:36.949000+00:00  
**Modified**: 2025-10-01T08:12:21+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `campaign_group_id` | INTEGER | NULLABLE |  |
| `campaign_group_last_modified_time` | TIMESTAMP | NULLABLE |  |
| `status` | STRING | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: campaign_history {#campaign-history}
**Type**: TABLE  
**Rows**: 35  
**Size**: 9,164 bytes  
**Created**: 2025-09-19T07:19:34.812000+00:00  
**Modified**: 2025-10-01T08:12:17.808000+00:00  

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

## Table Name: campaign_serving_status_history {#campaign-serving-status-history}
**Type**: TABLE  
**Rows**: 35  
**Size**: 1,188 bytes  
**Created**: 2025-09-19T07:19:36.632000+00:00  
**Modified**: 2025-10-01T08:12:18.794000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `campaign_id` | INTEGER | NULLABLE |  |
| `campaign_last_modified_time` | TIMESTAMP | NULLABLE |  |
| `status` | STRING | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: carousel_card {#carousel-card}
**Type**: TABLE  
**Rows**: 50  
**Size**: 9,042 bytes  
**Created**: 2025-09-19T07:19:33.812000+00:00  
**Modified**: 2025-10-01T08:12:11.908000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `_fivetran_id` | STRING | NULLABLE |  |
| `media_id` | STRING | NULLABLE |  |
| `media_title` | STRING | NULLABLE |  |
| `media_alt_text` | STRING | NULLABLE |  |
| `type` | STRING | NULLABLE |  |
| `landing_page` | STRING | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: content {#content}
**Type**: TABLE  
**Rows**: 15  
**Size**: 2,670 bytes  
**Created**: 2025-09-19T07:19:34.565000+00:00  
**Modified**: 2025-10-01T08:12:10.756000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `_fivetran_id` | STRING | NULLABLE |  |
| `post_id` | STRING | NULLABLE |  |
| `article_description` | STRING | NULLABLE |  |
| `article_source` | STRING | NULLABLE |  |
| `article_thumbnail` | STRING | NULLABLE |  |
| `article_title` | STRING | NULLABLE |  |
| `article_thumbnail_alt_text` | STRING | NULLABLE |  |
| `carousel_id` | INTEGER | NULLABLE |  |
| `media_id` | STRING | NULLABLE |  |
| `media_title` | STRING | NULLABLE |  |
| `media_alt_text` | STRING | NULLABLE |  |
| `multi_image_alt_text` | STRING | NULLABLE |  |
| `poll_question` | STRING | NULLABLE |  |
| `poll_settings_duration` | STRING | NULLABLE |  |
| `poll_settings_vote_selection_type` | STRING | NULLABLE |  |
| `poll_settings_is_voter_visible_to_author` | BOOLEAN | NULLABLE |  |
| `poll_unique_voters_count` | INTEGER | NULLABLE |  |
| `reference_id` | STRING | NULLABLE |  |
| `type` | STRING | NULLABLE |  |
| `type_of_content` | STRING | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: conversion_associated_campaign {#conversion-associated-campaign}
**Type**: TABLE  
**Rows**: 5  
**Size**: 160 bytes  
**Created**: 2025-09-19T07:19:37.129000+00:00  
**Modified**: 2025-10-01T08:12:17.285000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `associated_at` | TIMESTAMP | NULLABLE |  |
| `campaign_id` | INTEGER | NULLABLE |  |
| `conversion_id` | INTEGER | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: conversion_history {#conversion-history}
**Type**: TABLE  
**Rows**: 3  
**Size**: 865 bytes  
**Created**: 2025-09-19T07:19:35.496000+00:00  
**Modified**: 2025-10-01T08:12:15.990000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `id` | INTEGER | NULLABLE |  |
| `attribution_type` | STRING | NULLABLE |  |
| `created` | TIMESTAMP | NULLABLE |  |
| `enabled` | BOOLEAN | NULLABLE |  |
| `image_pixel_tag` | STRING | NULLABLE |  |
| `latest_first_party_callback_at` | TIMESTAMP | NULLABLE |  |
| `last_callback_at` | TIMESTAMP | NULLABLE |  |
| `name` | STRING | NULLABLE |  |
| `post_click_attribution_window_size` | INTEGER | NULLABLE |  |
| `type` | STRING | NULLABLE |  |
| `value_currency_code` | STRING | NULLABLE |  |
| `value_amount` | FLOAT | NULLABLE |  |
| `view_through_attribution_window_size` | INTEGER | NULLABLE |  |
| `url_match_rule_expression` | JSON | NULLABLE |  |
| `last_modified` | TIMESTAMP | NULLABLE |  |
| `account_id` | INTEGER | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: creative_history {#creative-history}
**Type**: TABLE  
**Rows**: 35  
**Size**: 4,768 bytes  
**Created**: 2025-09-19T07:19:33.451000+00:00  
**Modified**: 2025-10-01T08:12:15.052000+00:00  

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

## Table Name: creative_serving_status_history {#creative-serving-status-history}
**Type**: TABLE  
**Rows**: 10  
**Size**: 420 bytes  
**Created**: 2025-09-19T07:19:35.629000+00:00  
**Modified**: 2025-10-01T08:12:20.807000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `creative_id` | INTEGER | NULLABLE |  |
| `creative_last_modified_time` | TIMESTAMP | NULLABLE |  |
| `status` | STRING | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: function {#function}
**Type**: TABLE  
**Rows**: 26  
**Size**: 871 bytes  
**Created**: 2025-09-19T07:19:35.151000+00:00  
**Modified**: 2025-10-01T08:12:14.543000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `id` | INTEGER | NULLABLE |  |
| `name` | STRING | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: geo {#geo}
**Type**: TABLE  
**Rows**: 599  
**Size**: 23,267 bytes  
**Created**: 2025-09-19T07:19:32.431000+00:00  
**Modified**: 2025-10-01T08:12:15.393000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `id` | INTEGER | NULLABLE |  |
| `value` | STRING | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: in_mail_content_history {#in-mail-content-history}
**Type**: TABLE  
**Rows**: 10  
**Size**: 13,694 bytes  
**Created**: 2025-09-19T07:19:32.790000+00:00  
**Modified**: 2025-10-01T08:12:17.859000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `id` | INTEGER | NULLABLE |  |
| `last_modified_at` | TIMESTAMP | NULLABLE |  |
| `last_modified_by` | STRING | NULLABLE |  |
| `creative_id` | INTEGER | NULLABLE |  |
| `html_body` | STRING | NULLABLE |  |
| `name` | STRING | NULLABLE |  |
| `account` | INTEGER | NULLABLE |  |
| `created_at` | TIMESTAMP | NULLABLE |  |
| `created_by` | STRING | NULLABLE |  |
| `sender` | STRING | NULLABLE |  |
| `sub_content_regularcall_to_action_text` | STRING | NULLABLE |  |
| `sub_content_regularcall_to_action_landing_page_url` | STRING | NULLABLE |  |
| `sub_content_regularright_rail_ad_picture` | STRING | NULLABLE |  |
| `sub_content_formcall_to_action_text` | STRING | NULLABLE |  |
| `sub_content_formright_rail_ad_picture` | STRING | NULLABLE |  |
| `sub_content_guided_repliessponsored_conversation` | STRING | NULLABLE |  |
| `sub_content_guided_repliesright_rail_ad_picture` | STRING | NULLABLE |  |
| `subject` | STRING | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: industry {#industry}
**Type**: TABLE  
**Rows**: 171  
**Size**: 7,520 bytes  
**Created**: 2025-09-19T07:19:33.269000+00:00  
**Modified**: 2025-10-01T08:12:13.444000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `id` | INTEGER | NULLABLE |  |
| `name` | STRING | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: monthly_ad_analytics_by_member_company {#monthly-ad-analytics-by-member-company}
**Type**: TABLE  
**Rows**: 85,358  
**Size**: 26,999,186 bytes  
**Created**: 2025-09-19T07:19:29.950000+00:00  
**Modified**: 2025-10-01T08:12:14.966000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `campaign_id` | INTEGER | NULLABLE |  |
| `member_organization` | INTEGER | NULLABLE |  |
| `month` | STRING | NULLABLE |  |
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

## Table Name: monthly_ad_analytics_by_member_company_size {#monthly-ad-analytics-by-member-company-size}
**Type**: TABLE  
**Rows**: 405  
**Size**: 186,838 bytes  
**Created**: 2025-09-19T07:19:32.530000+00:00  
**Modified**: 2025-10-01T08:12:12.981000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `campaign_id` | INTEGER | NULLABLE |  |
| `member_company_size` | STRING | NULLABLE |  |
| `month` | STRING | NULLABLE |  |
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

## Table Name: monthly_ad_analytics_by_member_country {#monthly-ad-analytics-by-member-country}
**Type**: TABLE  
**Rows**: 1,742  
**Size**: 596,550 bytes  
**Created**: 2025-09-19T07:19:32.191000+00:00  
**Modified**: 2025-10-01T08:12:16.046000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `campaign_id` | INTEGER | NULLABLE |  |
| `member_country` | INTEGER | NULLABLE |  |
| `month` | STRING | NULLABLE |  |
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

## Table Name: monthly_ad_analytics_by_member_industry {#monthly-ad-analytics-by-member-industry}
**Type**: TABLE  
**Rows**: 6,978  
**Size**: 2,539,054 bytes  
**Created**: 2025-09-19T07:19:30.418000+00:00  
**Modified**: 2025-10-01T08:12:13.741000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `campaign_id` | INTEGER | NULLABLE |  |
| `member_industry` | INTEGER | NULLABLE |  |
| `month` | STRING | NULLABLE |  |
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

## Table Name: monthly_ad_analytics_by_member_job_function {#monthly-ad-analytics-by-member-job-function}
**Type**: TABLE  
**Rows**: 1,169  
**Size**: 490,494 bytes  
**Created**: 2025-09-19T07:19:30.058000+00:00  
**Modified**: 2025-10-01T08:12:13.441000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `campaign_id` | INTEGER | NULLABLE |  |
| `member_job_function` | INTEGER | NULLABLE |  |
| `month` | STRING | NULLABLE |  |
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

## Table Name: monthly_ad_analytics_by_member_job_title {#monthly-ad-analytics-by-member-job-title}
**Type**: TABLE  
**Rows**: 65,502  
**Size**: 21,206,290 bytes  
**Created**: 2025-09-19T07:19:29.821000+00:00  
**Modified**: 2025-10-01T08:12:16.936000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `campaign_id` | INTEGER | NULLABLE |  |
| `member_job_title` | INTEGER | NULLABLE |  |
| `month` | STRING | NULLABLE |  |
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

## Table Name: monthly_ad_analytics_by_member_region {#monthly-ad-analytics-by-member-region}
**Type**: TABLE  
**Rows**: 10,412  
**Size**: 3,632,485 bytes  
**Created**: 2025-09-19T07:19:29.834000+00:00  
**Modified**: 2025-10-01T08:12:12.381000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `campaign_id` | INTEGER | NULLABLE |  |
| `member_region` | INTEGER | NULLABLE |  |
| `month` | STRING | NULLABLE |  |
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

## Table Name: monthly_ad_analytics_by_member_seniority {#monthly-ad-analytics-by-member-seniority}
**Type**: TABLE  
**Rows**: 450  
**Size**: 186,670 bytes  
**Created**: 2025-09-19T07:19:32.124000+00:00  
**Modified**: 2025-10-01T08:12:13.813000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `campaign_id` | INTEGER | NULLABLE |  |
| `member_seniority` | INTEGER | NULLABLE |  |
| `month` | STRING | NULLABLE |  |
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

## Table Name: organization {#organization}
**Type**: TABLE  
**Rows**: 42,009  
**Size**: 8,767,697 bytes  
**Created**: 2025-09-19T07:19:30.039000+00:00  
**Modified**: 2025-10-01T08:12:14.495000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `id` | INTEGER | NULLABLE |  |
| `default_locale_country` | STRING | NULLABLE |  |
| `default_locale_language` | STRING | NULLABLE |  |
| `description_localized` | JSON | NULLABLE |  |
| `description_preferred_locale_country` | STRING | NULLABLE |  |
| `description_preferred_locale_language` | STRING | NULLABLE |  |
| `name_localized` | JSON | NULLABLE |  |
| `name_preferred_locale_country` | STRING | NULLABLE |  |
| `name_preferred_locale_language` | STRING | NULLABLE |  |
| `website_localized` | JSON | NULLABLE |  |
| `website_preferred_locale_country` | STRING | NULLABLE |  |
| `website_preferred_locale_language` | STRING | NULLABLE |  |
| `logo_v_2_crop_info_height` | INTEGER | NULLABLE |  |
| `logo_v_2_crop_info_width` | INTEGER | NULLABLE |  |
| `logo_v_2_crop_info_x` | INTEGER | NULLABLE |  |
| `logo_v_2_crop_info_y` | INTEGER | NULLABLE |  |
| `logo_v_2_cropped` | STRING | NULLABLE |  |
| `logo_v_2_original` | STRING | NULLABLE |  |
| `staff_count_range` | STRING | NULLABLE |  |
| `organization_status` | STRING | NULLABLE |  |
| `organization_type` | STRING | NULLABLE |  |
| `primary_organization_type` | STRING | NULLABLE |  |
| `localized_description` | STRING | NULLABLE |  |
| `localized_name` | STRING | NULLABLE |  |
| `localized_website` | STRING | NULLABLE |  |
| `vanity_name` | STRING | NULLABLE |  |
| `version_tag` | STRING | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: post_history {#post-history}
**Type**: TABLE  
**Rows**: 15  
**Size**: 5,591 bytes  
**Created**: 2025-09-19T07:19:33.708000+00:00  
**Modified**: 2025-10-01T08:12:13.833000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `id` | STRING | NULLABLE |  |
| `last_modified_time` | TIMESTAMP | NULLABLE |  |
| `ad_context_dsc_ad_account` | STRING | NULLABLE |  |
| `ad_context_dsc_ad_type` | STRING | NULLABLE |  |
| `ad_context_dsc_name` | STRING | NULLABLE |  |
| `ad_context_dsc_status` | STRING | NULLABLE |  |
| `ad_context_is_dsc` | BOOLEAN | NULLABLE |  |
| `author` | STRING | NULLABLE |  |
| `commentary` | STRING | NULLABLE |  |
| `distribution_external_distribution_channels` | JSON | NULLABLE |  |
| `distribution_feed_distribution` | STRING | NULLABLE |  |
| `lifecycle_state_info_content_status` | STRING | NULLABLE |  |
| `lifecycle_state_info_is_edited_by_author` | BOOLEAN | NULLABLE |  |
| `lifecycle_state_info_review_status` | STRING | NULLABLE |  |
| `response_context_parent` | STRING | NULLABLE |  |
| `response_context_root` | STRING | NULLABLE |  |
| `type` | STRING | NULLABLE |  |
| `visibility` | STRING | NULLABLE |  |
| `container_entity` | STRING | NULLABLE |  |
| `content_landing_page` | STRING | NULLABLE |  |
| `content_call_to_action_label` | STRING | NULLABLE |  |
| `created_time` | TIMESTAMP | NULLABLE |  |
| `is_reshare_disabled_by_author` | BOOLEAN | NULLABLE |  |
| `lifecycle_state` | STRING | NULLABLE |  |
| `first_published_at` | TIMESTAMP | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: seniority {#seniority}
**Type**: TABLE  
**Rows**: 10  
**Size**: 237 bytes  
**Created**: 2025-09-19T07:19:35.747000+00:00  
**Modified**: 2025-10-01T08:12:13.502000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `id` | INTEGER | NULLABLE |  |
| `name` | STRING | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: targeting_criteria_include_history {#targeting-criteria-include-history}
**Type**: TABLE  
**Rows**: 127  
**Size**: 11,966 bytes  
**Created**: 2025-09-19T07:19:34.577000+00:00  
**Modified**: 2025-10-01T08:12:21.608000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `campaign_id` | INTEGER | NULLABLE |  |
| `campaign_last_modified_time` | TIMESTAMP | NULLABLE |  |
| `facet_name` | STRING | NULLABLE |  |
| `facet_value` | STRING | NULLABLE |  |
| `index` | INTEGER | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: title {#title}
**Type**: TABLE  
**Rows**: 25,386  
**Size**: 1,250,411 bytes  
**Created**: 2025-09-19T07:19:29.830000+00:00  
**Modified**: 2025-10-01T08:12:12.123000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `id` | INTEGER | NULLABLE |  |
| `name_localized` | JSON | NULLABLE |  |
| `name_preferred_locale_country` | STRING | NULLABLE |  |
| `name_preferred_locale_language` | STRING | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

