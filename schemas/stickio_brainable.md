# Dataset: stickio_brainable
*Generated: 2025-11-29 13:28:43*
---
## Summary
- **Total Tables**: 5
- **Total Views**: 0
- **Total Rows**: 27,550,742
- **Total Size**: 7,208,504,020 bytes (6.71 GB)

---

# Tables & Views

- [Table: gateway_account](#gateway-account)
- [Table: gateway_profile](#gateway-profile)
- [Table: orders](#orders)
- [Table: orders_product](#orders-product)
- [Table: orders_system_note](#orders-system-note)

## Table Name: gateway_account {#gateway-account}
**Type**: TABLE  
**Rows**: 97  
**Size**: 4,226 bytes  
**Created**: 2025-09-16T16:41:12.222000+00:00  
**Modified**: 2025-10-01T08:06:42.305000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `id` | INTEGER | NULLABLE |  |
| `_fivetran_deleted` | BOOLEAN | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |
| `name` | STRING | NULLABLE |  |
| `type` | STRING | NULLABLE |  |

---

## Table Name: gateway_profile {#gateway-profile}
**Type**: TABLE  
**Rows**: 39  
**Size**: 4,016 bytes  
**Created**: 2025-09-16T16:41:11.673000+00:00  
**Modified**: 2025-10-01T08:06:42.416000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `gateway_account_id` | INTEGER | NULLABLE |  |
| `id` | INTEGER | NULLABLE |  |
| `_fivetran_deleted` | BOOLEAN | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |
| `current_monthly_amount` | FLOAT | NULLABLE |  |
| `created_on` | TIMESTAMP | NULLABLE |  |
| `currency_title` | STRING | NULLABLE |  |
| `alias` | STRING | NULLABLE |  |
| `currency_id` | INTEGER | NULLABLE |  |
| `currency_code` | STRING | NULLABLE |  |
| `processing_percent` | FLOAT | NULLABLE |  |

---

## Table Name: orders {#orders}
**Type**: TABLE  
**Rows**: 3,496,464  
**Size**: 3,277,725,469 bytes  
**Created**: 2025-09-16T16:41:33.757000+00:00  
**Modified**: 2025-10-01T08:06:39.861000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `shipping_id` | INTEGER | NULLABLE |  |
| `main_product_quantity` | INTEGER | NULLABLE |  |
| `credit_card_number` | STRING | NULLABLE |  |
| `shipping_city` | STRING | NULLABLE |  |
| `cc_orig_last_4` | STRING | NULLABLE |  |
| `volume_discount` | INTEGER | NULLABLE |  |
| `gateway_id` | INTEGER | NULLABLE |  |
| `void_amount` | FLOAT | NULLABLE |  |
| `is_any_product_recurring` | INTEGER | NULLABLE |  |
| `order_status` | INTEGER | NULLABLE |  |
| `shippable` | INTEGER | NULLABLE |  |
| `order_sales_tax` | FLOAT | NULLABLE |  |
| `billing_street_address_2` | STRING | NULLABLE |  |
| `id` | INTEGER | NULLABLE |  |
| `transaction_id` | STRING | NULLABLE |  |
| `is_chargeback` | INTEGER | NULLABLE |  |
| `is_blacklisted` | INTEGER | NULLABLE |  |
| `afid` | STRING | NULLABLE |  |
| `shipping_street_address_2` | STRING | NULLABLE |  |
| `ancestor_id` | INTEGER | NULLABLE |  |
| `click_id` | STRING | NULLABLE |  |
| `cc_expires` | STRING | NULLABLE |  |
| `subtotal` | FLOAT | NULLABLE |  |
| `billing_postcode` | STRING | NULLABLE |  |
| `is_3_d_protected` | STRING | NULLABLE |  |
| `prepaid_match` | STRING | NULLABLE |  |
| `affid` | STRING | NULLABLE |  |
| `decline_reason` | STRING | NULLABLE |  |
| `aid` | STRING | NULLABLE |  |
| `shipping_country` | STRING | NULLABLE |  |
| `current_rebill_discount_percent` | INTEGER | NULLABLE |  |
| `vat_tax_pct` | INTEGER | NULLABLE |  |
| `amount_refunded` | FLOAT | NULLABLE |  |
| `cc_orig_first_6` | STRING | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |
| `main_product_id` | INTEGER | NULLABLE |  |
| `c_1` | STRING | NULLABLE |  |
| `billing_state` | STRING | NULLABLE |  |
| `c_3` | STRING | NULLABLE |  |
| `c_2` | STRING | NULLABLE |  |
| `cc_last_4` | STRING | NULLABLE |  |
| `refund_amount` | FLOAT | NULLABLE |  |
| `cc_first_6` | STRING | NULLABLE |  |
| `retry_attempt` | INTEGER | NULLABLE |  |
| `next_subscription_product` | STRING | NULLABLE |  |
| `billing_first_name` | STRING | NULLABLE |  |
| `cc_number` | STRING | NULLABLE |  |
| `order_sales_tax_amount` | FLOAT | NULLABLE |  |
| `is_recurring` | INTEGER | NULLABLE |  |
| `stop_after_next_rebill` | INTEGER | NULLABLE |  |
| `is_rma` | INTEGER | NULLABLE |  |
| `time_stamp` | DATETIME | NULLABLE |  |
| `auth_id` | STRING | NULLABLE |  |
| `upsell_product_id` | STRING | NULLABLE |  |
| `billing_country` | STRING | NULLABLE |  |
| `last_name` | STRING | NULLABLE |  |
| `consent_required` | INTEGER | NULLABLE |  |
| `created_by_user_name` | STRING | NULLABLE |  |
| `shipping_amount` | FLOAT | NULLABLE |  |
| `shipping_street_address` | STRING | NULLABLE |  |
| `email_address` | STRING | NULLABLE |  |
| `shipping_state_id` | STRING | NULLABLE |  |
| `ip_address_lookup` | STRING | NULLABLE |  |
| `order_customer_types` | JSON | NULLABLE |  |
| `customer_id` | INTEGER | NULLABLE |  |
| `recurring_date` | STRING | NULLABLE |  |
| `billing_last_name` | STRING | NULLABLE |  |
| `billing_street_address` | STRING | NULLABLE |  |
| `next_subscription_product_id` | INTEGER | NULLABLE |  |
| `sub_affiliate` | STRING | NULLABLE |  |
| `coupon_discount_amount` | FLOAT | NULLABLE |  |
| `_fivetran_deleted` | BOOLEAN | NULLABLE |  |
| `chargeback_date` | DATETIME | NULLABLE |  |
| `shipping` | INTEGER | NULLABLE |  |
| `is_void` | STRING | NULLABLE |  |
| `on_hold_by` | STRING | NULLABLE |  |
| `rebill_discount_percent` | INTEGER | NULLABLE |  |
| `shipping_method_name` | STRING | NULLABLE |  |
| `customers_telephone` | STRING | NULLABLE |  |
| `billing_cycle` | INTEGER | NULLABLE |  |
| `campaign_id` | INTEGER | NULLABLE |  |
| `billing_state_id` | STRING | NULLABLE |  |
| `vat_tax` | INTEGER | NULLABLE |  |
| `preserve_gateway` | INTEGER | NULLABLE |  |
| `upsell_product_quantity` | STRING | NULLABLE |  |
| `shipping_first_name` | STRING | NULLABLE |  |
| `tax` | FLOAT | NULLABLE |  |
| `hold_date` | DATE | NULLABLE |  |
| `billing_city` | STRING | NULLABLE |  |
| `opt` | STRING | NULLABLE |  |
| `parent_id` | INTEGER | NULLABLE |  |
| `is_fraud` | INTEGER | NULLABLE |  |
| `order_total` | FLOAT | NULLABLE |  |
| `is_test_cc` | INTEGER | NULLABLE |  |
| `retry_date` | DATE | NULLABLE |  |
| `shipping_date` | STRING | NULLABLE |  |
| `credit_applied` | FLOAT | NULLABLE |  |
| `shipping_state` | STRING | NULLABLE |  |
| `decline_salvage_discount_percent` | INTEGER | NULLABLE |  |
| `contact_id` | INTEGER | NULLABLE |  |
| `restocking_fee` | INTEGER | NULLABLE |  |
| `acquisition_date` | DATETIME | NULLABLE |  |
| `sid` | STRING | NULLABLE |  |
| `cc_type` | STRING | NULLABLE |  |
| `total` | FLOAT | NULLABLE |  |
| `void_date` | DATETIME | NULLABLE |  |
| `tracking_number` | STRING | NULLABLE |  |
| `refunded` | INTEGER | NULLABLE |  |
| `is_refund` | STRING | NULLABLE |  |
| `shipping_postcode` | STRING | NULLABLE |  |
| `first_name` | STRING | NULLABLE |  |
| `created_by_employee_name` | STRING | NULLABLE |  |
| `consent_received` | INTEGER | NULLABLE |  |
| `amount_refunded_to_date` | FLOAT | NULLABLE |  |
| `on_hold` | INTEGER | NULLABLE |  |
| `ip_address` | STRING | NULLABLE |  |
| `tax_pct` | FLOAT | NULLABLE |  |
| `refund_date` | DATETIME | NULLABLE |  |
| `child_id` | STRING | NULLABLE |  |
| `order_confirmed` | STRING | NULLABLE |  |
| `shipping_last_name` | STRING | NULLABLE |  |
| `is_cascaded` | INTEGER | NULLABLE |  |
| `gateway_descriptor` | STRING | NULLABLE |  |
| `affiliate` | STRING | NULLABLE |  |

---

## Table Name: orders_product {#orders-product}
**Type**: TABLE  
**Rows**: 3,496,600  
**Size**: 759,481,171 bytes  
**Created**: 2025-09-16T16:41:23.383000+00:00  
**Modified**: 2025-10-01T08:06:39.501000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `recurring_date` | STRING | NULLABLE |  |
| `orders_id` | INTEGER | NULLABLE |  |
| `next_subscription_product_id` | INTEGER | NULLABLE |  |
| `_fivetran_deleted` | BOOLEAN | NULLABLE |  |
| `is_shippable` | INTEGER | NULLABLE |  |
| `forecasted_revenue` | FLOAT | NULLABLE |  |
| `subscription_id` | STRING | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |
| `step_number` | INTEGER | NULLABLE |  |
| `is_full_refund` | INTEGER | NULLABLE |  |
| `product_id` | INTEGER | NULLABLE |  |
| `billing_model_discount` | FLOAT | NULLABLE |  |
| `refund_amount` | FLOAT | NULLABLE |  |
| `next_subscription_product` | STRING | NULLABLE |  |
| `is_in_trial` | INTEGER | NULLABLE |  |
| `is_recurring` | INTEGER | NULLABLE |  |
| `next_subscription_product_price` | FLOAT | NULLABLE |  |
| `on_hold` | INTEGER | NULLABLE |  |
| `is_add_on` | INTEGER | NULLABLE |  |
| `offer_id` | INTEGER | NULLABLE |  |
| `billing_model_id` | INTEGER | NULLABLE |  |
| `hold_date` | STRING | NULLABLE |  |
| `is_terminal` | INTEGER | NULLABLE |  |
| `next_subscription_qty` | INTEGER | NULLABLE |  |

---

## Table Name: orders_system_note {#orders-system-note}
**Type**: TABLE  
**Rows**: 20,557,542  
**Size**: 3,171,289,138 bytes  
**Created**: 2025-09-16T16:41:29.924000+00:00  
**Modified**: 2025-10-01T08:06:43.856000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `orders_id` | INTEGER | NULLABLE |  |
| `index` | INTEGER | NULLABLE |  |
| `_fivetran_deleted` | BOOLEAN | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |
| `system_note` | STRING | NULLABLE |  |

---

