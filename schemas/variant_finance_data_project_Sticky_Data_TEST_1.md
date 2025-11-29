# Dataset: variant_finance_data_project_Sticky_Data_TEST_1
*Generated: 2025-11-29 13:28:53*
---
## Summary
- **Total Tables**: 4
- **Total Views**: 1
- **Total Rows**: 399,425
- **Total Size**: 740,612,811 bytes (0.69 GB)

---

# Tables & Views

- [Table: Dim_Gateway_API](#dim-gateway-api)
- [Table: MS_Ads_CL_GeographicPerformanceDailyReport](#ms-ads-cl-geographicperformancedailyreport)
- [Table: MS_Ads_JF_GeographicPerformanceDailyReport](#ms-ads-jf-geographicperformancedailyreport)
- [Table: Orders](#orders)
- [Table: Orders-2025-08-25T16_07_30](#orders-2025-08-25t16-07-30)
- [View: PD_API_V](#pd-api-v)

## Table Name: Dim_Gateway_API {#dim-gateway-api}
**Type**: TABLE  
**Rows**: 5  
**Size**: 85 bytes  
**Created**: 2025-08-28T06:24:33.933000+00:00  
**Modified**: 2025-08-28T06:24:33.933000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Entity_Name` | STRING | NULLABLE |  |
| `Gateway_ID` | INTEGER | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |

---

## Table Name: MS_Ads_CL_GeographicPerformanceDailyReport {#ms-ads-cl-geographicperformancedailyreport}
**Type**: TABLE  
**Rows**: 40  
**Size**: 4,360 bytes  
**Created**: 2025-08-28T12:37:42.185000+00:00  
**Modified**: 2025-08-28T12:37:49.789000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Date` | DATE | NULLABLE |  |
| `AccountId` | INTEGER | NULLABLE |  |
| `AccountName` | STRING | NULLABLE |  |
| `AccountNumber` | STRING | NULLABLE |  |
| `CampaignId` | INTEGER | NULLABLE |  |
| `CampaignName` | STRING | NULLABLE |  |
| `Country` | STRING | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: MS_Ads_JF_GeographicPerformanceDailyReport {#ms-ads-jf-geographicperformancedailyreport}
**Type**: TABLE  
**Rows**: 90  
**Size**: 9,030 bytes  
**Created**: 2025-08-28T12:46:27.373000+00:00  
**Modified**: 2025-08-28T12:46:34.497000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Date` | DATE | NULLABLE |  |
| `AccountId` | INTEGER | NULLABLE |  |
| `AccountName` | STRING | NULLABLE |  |
| `AccountNumber` | STRING | NULLABLE |  |
| `CampaignId` | INTEGER | NULLABLE |  |
| `CampaignName` | STRING | NULLABLE |  |
| `Country` | STRING | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: Orders {#orders}
**Type**: TABLE  
**Rows**: 199,645  
**Size**: 370,299,668 bytes  
**Created**: 2025-08-25T09:08:08.123000+00:00  
**Modified**: 2025-08-25T10:28:40.586000+00:00  
**Partitioned by**: _airbyte_extracted_at  
**Clustered by**: _airbyte_extracted_at  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `_airbyte_raw_id` | STRING | REQUIRED |  |
| `_airbyte_extracted_at` | TIMESTAMP | REQUIRED |  |
| `_airbyte_meta` | JSON | REQUIRED |  |
| `_airbyte_generation_id` | INTEGER | NULLABLE |  |
| `c1` | STRING | NULLABLE |  |
| `c2` | STRING | NULLABLE |  |
| `c3` | STRING | NULLABLE |  |
| `aid` | STRING | NULLABLE |  |
| `opt` | STRING | NULLABLE |  |
| `sid` | STRING | NULLABLE |  |
| `afid` | STRING | NULLABLE |  |
| `affid` | STRING | NULLABLE |  |
| `is_rma` | STRING | NULLABLE |  |
| `auth_id` | STRING | NULLABLE |  |
| `cc_type` | STRING | NULLABLE |  |
| `is_void` | STRING | NULLABLE |  |
| `on_hold` | STRING | NULLABLE |  |
| `prd_sku` | STRING | NULLABLE |  |
| `child_id` | STRING | NULLABLE |  |
| `click_id` | STRING | NULLABLE |  |
| `is_fraud` | STRING | NULLABLE |  |
| `order_id` | STRING | NULLABLE |  |
| `prd_name` | STRING | NULLABLE |  |
| `affiliate` | STRING | NULLABLE |  |
| `cc_last_4` | STRING | NULLABLE |  |
| `cc_number` | STRING | NULLABLE |  |
| `coupon_id` | STRING | NULLABLE |  |
| `hold_date` | STRING | NULLABLE |  |
| `is_refund` | STRING | NULLABLE |  |
| `last_name` | STRING | NULLABLE |  |
| `parent_id` | STRING | NULLABLE |  |
| `prd_price` | STRING | NULLABLE |  |
| `shippable` | STRING | NULLABLE |  |
| `void_date` | STRING | NULLABLE |  |
| `cc_expires` | STRING | NULLABLE |  |
| `cc_first_6` | STRING | NULLABLE |  |
| `contact_id` | STRING | NULLABLE |  |
| `first_name` | STRING | NULLABLE |  |
| `gateway_id` | STRING | NULLABLE |  |
| `ip_address` | STRING | NULLABLE |  |
| `is_test_cc` | STRING | NULLABLE |  |
| `on_hold_by` | STRING | NULLABLE |  |
| `promo_code` | STRING | NULLABLE |  |
| `retry_date` | STRING | NULLABLE |  |
| `rma_number` | STRING | NULLABLE |  |
| `rma_reason` | STRING | NULLABLE |  |
| `time_stamp` | STRING | NULLABLE |  |
| `ancestor_id` | STRING | NULLABLE |  |
| `campaign_id` | STRING | NULLABLE |  |
| `customer_id` | STRING | NULLABLE |  |
| `is_cascaded` | STRING | NULLABLE |  |
| `order_total` | STRING | NULLABLE |  |
| `prd_on_hold` | STRING | NULLABLE |  |
| `refund_date` | STRING | NULLABLE |  |
| `shipping_id` | STRING | NULLABLE |  |
| `systemNotes` | STRING | NULLABLE |  |
| `void_amount` | STRING | NULLABLE |  |
| `billing_city` | STRING | NULLABLE |  |
| `is_recurring` | STRING | NULLABLE |  |
| `order_status` | STRING | NULLABLE |  |
| `prd_offer_id` | STRING | NULLABLE |  |
| `processor_id` | STRING | NULLABLE |  |
| `website_sent` | STRING | NULLABLE |  |
| `billing_cycle` | STRING | NULLABLE |  |
| `billing_state` | STRING | NULLABLE |  |
| `breakdown_tax` | STRING | NULLABLE |  |
| `email_address` | STRING | NULLABLE |  |
| `employeeNotes` | JSON | NULLABLE |  |
| `is_chargeback` | STRING | NULLABLE |  |
| `prd_hold_date` | STRING | NULLABLE |  |
| `prd_hold_type` | STRING | NULLABLE |  |
| `prd_is_add_on` | STRING | NULLABLE |  |
| `prepaid_match` | STRING | NULLABLE |  |
| `refund_amount` | STRING | NULLABLE |  |
| `response_code` | STRING | NULLABLE |  |
| `retry_attempt` | STRING | NULLABLE |  |
| `return_reason` | STRING | NULLABLE |  |
| `shipping_city` | STRING | NULLABLE |  |
| `shipping_date` | STRING | NULLABLE |  |
| `sub_affiliate` | STRING | NULLABLE |  |
| `cc_orig_last_4` | STRING | NULLABLE |  |
| `credit_applied` | STRING | NULLABLE |  |
| `decline_reason` | STRING | NULLABLE |  |
| `is_blacklisted` | STRING | NULLABLE |  |
| `prd_offer_name` | STRING | NULLABLE |  |
| `prd_product_id` | STRING | NULLABLE |  |
| `recurring_date` | STRING | NULLABLE |  |
| `shipping_state` | STRING | NULLABLE |  |
| `transaction_id` | STRING | NULLABLE |  |
| `billing_country` | STRING | NULLABLE |  |
| `breakdown_total` | STRING | NULLABLE |  |
| `cc_orig_first_6` | STRING | NULLABLE |  |
| `chargeback_date` | STRING | NULLABLE |  |
| `is_3d_protected` | STRING | NULLABLE |  |
| `main_product_id` | STRING | NULLABLE |  |
| `order_confirmed` | STRING | NULLABLE |  |
| `order_sales_tax` | STRING | NULLABLE |  |
| `prd_is_in_trial` | STRING | NULLABLE |  |
| `prd_is_terminal` | STRING | NULLABLE |  |
| `prd_product_qty` | STRING | NULLABLE |  |
| `prd_step_number` | STRING | NULLABLE |  |
| `shipping_amount` | STRING | NULLABLE |  |
| `tracking_number` | STRING | NULLABLE |  |
| `acquisition_date` | STRING | NULLABLE |  |
| `billing_postcode` | STRING | NULLABLE |  |
| `billing_state_id` | STRING | NULLABLE |  |
| `check_ssn_last_4` | STRING | NULLABLE |  |
| `check_transitnum` | STRING | NULLABLE |  |
| `consent_received` | STRING | NULLABLE |  |
| `consent_required` | STRING | NULLABLE |  |
| `prd_is_recurring` | STRING | NULLABLE |  |
| `prd_is_shippable` | STRING | NULLABLE |  |
| `preserve_gateway` | STRING | NULLABLE |  |
| `shipping_country` | STRING | NULLABLE |  |
| `website_received` | STRING | NULLABLE |  |
| `billing_last_name` | STRING | NULLABLE |  |
| `breakdown_tax_pct` | STRING | NULLABLE |  |
| `breakdown_vat_tax` | STRING | NULLABLE |  |
| `ip_Address_lookup` | STRING | NULLABLE |  |
| `prd_refund_amount` | STRING | NULLABLE |  |
| `shipping_postcode` | STRING | NULLABLE |  |
| `shipping_state_id` | STRING | NULLABLE |  |
| `upsell_product_id` | STRING | NULLABLE |  |
| `billing_first_name` | STRING | NULLABLE |  |
| `breakdown_refunded` | STRING | NULLABLE |  |
| `breakdown_shipping` | STRING | NULLABLE |  |
| `breakdown_subtotal` | STRING | NULLABLE |  |
| `credit_card_number` | STRING | NULLABLE |  |
| `gateway_descriptor` | STRING | NULLABLE |  |
| `prd_is_full_refund` | STRING | NULLABLE |  |
| `prd_recurring_date` | STRING | NULLABLE |  |
| `shipping_last_name` | STRING | NULLABLE |  |
| `customers_telephone` | STRING | NULLABLE |  |
| `prd_subscription_id` | STRING | NULLABLE |  |
| `shipping_first_name` | STRING | NULLABLE |  |
| `billing_company_name` | STRING | NULLABLE |  |
| `check_account_last_4` | STRING | NULLABLE |  |
| `check_routing_last_4` | STRING | NULLABLE |  |
| `created_by_user_name` | STRING | NULLABLE |  |
| `order_confirmed_date` | STRING | NULLABLE |  |
| `order_customer_types` | JSON | NULLABLE |  |
| `prd_billing_model_id` | STRING | NULLABLE |  |
| `shipping_method_name` | STRING | NULLABLE |  |
| `breakdown_vat_tax_pct` | STRING | NULLABLE |  |
| `main_product_quantity` | STRING | NULLABLE |  |
| `prd_subscription_desc` | STRING | NULLABLE |  |
| `prd_subscription_type` | STRING | NULLABLE |  |
| `shipping_company_name` | STRING | NULLABLE |  |
| `billing_street_address` | STRING | NULLABLE |  |
| `coupon_discount_amount` | STRING | NULLABLE |  |
| `decline_reason_details` | STRING | NULLABLE |  |
| `order_sales_tax_amount` | STRING | NULLABLE |  |
| `prd_billing_model_name` | STRING | NULLABLE |  |
| `prd_forecasted_revenue` | STRING | NULLABLE |  |
| `stop_after_next_rebill` | STRING | NULLABLE |  |
| `amount_refunded_to_date` | STRING | NULLABLE |  |
| `billing_street_address2` | STRING | NULLABLE |  |
| `rebill_discount_percent` | STRING | NULLABLE |  |
| `shipping_street_address` | STRING | NULLABLE |  |
| `upsell_product_quantity` | STRING | NULLABLE |  |
| `breakdown_restocking_fee` | STRING | NULLABLE |  |
| `created_by_employee_name` | STRING | NULLABLE |  |
| `is_any_product_recurring` | STRING | NULLABLE |  |
| `shipping_street_address2` | STRING | NULLABLE |  |
| `breakdown_amount_refunded` | STRING | NULLABLE |  |
| `breakdown_volume_discount` | STRING | NULLABLE |  |
| `next_subscription_product` | STRING | NULLABLE |  |
| `prd_next_subscription_qty` | STRING | NULLABLE |  |
| `prd_billing_model_discount` | STRING | NULLABLE |  |
| `next_subscription_product_id` | STRING | NULLABLE |  |
| `prd_billing_model_description` | STRING | NULLABLE |  |
| `prd_next_subscription_product` | STRING | NULLABLE |  |
| `current_rebill_discount_percent` | STRING | NULLABLE |  |
| `decline_salvage_discount_percent` | STRING | NULLABLE |  |
| `prd_next_subscription_product_id` | STRING | NULLABLE |  |
| `prd_next_subscription_product_price` | STRING | NULLABLE |  |

---

## Table Name: Orders-2025-08-25T16_07_30 {#orders-2025-08-25t16-07-30}
**Type**: SNAPSHOT  
**Rows**: 199,645  
**Size**: 370,299,668 bytes  
**Created**: 2025-08-25T10:37:45.403000+00:00  
**Modified**: 2025-08-25T10:37:45.403000+00:00  
**Partitioned by**: _airbyte_extracted_at  
**Clustered by**: _airbyte_extracted_at  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `_airbyte_raw_id` | STRING | REQUIRED |  |
| `_airbyte_extracted_at` | TIMESTAMP | REQUIRED |  |
| `_airbyte_meta` | JSON | REQUIRED |  |
| `_airbyte_generation_id` | INTEGER | NULLABLE |  |
| `c1` | STRING | NULLABLE |  |
| `c2` | STRING | NULLABLE |  |
| `c3` | STRING | NULLABLE |  |
| `aid` | STRING | NULLABLE |  |
| `opt` | STRING | NULLABLE |  |
| `sid` | STRING | NULLABLE |  |
| `afid` | STRING | NULLABLE |  |
| `affid` | STRING | NULLABLE |  |
| `is_rma` | STRING | NULLABLE |  |
| `auth_id` | STRING | NULLABLE |  |
| `cc_type` | STRING | NULLABLE |  |
| `is_void` | STRING | NULLABLE |  |
| `on_hold` | STRING | NULLABLE |  |
| `prd_sku` | STRING | NULLABLE |  |
| `child_id` | STRING | NULLABLE |  |
| `click_id` | STRING | NULLABLE |  |
| `is_fraud` | STRING | NULLABLE |  |
| `order_id` | STRING | NULLABLE |  |
| `prd_name` | STRING | NULLABLE |  |
| `affiliate` | STRING | NULLABLE |  |
| `cc_last_4` | STRING | NULLABLE |  |
| `cc_number` | STRING | NULLABLE |  |
| `coupon_id` | STRING | NULLABLE |  |
| `hold_date` | STRING | NULLABLE |  |
| `is_refund` | STRING | NULLABLE |  |
| `last_name` | STRING | NULLABLE |  |
| `parent_id` | STRING | NULLABLE |  |
| `prd_price` | STRING | NULLABLE |  |
| `shippable` | STRING | NULLABLE |  |
| `void_date` | STRING | NULLABLE |  |
| `cc_expires` | STRING | NULLABLE |  |
| `cc_first_6` | STRING | NULLABLE |  |
| `contact_id` | STRING | NULLABLE |  |
| `first_name` | STRING | NULLABLE |  |
| `gateway_id` | STRING | NULLABLE |  |
| `ip_address` | STRING | NULLABLE |  |
| `is_test_cc` | STRING | NULLABLE |  |
| `on_hold_by` | STRING | NULLABLE |  |
| `promo_code` | STRING | NULLABLE |  |
| `retry_date` | STRING | NULLABLE |  |
| `rma_number` | STRING | NULLABLE |  |
| `rma_reason` | STRING | NULLABLE |  |
| `time_stamp` | STRING | NULLABLE |  |
| `ancestor_id` | STRING | NULLABLE |  |
| `campaign_id` | STRING | NULLABLE |  |
| `customer_id` | STRING | NULLABLE |  |
| `is_cascaded` | STRING | NULLABLE |  |
| `order_total` | STRING | NULLABLE |  |
| `prd_on_hold` | STRING | NULLABLE |  |
| `refund_date` | STRING | NULLABLE |  |
| `shipping_id` | STRING | NULLABLE |  |
| `systemNotes` | STRING | NULLABLE |  |
| `void_amount` | STRING | NULLABLE |  |
| `billing_city` | STRING | NULLABLE |  |
| `is_recurring` | STRING | NULLABLE |  |
| `order_status` | STRING | NULLABLE |  |
| `prd_offer_id` | STRING | NULLABLE |  |
| `processor_id` | STRING | NULLABLE |  |
| `website_sent` | STRING | NULLABLE |  |
| `billing_cycle` | STRING | NULLABLE |  |
| `billing_state` | STRING | NULLABLE |  |
| `breakdown_tax` | STRING | NULLABLE |  |
| `email_address` | STRING | NULLABLE |  |
| `employeeNotes` | JSON | NULLABLE |  |
| `is_chargeback` | STRING | NULLABLE |  |
| `prd_hold_date` | STRING | NULLABLE |  |
| `prd_hold_type` | STRING | NULLABLE |  |
| `prd_is_add_on` | STRING | NULLABLE |  |
| `prepaid_match` | STRING | NULLABLE |  |
| `refund_amount` | STRING | NULLABLE |  |
| `response_code` | STRING | NULLABLE |  |
| `retry_attempt` | STRING | NULLABLE |  |
| `return_reason` | STRING | NULLABLE |  |
| `shipping_city` | STRING | NULLABLE |  |
| `shipping_date` | STRING | NULLABLE |  |
| `sub_affiliate` | STRING | NULLABLE |  |
| `cc_orig_last_4` | STRING | NULLABLE |  |
| `credit_applied` | STRING | NULLABLE |  |
| `decline_reason` | STRING | NULLABLE |  |
| `is_blacklisted` | STRING | NULLABLE |  |
| `prd_offer_name` | STRING | NULLABLE |  |
| `prd_product_id` | STRING | NULLABLE |  |
| `recurring_date` | STRING | NULLABLE |  |
| `shipping_state` | STRING | NULLABLE |  |
| `transaction_id` | STRING | NULLABLE |  |
| `billing_country` | STRING | NULLABLE |  |
| `breakdown_total` | STRING | NULLABLE |  |
| `cc_orig_first_6` | STRING | NULLABLE |  |
| `chargeback_date` | STRING | NULLABLE |  |
| `is_3d_protected` | STRING | NULLABLE |  |
| `main_product_id` | STRING | NULLABLE |  |
| `order_confirmed` | STRING | NULLABLE |  |
| `order_sales_tax` | STRING | NULLABLE |  |
| `prd_is_in_trial` | STRING | NULLABLE |  |
| `prd_is_terminal` | STRING | NULLABLE |  |
| `prd_product_qty` | STRING | NULLABLE |  |
| `prd_step_number` | STRING | NULLABLE |  |
| `shipping_amount` | STRING | NULLABLE |  |
| `tracking_number` | STRING | NULLABLE |  |
| `acquisition_date` | STRING | NULLABLE |  |
| `billing_postcode` | STRING | NULLABLE |  |
| `billing_state_id` | STRING | NULLABLE |  |
| `check_ssn_last_4` | STRING | NULLABLE |  |
| `check_transitnum` | STRING | NULLABLE |  |
| `consent_received` | STRING | NULLABLE |  |
| `consent_required` | STRING | NULLABLE |  |
| `prd_is_recurring` | STRING | NULLABLE |  |
| `prd_is_shippable` | STRING | NULLABLE |  |
| `preserve_gateway` | STRING | NULLABLE |  |
| `shipping_country` | STRING | NULLABLE |  |
| `website_received` | STRING | NULLABLE |  |
| `billing_last_name` | STRING | NULLABLE |  |
| `breakdown_tax_pct` | STRING | NULLABLE |  |
| `breakdown_vat_tax` | STRING | NULLABLE |  |
| `ip_Address_lookup` | STRING | NULLABLE |  |
| `prd_refund_amount` | STRING | NULLABLE |  |
| `shipping_postcode` | STRING | NULLABLE |  |
| `shipping_state_id` | STRING | NULLABLE |  |
| `upsell_product_id` | STRING | NULLABLE |  |
| `billing_first_name` | STRING | NULLABLE |  |
| `breakdown_refunded` | STRING | NULLABLE |  |
| `breakdown_shipping` | STRING | NULLABLE |  |
| `breakdown_subtotal` | STRING | NULLABLE |  |
| `credit_card_number` | STRING | NULLABLE |  |
| `gateway_descriptor` | STRING | NULLABLE |  |
| `prd_is_full_refund` | STRING | NULLABLE |  |
| `prd_recurring_date` | STRING | NULLABLE |  |
| `shipping_last_name` | STRING | NULLABLE |  |
| `customers_telephone` | STRING | NULLABLE |  |
| `prd_subscription_id` | STRING | NULLABLE |  |
| `shipping_first_name` | STRING | NULLABLE |  |
| `billing_company_name` | STRING | NULLABLE |  |
| `check_account_last_4` | STRING | NULLABLE |  |
| `check_routing_last_4` | STRING | NULLABLE |  |
| `created_by_user_name` | STRING | NULLABLE |  |
| `order_confirmed_date` | STRING | NULLABLE |  |
| `order_customer_types` | JSON | NULLABLE |  |
| `prd_billing_model_id` | STRING | NULLABLE |  |
| `shipping_method_name` | STRING | NULLABLE |  |
| `breakdown_vat_tax_pct` | STRING | NULLABLE |  |
| `main_product_quantity` | STRING | NULLABLE |  |
| `prd_subscription_desc` | STRING | NULLABLE |  |
| `prd_subscription_type` | STRING | NULLABLE |  |
| `shipping_company_name` | STRING | NULLABLE |  |
| `billing_street_address` | STRING | NULLABLE |  |
| `coupon_discount_amount` | STRING | NULLABLE |  |
| `decline_reason_details` | STRING | NULLABLE |  |
| `order_sales_tax_amount` | STRING | NULLABLE |  |
| `prd_billing_model_name` | STRING | NULLABLE |  |
| `prd_forecasted_revenue` | STRING | NULLABLE |  |
| `stop_after_next_rebill` | STRING | NULLABLE |  |
| `amount_refunded_to_date` | STRING | NULLABLE |  |
| `billing_street_address2` | STRING | NULLABLE |  |
| `rebill_discount_percent` | STRING | NULLABLE |  |
| `shipping_street_address` | STRING | NULLABLE |  |
| `upsell_product_quantity` | STRING | NULLABLE |  |
| `breakdown_restocking_fee` | STRING | NULLABLE |  |
| `created_by_employee_name` | STRING | NULLABLE |  |
| `is_any_product_recurring` | STRING | NULLABLE |  |
| `shipping_street_address2` | STRING | NULLABLE |  |
| `breakdown_amount_refunded` | STRING | NULLABLE |  |
| `breakdown_volume_discount` | STRING | NULLABLE |  |
| `next_subscription_product` | STRING | NULLABLE |  |
| `prd_next_subscription_qty` | STRING | NULLABLE |  |
| `prd_billing_model_discount` | STRING | NULLABLE |  |
| `next_subscription_product_id` | STRING | NULLABLE |  |
| `prd_billing_model_description` | STRING | NULLABLE |  |
| `prd_next_subscription_product` | STRING | NULLABLE |  |
| `current_rebill_discount_percent` | STRING | NULLABLE |  |
| `decline_salvage_discount_percent` | STRING | NULLABLE |  |
| `prd_next_subscription_product_id` | STRING | NULLABLE |  |
| `prd_next_subscription_product_price` | STRING | NULLABLE |  |

---

## View Name: PD_API_V {#pd-api-v}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-08-29T16:08:15.446000+00:00  
**Modified**: 2025-08-29T16:08:15.446000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Order_Id` | STRING | NULLABLE |  |
| `Bill_First` | STRING | NULLABLE |  |
| `Bill_Last` | STRING | NULLABLE |  |
| `Bill_Address1` | STRING | NULLABLE |  |
| `Bill_Address2` | STRING | NULLABLE |  |
| `Bill_City` | STRING | NULLABLE |  |
| `Bill_State` | STRING | NULLABLE |  |
| `Bill_Zip` | STRING | NULLABLE |  |
| `Bill_Country` | STRING | NULLABLE |  |
| `Bill_Phone` | STRING | NULLABLE |  |
| `Bill_Email` | STRING | NULLABLE |  |
| `Ship_First` | STRING | NULLABLE |  |
| `Ship_Last` | STRING | NULLABLE |  |
| `Ship_Address1` | STRING | NULLABLE |  |
| `Ship_Address2` | STRING | NULLABLE |  |
| `Ship_City` | STRING | NULLABLE |  |
| `Ship_State` | STRING | NULLABLE |  |
| `Ship_Zip` | STRING | NULLABLE |  |
| `Ship_Country` | STRING | NULLABLE |  |
| `Ship_Method_Name` | STRING | NULLABLE |  |
| `Ship_Price` | STRING | NULLABLE |  |
| `Sub_Total` | STRING | NULLABLE |  |
| `Sales_Tax_Percent` | STRING | NULLABLE |  |
| `Sales_Tax_Factor` | STRING | NULLABLE |  |
| `Order_Total` | STRING | NULLABLE |  |
| `Date_of_Sale` | DATE | NULLABLE |  |
| `Tracking_Number` | STRING | NULLABLE |  |
| `Payment` | STRING | NULLABLE |  |
| `Campaign_Id` | STRING | NULLABLE |  |
| `Customer_Number` | STRING | NULLABLE |  |
| `Credit_Card_Number` | STRING | NULLABLE |  |
| `Credit_Card_Expiration` | STRING | NULLABLE |  |
| `Prepaid_Match` | STRING | NULLABLE |  |
| `Gateway_Id` | STRING | NULLABLE |  |
| `Gateway_Descriptor` | STRING | NULLABLE |  |
| `Processor_Id` | STRING | NULLABLE |  |
| `IP_Address` | STRING | NULLABLE |  |
| `IP_Address_Lookup` | STRING | NULLABLE |  |
| `Final_Order_Status` | INTEGER | NULLABLE |  |
| `Decline_Reason` | STRING | NULLABLE |  |
| `Is_Cascaded` | STRING | NULLABLE |  |
| `Is_Fraud` | STRING | NULLABLE |  |
| `Is_Chargeback` | STRING | NULLABLE |  |
| `Chargeback_Date` | STRING | NULLABLE |  |
| `Is_RMA` | STRING | NULLABLE |  |
| `RMA_Number` | STRING | NULLABLE |  |
| `RMA_Reason` | STRING | NULLABLE |  |
| `Return_Reason` | STRING | NULLABLE |  |
| `Is_Recurring` | STRING | NULLABLE |  |
| `Recurring_Date` | STRING | NULLABLE |  |
| `Retry_Date` | STRING | NULLABLE |  |
| `Transaction_Number` | STRING | NULLABLE |  |
| `Auth_Number` | STRING | NULLABLE |  |
| `Retry_Attempt` | STRING | NULLABLE |  |
| `Hold_Date` | STRING | NULLABLE |  |
| `Is_Void` | STRING | NULLABLE |  |
| `Void_Amount` | STRING | NULLABLE |  |
| `Void_Date` | STRING | NULLABLE |  |
| `Is_Refund` | STRING | NULLABLE |  |
| `Refund_Amount` | STRING | NULLABLE |  |
| `Refund_Date` | STRING | NULLABLE |  |
| `AFID` | STRING | NULLABLE |  |
| `SID` | STRING | NULLABLE |  |
| `AFFID` | STRING | NULLABLE |  |
| `C1` | STRING | NULLABLE |  |
| `C2` | STRING | NULLABLE |  |
| `C3` | STRING | NULLABLE |  |
| `AID` | STRING | NULLABLE |  |
| `OPT` | STRING | NULLABLE |  |
| `Rebill_Discount` | STRING | NULLABLE |  |
| `Billing_Cycle` | STRING | NULLABLE |  |
| `Parent_Order_Id` | STRING | NULLABLE |  |
| `Product_Id` | STRING | NULLABLE |  |
| `Product_Name` | STRING | NULLABLE |  |
| `Product_Price` | STRING | NULLABLE |  |
| `Product_Sku` | STRING | NULLABLE |  |
| `Quantity` | STRING | NULLABLE |  |
| `Acquisition_Date_Time` | STRING | NULLABLE |  |
| `Blacklisted` | STRING | NULLABLE |  |
| `Ancestor_Order_Id` | STRING | NULLABLE |  |
| `Decline_Salvage_Discount_per` | STRING | NULLABLE |  |
| `Test` | STRING | NULLABLE |  |
| `Hold_Type` | STRING | NULLABLE |  |
| `Offer_Id` | STRING | NULLABLE |  |

---

