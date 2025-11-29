# Dataset: Sticky_Data
*Generated: 2025-11-29 13:28:20*
---
## Summary
- **Total Tables**: 80
- **Total Views**: 37
- **Total Rows**: 64,001,080
- **Total Size**: 92,600,630,627 bytes (86.24 GB)

---

# Tables & Views

- [Table: Dim_AFID_API](#dim-afid-api)
- [Table: Hist_OrderID_AppName_Map](#hist-orderid-appname-map)
- [Table: Miscellaneous_Countries](#miscellaneous-countries)
- [Table: Open_exchange_rate](#open-exchange-rate)
- [Table: R100_BQ_Updated_Product_Name](#r100-bq-updated-product-name)
- [View: Sales_SS](#sales-ss)
- [View: Sales_SS1](#sales-ss1)
- [View: Sales_SS_API](#sales-ss-api)
- [View: Sales_SS_Merged](#sales-ss-merged)
- [Table: Sales_SS_TBL_Merged](#sales-ss-tbl-merged)
- [View: Sales_SS_original_API_Merged](#sales-ss-original-api-merged)
- [Table: Sales_SS_original_API_Merged_TBL](#sales-ss-original-api-merged-tbl)
- [Table: Sticky_AT](#sticky-at)
- [Table: Sticky_CN](#sticky-cn)
- [Table: Sticky_CT](#sticky-ct)
- [Table: Sticky_Dim_AFID](#sticky-dim-afid)
- [Table: Sticky_Dim_Brand_Map](#sticky-dim-brand-map)
- [Table: Sticky_Dim_Campaign](#sticky-dim-campaign)
- [Table: Sticky_Dim_Country_Code](#sticky-dim-country-code)
- [Table: Sticky_Dim_Document_Type_Map](#sticky-dim-document-type-map)
- [Table: Sticky_Dim_Exchnage_Rate](#sticky-dim-exchnage-rate)
- [Table: Sticky_Dim_Gateways](#sticky-dim-gateways)
- [Table: Sticky_Dim_Offer](#sticky-dim-offer)
- [Table: Sticky_Dim_Order_Status](#sticky-dim-order-status)
- [Table: Sticky_Dim_Plan_SOTDays_Map](#sticky-dim-plan-sotdays-map)
- [Table: Sticky_Dim_Product](#sticky-dim-product)
- [Table: Sticky_Dim_SS](#sticky-dim-ss)
- [Table: Sticky_Dim_Sales_Tax](#sticky-dim-sales-tax)
- [Table: Sticky_FS](#sticky-fs)
- [Table: Sticky_JF](#sticky-jf)
- [Table: Sticky_JFD](#sticky-jfd)
- [Table: Sticky_PD](#sticky-pd)
- [Table: Sticky_PDFinal](#sticky-pdfinal)
- [View: Sticky_Sales_PD_API_V](#sticky-sales-pd-api-v)
- [Table: Sticky_Sales_TBL_Merged](#sticky-sales-tbl-merged)
- [Table: Sticky_Sales_TBL_Merged_1](#sticky-sales-tbl-merged-1)
- [View: Sticky_Sales_V](#sticky-sales-v)
- [View: Sticky_Sales_V_AT_W_EC](#sticky-sales-v-at-w-ec)
- [View: Sticky_Sales_V_CN_W_EC](#sticky-sales-v-cn-w-ec)
- [View: Sticky_Sales_V_CT_W_EC](#sticky-sales-v-ct-w-ec)
- [View: Sticky_Sales_V_FS_W_EC](#sticky-sales-v-fs-w-ec)
- [View: Sticky_Sales_V_JF_W_EC](#sticky-sales-v-jf-w-ec)
- [View: Sticky_Sales_V_Merged](#sticky-sales-v-merged)
- [View: Sticky_Sales_V_PD_API_W_EC](#sticky-sales-v-pd-api-w-ec)
- [View: Sticky_Sales_V_PD_API_W_EC_test](#sticky-sales-v-pd-api-w-ec-test)
- [View: Sticky_Sales_V_PD_W_EC](#sticky-sales-v-pd-w-ec)
- [View: Sticky_Sales_V_W_EC](#sticky-sales-v-w-ec)
- [View: Sticky_Sales_V_W_EC_Merged](#sticky-sales-v-w-ec-merged)
- [View: Sticky_Sales_V_test](#sticky-sales-v-test)
- [View: Sticky_data_API_Original_V_W_EC_Merged](#sticky-data-api-original-v-w-ec-merged)
- [View: Sticky_data_API_original_AT](#sticky-data-api-original-at)
- [Table: Sticky_data_API_original_AT_1](#sticky-data-api-original-at-1)
- [View: Sticky_data_API_original_AT_11](#sticky-data-api-original-at-11)
- [Table: Sticky_data_API_original_AT_2](#sticky-data-api-original-at-2)
- [Table: Sticky_data_API_original_AT_3](#sticky-data-api-original-at-3)
- [Table: Sticky_data_API_original_AT_4](#sticky-data-api-original-at-4)
- [Table: Sticky_data_API_original_AT_5](#sticky-data-api-original-at-5)
- [Table: Sticky_data_API_original_AT_6](#sticky-data-api-original-at-6)
- [Table: Sticky_data_API_original_AT_7](#sticky-data-api-original-at-7)
- [Table: Sticky_data_API_original_AT_8](#sticky-data-api-original-at-8)
- [Table: Sticky_data_API_original_AT_9](#sticky-data-api-original-at-9)
- [Table: Sticky_data_API_original_AT_Incremental](#sticky-data-api-original-at-incremental)
- [View: Sticky_data_API_original_AT_W_EC](#sticky-data-api-original-at-w-ec)
- [View: Sticky_data_API_original_AT_W_EC_1](#sticky-data-api-original-at-w-ec-1)
- [View: Sticky_data_API_original_CN](#sticky-data-api-original-cn)
- [Table: Sticky_data_API_original_CN_1](#sticky-data-api-original-cn-1)
- [Table: Sticky_data_API_original_CN_2](#sticky-data-api-original-cn-2)
- [Table: Sticky_data_API_original_CN_2-2025-09-20T13_21_45](#sticky-data-api-original-cn-2-2025-09-20t13-21-45)
- [Table: Sticky_data_API_original_CN_Incremental](#sticky-data-api-original-cn-incremental)
- [View: Sticky_data_API_original_CN_W_EC](#sticky-data-api-original-cn-w-ec)
- [View: Sticky_data_API_original_CT](#sticky-data-api-original-ct)
- [Table: Sticky_data_API_original_CT_1](#sticky-data-api-original-ct-1)
- [Table: Sticky_data_API_original_CT_2](#sticky-data-api-original-ct-2)
- [Table: Sticky_data_API_original_CT_3](#sticky-data-api-original-ct-3)
- [Table: Sticky_data_API_original_CT_4](#sticky-data-api-original-ct-4)
- [Table: Sticky_data_API_original_CT_5](#sticky-data-api-original-ct-5)
- [Table: Sticky_data_API_original_CT_Incremental](#sticky-data-api-original-ct-incremental)
- [View: Sticky_data_API_original_CT_W_EC](#sticky-data-api-original-ct-w-ec)
- [Table: Sticky_data_API_original_DT](#sticky-data-api-original-dt)
- [Table: Sticky_data_API_original_DT_Incremental](#sticky-data-api-original-dt-incremental)
- [View: Sticky_data_API_original_FS](#sticky-data-api-original-fs)
- [Table: Sticky_data_API_original_FS_1](#sticky-data-api-original-fs-1)
- [Table: Sticky_data_API_original_FS_2](#sticky-data-api-original-fs-2)
- [Table: Sticky_data_API_original_FS_3](#sticky-data-api-original-fs-3)
- [Table: Sticky_data_API_original_FS_4](#sticky-data-api-original-fs-4)
- [Table: Sticky_data_API_original_FS_Incremental](#sticky-data-api-original-fs-incremental)
- [View: Sticky_data_API_original_FS_W_EC](#sticky-data-api-original-fs-w-ec)
- [View: Sticky_data_API_original_JF](#sticky-data-api-original-jf)
- [Table: Sticky_data_API_original_JF_1](#sticky-data-api-original-jf-1)
- [Table: Sticky_data_API_original_JF_2](#sticky-data-api-original-jf-2)
- [Table: Sticky_data_API_original_JF_3](#sticky-data-api-original-jf-3)
- [Table: Sticky_data_API_original_JF_4](#sticky-data-api-original-jf-4)
- [Table: Sticky_data_API_original_JF_5](#sticky-data-api-original-jf-5)
- [Table: Sticky_data_API_original_JF_6](#sticky-data-api-original-jf-6)
- [Table: Sticky_data_API_original_JF_7](#sticky-data-api-original-jf-7)
- [Table: Sticky_data_API_original_JF_8](#sticky-data-api-original-jf-8)
- [Table: Sticky_data_API_original_JF_8-2025-10-06T04_08_06](#sticky-data-api-original-jf-8-2025-10-06t04-08-06)
- [View: Sticky_data_API_original_JF_W_EC](#sticky-data-api-original-jf-w-ec)
- [Table: Sticky_data_API_original_PD](#sticky-data-api-original-pd)
- [Table: Sticky_data_API_original_PD_Incremental](#sticky-data-api-original-pd-incremental)
- [View: Sticky_data_API_original_PD_V](#sticky-data-api-original-pd-v)
- [View: Sticky_data_API_original_PD_V_W_EC](#sticky-data-api-original-pd-v-w-ec)
- [View: Sticky_data_API_original_V_Merged](#sticky-data-api-original-v-merged)
- [Table: Sticky_data_API_original_V_Merged_TBL](#sticky-data-api-original-v-merged-tbl)
- [View: Sticky_data_API_original_merged_TEST_Q](#sticky-data-api-original-merged-test-q)
- [Table: Sticky_data_API_updated_AT](#sticky-data-api-updated-at)
- [Table: Sticky_data_API_updated_CN](#sticky-data-api-updated-cn)
- [Table: Sticky_data_API_updated_CT](#sticky-data-api-updated-ct)
- [Table: Sticky_data_API_updated_FS](#sticky-data-api-updated-fs)
- [Table: Sticky_data_API_updated_JF](#sticky-data-api-updated-jf)
- [Table: Sticky_data_API_updated_PD](#sticky-data-api-updated-pd)
- [Table: User_Count_by_Day](#user-count-by-day)
- [Table: V1_Sticky_data_API_original_JF_3](#v1-sticky-data-api-original-jf-3)
- [Table: V1_Sticky_data_API_original_JF_3-2025-10-10T12_28_00](#v1-sticky-data-api-original-jf-3-2025-10-10t12-28-00)
- [Table: V1_Sticky_data_API_original_JF_4](#v1-sticky-data-api-original-jf-4)
- [Table: V1_Sticky_data_API_original_JF_4-2025-10-12T18_56_26](#v1-sticky-data-api-original-jf-4-2025-10-12t18-56-26)
- [Table: V1_Sticky_data_API_original_JF_7](#v1-sticky-data-api-original-jf-7)
- [Table: V1_Sticky_data_API_original_JF_7-2025-10-14T07_32_07](#v1-sticky-data-api-original-jf-7-2025-10-14t07-32-07)
- [Table: daily_report_all_Rebill](#daily-report-all-rebill)
- [View: sticky_data_merge_data_view_for_validation](#sticky-data-merge-data-view-for-validation)
- [Table: test20250904ulolf](#test20250904ulolf)
- [Table: test_Sticky_data_API_original_JF_Incremental](#test-sticky-data-api-original-jf-incremental)

## Table Name: Dim_AFID_API {#dim-afid-api}
**Type**: TABLE  
**Rows**: 295  
**Size**: 28,824 bytes  
**Created**: 2025-08-26T11:57:58.829000+00:00  
**Modified**: 2025-08-26T11:57:58.829000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `AFID` | STRING | NULLABLE |  |
| `traffic_source` | STRING | NULLABLE |  |
| `source_system_name` | STRING | NULLABLE |  |
| `Entity` | STRING | NULLABLE |  |
| `traffic_source_country` | STRING | NULLABLE |  |
| `afid_channel` | INTEGER | NULLABLE |  |
| `Country_name` | STRING | NULLABLE |  |
| `Country_Code` | STRING | NULLABLE |  |

---

## Table Name: Hist_OrderID_AppName_Map {#hist-orderid-appname-map}
**Type**: TABLE  
**Rows**: 860,985  
**Size**: 21,372,751 bytes  
**Created**: 2025-09-30T09:02:22.814000+00:00  
**Modified**: 2025-09-30T09:02:22.814000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `order_id` | STRING | NULLABLE |  |
| `transaction_datetime` | STRING | NULLABLE |  |
| `App_name` | STRING | NULLABLE |  |

---

## Table Name: Miscellaneous_Countries {#miscellaneous-countries}
**Type**: TABLE  
**Rows**: 7  
**Size**: 28 bytes  
**Created**: 2025-10-06T11:04:23.913000+00:00  
**Modified**: 2025-10-06T11:04:23.913000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Miscellaneous_Countries` | STRING | NULLABLE |  |

---

## Table Name: Open_exchange_rate {#open-exchange-rate}
**Type**: TABLE  
**Rows**: 15  
**Size**: 315 bytes  
**Created**: 2025-09-13T06:25:57.567000+00:00  
**Modified**: 2025-09-13T07:59:29.239000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Date` | DATE | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Value_USD` | FLOAT | NULLABLE |  |

---

## Table Name: R100_BQ_Updated_Product_Name {#r100-bq-updated-product-name}
**Type**: TABLE  
**Rows**: 147  
**Size**: 6,434 bytes  
**Created**: 2025-10-02T17:15:34.445000+00:00  
**Modified**: 2025-10-02T17:15:34.445000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `App_Name` | STRING | NULLABLE |  |
| `Updated_App_Name` | STRING | NULLABLE |  |
| `Product_Name` | STRING | NULLABLE |  |
| `Updated_Product_Name` | STRING | NULLABLE |  |
| `Concat` | STRING | NULLABLE |  |
| `Updated_Concat` | STRING | NULLABLE |  |

---

## View Name: Sales_SS {#sales-ss}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-08-13T12:06:18.616000+00:00  
**Modified**: 2025-08-13T12:06:18.616000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Order_Id` | STRING | NULLABLE |  |
| `Created_By` | STRING | NULLABLE |  |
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
| `Ship_Phone` | STRING | NULLABLE |  |
| `Ship_Email` | STRING | NULLABLE |  |
| `Ship_Method_Name` | STRING | NULLABLE |  |
| `Ship_Method_Description` | STRING | NULLABLE |  |
| `Ship_Group_Name` | STRING | NULLABLE |  |
| `Ship_Group_Code` | STRING | NULLABLE |  |
| `Ship_Price` | FLOAT | NULLABLE |  |
| `Weight` | STRING | NULLABLE |  |
| `Delivery_Confirmation` | STRING | NULLABLE |  |
| `Signature_Confirmation` | STRING | NULLABLE |  |
| `Non_Taxable_Total` | FLOAT | NULLABLE |  |
| `Taxable_Total` | FLOAT | NULLABLE |  |
| `Sub_Total` | FLOAT | NULLABLE |  |
| `Sales_Tax_Percent` | FLOAT | NULLABLE |  |
| `Sales_Tax_Factor` | FLOAT | NULLABLE |  |
| `Order_Total` | FLOAT | NULLABLE |  |
| `Date_of_Sale` | DATE | NULLABLE |  |
| `Time_of_Sale` | TIME | NULLABLE |  |
| `Tracking_Number` | STRING | NULLABLE |  |
| `Payment` | STRING | NULLABLE |  |
| `Campaign_Id` | STRING | NULLABLE |  |
| `Customer_Number` | STRING | NULLABLE |  |
| `Prospect_Number` | STRING | NULLABLE |  |
| `CNPJ_CPF_ID_Document_ID` | STRING | NULLABLE |  |
| `Credit_Card_Number` | STRING | NULLABLE |  |
| `Credit_Card_Expiration` | STRING | NULLABLE |  |
| `Prepaid_Match` | STRING | NULLABLE |  |
| `Gateway_Id` | STRING | NULLABLE |  |
| `Gateway_Alias` | STRING | NULLABLE |  |
| `Gateway_Processing_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Reserve_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Transaction_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Chargeback_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Descriptor` | STRING | NULLABLE |  |
| `Gateway_Customer_Service_Number` | STRING | NULLABLE |  |
| `Processor_Id` | STRING | NULLABLE |  |
| `IP_Address` | STRING | NULLABLE |  |
| `IP_Address_Lookup` | STRING | NULLABLE |  |
| `Order_Status` | STRING | NULLABLE |  |
| `Decline_Reason` | STRING | NULLABLE |  |
| `Is_Cascaded` | STRING | NULLABLE |  |
| `Original_Gateway_Id` | STRING | NULLABLE |  |
| `Original_Decline_Reason` | STRING | NULLABLE |  |
| `Shipped_Date` | DATE | NULLABLE |  |
| `Is_Fraud` | STRING | NULLABLE |  |
| `Fraud_Date` | DATE | NULLABLE |  |
| `Is_Chargeback` | STRING | NULLABLE |  |
| `Chargeback_Date` | DATE | NULLABLE |  |
| `Chargeback_By` | STRING | NULLABLE |  |
| `Is_RMA` | STRING | NULLABLE |  |
| `RMA_Number` | STRING | NULLABLE |  |
| `RMA_Reason` | STRING | NULLABLE |  |
| `RMA_Date` | DATE | NULLABLE |  |
| `RMA_Created_By` | STRING | NULLABLE |  |
| `Return` | STRING | NULLABLE |  |
| `Return_Reason` | STRING | NULLABLE |  |
| `Is_Recurring` | STRING | NULLABLE |  |
| `Recurring_Date` | DATE | NULLABLE |  |
| `Retry_Date` | DATE | NULLABLE |  |
| `Total_Installments` | FLOAT | NULLABLE |  |
| `Transaction_Number` | STRING | NULLABLE |  |
| `Auth_Number` | STRING | NULLABLE |  |
| `Retrying` | STRING | NULLABLE |  |
| `Retries_Left` | STRING | NULLABLE |  |
| `Retry_Attempt` | STRING | NULLABLE |  |
| `Hold_Date` | DATE | NULLABLE |  |
| `Is_Void` | STRING | NULLABLE |  |
| `Void_Amount` | FLOAT | NULLABLE |  |
| `Void_Date` | DATE | NULLABLE |  |
| `Voided_By` | STRING | NULLABLE |  |
| `Is_Refund` | STRING | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Refund_Date` | DATE | NULLABLE |  |
| `Refunded_By` | STRING | NULLABLE |  |
| `Refund_Note` | STRING | NULLABLE |  |
| `AFID` | STRING | NULLABLE |  |
| `SID` | STRING | NULLABLE |  |
| `AFFID` | STRING | NULLABLE |  |
| `C1` | STRING | NULLABLE |  |
| `C2` | STRING | NULLABLE |  |
| `C3` | STRING | NULLABLE |  |
| `BID` | STRING | NULLABLE |  |
| `AID` | STRING | NULLABLE |  |
| `OPT` | STRING | NULLABLE |  |
| `Rebill_Discount` | FLOAT | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `Parent_Order_Id` | STRING | NULLABLE |  |
| `Product_Id` | STRING | NULLABLE |  |
| `Product_Name` | STRING | NULLABLE |  |
| `Product_Attributes` | STRING | NULLABLE |  |
| `Is_Product_Shippable` | STRING | NULLABLE |  |
| `Product_Price` | FLOAT | NULLABLE |  |
| `Product_Sku_#` | STRING | NULLABLE |  |
| `Product_Category` | STRING | NULLABLE |  |
| `Description` | STRING | NULLABLE |  |
| `Quantity` | FLOAT | NULLABLE |  |
| `Declared_Value` | FLOAT | NULLABLE |  |
| `Confirmation` | STRING | NULLABLE |  |
| `Confirmation_Date` | DATE | NULLABLE |  |
| `Next_Recurring_Product` | STRING | NULLABLE |  |
| `Next_Recurring_Product_Id` | STRING | NULLABLE |  |
| `Acquisition_Date_Time` | DATETIME | NULLABLE |  |
| `Blacklisted` | STRING | NULLABLE |  |
| `Ancestor_Order_Id` | STRING | NULLABLE |  |
| `Decline_Salvage_Discount` | FLOAT | NULLABLE |  |
| `Decline_Salvage_Discount_%` | FLOAT | NULLABLE |  |
| `Test` | STRING | NULLABLE |  |
| `Is_Cancel` | STRING | NULLABLE |  |
| `Hold_Type` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Offer_Id` | STRING | NULLABLE |  |
| `Billing_Model_Id` | STRING | NULLABLE |  |
| `Notes` | STRING | NULLABLE |  |
| `Promo_Code` | STRING | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `last_1_word` | STRING | NULLABLE |  |
| `last_2_words` | STRING | NULLABLE |  |
| `last_3_words` | STRING | NULLABLE |  |
| `IP_Country_Name` | STRING | NULLABLE |  |
| `CAMPAIGN_KEY` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Updated_Cust_ID` | STRING | NULLABLE |  |
| `Updated_Order_ID` | STRING | NULLABLE |  |
| `Spend_Country` | STRING | NULLABLE |  |
| `Tax_Country` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Product_Name_updated` | INTEGER | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle_Updated` | INTEGER | NULLABLE |  |
| `Tax_Country_Code` | STRING | NULLABLE |  |
| `Spend_Country_Code` | STRING | NULLABLE |  |
| `Exchange_Rate` | FLOAT | NULLABLE |  |
| `Sales_Tax_Rate_Non_US` | FLOAT | NULLABLE |  |
| `Plan_Price_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Total_Native_Currency` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_USD` | FLOAT | NULLABLE |  |
| `Order_Total_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `FINAL_ORDER_STATUS` | INTEGER | NULLABLE |  |
| `AFID_CHANNEL` | INTEGER | NULLABLE |  |
| `Refund_Amount_USD` | FLOAT | NULLABLE |  |
| `Prev_Date_of_Sale` | DATE | NULLABLE |  |
| `Next_Date_of_Sale` | DATE | NULLABLE |  |
| `Reg_BC_Period` | INTEGER | NULLABLE |  |
| `Privious_BC_date_SOT` | DATE | NULLABLE |  |
| `Actual_BC_days_SOT` | INTEGER | NULLABLE |  |
| `Expected_BC_days_SOT` | INTEGER | NULLABLE |  |
| `Delay_days_SOT` | INTEGER | NULLABLE |  |
| `Next_BC_date_Actual` | DATE | NULLABLE |  |
| `Next_BC_Date_Calculated` | DATE | NULLABLE |  |
| `Delay_Crystal_Ball` | INTEGER | NULLABLE |  |
| `Product_Name_Final_Main` | STRING | NULLABLE |  |
| `Allocation_Percentage` | FLOAT | NULLABLE |  |
| `Plan_Price_Allocated_USD` | FLOAT | NULLABLE |  |
| `Order_Total_Allocated_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Allocated_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Allocated_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Allocated_USD` | FLOAT | NULLABLE |  |

---

## View Name: Sales_SS1 {#sales-ss1}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-08-12T09:47:50.856000+00:00  
**Modified**: 2025-08-12T09:47:50.856000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Order_Id` | STRING | NULLABLE |  |
| `Created_By` | STRING | NULLABLE |  |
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
| `Ship_Phone` | STRING | NULLABLE |  |
| `Ship_Email` | STRING | NULLABLE |  |
| `Ship_Method_Name` | STRING | NULLABLE |  |
| `Ship_Method_Description` | STRING | NULLABLE |  |
| `Ship_Group_Name` | STRING | NULLABLE |  |
| `Ship_Group_Code` | STRING | NULLABLE |  |
| `Ship_Price` | FLOAT | NULLABLE |  |
| `Weight` | STRING | NULLABLE |  |
| `Delivery_Confirmation` | STRING | NULLABLE |  |
| `Signature_Confirmation` | STRING | NULLABLE |  |
| `Non_Taxable_Total` | FLOAT | NULLABLE |  |
| `Taxable_Total` | FLOAT | NULLABLE |  |
| `Sub_Total` | FLOAT | NULLABLE |  |
| `Sales_Tax_Percent` | FLOAT | NULLABLE |  |
| `Sales_Tax_Factor` | FLOAT | NULLABLE |  |
| `Order_Total` | FLOAT | NULLABLE |  |
| `Date_of_Sale` | DATE | NULLABLE |  |
| `Time_of_Sale` | TIME | NULLABLE |  |
| `Tracking_Number` | STRING | NULLABLE |  |
| `Payment` | STRING | NULLABLE |  |
| `Campaign_Id` | STRING | NULLABLE |  |
| `Customer_Number` | STRING | NULLABLE |  |
| `Prospect_Number` | STRING | NULLABLE |  |
| `CNPJ_CPF_ID_Document_ID` | STRING | NULLABLE |  |
| `Credit_Card_Number` | STRING | NULLABLE |  |
| `Credit_Card_Expiration` | STRING | NULLABLE |  |
| `Prepaid_Match` | STRING | NULLABLE |  |
| `Gateway_Id` | STRING | NULLABLE |  |
| `Gateway_Alias` | STRING | NULLABLE |  |
| `Gateway_Processing_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Reserve_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Transaction_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Chargeback_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Descriptor` | STRING | NULLABLE |  |
| `Gateway_Customer_Service_Number` | STRING | NULLABLE |  |
| `Processor_Id` | STRING | NULLABLE |  |
| `IP_Address` | STRING | NULLABLE |  |
| `IP_Address_Lookup` | STRING | NULLABLE |  |
| `Order_Status` | STRING | NULLABLE |  |
| `Decline_Reason` | STRING | NULLABLE |  |
| `Is_Cascaded` | STRING | NULLABLE |  |
| `Original_Gateway_Id` | STRING | NULLABLE |  |
| `Original_Decline_Reason` | STRING | NULLABLE |  |
| `Shipped_Date` | DATE | NULLABLE |  |
| `Is_Fraud` | STRING | NULLABLE |  |
| `Fraud_Date` | DATE | NULLABLE |  |
| `Is_Chargeback` | STRING | NULLABLE |  |
| `Chargeback_Date` | DATE | NULLABLE |  |
| `Chargeback_By` | STRING | NULLABLE |  |
| `Is_RMA` | STRING | NULLABLE |  |
| `RMA_Number` | STRING | NULLABLE |  |
| `RMA_Reason` | STRING | NULLABLE |  |
| `RMA_Date` | DATE | NULLABLE |  |
| `RMA_Created_By` | STRING | NULLABLE |  |
| `Return` | STRING | NULLABLE |  |
| `Return_Reason` | STRING | NULLABLE |  |
| `Is_Recurring` | STRING | NULLABLE |  |
| `Recurring_Date` | DATE | NULLABLE |  |
| `Retry_Date` | DATE | NULLABLE |  |
| `Total_Installments` | FLOAT | NULLABLE |  |
| `Transaction_Number` | STRING | NULLABLE |  |
| `Auth_Number` | STRING | NULLABLE |  |
| `Retrying` | STRING | NULLABLE |  |
| `Retries_Left` | STRING | NULLABLE |  |
| `Retry_Attempt` | STRING | NULLABLE |  |
| `Hold_Date` | DATE | NULLABLE |  |
| `Is_Void` | STRING | NULLABLE |  |
| `Void_Amount` | FLOAT | NULLABLE |  |
| `Void_Date` | DATE | NULLABLE |  |
| `Voided_By` | STRING | NULLABLE |  |
| `Is_Refund` | STRING | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Refund_Date` | DATE | NULLABLE |  |
| `Refunded_By` | STRING | NULLABLE |  |
| `Refund_Note` | STRING | NULLABLE |  |
| `AFID` | STRING | NULLABLE |  |
| `SID` | STRING | NULLABLE |  |
| `AFFID` | STRING | NULLABLE |  |
| `C1` | STRING | NULLABLE |  |
| `C2` | STRING | NULLABLE |  |
| `C3` | STRING | NULLABLE |  |
| `BID` | STRING | NULLABLE |  |
| `AID` | STRING | NULLABLE |  |
| `OPT` | STRING | NULLABLE |  |
| `Rebill_Discount` | FLOAT | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `Parent_Order_Id` | STRING | NULLABLE |  |
| `Product_Id` | STRING | NULLABLE |  |
| `Product_Name` | STRING | NULLABLE |  |
| `Product_Attributes` | STRING | NULLABLE |  |
| `Is_Product_Shippable` | STRING | NULLABLE |  |
| `Product_Price` | FLOAT | NULLABLE |  |
| `Product_Sku_#` | STRING | NULLABLE |  |
| `Product_Category` | STRING | NULLABLE |  |
| `Description` | STRING | NULLABLE |  |
| `Quantity` | FLOAT | NULLABLE |  |
| `Declared_Value` | FLOAT | NULLABLE |  |
| `Confirmation` | STRING | NULLABLE |  |
| `Confirmation_Date` | DATE | NULLABLE |  |
| `Next_Recurring_Product` | STRING | NULLABLE |  |
| `Next_Recurring_Product_Id` | STRING | NULLABLE |  |
| `Acquisition_Date_Time` | DATETIME | NULLABLE |  |
| `Blacklisted` | STRING | NULLABLE |  |
| `Ancestor_Order_Id` | STRING | NULLABLE |  |
| `Decline_Salvage_Discount` | FLOAT | NULLABLE |  |
| `Decline_Salvage_Discount_%` | FLOAT | NULLABLE |  |
| `Test` | STRING | NULLABLE |  |
| `Is_Cancel` | STRING | NULLABLE |  |
| `Hold_Type` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Offer_Id` | STRING | NULLABLE |  |
| `Billing_Model_Id` | STRING | NULLABLE |  |
| `Notes` | STRING | NULLABLE |  |
| `Promo_Code` | STRING | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `last_1_word` | STRING | NULLABLE |  |
| `last_2_words` | STRING | NULLABLE |  |
| `last_3_words` | STRING | NULLABLE |  |
| `IP_Country_Name` | STRING | NULLABLE |  |
| `CAMPAIGN_KEY` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Updated_Cust_ID` | STRING | NULLABLE |  |
| `Updated_Order_ID` | STRING | NULLABLE |  |
| `Spend_Country` | STRING | NULLABLE |  |
| `Tax_Country` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Product_Name_updated` | INTEGER | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle_Updated` | INTEGER | NULLABLE |  |
| `Tax_Country_Code` | STRING | NULLABLE |  |
| `Spend_Country_Code` | STRING | NULLABLE |  |
| `Exchange_Rate` | FLOAT | NULLABLE |  |
| `Sales_Tax_Rate_Non_US` | FLOAT | NULLABLE |  |
| `Plan_Price_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Total_Native_Currency` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_USD` | FLOAT | NULLABLE |  |
| `Order_Total_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `FINAL_ORDER_STATUS` | INTEGER | NULLABLE |  |
| `AFID_CHANNEL` | INTEGER | NULLABLE |  |
| `Refund_Amount_USD` | FLOAT | NULLABLE |  |
| `Prev_Date_of_Sale` | DATE | NULLABLE |  |
| `Next_Date_of_Sale` | DATE | NULLABLE |  |
| `Reg_BC_Period` | INTEGER | NULLABLE |  |
| `Privious_BC_date_SOT` | DATE | NULLABLE |  |
| `Actual_BC_days_SOT` | INTEGER | NULLABLE |  |
| `Expected_BC_days_SOT` | INTEGER | NULLABLE |  |
| `Delay_days_SOT` | INTEGER | NULLABLE |  |
| `Next_BC_date_Actual` | DATE | NULLABLE |  |
| `Next_BC_Date_Calculated` | DATE | NULLABLE |  |
| `Delay_Crystal_Ball` | INTEGER | NULLABLE |  |
| `Product_Name_Final_Main` | STRING | NULLABLE |  |
| `Allocation_Percentage` | FLOAT | NULLABLE |  |
| `Plan_Price_Allocated_USD` | FLOAT | NULLABLE |  |
| `Order_Total_Allocated_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Allocated_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Allocated_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Allocated_USD` | FLOAT | NULLABLE |  |

---

## View Name: Sales_SS_API {#sales-ss-api}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-01T10:44:40.324000+00:00  
**Modified**: 2025-09-01T10:44:40.324000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Order_Id` | STRING | NULLABLE |  |
| `Created_By` | STRING | NULLABLE |  |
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
| `Ship_Phone` | STRING | NULLABLE |  |
| `Ship_Email` | STRING | NULLABLE |  |
| `Ship_Method_Name` | STRING | NULLABLE |  |
| `Ship_Method_Description` | STRING | NULLABLE |  |
| `Ship_Group_Name` | STRING | NULLABLE |  |
| `Ship_Group_Code` | STRING | NULLABLE |  |
| `Ship_Price` | FLOAT | NULLABLE |  |
| `Weight` | STRING | NULLABLE |  |
| `Delivery_Confirmation` | STRING | NULLABLE |  |
| `Signature_Confirmation` | STRING | NULLABLE |  |
| `Non_Taxable_Total` | FLOAT | NULLABLE |  |
| `Taxable_Total` | FLOAT | NULLABLE |  |
| `Sub_Total` | FLOAT | NULLABLE |  |
| `Sales_Tax_Percent` | FLOAT | NULLABLE |  |
| `Sales_Tax_Factor` | FLOAT | NULLABLE |  |
| `Order_Total` | FLOAT | NULLABLE |  |
| `Date_of_Sale` | DATE | NULLABLE |  |
| `Time_of_Sale` | TIME | NULLABLE |  |
| `Tracking_Number` | STRING | NULLABLE |  |
| `Payment` | STRING | NULLABLE |  |
| `Campaign_Id` | STRING | NULLABLE |  |
| `Customer_Number` | STRING | NULLABLE |  |
| `Prospect_Number` | STRING | NULLABLE |  |
| `CNPJ_CPF_ID_Document_ID` | STRING | NULLABLE |  |
| `Credit_Card_Number` | STRING | NULLABLE |  |
| `Credit_Card_Expiration` | STRING | NULLABLE |  |
| `Prepaid_Match` | STRING | NULLABLE |  |
| `Gateway_Id` | STRING | NULLABLE |  |
| `Gateway_Alias` | STRING | NULLABLE |  |
| `Gateway_Processing_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Reserve_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Transaction_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Chargeback_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Descriptor` | STRING | NULLABLE |  |
| `Gateway_Customer_Service_Number` | STRING | NULLABLE |  |
| `Processor_Id` | STRING | NULLABLE |  |
| `IP_Address` | STRING | NULLABLE |  |
| `IP_Address_Lookup` | STRING | NULLABLE |  |
| `Order_Status` | STRING | NULLABLE |  |
| `Decline_Reason` | STRING | NULLABLE |  |
| `Is_Cascaded` | STRING | NULLABLE |  |
| `Original_Gateway_Id` | STRING | NULLABLE |  |
| `Original_Decline_Reason` | STRING | NULLABLE |  |
| `Shipped_Date` | DATE | NULLABLE |  |
| `Is_Fraud` | STRING | NULLABLE |  |
| `Fraud_Date` | DATE | NULLABLE |  |
| `Is_Chargeback` | STRING | NULLABLE |  |
| `Chargeback_Date` | DATE | NULLABLE |  |
| `Chargeback_By` | STRING | NULLABLE |  |
| `Is_RMA` | STRING | NULLABLE |  |
| `RMA_Number` | STRING | NULLABLE |  |
| `RMA_Reason` | STRING | NULLABLE |  |
| `RMA_Date` | DATE | NULLABLE |  |
| `RMA_Created_By` | STRING | NULLABLE |  |
| `Return` | STRING | NULLABLE |  |
| `Return_Reason` | STRING | NULLABLE |  |
| `Is_Recurring` | STRING | NULLABLE |  |
| `Recurring_Date` | DATE | NULLABLE |  |
| `Retry_Date` | DATE | NULLABLE |  |
| `Total_Installments` | FLOAT | NULLABLE |  |
| `Transaction_Number` | STRING | NULLABLE |  |
| `Auth_Number` | STRING | NULLABLE |  |
| `Retrying` | STRING | NULLABLE |  |
| `Retries_Left` | STRING | NULLABLE |  |
| `Retry_Attempt` | STRING | NULLABLE |  |
| `Hold_Date` | DATE | NULLABLE |  |
| `Is_Void` | STRING | NULLABLE |  |
| `Void_Amount` | FLOAT | NULLABLE |  |
| `Void_Date` | DATE | NULLABLE |  |
| `Voided_By` | STRING | NULLABLE |  |
| `Is_Refund` | STRING | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Refund_Date` | DATE | NULLABLE |  |
| `Refunded_By` | STRING | NULLABLE |  |
| `Refund_Note` | STRING | NULLABLE |  |
| `AFID` | STRING | NULLABLE |  |
| `SID` | STRING | NULLABLE |  |
| `AFFID` | STRING | NULLABLE |  |
| `C1` | STRING | NULLABLE |  |
| `C2` | STRING | NULLABLE |  |
| `C3` | STRING | NULLABLE |  |
| `BID` | STRING | NULLABLE |  |
| `AID` | STRING | NULLABLE |  |
| `OPT` | STRING | NULLABLE |  |
| `Rebill_Discount` | FLOAT | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `Parent_Order_Id` | STRING | NULLABLE |  |
| `Product_Id` | STRING | NULLABLE |  |
| `Product_Name` | STRING | NULLABLE |  |
| `Product_Attributes` | STRING | NULLABLE |  |
| `Is_Product_Shippable` | STRING | NULLABLE |  |
| `Product_Price` | FLOAT | NULLABLE |  |
| `Product_Sku_#` | STRING | NULLABLE |  |
| `Product_Category` | STRING | NULLABLE |  |
| `Description` | STRING | NULLABLE |  |
| `Quantity` | FLOAT | NULLABLE |  |
| `Declared_Value` | FLOAT | NULLABLE |  |
| `Confirmation` | STRING | NULLABLE |  |
| `Confirmation_Date` | DATE | NULLABLE |  |
| `Next_Recurring_Product` | STRING | NULLABLE |  |
| `Next_Recurring_Product_Id` | STRING | NULLABLE |  |
| `Acquisition_Date_Time` | DATETIME | NULLABLE |  |
| `Blacklisted` | STRING | NULLABLE |  |
| `Ancestor_Order_Id` | STRING | NULLABLE |  |
| `Decline_Salvage_Discount` | FLOAT | NULLABLE |  |
| `Decline_Salvage_Discount_%` | FLOAT | NULLABLE |  |
| `Test` | STRING | NULLABLE |  |
| `Is_Cancel` | STRING | NULLABLE |  |
| `Hold_Type` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Offer_Id` | STRING | NULLABLE |  |
| `Billing_Model_Id` | STRING | NULLABLE |  |
| `Notes` | STRING | NULLABLE |  |
| `Promo_Code` | STRING | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `last_1_word` | STRING | NULLABLE |  |
| `last_2_words` | STRING | NULLABLE |  |
| `last_3_words` | STRING | NULLABLE |  |
| `IP_Country_Name` | STRING | NULLABLE |  |
| `CAMPAIGN_KEY` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Updated_Cust_ID` | STRING | NULLABLE |  |
| `Updated_Order_ID` | STRING | NULLABLE |  |
| `Spend_Country` | STRING | NULLABLE |  |
| `Tax_Country` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Product_Name_updated` | STRING | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle_Updated` | INTEGER | NULLABLE |  |
| `Tax_Country_Code` | STRING | NULLABLE |  |
| `Spend_Country_Code` | STRING | NULLABLE |  |
| `Exchange_Rate` | FLOAT | NULLABLE |  |
| `Sales_Tax_Rate_Non_US` | FLOAT | NULLABLE |  |
| `Plan_Price_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Total_Native_Currency` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_USD` | FLOAT | NULLABLE |  |
| `Order_Total_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `FINAL_ORDER_STATUS` | INTEGER | NULLABLE |  |
| `AFID_CHANNEL` | INTEGER | NULLABLE |  |
| `Refund_Amount_USD` | FLOAT | NULLABLE |  |
| `Prev_Date_of_Sale` | DATE | NULLABLE |  |
| `Next_Date_of_Sale` | DATE | NULLABLE |  |
| `Reg_BC_Period` | INTEGER | NULLABLE |  |
| `Privious_BC_date_SOT` | DATE | NULLABLE |  |
| `Actual_BC_days_SOT` | INTEGER | NULLABLE |  |
| `Expected_BC_days_SOT` | INTEGER | NULLABLE |  |
| `Delay_days_SOT` | INTEGER | NULLABLE |  |
| `Next_BC_date_Actual` | DATE | NULLABLE |  |
| `Next_BC_Date_Calculated` | DATE | NULLABLE |  |
| `Delay_Crystal_Ball` | INTEGER | NULLABLE |  |
| `Product_Name_Final_Main` | STRING | NULLABLE |  |
| `Allocation_Percentage` | FLOAT | NULLABLE |  |
| `Plan_Price_Allocated_USD` | FLOAT | NULLABLE |  |
| `Order_Total_Allocated_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Allocated_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Allocated_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Allocated_USD` | FLOAT | NULLABLE |  |

---

## View Name: Sales_SS_Merged {#sales-ss-merged}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-08-14T14:32:03.904000+00:00  
**Modified**: 2025-08-14T14:32:03.904000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Order_Id` | STRING | NULLABLE |  |
| `Created_By` | STRING | NULLABLE |  |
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
| `Ship_Phone` | STRING | NULLABLE |  |
| `Ship_Email` | STRING | NULLABLE |  |
| `Ship_Method_Name` | STRING | NULLABLE |  |
| `Ship_Method_Description` | STRING | NULLABLE |  |
| `Ship_Group_Name` | STRING | NULLABLE |  |
| `Ship_Group_Code` | STRING | NULLABLE |  |
| `Ship_Price` | FLOAT | NULLABLE |  |
| `Weight` | STRING | NULLABLE |  |
| `Delivery_Confirmation` | STRING | NULLABLE |  |
| `Signature_Confirmation` | STRING | NULLABLE |  |
| `Non_Taxable_Total` | FLOAT | NULLABLE |  |
| `Taxable_Total` | FLOAT | NULLABLE |  |
| `Sub_Total` | FLOAT | NULLABLE |  |
| `Sales_Tax_Percent` | FLOAT | NULLABLE |  |
| `Sales_Tax_Factor` | FLOAT | NULLABLE |  |
| `Order_Total` | FLOAT | NULLABLE |  |
| `Date_of_Sale` | DATE | NULLABLE |  |
| `Time_of_Sale` | TIME | NULLABLE |  |
| `Tracking_Number` | STRING | NULLABLE |  |
| `Payment` | STRING | NULLABLE |  |
| `Campaign_Id` | STRING | NULLABLE |  |
| `Customer_Number` | STRING | NULLABLE |  |
| `Prospect_Number` | STRING | NULLABLE |  |
| `CNPJ_CPF_ID_Document_ID` | STRING | NULLABLE |  |
| `Credit_Card_Number` | STRING | NULLABLE |  |
| `Credit_Card_Expiration` | STRING | NULLABLE |  |
| `Prepaid_Match` | STRING | NULLABLE |  |
| `Gateway_Id` | STRING | NULLABLE |  |
| `Gateway_Alias` | STRING | NULLABLE |  |
| `Gateway_Processing_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Reserve_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Transaction_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Chargeback_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Descriptor` | STRING | NULLABLE |  |
| `Gateway_Customer_Service_Number` | STRING | NULLABLE |  |
| `Processor_Id` | STRING | NULLABLE |  |
| `IP_Address` | STRING | NULLABLE |  |
| `IP_Address_Lookup` | STRING | NULLABLE |  |
| `Order_Status` | STRING | NULLABLE |  |
| `Decline_Reason` | STRING | NULLABLE |  |
| `Is_Cascaded` | STRING | NULLABLE |  |
| `Original_Gateway_Id` | STRING | NULLABLE |  |
| `Original_Decline_Reason` | STRING | NULLABLE |  |
| `Shipped_Date` | DATE | NULLABLE |  |
| `Is_Fraud` | STRING | NULLABLE |  |
| `Fraud_Date` | DATE | NULLABLE |  |
| `Is_Chargeback` | STRING | NULLABLE |  |
| `Chargeback_Date` | DATE | NULLABLE |  |
| `Chargeback_By` | STRING | NULLABLE |  |
| `Is_RMA` | STRING | NULLABLE |  |
| `RMA_Number` | STRING | NULLABLE |  |
| `RMA_Reason` | STRING | NULLABLE |  |
| `RMA_Date` | DATE | NULLABLE |  |
| `RMA_Created_By` | STRING | NULLABLE |  |
| `Return` | STRING | NULLABLE |  |
| `Return_Reason` | STRING | NULLABLE |  |
| `Is_Recurring` | STRING | NULLABLE |  |
| `Recurring_Date` | DATE | NULLABLE |  |
| `Retry_Date` | DATE | NULLABLE |  |
| `Total_Installments` | FLOAT | NULLABLE |  |
| `Transaction_Number` | STRING | NULLABLE |  |
| `Auth_Number` | STRING | NULLABLE |  |
| `Retrying` | STRING | NULLABLE |  |
| `Retries_Left` | STRING | NULLABLE |  |
| `Retry_Attempt` | STRING | NULLABLE |  |
| `Hold_Date` | DATE | NULLABLE |  |
| `Is_Void` | STRING | NULLABLE |  |
| `Void_Amount` | FLOAT | NULLABLE |  |
| `Void_Date` | DATE | NULLABLE |  |
| `Voided_By` | STRING | NULLABLE |  |
| `Is_Refund` | STRING | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Refund_Date` | DATE | NULLABLE |  |
| `Refunded_By` | STRING | NULLABLE |  |
| `Refund_Note` | STRING | NULLABLE |  |
| `AFID` | STRING | NULLABLE |  |
| `SID` | STRING | NULLABLE |  |
| `AFFID` | STRING | NULLABLE |  |
| `C1` | STRING | NULLABLE |  |
| `C2` | STRING | NULLABLE |  |
| `C3` | STRING | NULLABLE |  |
| `BID` | STRING | NULLABLE |  |
| `AID` | STRING | NULLABLE |  |
| `OPT` | STRING | NULLABLE |  |
| `Rebill_Discount` | FLOAT | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `Parent_Order_Id` | STRING | NULLABLE |  |
| `Product_Id` | STRING | NULLABLE |  |
| `Product_Name` | STRING | NULLABLE |  |
| `Product_Attributes` | STRING | NULLABLE |  |
| `Is_Product_Shippable` | STRING | NULLABLE |  |
| `Product_Price` | FLOAT | NULLABLE |  |
| `Product_Sku_#` | STRING | NULLABLE |  |
| `Product_Category` | STRING | NULLABLE |  |
| `Description` | STRING | NULLABLE |  |
| `Quantity` | FLOAT | NULLABLE |  |
| `Declared_Value` | FLOAT | NULLABLE |  |
| `Confirmation` | STRING | NULLABLE |  |
| `Confirmation_Date` | DATE | NULLABLE |  |
| `Next_Recurring_Product` | STRING | NULLABLE |  |
| `Next_Recurring_Product_Id` | STRING | NULLABLE |  |
| `Acquisition_Date_Time` | DATETIME | NULLABLE |  |
| `Blacklisted` | STRING | NULLABLE |  |
| `Ancestor_Order_Id` | STRING | NULLABLE |  |
| `Decline_Salvage_Discount` | FLOAT | NULLABLE |  |
| `Decline_Salvage_Discount_%` | FLOAT | NULLABLE |  |
| `Test` | STRING | NULLABLE |  |
| `Is_Cancel` | STRING | NULLABLE |  |
| `Hold_Type` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Offer_Id` | STRING | NULLABLE |  |
| `Billing_Model_Id` | STRING | NULLABLE |  |
| `Notes` | STRING | NULLABLE |  |
| `Promo_Code` | STRING | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `last_1_word` | STRING | NULLABLE |  |
| `last_2_words` | STRING | NULLABLE |  |
| `last_3_words` | STRING | NULLABLE |  |
| `IP_Country_Name` | STRING | NULLABLE |  |
| `CAMPAIGN_KEY` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Updated_Cust_ID` | STRING | NULLABLE |  |
| `Updated_Order_ID` | STRING | NULLABLE |  |
| `Spend_Country` | STRING | NULLABLE |  |
| `Tax_Country` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Product_Name_updated` | INTEGER | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle_Updated` | INTEGER | NULLABLE |  |
| `Tax_Country_Code` | STRING | NULLABLE |  |
| `Spend_Country_Code` | STRING | NULLABLE |  |
| `Exchange_Rate` | FLOAT | NULLABLE |  |
| `Sales_Tax_Rate_Non_US` | FLOAT | NULLABLE |  |
| `Plan_Price_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Total_Native_Currency` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_USD` | FLOAT | NULLABLE |  |
| `Order_Total_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `FINAL_ORDER_STATUS` | INTEGER | NULLABLE |  |
| `AFID_CHANNEL` | INTEGER | NULLABLE |  |
| `Refund_Amount_USD` | FLOAT | NULLABLE |  |
| `Prev_Date_of_Sale` | DATE | NULLABLE |  |
| `Next_Date_of_Sale` | DATE | NULLABLE |  |
| `Reg_BC_Period` | INTEGER | NULLABLE |  |
| `Privious_BC_date_SOT` | DATE | NULLABLE |  |
| `Actual_BC_days_SOT` | INTEGER | NULLABLE |  |
| `Expected_BC_days_SOT` | INTEGER | NULLABLE |  |
| `Delay_days_SOT` | INTEGER | NULLABLE |  |
| `Next_BC_date_Actual` | DATE | NULLABLE |  |
| `Next_BC_Date_Calculated` | DATE | NULLABLE |  |
| `Delay_Crystal_Ball` | INTEGER | NULLABLE |  |
| `Product_Name_Final_Main` | STRING | NULLABLE |  |
| `Allocation_Percentage` | FLOAT | NULLABLE |  |
| `Plan_Price_Allocated_USD` | FLOAT | NULLABLE |  |
| `Order_Total_Allocated_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Allocated_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Allocated_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Allocated_USD` | FLOAT | NULLABLE |  |

---

## Table Name: Sales_SS_TBL_Merged {#sales-ss-tbl-merged}
**Type**: TABLE  
**Rows**: 70  
**Size**: 93,296 bytes  
**Created**: 2025-08-22T13:10:58.696000+00:00  
**Modified**: 2025-08-22T13:10:58.697000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Order_Id` | STRING | NULLABLE |  |
| `Created_By` | STRING | NULLABLE |  |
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
| `Ship_Phone` | STRING | NULLABLE |  |
| `Ship_Email` | STRING | NULLABLE |  |
| `Ship_Method_Name` | STRING | NULLABLE |  |
| `Ship_Method_Description` | STRING | NULLABLE |  |
| `Ship_Group_Name` | STRING | NULLABLE |  |
| `Ship_Group_Code` | STRING | NULLABLE |  |
| `Ship_Price` | FLOAT | NULLABLE |  |
| `Weight` | STRING | NULLABLE |  |
| `Delivery_Confirmation` | STRING | NULLABLE |  |
| `Signature_Confirmation` | STRING | NULLABLE |  |
| `Non_Taxable_Total` | FLOAT | NULLABLE |  |
| `Taxable_Total` | FLOAT | NULLABLE |  |
| `Sub_Total` | FLOAT | NULLABLE |  |
| `Sales_Tax_Percent` | FLOAT | NULLABLE |  |
| `Sales_Tax_Factor` | FLOAT | NULLABLE |  |
| `Order_Total` | FLOAT | NULLABLE |  |
| `Date_of_Sale` | DATE | NULLABLE |  |
| `Time_of_Sale` | TIME | NULLABLE |  |
| `Tracking_Number` | STRING | NULLABLE |  |
| `Payment` | STRING | NULLABLE |  |
| `Campaign_Id` | STRING | NULLABLE |  |
| `Customer_Number` | STRING | NULLABLE |  |
| `Prospect_Number` | STRING | NULLABLE |  |
| `CNPJ_CPF_ID_Document_ID` | STRING | NULLABLE |  |
| `Credit_Card_Number` | STRING | NULLABLE |  |
| `Credit_Card_Expiration` | STRING | NULLABLE |  |
| `Prepaid_Match` | STRING | NULLABLE |  |
| `Gateway_Id` | STRING | NULLABLE |  |
| `Gateway_Alias` | STRING | NULLABLE |  |
| `Gateway_Processing_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Reserve_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Transaction_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Chargeback_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Descriptor` | STRING | NULLABLE |  |
| `Gateway_Customer_Service_Number` | STRING | NULLABLE |  |
| `Processor_Id` | STRING | NULLABLE |  |
| `IP_Address` | STRING | NULLABLE |  |
| `IP_Address_Lookup` | STRING | NULLABLE |  |
| `Order_Status` | STRING | NULLABLE |  |
| `Decline_Reason` | STRING | NULLABLE |  |
| `Is_Cascaded` | STRING | NULLABLE |  |
| `Original_Gateway_Id` | STRING | NULLABLE |  |
| `Original_Decline_Reason` | STRING | NULLABLE |  |
| `Shipped_Date` | DATE | NULLABLE |  |
| `Is_Fraud` | STRING | NULLABLE |  |
| `Fraud_Date` | DATE | NULLABLE |  |
| `Is_Chargeback` | STRING | NULLABLE |  |
| `Chargeback_Date` | DATE | NULLABLE |  |
| `Chargeback_By` | STRING | NULLABLE |  |
| `Is_RMA` | STRING | NULLABLE |  |
| `RMA_Number` | STRING | NULLABLE |  |
| `RMA_Reason` | STRING | NULLABLE |  |
| `RMA_Date` | DATE | NULLABLE |  |
| `RMA_Created_By` | STRING | NULLABLE |  |
| `Return` | STRING | NULLABLE |  |
| `Return_Reason` | STRING | NULLABLE |  |
| `Is_Recurring` | STRING | NULLABLE |  |
| `Recurring_Date` | DATE | NULLABLE |  |
| `Retry_Date` | DATE | NULLABLE |  |
| `Total_Installments` | FLOAT | NULLABLE |  |
| `Transaction_Number` | STRING | NULLABLE |  |
| `Auth_Number` | STRING | NULLABLE |  |
| `Retrying` | STRING | NULLABLE |  |
| `Retries_Left` | STRING | NULLABLE |  |
| `Retry_Attempt` | STRING | NULLABLE |  |
| `Hold_Date` | DATE | NULLABLE |  |
| `Is_Void` | STRING | NULLABLE |  |
| `Void_Amount` | FLOAT | NULLABLE |  |
| `Void_Date` | DATE | NULLABLE |  |
| `Voided_By` | STRING | NULLABLE |  |
| `Is_Refund` | STRING | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Refund_Date` | DATE | NULLABLE |  |
| `Refunded_By` | STRING | NULLABLE |  |
| `Refund_Note` | STRING | NULLABLE |  |
| `AFID` | STRING | NULLABLE |  |
| `SID` | STRING | NULLABLE |  |
| `AFFID` | STRING | NULLABLE |  |
| `C1` | STRING | NULLABLE |  |
| `C2` | STRING | NULLABLE |  |
| `C3` | STRING | NULLABLE |  |
| `BID` | STRING | NULLABLE |  |
| `AID` | STRING | NULLABLE |  |
| `OPT` | STRING | NULLABLE |  |
| `Rebill_Discount` | FLOAT | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `Parent_Order_Id` | STRING | NULLABLE |  |
| `Product_Id` | STRING | NULLABLE |  |
| `Product_Name` | STRING | NULLABLE |  |
| `Product_Attributes` | STRING | NULLABLE |  |
| `Is_Product_Shippable` | STRING | NULLABLE |  |
| `Product_Price` | FLOAT | NULLABLE |  |
| `Product_Sku_#` | STRING | NULLABLE |  |
| `Product_Category` | STRING | NULLABLE |  |
| `Description` | STRING | NULLABLE |  |
| `Quantity` | FLOAT | NULLABLE |  |
| `Declared_Value` | FLOAT | NULLABLE |  |
| `Confirmation` | STRING | NULLABLE |  |
| `Confirmation_Date` | DATE | NULLABLE |  |
| `Next_Recurring_Product` | STRING | NULLABLE |  |
| `Next_Recurring_Product_Id` | STRING | NULLABLE |  |
| `Acquisition_Date_Time` | DATETIME | NULLABLE |  |
| `Blacklisted` | STRING | NULLABLE |  |
| `Ancestor_Order_Id` | STRING | NULLABLE |  |
| `Decline_Salvage_Discount` | FLOAT | NULLABLE |  |
| `Decline_Salvage_Discount_%` | FLOAT | NULLABLE |  |
| `Test` | STRING | NULLABLE |  |
| `Is_Cancel` | STRING | NULLABLE |  |
| `Hold_Type` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Offer_Id` | STRING | NULLABLE |  |
| `Billing_Model_Id` | STRING | NULLABLE |  |
| `Notes` | STRING | NULLABLE |  |
| `Promo_Code` | STRING | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `last_1_word` | STRING | NULLABLE |  |
| `last_2_words` | STRING | NULLABLE |  |
| `last_3_words` | STRING | NULLABLE |  |
| `IP_Country_Name` | STRING | NULLABLE |  |
| `CAMPAIGN_KEY` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Updated_Cust_ID` | STRING | NULLABLE |  |
| `Updated_Order_ID` | STRING | NULLABLE |  |
| `Spend_Country` | STRING | NULLABLE |  |
| `Tax_Country` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Product_Name_updated` | STRING | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle_Updated` | INTEGER | NULLABLE |  |
| `Tax_Country_Code` | STRING | NULLABLE |  |
| `Spend_Country_Code` | STRING | NULLABLE |  |
| `Exchange_Rate` | FLOAT | NULLABLE |  |
| `Sales_Tax_Rate_Non_US` | FLOAT | NULLABLE |  |
| `Plan_Price_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Total_Native_Currency` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_USD` | FLOAT | NULLABLE |  |
| `Order_Total_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `FINAL_ORDER_STATUS` | INTEGER | NULLABLE |  |
| `AFID_CHANNEL` | INTEGER | NULLABLE |  |
| `Refund_Amount_USD` | FLOAT | NULLABLE |  |
| `Prev_Date_of_Sale` | DATE | NULLABLE |  |
| `Next_Date_of_Sale` | DATE | NULLABLE |  |
| `Reg_BC_Period` | INTEGER | NULLABLE |  |
| `Privious_BC_date_SOT` | DATE | NULLABLE |  |
| `Actual_BC_days_SOT` | INTEGER | NULLABLE |  |
| `Expected_BC_days_SOT` | INTEGER | NULLABLE |  |
| `Delay_days_SOT` | INTEGER | NULLABLE |  |
| `Next_BC_date_Actual` | DATE | NULLABLE |  |
| `Next_BC_Date_Calculated` | DATE | NULLABLE |  |
| `Delay_Crystal_Ball` | INTEGER | NULLABLE |  |
| `Product_Name_Final_Main` | STRING | NULLABLE |  |
| `Allocation_Percentage` | FLOAT | NULLABLE |  |
| `Plan_Price_Allocated_USD` | FLOAT | NULLABLE |  |
| `Order_Total_Allocated_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Allocated_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Allocated_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Allocated_USD` | FLOAT | NULLABLE |  |

---

## View Name: Sales_SS_original_API_Merged {#sales-ss-original-api-merged}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-19T17:15:12.050000+00:00  
**Modified**: 2025-09-19T17:15:12.050000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `last_updated` | STRING | NULLABLE |  |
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
| `Entity_Name` | STRING | NULLABLE |  |
| `last_1_word` | STRING | NULLABLE |  |
| `last_2_words` | STRING | NULLABLE |  |
| `last_3_words` | STRING | NULLABLE |  |
| `IP_Country_Code` | STRING | NULLABLE |  |
| `Bill_Country_Code` | STRING | NULLABLE |  |
| `Ship_Country_Code` | STRING | NULLABLE |  |
| `CAMPAIGN_KEY` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Country_Code` | STRING | NULLABLE |  |
| `AFID_CHANNEL` | INTEGER | NULLABLE |  |
| `Updated_Cust_ID` | STRING | NULLABLE |  |
| `Updated_Order_ID` | STRING | NULLABLE |  |
| `Spend_Country` | STRING | NULLABLE |  |
| `Tax_Country` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Product_Name_updated` | STRING | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle_Updated` | INTEGER | NULLABLE |  |
| `Spend_Country_Code` | STRING | NULLABLE |  |
| `Tax_Country_Code` | STRING | NULLABLE |  |
| `Exchange_Rate` | FLOAT | NULLABLE |  |
| `Sales_Tax_Rate_Non_US` | FLOAT | NULLABLE |  |
| `Plan_Price_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Total_Native_Currency` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_USD` | FLOAT | NULLABLE |  |
| `Order_Total_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Refund_Amount_USD` | FLOAT | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Refund_Date` | DATE | NULLABLE |  |
| `Prev_Date_of_Sale` | DATE | NULLABLE |  |
| `Next_Date_of_Sale` | DATE | NULLABLE |  |
| `Reg_BC_Period` | INTEGER | NULLABLE |  |
| `Privious_BC_date_SOT` | DATE | NULLABLE |  |
| `Actual_BC_days_SOT` | INTEGER | NULLABLE |  |
| `Expected_BC_days_SOT` | INTEGER | NULLABLE |  |
| `Delay_days_SOT` | INTEGER | NULLABLE |  |
| `Next_BC_date_Actual` | DATE | NULLABLE |  |
| `Next_BC_Date_Calculated` | DATE | NULLABLE |  |
| `Delay_Crystal_Ball` | INTEGER | NULLABLE |  |
| `Product_Name_Final_Main` | STRING | NULLABLE |  |
| `Allocation_Percentage` | FLOAT | NULLABLE |  |
| `Plan_Price_Allocated_USD` | FLOAT | NULLABLE |  |
| `Order_Total_Allocated_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Allocated_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Allocated_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Allocated_USD` | FLOAT | NULLABLE |  |

---

## Table Name: Sales_SS_original_API_Merged_TBL {#sales-ss-original-api-merged-tbl}
**Type**: TABLE  
**Rows**: 86,709  
**Size**: 68,888,180 bytes  
**Created**: 2025-11-19T07:40:15.774000+00:00  
**Modified**: 2025-11-19T07:40:15.775000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `last_updated` | STRING | NULLABLE |  |
| `Order_Id` | STRING | NULLABLE |  |
| `Bill_Country` | STRING | NULLABLE |  |
| `Bill_Email` | STRING | NULLABLE |  |
| `Ship_Country` | STRING | NULLABLE |  |
| `Sub_Total` | STRING | NULLABLE |  |
| `Sales_Tax_Percent` | STRING | NULLABLE |  |
| `Sales_Tax_Factor` | STRING | NULLABLE |  |
| `Order_Total` | STRING | NULLABLE |  |
| `Date_of_Sale` | DATE | NULLABLE |  |
| `Payment` | STRING | NULLABLE |  |
| `Campaign_Id` | STRING | NULLABLE |  |
| `Customer_Number` | STRING | NULLABLE |  |
| `Gateway_Id` | STRING | NULLABLE |  |
| `Gateway_Descriptor` | STRING | NULLABLE |  |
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
| `Transaction_Number` | STRING | NULLABLE |  |
| `Is_Void` | STRING | NULLABLE |  |
| `Void_Amount` | STRING | NULLABLE |  |
| `Void_Date` | STRING | NULLABLE |  |
| `Is_Refund` | STRING | NULLABLE |  |
| `AFID` | STRING | NULLABLE |  |
| `Billing_Cycle` | STRING | NULLABLE |  |
| `Parent_Order_Id` | STRING | NULLABLE |  |
| `Product_Id` | STRING | NULLABLE |  |
| `Product_Name` | STRING | NULLABLE |  |
| `Product_Price` | STRING | NULLABLE |  |
| `Product_Sku` | STRING | NULLABLE |  |
| `Quantity` | STRING | NULLABLE |  |
| `Acquisition_Date_Time` | STRING | NULLABLE |  |
| `Ancestor_Order_Id` | STRING | NULLABLE |  |
| `Decline_Salvage_Discount_per` | STRING | NULLABLE |  |
| `Test` | STRING | NULLABLE |  |
| `Hold_Type` | STRING | NULLABLE |  |
| `Offer_Id` | STRING | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `last_1_word` | STRING | NULLABLE |  |
| `last_2_words` | STRING | NULLABLE |  |
| `last_3_words` | STRING | NULLABLE |  |
| `IP_Country_Code` | STRING | NULLABLE |  |
| `Bill_Country_Code` | STRING | NULLABLE |  |
| `Ship_Country_Code` | STRING | NULLABLE |  |
| `CAMPAIGN_KEY` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Country_Code` | STRING | NULLABLE |  |
| `AFID_CHANNEL` | INTEGER | NULLABLE |  |
| `Updated_Cust_ID` | STRING | NULLABLE |  |
| `Updated_Order_ID` | STRING | NULLABLE |  |
| `Spend_Country` | STRING | NULLABLE |  |
| `Tax_Country` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Product_Name_updated` | STRING | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle_Updated` | INTEGER | NULLABLE |  |
| `Spend_Country_Code` | STRING | NULLABLE |  |
| `Tax_Country_Code` | STRING | NULLABLE |  |
| `Exchange_Rate` | FLOAT | NULLABLE |  |
| `Sales_Tax_Rate_Non_US` | FLOAT | NULLABLE |  |
| `Plan_Price_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Total_Native_Currency` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_USD` | FLOAT | NULLABLE |  |
| `Order_Total_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Refund_Amount_USD` | FLOAT | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Refund_Date` | DATE | NULLABLE |  |
| `Prev_Date_of_Sale` | DATE | NULLABLE |  |
| `Next_Date_of_Sale` | DATE | NULLABLE |  |
| `Reg_BC_Period` | INTEGER | NULLABLE |  |
| `Privious_BC_date_SOT` | DATE | NULLABLE |  |
| `Actual_BC_days_SOT` | INTEGER | NULLABLE |  |
| `Expected_BC_days_SOT` | INTEGER | NULLABLE |  |
| `Delay_days_SOT` | INTEGER | NULLABLE |  |
| `Next_BC_date_Actual` | DATE | NULLABLE |  |
| `Next_BC_Date_Calculated` | DATE | NULLABLE |  |
| `Delay_Crystal_Ball` | INTEGER | NULLABLE |  |
| `Spend_Country_Code_AFID` | STRING | NULLABLE |  |
| `Product_Name_Final_Merged` | STRING | NULLABLE |  |
| `Product_Name_Final_Main` | STRING | NULLABLE |  |
| `Allocation_Percentage` | FLOAT | NULLABLE |  |
| `Plan_Price_Allocated_USD` | FLOAT | NULLABLE |  |
| `Order_Total_Allocated_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Allocated_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Allocated_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Allocated_USD` | FLOAT | NULLABLE |  |
| `Product_Name_Final_Main_Merged` | STRING | NULLABLE |  |

---

## Table Name: Sticky_AT {#sticky-at}
**Type**: TABLE  
**Rows**: 4,680,321  
**Size**: 4,561,327,340 bytes  
**Created**: 2025-07-21T06:23:34.615000+00:00  
**Modified**: 2025-08-20T09:35:31+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Order_Id` | STRING | NULLABLE |  |
| `Created_By` | STRING | NULLABLE |  |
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
| `Ship_Phone` | STRING | NULLABLE |  |
| `Ship_Email` | STRING | NULLABLE |  |
| `Ship_Method_Name` | STRING | NULLABLE |  |
| `Ship_Method_Description` | STRING | NULLABLE |  |
| `Ship_Group_Name` | STRING | NULLABLE |  |
| `Ship_Group_Code` | STRING | NULLABLE |  |
| `Ship_Price` | FLOAT | NULLABLE |  |
| `Weight` | STRING | NULLABLE |  |
| `Delivery_Confirmation` | STRING | NULLABLE |  |
| `Signature_Confirmation` | STRING | NULLABLE |  |
| `Non_Taxable_Total` | FLOAT | NULLABLE |  |
| `Taxable_Total` | FLOAT | NULLABLE |  |
| `Sub_Total` | FLOAT | NULLABLE |  |
| `Sales_Tax_Percent` | FLOAT | NULLABLE |  |
| `Sales_Tax_Factor` | FLOAT | NULLABLE |  |
| `Order_Total` | FLOAT | NULLABLE |  |
| `Date_of_Sale` | DATE | NULLABLE |  |
| `Time_of_Sale` | DATETIME | NULLABLE |  |
| `Tracking_Number` | STRING | NULLABLE |  |
| `Payment` | STRING | NULLABLE |  |
| `Campaign_Id` | STRING | NULLABLE |  |
| `Customer_Number` | STRING | NULLABLE |  |
| `Prospect_Number` | STRING | NULLABLE |  |
| `CNPJ_CPF_ID_Document_ID` | STRING | NULLABLE |  |
| `Credit_Card_Number` | STRING | NULLABLE |  |
| `Credit_Card_Expiration` | STRING | NULLABLE |  |
| `Prepaid_Match` | STRING | NULLABLE |  |
| `Gateway_Id` | STRING | NULLABLE |  |
| `Gateway_Alias` | STRING | NULLABLE |  |
| `Gateway_Processing_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Reserve_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Transaction_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Chargeback_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Descriptor` | STRING | NULLABLE |  |
| `Gateway_Customer_Service_Number` | STRING | NULLABLE |  |
| `Processor_Id` | STRING | NULLABLE |  |
| `IP_Address` | STRING | NULLABLE |  |
| `IP_Address_Lookup` | STRING | NULLABLE |  |
| `Order_Status` | STRING | NULLABLE |  |
| `Decline_Reason` | STRING | NULLABLE |  |
| `Is_Cascaded` | STRING | NULLABLE |  |
| `Original_Gateway_Id` | STRING | NULLABLE |  |
| `Original_Decline_Reason` | STRING | NULLABLE |  |
| `Shipped_Date` | DATE | NULLABLE |  |
| `Is_Fraud` | STRING | NULLABLE |  |
| `Fraud_Date` | DATE | NULLABLE |  |
| `Is_Chargeback` | STRING | NULLABLE |  |
| `Chargeback_Date` | DATE | NULLABLE |  |
| `Chargeback_By` | STRING | NULLABLE |  |
| `Is_RMA` | STRING | NULLABLE |  |
| `RMA_Number` | STRING | NULLABLE |  |
| `RMA_Reason` | STRING | NULLABLE |  |
| `RMA_Date` | DATE | NULLABLE |  |
| `RMA_Created_By` | STRING | NULLABLE |  |
| `Return` | STRING | NULLABLE |  |
| `Return_Reason` | STRING | NULLABLE |  |
| `Is_Recurring` | STRING | NULLABLE |  |
| `Recurring_Date` | DATE | NULLABLE |  |
| `Retry_Date` | DATE | NULLABLE |  |
| `Total_Installments` | FLOAT | NULLABLE |  |
| `Transaction_Number` | STRING | NULLABLE |  |
| `Auth_Number` | STRING | NULLABLE |  |
| `Retrying` | STRING | NULLABLE |  |
| `Retries_Left` | STRING | NULLABLE |  |
| `Retry_Attempt` | STRING | NULLABLE |  |
| `Hold_Date` | DATE | NULLABLE |  |
| `Is_Void` | STRING | NULLABLE |  |
| `Void_Amount` | FLOAT | NULLABLE |  |
| `Void_Date` | DATE | NULLABLE |  |
| `Voided_By` | STRING | NULLABLE |  |
| `Is_Refund` | STRING | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Refund_Date` | DATE | NULLABLE |  |
| `Refunded_By` | STRING | NULLABLE |  |
| `Refund_Note` | STRING | NULLABLE |  |
| `AFID` | STRING | NULLABLE |  |
| `SID` | STRING | NULLABLE |  |
| `AFFID` | STRING | NULLABLE |  |
| `C1` | STRING | NULLABLE |  |
| `C2` | STRING | NULLABLE |  |
| `C3` | STRING | NULLABLE |  |
| `BID` | STRING | NULLABLE |  |
| `AID` | STRING | NULLABLE |  |
| `OPT` | STRING | NULLABLE |  |
| `Rebill_Discount` | FLOAT | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `Parent_Order_Id` | STRING | NULLABLE |  |
| `Product_Id` | STRING | NULLABLE |  |
| `Product_Name` | STRING | NULLABLE |  |
| `Product_Attributes` | STRING | NULLABLE |  |
| `Is_Product_Shippable` | STRING | NULLABLE |  |
| `Product_Price` | FLOAT | NULLABLE |  |
| `Product_Sku_#` | STRING | NULLABLE |  |
| `Product_Category` | STRING | NULLABLE |  |
| `Description` | STRING | NULLABLE |  |
| `Quantity` | FLOAT | NULLABLE |  |
| `Declared_Value` | FLOAT | NULLABLE |  |
| `Confirmation` | STRING | NULLABLE |  |
| `Confirmation_Date` | DATE | NULLABLE |  |
| `Next_Recurring_Product` | STRING | NULLABLE |  |
| `Next_Recurring_Product_Id` | STRING | NULLABLE |  |
| `Acquisition_Date_Time` | DATETIME | NULLABLE |  |
| `Blacklisted` | STRING | NULLABLE |  |
| `Ancestor_Order_Id` | STRING | NULLABLE |  |
| `Decline_Salvage_Discount` | FLOAT | NULLABLE |  |
| `Decline_Salvage_Discount_%` | FLOAT | NULLABLE |  |
| `Test` | STRING | NULLABLE |  |
| `Is_Cancel` | STRING | NULLABLE |  |
| `Hold_Type` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Offer_Id` | STRING | NULLABLE |  |
| `Billing_Model_Id` | STRING | NULLABLE |  |
| `Notes` | STRING | NULLABLE |  |
| `Promo_Code` | STRING | NULLABLE |  |

---

## Table Name: Sticky_CN {#sticky-cn}
**Type**: TABLE  
**Rows**: 182,592  
**Size**: 178,752,512 bytes  
**Created**: 2025-07-18T11:25:06.150000+00:00  
**Modified**: 2025-07-21T07:20:42.595000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Order_Id` | STRING | NULLABLE |  |
| `Created_By` | STRING | NULLABLE |  |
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
| `Ship_Phone` | STRING | NULLABLE |  |
| `Ship_Email` | STRING | NULLABLE |  |
| `Ship_Method_Name` | STRING | NULLABLE |  |
| `Ship_Method_Description` | STRING | NULLABLE |  |
| `Ship_Group_Name` | STRING | NULLABLE |  |
| `Ship_Group_Code` | STRING | NULLABLE |  |
| `Ship_Price` | FLOAT | NULLABLE |  |
| `Weight` | STRING | NULLABLE |  |
| `Delivery_Confirmation` | STRING | NULLABLE |  |
| `Signature_Confirmation` | STRING | NULLABLE |  |
| `Non_Taxable_Total` | FLOAT | NULLABLE |  |
| `Taxable_Total` | FLOAT | NULLABLE |  |
| `Sub_Total` | FLOAT | NULLABLE |  |
| `Sales_Tax_Percent` | FLOAT | NULLABLE |  |
| `Sales_Tax_Factor` | FLOAT | NULLABLE |  |
| `Order_Total` | FLOAT | NULLABLE |  |
| `Date_of_Sale` | DATE | NULLABLE |  |
| `Time_of_Sale` | DATETIME | NULLABLE |  |
| `Tracking_Number` | STRING | NULLABLE |  |
| `Payment` | STRING | NULLABLE |  |
| `Campaign_Id` | STRING | NULLABLE |  |
| `Customer_Number` | STRING | NULLABLE |  |
| `Prospect_Number` | STRING | NULLABLE |  |
| `CNPJ_CPF_ID_Document_ID` | STRING | NULLABLE |  |
| `Credit_Card_Number` | STRING | NULLABLE |  |
| `Credit_Card_Expiration` | STRING | NULLABLE |  |
| `Prepaid_Match` | STRING | NULLABLE |  |
| `Gateway_Id` | STRING | NULLABLE |  |
| `Gateway_Alias` | STRING | NULLABLE |  |
| `Gateway_Processing_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Reserve_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Transaction_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Chargeback_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Descriptor` | STRING | NULLABLE |  |
| `Gateway_Customer_Service_Number` | STRING | NULLABLE |  |
| `Processor_Id` | STRING | NULLABLE |  |
| `IP_Address` | STRING | NULLABLE |  |
| `IP_Address_Lookup` | STRING | NULLABLE |  |
| `Order_Status` | STRING | NULLABLE |  |
| `Decline_Reason` | STRING | NULLABLE |  |
| `Is_Cascaded` | STRING | NULLABLE |  |
| `Original_Gateway_Id` | STRING | NULLABLE |  |
| `Original_Decline_Reason` | STRING | NULLABLE |  |
| `Shipped_Date` | DATE | NULLABLE |  |
| `Is_Fraud` | STRING | NULLABLE |  |
| `Fraud_Date` | DATE | NULLABLE |  |
| `Is_Chargeback` | STRING | NULLABLE |  |
| `Chargeback_Date` | DATE | NULLABLE |  |
| `Chargeback_By` | STRING | NULLABLE |  |
| `Is_RMA` | STRING | NULLABLE |  |
| `RMA_Number` | STRING | NULLABLE |  |
| `RMA_Reason` | STRING | NULLABLE |  |
| `RMA_Date` | DATE | NULLABLE |  |
| `RMA_Created_By` | STRING | NULLABLE |  |
| `Return` | STRING | NULLABLE |  |
| `Return_Reason` | STRING | NULLABLE |  |
| `Is_Recurring` | STRING | NULLABLE |  |
| `Recurring_Date` | DATE | NULLABLE |  |
| `Retry_Date` | DATE | NULLABLE |  |
| `Total_Installments` | FLOAT | NULLABLE |  |
| `Transaction_Number` | STRING | NULLABLE |  |
| `Auth_Number` | STRING | NULLABLE |  |
| `Retrying` | STRING | NULLABLE |  |
| `Retries_Left` | STRING | NULLABLE |  |
| `Retry_Attempt` | STRING | NULLABLE |  |
| `Hold_Date` | DATE | NULLABLE |  |
| `Is_Void` | STRING | NULLABLE |  |
| `Void_Amount` | FLOAT | NULLABLE |  |
| `Void_Date` | DATE | NULLABLE |  |
| `Voided_By` | STRING | NULLABLE |  |
| `Is_Refund` | STRING | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Refund_Date` | DATE | NULLABLE |  |
| `Refunded_By` | STRING | NULLABLE |  |
| `Refund_Note` | STRING | NULLABLE |  |
| `AFID` | STRING | NULLABLE |  |
| `SID` | STRING | NULLABLE |  |
| `AFFID` | STRING | NULLABLE |  |
| `C1` | STRING | NULLABLE |  |
| `C2` | STRING | NULLABLE |  |
| `C3` | STRING | NULLABLE |  |
| `BID` | STRING | NULLABLE |  |
| `AID` | STRING | NULLABLE |  |
| `OPT` | STRING | NULLABLE |  |
| `Rebill_Discount` | FLOAT | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `Parent_Order_Id` | STRING | NULLABLE |  |
| `Product_Id` | STRING | NULLABLE |  |
| `Product_Name` | STRING | NULLABLE |  |
| `Product_Attributes` | STRING | NULLABLE |  |
| `Is_Product_Shippable` | STRING | NULLABLE |  |
| `Product_Price` | FLOAT | NULLABLE |  |
| `Product_Sku_#` | STRING | NULLABLE |  |
| `Product_Category` | STRING | NULLABLE |  |
| `Description` | STRING | NULLABLE |  |
| `Quantity` | FLOAT | NULLABLE |  |
| `Declared_Value` | FLOAT | NULLABLE |  |
| `Confirmation` | STRING | NULLABLE |  |
| `Confirmation_Date` | DATE | NULLABLE |  |
| `Next_Recurring_Product` | STRING | NULLABLE |  |
| `Next_Recurring_Product_Id` | STRING | NULLABLE |  |
| `Acquisition_Date_Time` | DATE | NULLABLE |  |
| `Blacklisted` | STRING | NULLABLE |  |
| `Ancestor_Order_Id` | STRING | NULLABLE |  |
| `Decline_Salvage_Discount` | FLOAT | NULLABLE |  |
| `Decline_Salvage_Discount_%` | FLOAT | NULLABLE |  |
| `Test` | STRING | NULLABLE |  |
| `Is_Cancel` | STRING | NULLABLE |  |
| `Hold_Type` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Offer_Id` | STRING | NULLABLE |  |
| `Billing_Model_Id` | STRING | NULLABLE |  |
| `Notes` | STRING | NULLABLE |  |
| `Promo_Code` | STRING | NULLABLE |  |

---

## Table Name: Sticky_CT {#sticky-ct}
**Type**: TABLE  
**Rows**: 2,408,039  
**Size**: 2,364,664,045 bytes  
**Created**: 2025-07-18T12:05:21.544000+00:00  
**Modified**: 2025-07-21T07:31:37.101000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Order_Id` | STRING | NULLABLE |  |
| `Created_By` | STRING | NULLABLE |  |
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
| `Ship_Phone` | STRING | NULLABLE |  |
| `Ship_Email` | STRING | NULLABLE |  |
| `Ship_Method_Name` | STRING | NULLABLE |  |
| `Ship_Method_Description` | STRING | NULLABLE |  |
| `Ship_Group_Name` | STRING | NULLABLE |  |
| `Ship_Group_Code` | STRING | NULLABLE |  |
| `Ship_Price` | FLOAT | NULLABLE |  |
| `Weight` | STRING | NULLABLE |  |
| `Delivery_Confirmation` | STRING | NULLABLE |  |
| `Signature_Confirmation` | STRING | NULLABLE |  |
| `Non_Taxable_Total` | FLOAT | NULLABLE |  |
| `Taxable_Total` | FLOAT | NULLABLE |  |
| `Sub_Total` | FLOAT | NULLABLE |  |
| `Sales_Tax_Percent` | FLOAT | NULLABLE |  |
| `Sales_Tax_Factor` | FLOAT | NULLABLE |  |
| `Order_Total` | FLOAT | NULLABLE |  |
| `Date_of_Sale` | DATE | NULLABLE |  |
| `Time_of_Sale` | DATETIME | NULLABLE |  |
| `Tracking_Number` | STRING | NULLABLE |  |
| `Payment` | STRING | NULLABLE |  |
| `Campaign_Id` | STRING | NULLABLE |  |
| `Customer_Number` | STRING | NULLABLE |  |
| `Prospect_Number` | STRING | NULLABLE |  |
| `CNPJ_CPF_ID_Document_ID` | STRING | NULLABLE |  |
| `Credit_Card_Number` | STRING | NULLABLE |  |
| `Credit_Card_Expiration` | STRING | NULLABLE |  |
| `Prepaid_Match` | STRING | NULLABLE |  |
| `Gateway_Id` | STRING | NULLABLE |  |
| `Gateway_Alias` | STRING | NULLABLE |  |
| `Gateway_Processing_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Reserve_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Transaction_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Chargeback_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Descriptor` | STRING | NULLABLE |  |
| `Gateway_Customer_Service_Number` | STRING | NULLABLE |  |
| `Processor_Id` | STRING | NULLABLE |  |
| `IP_Address` | STRING | NULLABLE |  |
| `IP_Address_Lookup` | STRING | NULLABLE |  |
| `Order_Status` | STRING | NULLABLE |  |
| `Decline_Reason` | STRING | NULLABLE |  |
| `Is_Cascaded` | STRING | NULLABLE |  |
| `Original_Gateway_Id` | STRING | NULLABLE |  |
| `Original_Decline_Reason` | STRING | NULLABLE |  |
| `Shipped_Date` | DATE | NULLABLE |  |
| `Is_Fraud` | STRING | NULLABLE |  |
| `Fraud_Date` | DATE | NULLABLE |  |
| `Is_Chargeback` | STRING | NULLABLE |  |
| `Chargeback_Date` | DATE | NULLABLE |  |
| `Chargeback_By` | STRING | NULLABLE |  |
| `Is_RMA` | STRING | NULLABLE |  |
| `RMA_Number` | STRING | NULLABLE |  |
| `RMA_Reason` | STRING | NULLABLE |  |
| `RMA_Date` | DATE | NULLABLE |  |
| `RMA_Created_By` | STRING | NULLABLE |  |
| `Return` | STRING | NULLABLE |  |
| `Return_Reason` | STRING | NULLABLE |  |
| `Is_Recurring` | STRING | NULLABLE |  |
| `Recurring_Date` | DATE | NULLABLE |  |
| `Retry_Date` | DATE | NULLABLE |  |
| `Total_Installments` | FLOAT | NULLABLE |  |
| `Transaction_Number` | STRING | NULLABLE |  |
| `Auth_Number` | STRING | NULLABLE |  |
| `Retrying` | STRING | NULLABLE |  |
| `Retries_Left` | STRING | NULLABLE |  |
| `Retry_Attempt` | STRING | NULLABLE |  |
| `Hold_Date` | DATE | NULLABLE |  |
| `Is_Void` | STRING | NULLABLE |  |
| `Void_Amount` | FLOAT | NULLABLE |  |
| `Void_Date` | DATE | NULLABLE |  |
| `Voided_By` | STRING | NULLABLE |  |
| `Is_Refund` | STRING | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Refund_Date` | DATE | NULLABLE |  |
| `Refunded_By` | STRING | NULLABLE |  |
| `Refund_Note` | STRING | NULLABLE |  |
| `AFID` | STRING | NULLABLE |  |
| `SID` | STRING | NULLABLE |  |
| `AFFID` | STRING | NULLABLE |  |
| `C1` | STRING | NULLABLE |  |
| `C2` | STRING | NULLABLE |  |
| `C3` | STRING | NULLABLE |  |
| `BID` | STRING | NULLABLE |  |
| `AID` | STRING | NULLABLE |  |
| `OPT` | STRING | NULLABLE |  |
| `Rebill_Discount` | FLOAT | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `Parent_Order_Id` | STRING | NULLABLE |  |
| `Product_Id` | STRING | NULLABLE |  |
| `Product_Name` | STRING | NULLABLE |  |
| `Product_Attributes` | STRING | NULLABLE |  |
| `Is_Product_Shippable` | STRING | NULLABLE |  |
| `Product_Price` | FLOAT | NULLABLE |  |
| `Product_Sku_#` | STRING | NULLABLE |  |
| `Product_Category` | STRING | NULLABLE |  |
| `Description` | STRING | NULLABLE |  |
| `Quantity` | FLOAT | NULLABLE |  |
| `Declared_Value` | FLOAT | NULLABLE |  |
| `Confirmation` | STRING | NULLABLE |  |
| `Confirmation_Date` | DATE | NULLABLE |  |
| `Next_Recurring_Product` | STRING | NULLABLE |  |
| `Next_Recurring_Product_Id` | STRING | NULLABLE |  |
| `Acquisition_Date_Time` | DATE | NULLABLE |  |
| `Blacklisted` | STRING | NULLABLE |  |
| `Ancestor_Order_Id` | STRING | NULLABLE |  |
| `Decline_Salvage_Discount` | FLOAT | NULLABLE |  |
| `Decline_Salvage_Discount_%` | FLOAT | NULLABLE |  |
| `Test` | STRING | NULLABLE |  |
| `Is_Cancel` | STRING | NULLABLE |  |
| `Hold_Type` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Offer_Id` | STRING | NULLABLE |  |
| `Billing_Model_Id` | STRING | NULLABLE |  |
| `Notes` | STRING | NULLABLE |  |
| `Promo_Code` | STRING | NULLABLE |  |

---

## Table Name: Sticky_Dim_AFID {#sticky-dim-afid}
**Type**: TABLE  
**Rows**: 344  
**Size**: 32,280 bytes  
**Created**: 2025-11-11T14:19:19.835000+00:00  
**Modified**: 2025-11-11T14:19:19.835000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `AFID` | STRING | NULLABLE |  |
| `Country_Code` | STRING | NULLABLE |  |
| `Source` | STRING | NULLABLE |  |
| `Channel_Name` | STRING | NULLABLE |  |
| `Channel_Type` | STRING | NULLABLE |  |
| `afid_channel` | INTEGER | NULLABLE |  |
| `Country_name` | STRING | NULLABLE |  |
| `JF_App_Name` | STRING | NULLABLE |  |

---

## Table Name: Sticky_Dim_Brand_Map {#sticky-dim-brand-map}
**Type**: TABLE  
**Rows**: 4  
**Size**: 71 bytes  
**Created**: 2025-09-30T10:36:15.968000+00:00  
**Modified**: 2025-09-30T10:36:15.968000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Brand` | STRING | NULLABLE |  |
| `App_name` | STRING | NULLABLE |  |

---

## Table Name: Sticky_Dim_Campaign {#sticky-dim-campaign}
**Type**: TABLE  
**Rows**: 442  
**Size**: 34,564 bytes  
**Created**: 2025-11-28T13:07:17.183000+00:00  
**Modified**: 2025-11-28T13:07:17.183000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Entity` | STRING | NULLABLE |  |
| `Campaign_Id` | STRING | NULLABLE |  |
| `Campaign_Name` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Gateway_Payment_Router` | STRING | NULLABLE |  |

---

## Table Name: Sticky_Dim_Country_Code {#sticky-dim-country-code}
**Type**: TABLE  
**Rows**: 302  
**Size**: 5,572 bytes  
**Created**: 2025-09-01T07:24:17.106000+00:00  
**Modified**: 2025-09-01T07:24:17.106000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Country_Name` | STRING | NULLABLE |  |
| `Country_Code` | STRING | NULLABLE |  |

---

## Table Name: Sticky_Dim_Document_Type_Map {#sticky-dim-document-type-map}
**Type**: TABLE  
**Rows**: 3  
**Size**: 52 bytes  
**Created**: 2025-09-30T10:33:04.244000+00:00  
**Modified**: 2025-09-30T10:33:04.244000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Document_Type` | STRING | NULLABLE |  |
| `App_name` | STRING | NULLABLE |  |

---

## Table Name: Sticky_Dim_Exchnage_Rate {#sticky-dim-exchnage-rate}
**Type**: TABLE  
**Rows**: 10,635  
**Size**: 223,335 bytes  
**Created**: 2025-08-29T19:36:11.872000+00:00  
**Modified**: 2025-11-29T05:30:12.574000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Date` | DATE | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Value_USD` | FLOAT | NULLABLE |  |

---

## Table Name: Sticky_Dim_Gateways {#sticky-dim-gateways}
**Type**: TABLE  
**Rows**: 128  
**Size**: 6,588 bytes  
**Created**: 2025-09-10T17:02:26.986000+00:00  
**Modified**: 2025-11-29T05:30:15.458000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Entity` | STRING | NULLABLE |  |
| `Gateway_ID` | INTEGER | NULLABLE |  |
| `Gateway_Alias` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |

---

## Table Name: Sticky_Dim_Offer {#sticky-dim-offer}
**Type**: TABLE  
**Rows**: 194  
**Size**: 11,582 bytes  
**Created**: 2025-11-18T17:35:18.974000+00:00  
**Modified**: 2025-11-18T17:35:18.974000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Entity` | STRING | NULLABLE |  |
| `ID` | INTEGER | NULLABLE |  |
| `Name` | STRING | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |

---

## Table Name: Sticky_Dim_Order_Status {#sticky-dim-order-status}
**Type**: TABLE  
**Rows**: 5  
**Size**: 146 bytes  
**Created**: 2025-07-26T09:52:03.929000+00:00  
**Modified**: 2025-07-26T09:52:03.929000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Order_Status` | STRING | NULLABLE |  |
| `Code` | INTEGER | NULLABLE |  |
| `Meaning` | STRING | NULLABLE |  |

---

## Table Name: Sticky_Dim_Plan_SOTDays_Map {#sticky-dim-plan-sotdays-map}
**Type**: TABLE  
**Rows**: 1  
**Size**: 18 bytes  
**Created**: 2025-09-23T14:37:55.419000+00:00  
**Modified**: 2025-09-23T14:37:55.419000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Plan Name` | STRING | NULLABLE |  |
| `Delay days` | INTEGER | NULLABLE |  |

---

## Table Name: Sticky_Dim_Product {#sticky-dim-product}
**Type**: TABLE  
**Rows**: 123  
**Size**: 6,562 bytes  
**Created**: 2025-11-28T12:53:23.109000+00:00  
**Modified**: 2025-11-28T12:53:23.109000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Entity` | STRING | NULLABLE |  |
| `Product_Id` | STRING | NULLABLE |  |
| `Product_Name` | STRING | NULLABLE |  |
| `Product_Price` | FLOAT | NULLABLE |  |
| `Product_Name_updated` | STRING | NULLABLE |  |
| `New_Product_Id` | STRING | NULLABLE |  |

---

## Table Name: Sticky_Dim_SS {#sticky-dim-ss}
**Type**: TABLE  
**Rows**: 76  
**Size**: 3,602 bytes  
**Created**: 2025-11-19T16:45:35.622000+00:00  
**Modified**: 2025-11-19T16:45:35.622000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Product_Name_Final_SS` | STRING | NULLABLE |  |
| `Product_Name_Final_Main` | STRING | NULLABLE |  |
| `Start_date` | STRING | NULLABLE |  |
| `End_date` | STRING | NULLABLE |  |
| `Allocation_Percentage` | STRING | NULLABLE |  |

---

## Table Name: Sticky_Dim_Sales_Tax {#sticky-dim-sales-tax}
**Type**: TABLE  
**Rows**: 18  
**Size**: 432 bytes  
**Created**: 2025-09-17T10:24:22.268000+00:00  
**Modified**: 2025-09-17T10:24:22.268000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Country` | STRING | NULLABLE |  |
| `VAT_Rate` | FLOAT | NULLABLE |  |
| `From_Date` | DATE | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |

---

## Table Name: Sticky_FS {#sticky-fs}
**Type**: TABLE  
**Rows**: 1,363,352  
**Size**: 1,334,087,153 bytes  
**Created**: 2025-07-18T11:35:35.616000+00:00  
**Modified**: 2025-07-21T07:23:27.814000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Order_Id` | STRING | NULLABLE |  |
| `Created_By` | STRING | NULLABLE |  |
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
| `Ship_Phone` | STRING | NULLABLE |  |
| `Ship_Email` | STRING | NULLABLE |  |
| `Ship_Method_Name` | STRING | NULLABLE |  |
| `Ship_Method_Description` | STRING | NULLABLE |  |
| `Ship_Group_Name` | STRING | NULLABLE |  |
| `Ship_Group_Code` | STRING | NULLABLE |  |
| `Ship_Price` | FLOAT | NULLABLE |  |
| `Weight` | STRING | NULLABLE |  |
| `Delivery_Confirmation` | STRING | NULLABLE |  |
| `Signature_Confirmation` | STRING | NULLABLE |  |
| `Non_Taxable_Total` | FLOAT | NULLABLE |  |
| `Taxable_Total` | FLOAT | NULLABLE |  |
| `Sub_Total` | FLOAT | NULLABLE |  |
| `Sales_Tax_Percent` | FLOAT | NULLABLE |  |
| `Sales_Tax_Factor` | FLOAT | NULLABLE |  |
| `Order_Total` | FLOAT | NULLABLE |  |
| `Date_of_Sale` | DATE | NULLABLE |  |
| `Time_of_Sale` | DATETIME | NULLABLE |  |
| `Tracking_Number` | STRING | NULLABLE |  |
| `Payment` | STRING | NULLABLE |  |
| `Campaign_Id` | STRING | NULLABLE |  |
| `Customer_Number` | STRING | NULLABLE |  |
| `Prospect_Number` | STRING | NULLABLE |  |
| `CNPJ_CPF_ID_Document_ID` | STRING | NULLABLE |  |
| `Credit_Card_Number` | STRING | NULLABLE |  |
| `Credit_Card_Expiration` | STRING | NULLABLE |  |
| `Prepaid_Match` | STRING | NULLABLE |  |
| `Gateway_Id` | STRING | NULLABLE |  |
| `Gateway_Alias` | STRING | NULLABLE |  |
| `Gateway_Processing_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Reserve_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Transaction_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Chargeback_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Descriptor` | STRING | NULLABLE |  |
| `Gateway_Customer_Service_Number` | STRING | NULLABLE |  |
| `Processor_Id` | STRING | NULLABLE |  |
| `IP_Address` | STRING | NULLABLE |  |
| `IP_Address_Lookup` | STRING | NULLABLE |  |
| `Order_Status` | STRING | NULLABLE |  |
| `Decline_Reason` | STRING | NULLABLE |  |
| `Is_Cascaded` | STRING | NULLABLE |  |
| `Original_Gateway_Id` | STRING | NULLABLE |  |
| `Original_Decline_Reason` | STRING | NULLABLE |  |
| `Shipped_Date` | DATE | NULLABLE |  |
| `Is_Fraud` | STRING | NULLABLE |  |
| `Fraud_Date` | DATE | NULLABLE |  |
| `Is_Chargeback` | STRING | NULLABLE |  |
| `Chargeback_Date` | DATE | NULLABLE |  |
| `Chargeback_By` | STRING | NULLABLE |  |
| `Is_RMA` | STRING | NULLABLE |  |
| `RMA_Number` | STRING | NULLABLE |  |
| `RMA_Reason` | STRING | NULLABLE |  |
| `RMA_Date` | DATE | NULLABLE |  |
| `RMA_Created_By` | STRING | NULLABLE |  |
| `Return` | STRING | NULLABLE |  |
| `Return_Reason` | STRING | NULLABLE |  |
| `Is_Recurring` | STRING | NULLABLE |  |
| `Recurring_Date` | DATE | NULLABLE |  |
| `Retry_Date` | DATE | NULLABLE |  |
| `Total_Installments` | FLOAT | NULLABLE |  |
| `Transaction_Number` | STRING | NULLABLE |  |
| `Auth_Number` | STRING | NULLABLE |  |
| `Retrying` | STRING | NULLABLE |  |
| `Retries_Left` | STRING | NULLABLE |  |
| `Retry_Attempt` | STRING | NULLABLE |  |
| `Hold_Date` | DATE | NULLABLE |  |
| `Is_Void` | STRING | NULLABLE |  |
| `Void_Amount` | FLOAT | NULLABLE |  |
| `Void_Date` | DATE | NULLABLE |  |
| `Voided_By` | STRING | NULLABLE |  |
| `Is_Refund` | STRING | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Refund_Date` | DATE | NULLABLE |  |
| `Refunded_By` | STRING | NULLABLE |  |
| `Refund_Note` | STRING | NULLABLE |  |
| `AFID` | STRING | NULLABLE |  |
| `SID` | STRING | NULLABLE |  |
| `AFFID` | STRING | NULLABLE |  |
| `C1` | STRING | NULLABLE |  |
| `C2` | STRING | NULLABLE |  |
| `C3` | STRING | NULLABLE |  |
| `BID` | STRING | NULLABLE |  |
| `AID` | STRING | NULLABLE |  |
| `OPT` | STRING | NULLABLE |  |
| `Rebill_Discount` | FLOAT | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `Parent_Order_Id` | STRING | NULLABLE |  |
| `Product_Id` | STRING | NULLABLE |  |
| `Product_Name` | STRING | NULLABLE |  |
| `Product_Attributes` | STRING | NULLABLE |  |
| `Is_Product_Shippable` | STRING | NULLABLE |  |
| `Product_Price` | FLOAT | NULLABLE |  |
| `Product_Sku_#` | STRING | NULLABLE |  |
| `Product_Category` | STRING | NULLABLE |  |
| `Description` | STRING | NULLABLE |  |
| `Quantity` | FLOAT | NULLABLE |  |
| `Declared_Value` | FLOAT | NULLABLE |  |
| `Confirmation` | STRING | NULLABLE |  |
| `Confirmation_Date` | DATE | NULLABLE |  |
| `Next_Recurring_Product` | STRING | NULLABLE |  |
| `Next_Recurring_Product_Id` | STRING | NULLABLE |  |
| `Acquisition_Date_Time` | DATE | NULLABLE |  |
| `Blacklisted` | STRING | NULLABLE |  |
| `Ancestor_Order_Id` | STRING | NULLABLE |  |
| `Decline_Salvage_Discount` | FLOAT | NULLABLE |  |
| `Decline_Salvage_Discount_%` | FLOAT | NULLABLE |  |
| `Test` | STRING | NULLABLE |  |
| `Is_Cancel` | STRING | NULLABLE |  |
| `Hold_Type` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Offer_Id` | STRING | NULLABLE |  |
| `Billing_Model_Id` | STRING | NULLABLE |  |
| `Notes` | STRING | NULLABLE |  |
| `Promo_Code` | STRING | NULLABLE |  |

---

## Table Name: Sticky_JF {#sticky-jf}
**Type**: TABLE  
**Rows**: 5,036,902  
**Size**: 5,087,843,750 bytes  
**Created**: 2025-07-18T12:41:02.993000+00:00  
**Modified**: 2025-08-18T13:33:27.634000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Order_Id` | STRING | NULLABLE |  |
| `Created_By` | STRING | NULLABLE |  |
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
| `Ship_Phone` | STRING | NULLABLE |  |
| `Ship_Email` | STRING | NULLABLE |  |
| `Ship_Method_Name` | STRING | NULLABLE |  |
| `Ship_Method_Description` | STRING | NULLABLE |  |
| `Ship_Group_Name` | STRING | NULLABLE |  |
| `Ship_Group_Code` | STRING | NULLABLE |  |
| `Ship_Price` | FLOAT | NULLABLE |  |
| `Weight` | STRING | NULLABLE |  |
| `Delivery_Confirmation` | STRING | NULLABLE |  |
| `Signature_Confirmation` | STRING | NULLABLE |  |
| `Non_Taxable_Total` | FLOAT | NULLABLE |  |
| `Taxable_Total` | FLOAT | NULLABLE |  |
| `Sub_Total` | FLOAT | NULLABLE |  |
| `Sales_Tax_Percent` | FLOAT | NULLABLE |  |
| `Sales_Tax_Factor` | FLOAT | NULLABLE |  |
| `Order_Total` | FLOAT | NULLABLE |  |
| `Date_of_Sale` | DATE | NULLABLE |  |
| `Time_of_Sale` | DATETIME | NULLABLE |  |
| `Tracking_Number` | STRING | NULLABLE |  |
| `Payment` | STRING | NULLABLE |  |
| `Campaign_Id` | STRING | NULLABLE |  |
| `Customer_Number` | STRING | NULLABLE |  |
| `Prospect_Number` | STRING | NULLABLE |  |
| `CNPJ_CPF_ID_Document_ID` | STRING | NULLABLE |  |
| `Credit_Card_Number` | STRING | NULLABLE |  |
| `Credit_Card_Expiration` | STRING | NULLABLE |  |
| `Prepaid_Match` | STRING | NULLABLE |  |
| `Gateway_Id` | STRING | NULLABLE |  |
| `Gateway_Alias` | STRING | NULLABLE |  |
| `Gateway_Processing_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Reserve_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Transaction_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Chargeback_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Descriptor` | STRING | NULLABLE |  |
| `Gateway_Customer_Service_Number` | STRING | NULLABLE |  |
| `Processor_Id` | STRING | NULLABLE |  |
| `IP_Address` | STRING | NULLABLE |  |
| `IP_Address_Lookup` | STRING | NULLABLE |  |
| `Order_Status` | STRING | NULLABLE |  |
| `Decline_Reason` | STRING | NULLABLE |  |
| `Is_Cascaded` | STRING | NULLABLE |  |
| `Original_Gateway_Id` | STRING | NULLABLE |  |
| `Original_Decline_Reason` | STRING | NULLABLE |  |
| `Shipped_Date` | DATE | NULLABLE |  |
| `Is_Fraud` | STRING | NULLABLE |  |
| `Fraud_Date` | DATE | NULLABLE |  |
| `Is_Chargeback` | STRING | NULLABLE |  |
| `Chargeback_Date` | DATE | NULLABLE |  |
| `Chargeback_By` | STRING | NULLABLE |  |
| `Is_RMA` | STRING | NULLABLE |  |
| `RMA_Number` | STRING | NULLABLE |  |
| `RMA_Reason` | STRING | NULLABLE |  |
| `RMA_Date` | DATE | NULLABLE |  |
| `RMA_Created_By` | STRING | NULLABLE |  |
| `Return` | STRING | NULLABLE |  |
| `Return_Reason` | STRING | NULLABLE |  |
| `Is_Recurring` | STRING | NULLABLE |  |
| `Recurring_Date` | DATE | NULLABLE |  |
| `Retry_Date` | DATE | NULLABLE |  |
| `Total_Installments` | FLOAT | NULLABLE |  |
| `Transaction_Number` | STRING | NULLABLE |  |
| `Auth_Number` | STRING | NULLABLE |  |
| `Retrying` | STRING | NULLABLE |  |
| `Retries_Left` | STRING | NULLABLE |  |
| `Retry_Attempt` | STRING | NULLABLE |  |
| `Hold_Date` | DATE | NULLABLE |  |
| `Is_Void` | STRING | NULLABLE |  |
| `Void_Amount` | FLOAT | NULLABLE |  |
| `Void_Date` | DATE | NULLABLE |  |
| `Voided_By` | STRING | NULLABLE |  |
| `Is_Refund` | STRING | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Refund_Date` | DATE | NULLABLE |  |
| `Refunded_By` | STRING | NULLABLE |  |
| `Refund_Note` | STRING | NULLABLE |  |
| `AFID` | STRING | NULLABLE |  |
| `SID` | STRING | NULLABLE |  |
| `AFFID` | STRING | NULLABLE |  |
| `C1` | STRING | NULLABLE |  |
| `C2` | STRING | NULLABLE |  |
| `C3` | STRING | NULLABLE |  |
| `BID` | STRING | NULLABLE |  |
| `AID` | STRING | NULLABLE |  |
| `OPT` | STRING | NULLABLE |  |
| `Rebill_Discount` | FLOAT | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `Parent_Order_Id` | STRING | NULLABLE |  |
| `Product_Id` | STRING | NULLABLE |  |
| `Product_Name` | STRING | NULLABLE |  |
| `Product_Attributes` | STRING | NULLABLE |  |
| `Is_Product_Shippable` | STRING | NULLABLE |  |
| `Product_Price` | FLOAT | NULLABLE |  |
| `Product_Sku_#` | STRING | NULLABLE |  |
| `Product_Category` | STRING | NULLABLE |  |
| `Description` | STRING | NULLABLE |  |
| `Quantity` | FLOAT | NULLABLE |  |
| `Declared_Value` | FLOAT | NULLABLE |  |
| `Confirmation` | STRING | NULLABLE |  |
| `Confirmation_Date` | DATE | NULLABLE |  |
| `Next_Recurring_Product` | STRING | NULLABLE |  |
| `Next_Recurring_Product_Id` | STRING | NULLABLE |  |
| `Acquisition_Date_Time` | DATETIME | NULLABLE |  |
| `Blacklisted` | STRING | NULLABLE |  |
| `Ancestor_Order_Id` | STRING | NULLABLE |  |
| `Decline_Salvage_Discount` | FLOAT | NULLABLE |  |
| `Decline_Salvage_Discount_%` | FLOAT | NULLABLE |  |
| `Test` | STRING | NULLABLE |  |
| `Is_Cancel` | STRING | NULLABLE |  |
| `Hold_Type` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Offer_Id` | STRING | NULLABLE |  |
| `Billing_Model_Id` | STRING | NULLABLE |  |
| `Notes` | STRING | NULLABLE |  |
| `Promo_Code` | STRING | NULLABLE |  |

---

## Table Name: Sticky_JFD {#sticky-jfd}
**Type**: TABLE  
**Rows**: 5,031,443  
**Size**: 5,122,591,244 bytes  
**Created**: 2025-08-22T13:16:16.709000+00:00  
**Modified**: 2025-08-22T13:16:16.709000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Order_Id` | STRING | NULLABLE |  |
| `Created_By` | STRING | NULLABLE |  |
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
| `Ship_Phone` | STRING | NULLABLE |  |
| `Ship_Email` | STRING | NULLABLE |  |
| `Ship_Method_Name` | STRING | NULLABLE |  |
| `Ship_Method_Description` | STRING | NULLABLE |  |
| `Ship_Group_Name` | STRING | NULLABLE |  |
| `Ship_Group_Code` | STRING | NULLABLE |  |
| `Ship_Price` | FLOAT | NULLABLE |  |
| `Weight` | STRING | NULLABLE |  |
| `Delivery_Confirmation` | STRING | NULLABLE |  |
| `Signature_Confirmation` | STRING | NULLABLE |  |
| `Non_Taxable_Total` | FLOAT | NULLABLE |  |
| `Taxable_Total` | FLOAT | NULLABLE |  |
| `Sub_Total` | FLOAT | NULLABLE |  |
| `Sales_Tax_Percent` | FLOAT | NULLABLE |  |
| `Sales_Tax_Factor` | FLOAT | NULLABLE |  |
| `Order_Total` | FLOAT | NULLABLE |  |
| `Date_of_Sale` | DATE | NULLABLE |  |
| `Time_of_Sale` | DATETIME | NULLABLE |  |
| `Tracking_Number` | STRING | NULLABLE |  |
| `Payment` | STRING | NULLABLE |  |
| `Campaign_Id` | STRING | NULLABLE |  |
| `Customer_Number` | STRING | NULLABLE |  |
| `Prospect_Number` | STRING | NULLABLE |  |
| `CNPJ_CPF_ID_Document_ID` | STRING | NULLABLE |  |
| `Credit_Card_Number` | STRING | NULLABLE |  |
| `Credit_Card_Expiration` | STRING | NULLABLE |  |
| `Prepaid_Match` | STRING | NULLABLE |  |
| `Gateway_Id` | STRING | NULLABLE |  |
| `Gateway_Alias` | STRING | NULLABLE |  |
| `Gateway_Processing_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Reserve_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Transaction_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Chargeback_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Descriptor` | STRING | NULLABLE |  |
| `Gateway_Customer_Service_Number` | STRING | NULLABLE |  |
| `Processor_Id` | STRING | NULLABLE |  |
| `IP_Address` | STRING | NULLABLE |  |
| `IP_Address_Lookup` | STRING | NULLABLE |  |
| `Order_Status` | STRING | NULLABLE |  |
| `Decline_Reason` | STRING | NULLABLE |  |
| `Is_Cascaded` | STRING | NULLABLE |  |
| `Original_Gateway_Id` | STRING | NULLABLE |  |
| `Original_Decline_Reason` | STRING | NULLABLE |  |
| `Shipped_Date` | DATE | NULLABLE |  |
| `Is_Fraud` | STRING | NULLABLE |  |
| `Fraud_Date` | DATE | NULLABLE |  |
| `Is_Chargeback` | STRING | NULLABLE |  |
| `Chargeback_Date` | DATE | NULLABLE |  |
| `Chargeback_By` | STRING | NULLABLE |  |
| `Is_RMA` | STRING | NULLABLE |  |
| `RMA_Number` | STRING | NULLABLE |  |
| `RMA_Reason` | STRING | NULLABLE |  |
| `RMA_Date` | DATE | NULLABLE |  |
| `RMA_Created_By` | STRING | NULLABLE |  |
| `Return` | STRING | NULLABLE |  |
| `Return_Reason` | STRING | NULLABLE |  |
| `Is_Recurring` | STRING | NULLABLE |  |
| `Recurring_Date` | DATE | NULLABLE |  |
| `Retry_Date` | DATE | NULLABLE |  |
| `Total_Installments` | FLOAT | NULLABLE |  |
| `Transaction_Number` | STRING | NULLABLE |  |
| `Auth_Number` | STRING | NULLABLE |  |
| `Retrying` | STRING | NULLABLE |  |
| `Retries_Left` | STRING | NULLABLE |  |
| `Retry_Attempt` | STRING | NULLABLE |  |
| `Hold_Date` | DATE | NULLABLE |  |
| `Is_Void` | STRING | NULLABLE |  |
| `Void_Amount` | FLOAT | NULLABLE |  |
| `Void_Date` | DATE | NULLABLE |  |
| `Voided_By` | STRING | NULLABLE |  |
| `Is_Refund` | STRING | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Refund_Date` | DATE | NULLABLE |  |
| `Refunded_By` | STRING | NULLABLE |  |
| `Refund_Note` | STRING | NULLABLE |  |
| `AFID` | STRING | NULLABLE |  |
| `SID` | STRING | NULLABLE |  |
| `AFFID` | STRING | NULLABLE |  |
| `C1` | STRING | NULLABLE |  |
| `C2` | STRING | NULLABLE |  |
| `C3` | STRING | NULLABLE |  |
| `BID` | STRING | NULLABLE |  |
| `AID` | STRING | NULLABLE |  |
| `OPT` | STRING | NULLABLE |  |
| `Rebill_Discount` | FLOAT | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `Parent_Order_Id` | STRING | NULLABLE |  |
| `Product_Id` | STRING | NULLABLE |  |
| `Product_Name` | STRING | NULLABLE |  |
| `Product_Attributes` | STRING | NULLABLE |  |
| `Is_Product_Shippable` | STRING | NULLABLE |  |
| `Product_Price` | FLOAT | NULLABLE |  |
| `Product_Sku_#` | STRING | NULLABLE |  |
| `Product_Category` | STRING | NULLABLE |  |
| `Description` | STRING | NULLABLE |  |
| `Quantity` | FLOAT | NULLABLE |  |
| `Declared_Value` | FLOAT | NULLABLE |  |
| `Confirmation` | STRING | NULLABLE |  |
| `Confirmation_Date` | DATE | NULLABLE |  |
| `Next_Recurring_Product` | STRING | NULLABLE |  |
| `Next_Recurring_Product_Id` | STRING | NULLABLE |  |
| `Acquisition_Date_Time` | DATETIME | NULLABLE |  |
| `Blacklisted` | STRING | NULLABLE |  |
| `Ancestor_Order_Id` | STRING | NULLABLE |  |
| `Decline_Salvage_Discount` | FLOAT | NULLABLE |  |
| `Decline_Salvage_Discount_%` | FLOAT | NULLABLE |  |
| `Test` | STRING | NULLABLE |  |
| `Is_Cancel` | STRING | NULLABLE |  |
| `Hold_Type` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Offer_Id` | STRING | NULLABLE |  |
| `Billing_Model_Id` | STRING | NULLABLE |  |
| `Notes` | STRING | NULLABLE |  |
| `Promo_Code` | STRING | NULLABLE |  |
| `rn` | INTEGER | NULLABLE |  |

---

## Table Name: Sticky_PD {#sticky-pd}
**Type**: TABLE  
**Rows**: 133,380  
**Size**: 129,480,653 bytes  
**Created**: 2025-07-18T11:08:38.676000+00:00  
**Modified**: 2025-08-01T11:28:55.357000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Order_Id` | STRING | NULLABLE |  |
| `Created_By` | STRING | NULLABLE |  |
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
| `Ship_Phone` | STRING | NULLABLE |  |
| `Ship_Email` | STRING | NULLABLE |  |
| `Ship_Method_Name` | STRING | NULLABLE |  |
| `Ship_Method_Description` | STRING | NULLABLE |  |
| `Ship_Group_Name` | STRING | NULLABLE |  |
| `Ship_Group_Code` | STRING | NULLABLE |  |
| `Ship_Price` | FLOAT | NULLABLE |  |
| `Weight` | STRING | NULLABLE |  |
| `Delivery_Confirmation` | STRING | NULLABLE |  |
| `Signature_Confirmation` | STRING | NULLABLE |  |
| `Non_Taxable_Total` | FLOAT | NULLABLE |  |
| `Taxable_Total` | FLOAT | NULLABLE |  |
| `Sub_Total` | FLOAT | NULLABLE |  |
| `Sales_Tax_Percent` | FLOAT | NULLABLE |  |
| `Sales_Tax_Factor` | FLOAT | NULLABLE |  |
| `Order_Total` | FLOAT | NULLABLE |  |
| `Date_of_Sale` | DATE | NULLABLE |  |
| `Time_of_Sale` | DATETIME | NULLABLE |  |
| `Tracking_Number` | STRING | NULLABLE |  |
| `Payment` | STRING | NULLABLE |  |
| `Campaign_Id` | STRING | NULLABLE |  |
| `Customer_Number` | STRING | NULLABLE |  |
| `Prospect_Number` | STRING | NULLABLE |  |
| `CNPJ_CPF_ID_Document_ID` | STRING | NULLABLE |  |
| `Credit_Card_Number` | STRING | NULLABLE |  |
| `Credit_Card_Expiration` | STRING | NULLABLE |  |
| `Prepaid_Match` | STRING | NULLABLE |  |
| `Gateway_Id` | STRING | NULLABLE |  |
| `Gateway_Alias` | STRING | NULLABLE |  |
| `Gateway_Processing_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Reserve_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Transaction_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Chargeback_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Descriptor` | STRING | NULLABLE |  |
| `Gateway_Customer_Service_Number` | STRING | NULLABLE |  |
| `Processor_Id` | STRING | NULLABLE |  |
| `IP_Address` | STRING | NULLABLE |  |
| `IP_Address_Lookup` | STRING | NULLABLE |  |
| `Order_Status` | STRING | NULLABLE |  |
| `Decline_Reason` | STRING | NULLABLE |  |
| `Is_Cascaded` | STRING | NULLABLE |  |
| `Original_Gateway_Id` | STRING | NULLABLE |  |
| `Original_Decline_Reason` | STRING | NULLABLE |  |
| `Shipped_Date` | DATE | NULLABLE |  |
| `Is_Fraud` | STRING | NULLABLE |  |
| `Fraud_Date` | DATE | NULLABLE |  |
| `Is_Chargeback` | STRING | NULLABLE |  |
| `Chargeback_Date` | DATE | NULLABLE |  |
| `Chargeback_By` | STRING | NULLABLE |  |
| `Is_RMA` | STRING | NULLABLE |  |
| `RMA_Number` | STRING | NULLABLE |  |
| `RMA_Reason` | STRING | NULLABLE |  |
| `RMA_Date` | DATE | NULLABLE |  |
| `RMA_Created_By` | STRING | NULLABLE |  |
| `Return` | STRING | NULLABLE |  |
| `Return_Reason` | STRING | NULLABLE |  |
| `Is_Recurring` | STRING | NULLABLE |  |
| `Recurring_Date` | DATE | NULLABLE |  |
| `Retry_Date` | DATE | NULLABLE |  |
| `Total_Installments` | FLOAT | NULLABLE |  |
| `Transaction_Number` | STRING | NULLABLE |  |
| `Auth_Number` | STRING | NULLABLE |  |
| `Retrying` | STRING | NULLABLE |  |
| `Retries_Left` | STRING | NULLABLE |  |
| `Retry_Attempt` | STRING | NULLABLE |  |
| `Hold_Date` | DATE | NULLABLE |  |
| `Is_Void` | STRING | NULLABLE |  |
| `Void_Amount` | FLOAT | NULLABLE |  |
| `Void_Date` | DATE | NULLABLE |  |
| `Voided_By` | STRING | NULLABLE |  |
| `Is_Refund` | STRING | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Refund_Date` | DATE | NULLABLE |  |
| `Refunded_By` | STRING | NULLABLE |  |
| `Refund_Note` | STRING | NULLABLE |  |
| `AFID` | STRING | NULLABLE |  |
| `SID` | STRING | NULLABLE |  |
| `AFFID` | STRING | NULLABLE |  |
| `C1` | STRING | NULLABLE |  |
| `C2` | STRING | NULLABLE |  |
| `C3` | STRING | NULLABLE |  |
| `BID` | STRING | NULLABLE |  |
| `AID` | STRING | NULLABLE |  |
| `OPT` | STRING | NULLABLE |  |
| `Rebill_Discount` | FLOAT | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `Parent_Order_Id` | STRING | NULLABLE |  |
| `Product_Id` | STRING | NULLABLE |  |
| `Product_Name` | STRING | NULLABLE |  |
| `Product_Attributes` | STRING | NULLABLE |  |
| `Is_Product_Shippable` | STRING | NULLABLE |  |
| `Product_Price` | FLOAT | NULLABLE |  |
| `Product_Sku_#` | STRING | NULLABLE |  |
| `Product_Category` | STRING | NULLABLE |  |
| `Description` | STRING | NULLABLE |  |
| `Quantity` | FLOAT | NULLABLE |  |
| `Declared_Value` | FLOAT | NULLABLE |  |
| `Confirmation` | STRING | NULLABLE |  |
| `Confirmation_Date` | DATE | NULLABLE |  |
| `Next_Recurring_Product` | STRING | NULLABLE |  |
| `Next_Recurring_Product_Id` | STRING | NULLABLE |  |
| `Acquisition_Date_Time` | DATETIME | NULLABLE |  |
| `Blacklisted` | STRING | NULLABLE |  |
| `Ancestor_Order_Id` | STRING | NULLABLE |  |
| `Decline_Salvage_Discount` | FLOAT | NULLABLE |  |
| `Decline_Salvage_Discount_%` | FLOAT | NULLABLE |  |
| `Test` | STRING | NULLABLE |  |
| `Is_Cancel` | STRING | NULLABLE |  |
| `Hold_Type` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Offer_Id` | STRING | NULLABLE |  |
| `Billing_Model_Id` | STRING | NULLABLE |  |
| `Notes` | STRING | NULLABLE |  |
| `Promo_Code` | STRING | NULLABLE |  |

---

## Table Name: Sticky_PDFinal {#sticky-pdfinal}
**Type**: TABLE  
**Rows**: 178,510  
**Size**: 173,002,184 bytes  
**Created**: 2025-08-07T12:12:00.036000+00:00  
**Modified**: 2025-08-12T06:21:13.583000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Order_Id` | STRING | NULLABLE |  |
| `Created_By` | STRING | NULLABLE |  |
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
| `Ship_Phone` | STRING | NULLABLE |  |
| `Ship_Email` | STRING | NULLABLE |  |
| `Ship_Method_Name` | STRING | NULLABLE |  |
| `Ship_Method_Description` | STRING | NULLABLE |  |
| `Ship_Group_Name` | STRING | NULLABLE |  |
| `Ship_Group_Code` | STRING | NULLABLE |  |
| `Ship_Price` | FLOAT | NULLABLE |  |
| `Weight` | STRING | NULLABLE |  |
| `Delivery_Confirmation` | STRING | NULLABLE |  |
| `Signature_Confirmation` | STRING | NULLABLE |  |
| `Non_Taxable_Total` | FLOAT | NULLABLE |  |
| `Taxable_Total` | FLOAT | NULLABLE |  |
| `Sub_Total` | FLOAT | NULLABLE |  |
| `Sales_Tax_Percent` | FLOAT | NULLABLE |  |
| `Sales_Tax_Factor` | FLOAT | NULLABLE |  |
| `Order_Total` | FLOAT | NULLABLE |  |
| `Date_of_Sale` | DATE | NULLABLE |  |
| `Time_of_Sale` | TIME | NULLABLE |  |
| `Tracking_Number` | STRING | NULLABLE |  |
| `Payment` | STRING | NULLABLE |  |
| `Campaign_Id` | STRING | NULLABLE |  |
| `Customer_Number` | STRING | NULLABLE |  |
| `Prospect_Number` | STRING | NULLABLE |  |
| `CNPJ_CPF_ID_Document_ID` | STRING | NULLABLE |  |
| `Credit_Card_Number` | STRING | NULLABLE |  |
| `Credit_Card_Expiration` | STRING | NULLABLE |  |
| `Prepaid_Match` | STRING | NULLABLE |  |
| `Gateway_Id` | STRING | NULLABLE |  |
| `Gateway_Alias` | STRING | NULLABLE |  |
| `Gateway_Processing_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Reserve_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Transaction_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Chargeback_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Descriptor` | STRING | NULLABLE |  |
| `Gateway_Customer_Service_Number` | STRING | NULLABLE |  |
| `Processor_Id` | STRING | NULLABLE |  |
| `IP_Address` | STRING | NULLABLE |  |
| `IP_Address_Lookup` | STRING | NULLABLE |  |
| `Order_Status` | STRING | NULLABLE |  |
| `Decline_Reason` | STRING | NULLABLE |  |
| `Is_Cascaded` | STRING | NULLABLE |  |
| `Original_Gateway_Id` | STRING | NULLABLE |  |
| `Original_Decline_Reason` | STRING | NULLABLE |  |
| `Shipped_Date` | DATE | NULLABLE |  |
| `Is_Fraud` | STRING | NULLABLE |  |
| `Fraud_Date` | DATE | NULLABLE |  |
| `Is_Chargeback` | STRING | NULLABLE |  |
| `Chargeback_Date` | DATE | NULLABLE |  |
| `Chargeback_By` | STRING | NULLABLE |  |
| `Is_RMA` | STRING | NULLABLE |  |
| `RMA_Number` | STRING | NULLABLE |  |
| `RMA_Reason` | STRING | NULLABLE |  |
| `RMA_Date` | DATE | NULLABLE |  |
| `RMA_Created_By` | STRING | NULLABLE |  |
| `Return` | STRING | NULLABLE |  |
| `Return_Reason` | STRING | NULLABLE |  |
| `Is_Recurring` | STRING | NULLABLE |  |
| `Recurring_Date` | DATE | NULLABLE |  |
| `Retry_Date` | DATE | NULLABLE |  |
| `Total_Installments` | FLOAT | NULLABLE |  |
| `Transaction_Number` | STRING | NULLABLE |  |
| `Auth_Number` | STRING | NULLABLE |  |
| `Retrying` | STRING | NULLABLE |  |
| `Retries_Left` | STRING | NULLABLE |  |
| `Retry_Attempt` | STRING | NULLABLE |  |
| `Hold_Date` | DATE | NULLABLE |  |
| `Is_Void` | STRING | NULLABLE |  |
| `Void_Amount` | FLOAT | NULLABLE |  |
| `Void_Date` | DATE | NULLABLE |  |
| `Voided_By` | STRING | NULLABLE |  |
| `Is_Refund` | STRING | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Refund_Date` | DATE | NULLABLE |  |
| `Refunded_By` | STRING | NULLABLE |  |
| `Refund_Note` | STRING | NULLABLE |  |
| `AFID` | STRING | NULLABLE |  |
| `SID` | STRING | NULLABLE |  |
| `AFFID` | STRING | NULLABLE |  |
| `C1` | STRING | NULLABLE |  |
| `C2` | STRING | NULLABLE |  |
| `C3` | STRING | NULLABLE |  |
| `BID` | STRING | NULLABLE |  |
| `AID` | STRING | NULLABLE |  |
| `OPT` | STRING | NULLABLE |  |
| `Rebill_Discount` | FLOAT | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `Parent_Order_Id` | STRING | NULLABLE |  |
| `Product_Id` | STRING | NULLABLE |  |
| `Product_Name` | STRING | NULLABLE |  |
| `Product_Attributes` | STRING | NULLABLE |  |
| `Is_Product_Shippable` | STRING | NULLABLE |  |
| `Product_Price` | FLOAT | NULLABLE |  |
| `Product_Sku_#` | STRING | NULLABLE |  |
| `Product_Category` | STRING | NULLABLE |  |
| `Description` | STRING | NULLABLE |  |
| `Quantity` | FLOAT | NULLABLE |  |
| `Declared_Value` | FLOAT | NULLABLE |  |
| `Confirmation` | STRING | NULLABLE |  |
| `Confirmation_Date` | DATE | NULLABLE |  |
| `Next_Recurring_Product` | STRING | NULLABLE |  |
| `Next_Recurring_Product_Id` | STRING | NULLABLE |  |
| `Acquisition_Date_Time` | DATETIME | NULLABLE |  |
| `Blacklisted` | STRING | NULLABLE |  |
| `Ancestor_Order_Id` | STRING | NULLABLE |  |
| `Decline_Salvage_Discount` | FLOAT | NULLABLE |  |
| `Decline_Salvage_Discount_%` | FLOAT | NULLABLE |  |
| `Test` | STRING | NULLABLE |  |
| `Is_Cancel` | STRING | NULLABLE |  |
| `Hold_Type` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Offer_Id` | STRING | NULLABLE |  |
| `Billing_Model_Id` | STRING | NULLABLE |  |
| `Notes` | STRING | NULLABLE |  |
| `Promo_Code` | STRING | NULLABLE |  |

---

## View Name: Sticky_Sales_PD_API_V {#sticky-sales-pd-api-v}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-01T07:00:11.003000+00:00  
**Modified**: 2025-09-01T07:00:11.003000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Order_Id` | STRING | NULLABLE |  |
| `Created_By` | STRING | NULLABLE |  |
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
| `Ship_Phone` | STRING | NULLABLE |  |
| `Ship_Email` | STRING | NULLABLE |  |
| `Ship_Method_Name` | STRING | NULLABLE |  |
| `Ship_Method_Description` | STRING | NULLABLE |  |
| `Ship_Group_Name` | STRING | NULLABLE |  |
| `Ship_Group_Code` | STRING | NULLABLE |  |
| `Ship_Price` | FLOAT | NULLABLE |  |
| `Weight` | STRING | NULLABLE |  |
| `Delivery_Confirmation` | STRING | NULLABLE |  |
| `Signature_Confirmation` | STRING | NULLABLE |  |
| `Non_Taxable_Total` | FLOAT | NULLABLE |  |
| `Taxable_Total` | FLOAT | NULLABLE |  |
| `Sub_Total` | FLOAT | NULLABLE |  |
| `Sales_Tax_Percent` | FLOAT | NULLABLE |  |
| `Sales_Tax_Factor` | FLOAT | NULLABLE |  |
| `Order_Total` | FLOAT | NULLABLE |  |
| `Date_of_Sale` | DATE | NULLABLE |  |
| `Time_of_Sale` | TIME | NULLABLE |  |
| `Tracking_Number` | STRING | NULLABLE |  |
| `Payment` | STRING | NULLABLE |  |
| `Campaign_Id` | STRING | NULLABLE |  |
| `Customer_Number` | STRING | NULLABLE |  |
| `Prospect_Number` | STRING | NULLABLE |  |
| `CNPJ_CPF_ID_Document_ID` | STRING | NULLABLE |  |
| `Credit_Card_Number` | STRING | NULLABLE |  |
| `Credit_Card_Expiration` | STRING | NULLABLE |  |
| `Prepaid_Match` | STRING | NULLABLE |  |
| `Gateway_Id` | STRING | NULLABLE |  |
| `Gateway_Alias` | STRING | NULLABLE |  |
| `Gateway_Processing_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Reserve_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Transaction_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Chargeback_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Descriptor` | STRING | NULLABLE |  |
| `Gateway_Customer_Service_Number` | STRING | NULLABLE |  |
| `Processor_Id` | STRING | NULLABLE |  |
| `IP_Address` | STRING | NULLABLE |  |
| `IP_Address_Lookup` | STRING | NULLABLE |  |
| `Order_Status` | STRING | NULLABLE |  |
| `Decline_Reason` | STRING | NULLABLE |  |
| `Is_Cascaded` | STRING | NULLABLE |  |
| `Original_Gateway_Id` | STRING | NULLABLE |  |
| `Original_Decline_Reason` | STRING | NULLABLE |  |
| `Shipped_Date` | DATE | NULLABLE |  |
| `Is_Fraud` | STRING | NULLABLE |  |
| `Fraud_Date` | DATE | NULLABLE |  |
| `Is_Chargeback` | STRING | NULLABLE |  |
| `Chargeback_Date` | DATE | NULLABLE |  |
| `Chargeback_By` | STRING | NULLABLE |  |
| `Is_RMA` | STRING | NULLABLE |  |
| `RMA_Number` | STRING | NULLABLE |  |
| `RMA_Reason` | STRING | NULLABLE |  |
| `RMA_Date` | DATE | NULLABLE |  |
| `RMA_Created_By` | STRING | NULLABLE |  |
| `Return` | STRING | NULLABLE |  |
| `Return_Reason` | STRING | NULLABLE |  |
| `Is_Recurring` | STRING | NULLABLE |  |
| `Recurring_Date` | DATE | NULLABLE |  |
| `Retry_Date` | DATE | NULLABLE |  |
| `Total_Installments` | FLOAT | NULLABLE |  |
| `Transaction_Number` | STRING | NULLABLE |  |
| `Auth_Number` | STRING | NULLABLE |  |
| `Retrying` | STRING | NULLABLE |  |
| `Retries_Left` | STRING | NULLABLE |  |
| `Retry_Attempt` | STRING | NULLABLE |  |
| `Hold_Date` | DATE | NULLABLE |  |
| `Is_Void` | STRING | NULLABLE |  |
| `Void_Amount` | FLOAT | NULLABLE |  |
| `Void_Date` | DATE | NULLABLE |  |
| `Voided_By` | STRING | NULLABLE |  |
| `Is_Refund` | STRING | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Refund_Date` | DATE | NULLABLE |  |
| `Refunded_By` | STRING | NULLABLE |  |
| `Refund_Note` | STRING | NULLABLE |  |
| `AFID` | STRING | NULLABLE |  |
| `SID` | STRING | NULLABLE |  |
| `AFFID` | STRING | NULLABLE |  |
| `C1` | STRING | NULLABLE |  |
| `C2` | STRING | NULLABLE |  |
| `C3` | STRING | NULLABLE |  |
| `BID` | STRING | NULLABLE |  |
| `AID` | STRING | NULLABLE |  |
| `OPT` | STRING | NULLABLE |  |
| `Rebill_Discount` | FLOAT | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `Parent_Order_Id` | STRING | NULLABLE |  |
| `Product_Id` | STRING | NULLABLE |  |
| `Product_Name` | STRING | NULLABLE |  |
| `Product_Attributes` | STRING | NULLABLE |  |
| `Is_Product_Shippable` | STRING | NULLABLE |  |
| `Product_Price` | FLOAT | NULLABLE |  |
| `Product_Sku_#` | STRING | NULLABLE |  |
| `Product_Category` | STRING | NULLABLE |  |
| `Description` | STRING | NULLABLE |  |
| `Quantity` | FLOAT | NULLABLE |  |
| `Declared_Value` | FLOAT | NULLABLE |  |
| `Confirmation` | STRING | NULLABLE |  |
| `Confirmation_Date` | DATE | NULLABLE |  |
| `Next_Recurring_Product` | STRING | NULLABLE |  |
| `Next_Recurring_Product_Id` | STRING | NULLABLE |  |
| `Acquisition_Date_Time` | DATETIME | NULLABLE |  |
| `Blacklisted` | STRING | NULLABLE |  |
| `Ancestor_Order_Id` | STRING | NULLABLE |  |
| `Decline_Salvage_Discount` | FLOAT | NULLABLE |  |
| `Decline_Salvage_Discount_%` | FLOAT | NULLABLE |  |
| `Test` | STRING | NULLABLE |  |
| `Is_Cancel` | STRING | NULLABLE |  |
| `Hold_Type` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Offer_Id` | STRING | NULLABLE |  |
| `Billing_Model_Id` | STRING | NULLABLE |  |
| `Notes` | STRING | NULLABLE |  |
| `Promo_Code` | STRING | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `last_1_word` | STRING | NULLABLE |  |
| `last_2_words` | STRING | NULLABLE |  |
| `last_3_words` | STRING | NULLABLE |  |
| `IP_Country_Name` | STRING | NULLABLE |  |
| `CAMPAIGN_KEY` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Updated_Cust_ID` | STRING | NULLABLE |  |
| `Updated_Order_ID` | STRING | NULLABLE |  |
| `Spend_Country` | STRING | NULLABLE |  |
| `Tax_Country` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Product_Name_updated` | STRING | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle_Updated` | INTEGER | NULLABLE |  |
| `Tax_Country_Code` | STRING | NULLABLE |  |
| `Spend_Country_Code` | STRING | NULLABLE |  |
| `Exchange_Rate` | FLOAT | NULLABLE |  |
| `Sales_Tax_Rate_Non_US` | FLOAT | NULLABLE |  |
| `Plan_Price_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Total_Native_Currency` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_USD` | FLOAT | NULLABLE |  |
| `Order_Total_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `FINAL_ORDER_STATUS` | INTEGER | NULLABLE |  |
| `AFID_CHANNEL` | INTEGER | NULLABLE |  |
| `Refund_Amount_USD` | FLOAT | NULLABLE |  |
| `Prev_Date_of_Sale` | DATE | NULLABLE |  |
| `Next_Date_of_Sale` | DATE | NULLABLE |  |
| `Reg_BC_Period` | INTEGER | NULLABLE |  |
| `Privious_BC_date_SOT` | DATE | NULLABLE |  |
| `Actual_BC_days_SOT` | INTEGER | NULLABLE |  |
| `Expected_BC_days_SOT` | INTEGER | NULLABLE |  |
| `Delay_days_SOT` | INTEGER | NULLABLE |  |
| `Next_BC_date_Actual` | DATE | NULLABLE |  |
| `Next_BC_Date_Calculated` | DATE | NULLABLE |  |
| `Delay_Crystal_Ball` | INTEGER | NULLABLE |  |

---

## Table Name: Sticky_Sales_TBL_Merged {#sticky-sales-tbl-merged}
**Type**: TABLE  
**Rows**: 6,423,358  
**Size**: 8,991,978,717 bytes  
**Created**: 2025-08-22T13:37:17.558000+00:00  
**Modified**: 2025-08-22T13:37:17.559000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Order_Id` | STRING | NULLABLE |  |
| `Created_By` | STRING | NULLABLE |  |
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
| `Ship_Phone` | STRING | NULLABLE |  |
| `Ship_Email` | STRING | NULLABLE |  |
| `Ship_Method_Name` | STRING | NULLABLE |  |
| `Ship_Method_Description` | STRING | NULLABLE |  |
| `Ship_Group_Name` | STRING | NULLABLE |  |
| `Ship_Group_Code` | STRING | NULLABLE |  |
| `Ship_Price` | FLOAT | NULLABLE |  |
| `Weight` | STRING | NULLABLE |  |
| `Delivery_Confirmation` | STRING | NULLABLE |  |
| `Signature_Confirmation` | STRING | NULLABLE |  |
| `Non_Taxable_Total` | FLOAT | NULLABLE |  |
| `Taxable_Total` | FLOAT | NULLABLE |  |
| `Sub_Total` | FLOAT | NULLABLE |  |
| `Sales_Tax_Percent` | FLOAT | NULLABLE |  |
| `Sales_Tax_Factor` | FLOAT | NULLABLE |  |
| `Order_Total` | FLOAT | NULLABLE |  |
| `Date_of_Sale` | DATE | NULLABLE |  |
| `Time_of_Sale` | TIME | NULLABLE |  |
| `Tracking_Number` | STRING | NULLABLE |  |
| `Payment` | STRING | NULLABLE |  |
| `Campaign_Id` | STRING | NULLABLE |  |
| `Customer_Number` | STRING | NULLABLE |  |
| `Prospect_Number` | STRING | NULLABLE |  |
| `CNPJ_CPF_ID_Document_ID` | STRING | NULLABLE |  |
| `Credit_Card_Number` | STRING | NULLABLE |  |
| `Credit_Card_Expiration` | STRING | NULLABLE |  |
| `Prepaid_Match` | STRING | NULLABLE |  |
| `Gateway_Id` | STRING | NULLABLE |  |
| `Gateway_Alias` | STRING | NULLABLE |  |
| `Gateway_Processing_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Reserve_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Transaction_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Chargeback_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Descriptor` | STRING | NULLABLE |  |
| `Gateway_Customer_Service_Number` | STRING | NULLABLE |  |
| `Processor_Id` | STRING | NULLABLE |  |
| `IP_Address` | STRING | NULLABLE |  |
| `IP_Address_Lookup` | STRING | NULLABLE |  |
| `Order_Status` | STRING | NULLABLE |  |
| `Decline_Reason` | STRING | NULLABLE |  |
| `Is_Cascaded` | STRING | NULLABLE |  |
| `Original_Gateway_Id` | STRING | NULLABLE |  |
| `Original_Decline_Reason` | STRING | NULLABLE |  |
| `Shipped_Date` | DATE | NULLABLE |  |
| `Is_Fraud` | STRING | NULLABLE |  |
| `Fraud_Date` | DATE | NULLABLE |  |
| `Is_Chargeback` | STRING | NULLABLE |  |
| `Chargeback_Date` | DATE | NULLABLE |  |
| `Chargeback_By` | STRING | NULLABLE |  |
| `Is_RMA` | STRING | NULLABLE |  |
| `RMA_Number` | STRING | NULLABLE |  |
| `RMA_Reason` | STRING | NULLABLE |  |
| `RMA_Date` | DATE | NULLABLE |  |
| `RMA_Created_By` | STRING | NULLABLE |  |
| `Return` | STRING | NULLABLE |  |
| `Return_Reason` | STRING | NULLABLE |  |
| `Is_Recurring` | STRING | NULLABLE |  |
| `Recurring_Date` | DATE | NULLABLE |  |
| `Retry_Date` | DATE | NULLABLE |  |
| `Total_Installments` | FLOAT | NULLABLE |  |
| `Transaction_Number` | STRING | NULLABLE |  |
| `Auth_Number` | STRING | NULLABLE |  |
| `Retrying` | STRING | NULLABLE |  |
| `Retries_Left` | STRING | NULLABLE |  |
| `Retry_Attempt` | STRING | NULLABLE |  |
| `Hold_Date` | DATE | NULLABLE |  |
| `Is_Void` | STRING | NULLABLE |  |
| `Void_Amount` | FLOAT | NULLABLE |  |
| `Void_Date` | DATE | NULLABLE |  |
| `Voided_By` | STRING | NULLABLE |  |
| `Is_Refund` | STRING | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Refund_Date` | DATE | NULLABLE |  |
| `Refunded_By` | STRING | NULLABLE |  |
| `Refund_Note` | STRING | NULLABLE |  |
| `AFID` | STRING | NULLABLE |  |
| `SID` | STRING | NULLABLE |  |
| `AFFID` | STRING | NULLABLE |  |
| `C1` | STRING | NULLABLE |  |
| `C2` | STRING | NULLABLE |  |
| `C3` | STRING | NULLABLE |  |
| `BID` | STRING | NULLABLE |  |
| `AID` | STRING | NULLABLE |  |
| `OPT` | STRING | NULLABLE |  |
| `Rebill_Discount` | FLOAT | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `Parent_Order_Id` | STRING | NULLABLE |  |
| `Product_Id` | STRING | NULLABLE |  |
| `Product_Name` | STRING | NULLABLE |  |
| `Product_Attributes` | STRING | NULLABLE |  |
| `Is_Product_Shippable` | STRING | NULLABLE |  |
| `Product_Price` | FLOAT | NULLABLE |  |
| `Product_Sku_#` | STRING | NULLABLE |  |
| `Product_Category` | STRING | NULLABLE |  |
| `Description` | STRING | NULLABLE |  |
| `Quantity` | FLOAT | NULLABLE |  |
| `Declared_Value` | FLOAT | NULLABLE |  |
| `Confirmation` | STRING | NULLABLE |  |
| `Confirmation_Date` | DATE | NULLABLE |  |
| `Next_Recurring_Product` | STRING | NULLABLE |  |
| `Next_Recurring_Product_Id` | STRING | NULLABLE |  |
| `Acquisition_Date_Time` | DATETIME | NULLABLE |  |
| `Blacklisted` | STRING | NULLABLE |  |
| `Ancestor_Order_Id` | STRING | NULLABLE |  |
| `Decline_Salvage_Discount` | FLOAT | NULLABLE |  |
| `Decline_Salvage_Discount_%` | FLOAT | NULLABLE |  |
| `Test` | STRING | NULLABLE |  |
| `Is_Cancel` | STRING | NULLABLE |  |
| `Hold_Type` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Offer_Id` | STRING | NULLABLE |  |
| `Billing_Model_Id` | STRING | NULLABLE |  |
| `Notes` | STRING | NULLABLE |  |
| `Promo_Code` | STRING | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `last_1_word` | STRING | NULLABLE |  |
| `last_2_words` | STRING | NULLABLE |  |
| `last_3_words` | STRING | NULLABLE |  |
| `IP_Country_Name` | STRING | NULLABLE |  |
| `CAMPAIGN_KEY` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Updated_Cust_ID` | STRING | NULLABLE |  |
| `Updated_Order_ID` | STRING | NULLABLE |  |
| `Spend_Country` | STRING | NULLABLE |  |
| `Tax_Country` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Product_Name_updated` | STRING | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle_Updated` | INTEGER | NULLABLE |  |
| `Tax_Country_Code` | STRING | NULLABLE |  |
| `Spend_Country_Code` | STRING | NULLABLE |  |
| `Exchange_Rate` | FLOAT | NULLABLE |  |
| `Sales_Tax_Rate_Non_US` | FLOAT | NULLABLE |  |
| `Plan_Price_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Total_Native_Currency` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_USD` | FLOAT | NULLABLE |  |
| `Order_Total_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `FINAL_ORDER_STATUS` | INTEGER | NULLABLE |  |
| `AFID_CHANNEL` | INTEGER | NULLABLE |  |
| `Refund_Amount_USD` | FLOAT | NULLABLE |  |
| `Prev_Date_of_Sale` | DATE | NULLABLE |  |
| `Next_Date_of_Sale` | DATE | NULLABLE |  |
| `Reg_BC_Period` | INTEGER | NULLABLE |  |
| `Privious_BC_date_SOT` | DATE | NULLABLE |  |
| `Actual_BC_days_SOT` | INTEGER | NULLABLE |  |
| `Expected_BC_days_SOT` | INTEGER | NULLABLE |  |
| `Delay_days_SOT` | INTEGER | NULLABLE |  |
| `Next_BC_date_Actual` | DATE | NULLABLE |  |
| `Next_BC_Date_Calculated` | DATE | NULLABLE |  |
| `Delay_Crystal_Ball` | INTEGER | NULLABLE |  |

---

## Table Name: Sticky_Sales_TBL_Merged_1 {#sticky-sales-tbl-merged-1}
**Type**: TABLE  
**Rows**: 6,423,358  
**Size**: 8,999,148,933 bytes  
**Created**: 2025-09-10T10:10:21.833000+00:00  
**Modified**: 2025-09-10T10:10:21.834000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Order_Id` | STRING | NULLABLE |  |
| `Created_By` | STRING | NULLABLE |  |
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
| `Ship_Phone` | STRING | NULLABLE |  |
| `Ship_Email` | STRING | NULLABLE |  |
| `Ship_Method_Name` | STRING | NULLABLE |  |
| `Ship_Method_Description` | STRING | NULLABLE |  |
| `Ship_Group_Name` | STRING | NULLABLE |  |
| `Ship_Group_Code` | STRING | NULLABLE |  |
| `Ship_Price` | FLOAT | NULLABLE |  |
| `Weight` | STRING | NULLABLE |  |
| `Delivery_Confirmation` | STRING | NULLABLE |  |
| `Signature_Confirmation` | STRING | NULLABLE |  |
| `Non_Taxable_Total` | FLOAT | NULLABLE |  |
| `Taxable_Total` | FLOAT | NULLABLE |  |
| `Sub_Total` | FLOAT | NULLABLE |  |
| `Sales_Tax_Percent` | FLOAT | NULLABLE |  |
| `Sales_Tax_Factor` | FLOAT | NULLABLE |  |
| `Order_Total` | FLOAT | NULLABLE |  |
| `Date_of_Sale` | DATE | NULLABLE |  |
| `Time_of_Sale` | TIME | NULLABLE |  |
| `Tracking_Number` | STRING | NULLABLE |  |
| `Payment` | STRING | NULLABLE |  |
| `Campaign_Id` | STRING | NULLABLE |  |
| `Customer_Number` | STRING | NULLABLE |  |
| `Prospect_Number` | STRING | NULLABLE |  |
| `CNPJ_CPF_ID_Document_ID` | STRING | NULLABLE |  |
| `Credit_Card_Number` | STRING | NULLABLE |  |
| `Credit_Card_Expiration` | STRING | NULLABLE |  |
| `Prepaid_Match` | STRING | NULLABLE |  |
| `Gateway_Id` | STRING | NULLABLE |  |
| `Gateway_Alias` | STRING | NULLABLE |  |
| `Gateway_Processing_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Reserve_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Transaction_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Chargeback_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Descriptor` | STRING | NULLABLE |  |
| `Gateway_Customer_Service_Number` | STRING | NULLABLE |  |
| `Processor_Id` | STRING | NULLABLE |  |
| `IP_Address` | STRING | NULLABLE |  |
| `IP_Address_Lookup` | STRING | NULLABLE |  |
| `Order_Status` | STRING | NULLABLE |  |
| `Decline_Reason` | STRING | NULLABLE |  |
| `Is_Cascaded` | STRING | NULLABLE |  |
| `Original_Gateway_Id` | STRING | NULLABLE |  |
| `Original_Decline_Reason` | STRING | NULLABLE |  |
| `Shipped_Date` | DATE | NULLABLE |  |
| `Is_Fraud` | STRING | NULLABLE |  |
| `Fraud_Date` | DATE | NULLABLE |  |
| `Is_Chargeback` | STRING | NULLABLE |  |
| `Chargeback_Date` | DATE | NULLABLE |  |
| `Chargeback_By` | STRING | NULLABLE |  |
| `Is_RMA` | STRING | NULLABLE |  |
| `RMA_Number` | STRING | NULLABLE |  |
| `RMA_Reason` | STRING | NULLABLE |  |
| `RMA_Date` | DATE | NULLABLE |  |
| `RMA_Created_By` | STRING | NULLABLE |  |
| `Return` | STRING | NULLABLE |  |
| `Return_Reason` | STRING | NULLABLE |  |
| `Is_Recurring` | STRING | NULLABLE |  |
| `Recurring_Date` | DATE | NULLABLE |  |
| `Retry_Date` | DATE | NULLABLE |  |
| `Total_Installments` | FLOAT | NULLABLE |  |
| `Transaction_Number` | STRING | NULLABLE |  |
| `Auth_Number` | STRING | NULLABLE |  |
| `Retrying` | STRING | NULLABLE |  |
| `Retries_Left` | STRING | NULLABLE |  |
| `Retry_Attempt` | STRING | NULLABLE |  |
| `Hold_Date` | DATE | NULLABLE |  |
| `Is_Void` | STRING | NULLABLE |  |
| `Void_Amount` | FLOAT | NULLABLE |  |
| `Void_Date` | DATE | NULLABLE |  |
| `Voided_By` | STRING | NULLABLE |  |
| `Is_Refund` | STRING | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Refund_Date` | DATE | NULLABLE |  |
| `Refunded_By` | STRING | NULLABLE |  |
| `Refund_Note` | STRING | NULLABLE |  |
| `AFID` | STRING | NULLABLE |  |
| `SID` | STRING | NULLABLE |  |
| `AFFID` | STRING | NULLABLE |  |
| `C1` | STRING | NULLABLE |  |
| `C2` | STRING | NULLABLE |  |
| `C3` | STRING | NULLABLE |  |
| `BID` | STRING | NULLABLE |  |
| `AID` | STRING | NULLABLE |  |
| `OPT` | STRING | NULLABLE |  |
| `Rebill_Discount` | FLOAT | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `Parent_Order_Id` | STRING | NULLABLE |  |
| `Product_Id` | STRING | NULLABLE |  |
| `Product_Name` | STRING | NULLABLE |  |
| `Product_Attributes` | STRING | NULLABLE |  |
| `Is_Product_Shippable` | STRING | NULLABLE |  |
| `Product_Price` | FLOAT | NULLABLE |  |
| `Product_Sku_#` | STRING | NULLABLE |  |
| `Product_Category` | STRING | NULLABLE |  |
| `Description` | STRING | NULLABLE |  |
| `Quantity` | FLOAT | NULLABLE |  |
| `Declared_Value` | FLOAT | NULLABLE |  |
| `Confirmation` | STRING | NULLABLE |  |
| `Confirmation_Date` | DATE | NULLABLE |  |
| `Next_Recurring_Product` | STRING | NULLABLE |  |
| `Next_Recurring_Product_Id` | STRING | NULLABLE |  |
| `Acquisition_Date_Time` | DATETIME | NULLABLE |  |
| `Blacklisted` | STRING | NULLABLE |  |
| `Ancestor_Order_Id` | STRING | NULLABLE |  |
| `Decline_Salvage_Discount` | FLOAT | NULLABLE |  |
| `Decline_Salvage_Discount_%` | FLOAT | NULLABLE |  |
| `Test` | STRING | NULLABLE |  |
| `Is_Cancel` | STRING | NULLABLE |  |
| `Hold_Type` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Offer_Id` | STRING | NULLABLE |  |
| `Billing_Model_Id` | STRING | NULLABLE |  |
| `Notes` | STRING | NULLABLE |  |
| `Promo_Code` | STRING | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `last_1_word` | STRING | NULLABLE |  |
| `last_2_words` | STRING | NULLABLE |  |
| `last_3_words` | STRING | NULLABLE |  |
| `IP_Country_Name` | STRING | NULLABLE |  |
| `CAMPAIGN_KEY` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Updated_Cust_ID` | STRING | NULLABLE |  |
| `Updated_Order_ID` | STRING | NULLABLE |  |
| `Spend_Country` | STRING | NULLABLE |  |
| `Tax_Country` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Product_Name_updated` | STRING | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle_Updated` | INTEGER | NULLABLE |  |
| `Tax_Country_Code` | STRING | NULLABLE |  |
| `Spend_Country_Code` | STRING | NULLABLE |  |
| `Exchange_Rate` | FLOAT | NULLABLE |  |
| `Sales_Tax_Rate_Non_US` | FLOAT | NULLABLE |  |
| `Plan_Price_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Total_Native_Currency` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_USD` | FLOAT | NULLABLE |  |
| `Order_Total_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `FINAL_ORDER_STATUS` | INTEGER | NULLABLE |  |
| `AFID_CHANNEL` | INTEGER | NULLABLE |  |
| `Refund_Amount_USD` | FLOAT | NULLABLE |  |
| `Prev_Date_of_Sale` | DATE | NULLABLE |  |
| `Next_Date_of_Sale` | DATE | NULLABLE |  |
| `Reg_BC_Period` | INTEGER | NULLABLE |  |
| `Privious_BC_date_SOT` | DATE | NULLABLE |  |
| `Actual_BC_days_SOT` | INTEGER | NULLABLE |  |
| `Expected_BC_days_SOT` | INTEGER | NULLABLE |  |
| `Delay_days_SOT` | INTEGER | NULLABLE |  |
| `Next_BC_date_Actual` | DATE | NULLABLE |  |
| `Next_BC_Date_Calculated` | DATE | NULLABLE |  |
| `Delay_Crystal_Ball` | INTEGER | NULLABLE |  |

---

## View Name: Sticky_Sales_V {#sticky-sales-v}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-08-13T12:06:05.413000+00:00  
**Modified**: 2025-08-13T12:06:05.413000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Order_Id` | STRING | NULLABLE |  |
| `Created_By` | STRING | NULLABLE |  |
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
| `Ship_Phone` | STRING | NULLABLE |  |
| `Ship_Email` | STRING | NULLABLE |  |
| `Ship_Method_Name` | STRING | NULLABLE |  |
| `Ship_Method_Description` | STRING | NULLABLE |  |
| `Ship_Group_Name` | STRING | NULLABLE |  |
| `Ship_Group_Code` | STRING | NULLABLE |  |
| `Ship_Price` | FLOAT | NULLABLE |  |
| `Weight` | STRING | NULLABLE |  |
| `Delivery_Confirmation` | STRING | NULLABLE |  |
| `Signature_Confirmation` | STRING | NULLABLE |  |
| `Non_Taxable_Total` | FLOAT | NULLABLE |  |
| `Taxable_Total` | FLOAT | NULLABLE |  |
| `Sub_Total` | FLOAT | NULLABLE |  |
| `Sales_Tax_Percent` | FLOAT | NULLABLE |  |
| `Sales_Tax_Factor` | FLOAT | NULLABLE |  |
| `Order_Total` | FLOAT | NULLABLE |  |
| `Date_of_Sale` | DATE | NULLABLE |  |
| `Time_of_Sale` | TIME | NULLABLE |  |
| `Tracking_Number` | STRING | NULLABLE |  |
| `Payment` | STRING | NULLABLE |  |
| `Campaign_Id` | STRING | NULLABLE |  |
| `Customer_Number` | STRING | NULLABLE |  |
| `Prospect_Number` | STRING | NULLABLE |  |
| `CNPJ_CPF_ID_Document_ID` | STRING | NULLABLE |  |
| `Credit_Card_Number` | STRING | NULLABLE |  |
| `Credit_Card_Expiration` | STRING | NULLABLE |  |
| `Prepaid_Match` | STRING | NULLABLE |  |
| `Gateway_Id` | STRING | NULLABLE |  |
| `Gateway_Alias` | STRING | NULLABLE |  |
| `Gateway_Processing_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Reserve_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Transaction_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Chargeback_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Descriptor` | STRING | NULLABLE |  |
| `Gateway_Customer_Service_Number` | STRING | NULLABLE |  |
| `Processor_Id` | STRING | NULLABLE |  |
| `IP_Address` | STRING | NULLABLE |  |
| `IP_Address_Lookup` | STRING | NULLABLE |  |
| `Order_Status` | STRING | NULLABLE |  |
| `Decline_Reason` | STRING | NULLABLE |  |
| `Is_Cascaded` | STRING | NULLABLE |  |
| `Original_Gateway_Id` | STRING | NULLABLE |  |
| `Original_Decline_Reason` | STRING | NULLABLE |  |
| `Shipped_Date` | DATE | NULLABLE |  |
| `Is_Fraud` | STRING | NULLABLE |  |
| `Fraud_Date` | DATE | NULLABLE |  |
| `Is_Chargeback` | STRING | NULLABLE |  |
| `Chargeback_Date` | DATE | NULLABLE |  |
| `Chargeback_By` | STRING | NULLABLE |  |
| `Is_RMA` | STRING | NULLABLE |  |
| `RMA_Number` | STRING | NULLABLE |  |
| `RMA_Reason` | STRING | NULLABLE |  |
| `RMA_Date` | DATE | NULLABLE |  |
| `RMA_Created_By` | STRING | NULLABLE |  |
| `Return` | STRING | NULLABLE |  |
| `Return_Reason` | STRING | NULLABLE |  |
| `Is_Recurring` | STRING | NULLABLE |  |
| `Recurring_Date` | DATE | NULLABLE |  |
| `Retry_Date` | DATE | NULLABLE |  |
| `Total_Installments` | FLOAT | NULLABLE |  |
| `Transaction_Number` | STRING | NULLABLE |  |
| `Auth_Number` | STRING | NULLABLE |  |
| `Retrying` | STRING | NULLABLE |  |
| `Retries_Left` | STRING | NULLABLE |  |
| `Retry_Attempt` | STRING | NULLABLE |  |
| `Hold_Date` | DATE | NULLABLE |  |
| `Is_Void` | STRING | NULLABLE |  |
| `Void_Amount` | FLOAT | NULLABLE |  |
| `Void_Date` | DATE | NULLABLE |  |
| `Voided_By` | STRING | NULLABLE |  |
| `Is_Refund` | STRING | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Refund_Date` | DATE | NULLABLE |  |
| `Refunded_By` | STRING | NULLABLE |  |
| `Refund_Note` | STRING | NULLABLE |  |
| `AFID` | STRING | NULLABLE |  |
| `SID` | STRING | NULLABLE |  |
| `AFFID` | STRING | NULLABLE |  |
| `C1` | STRING | NULLABLE |  |
| `C2` | STRING | NULLABLE |  |
| `C3` | STRING | NULLABLE |  |
| `BID` | STRING | NULLABLE |  |
| `AID` | STRING | NULLABLE |  |
| `OPT` | STRING | NULLABLE |  |
| `Rebill_Discount` | FLOAT | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `Parent_Order_Id` | STRING | NULLABLE |  |
| `Product_Id` | STRING | NULLABLE |  |
| `Product_Name` | STRING | NULLABLE |  |
| `Product_Attributes` | STRING | NULLABLE |  |
| `Is_Product_Shippable` | STRING | NULLABLE |  |
| `Product_Price` | FLOAT | NULLABLE |  |
| `Product_Sku_#` | STRING | NULLABLE |  |
| `Product_Category` | STRING | NULLABLE |  |
| `Description` | STRING | NULLABLE |  |
| `Quantity` | FLOAT | NULLABLE |  |
| `Declared_Value` | FLOAT | NULLABLE |  |
| `Confirmation` | STRING | NULLABLE |  |
| `Confirmation_Date` | DATE | NULLABLE |  |
| `Next_Recurring_Product` | STRING | NULLABLE |  |
| `Next_Recurring_Product_Id` | STRING | NULLABLE |  |
| `Acquisition_Date_Time` | DATETIME | NULLABLE |  |
| `Blacklisted` | STRING | NULLABLE |  |
| `Ancestor_Order_Id` | STRING | NULLABLE |  |
| `Decline_Salvage_Discount` | FLOAT | NULLABLE |  |
| `Decline_Salvage_Discount_%` | FLOAT | NULLABLE |  |
| `Test` | STRING | NULLABLE |  |
| `Is_Cancel` | STRING | NULLABLE |  |
| `Hold_Type` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Offer_Id` | STRING | NULLABLE |  |
| `Billing_Model_Id` | STRING | NULLABLE |  |
| `Notes` | STRING | NULLABLE |  |
| `Promo_Code` | STRING | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `last_1_word` | STRING | NULLABLE |  |
| `last_2_words` | STRING | NULLABLE |  |
| `last_3_words` | STRING | NULLABLE |  |
| `IP_Country_Name` | STRING | NULLABLE |  |
| `CAMPAIGN_KEY` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Updated_Cust_ID` | STRING | NULLABLE |  |
| `Updated_Order_ID` | STRING | NULLABLE |  |
| `Spend_Country` | STRING | NULLABLE |  |
| `Tax_Country` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Product_Name_updated` | INTEGER | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle_Updated` | INTEGER | NULLABLE |  |
| `Tax_Country_Code` | STRING | NULLABLE |  |
| `Spend_Country_Code` | STRING | NULLABLE |  |
| `Exchange_Rate` | FLOAT | NULLABLE |  |
| `Sales_Tax_Rate_Non_US` | FLOAT | NULLABLE |  |
| `Plan_Price_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Total_Native_Currency` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_USD` | FLOAT | NULLABLE |  |
| `Order_Total_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `FINAL_ORDER_STATUS` | INTEGER | NULLABLE |  |
| `AFID_CHANNEL` | INTEGER | NULLABLE |  |
| `Refund_Amount_USD` | FLOAT | NULLABLE |  |
| `Prev_Date_of_Sale` | DATE | NULLABLE |  |
| `Next_Date_of_Sale` | DATE | NULLABLE |  |
| `Reg_BC_Period` | INTEGER | NULLABLE |  |
| `Privious_BC_date_SOT` | DATE | NULLABLE |  |
| `Actual_BC_days_SOT` | INTEGER | NULLABLE |  |
| `Expected_BC_days_SOT` | INTEGER | NULLABLE |  |
| `Delay_days_SOT` | INTEGER | NULLABLE |  |
| `Next_BC_date_Actual` | DATE | NULLABLE |  |
| `Next_BC_Date_Calculated` | DATE | NULLABLE |  |
| `Delay_Crystal_Ball` | INTEGER | NULLABLE |  |

---

## View Name: Sticky_Sales_V_AT_W_EC {#sticky-sales-v-at-w-ec}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-08-26T07:20:06.412000+00:00  
**Modified**: 2025-08-26T07:20:06.412000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Order_Id` | STRING | NULLABLE |  |
| `Created_By` | STRING | NULLABLE |  |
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
| `Ship_Phone` | STRING | NULLABLE |  |
| `Ship_Email` | STRING | NULLABLE |  |
| `Ship_Method_Name` | STRING | NULLABLE |  |
| `Ship_Method_Description` | STRING | NULLABLE |  |
| `Ship_Group_Name` | STRING | NULLABLE |  |
| `Ship_Group_Code` | STRING | NULLABLE |  |
| `Ship_Price` | FLOAT | NULLABLE |  |
| `Weight` | STRING | NULLABLE |  |
| `Delivery_Confirmation` | STRING | NULLABLE |  |
| `Signature_Confirmation` | STRING | NULLABLE |  |
| `Non_Taxable_Total` | FLOAT | NULLABLE |  |
| `Taxable_Total` | FLOAT | NULLABLE |  |
| `Sub_Total` | FLOAT | NULLABLE |  |
| `Sales_Tax_Percent` | FLOAT | NULLABLE |  |
| `Sales_Tax_Factor` | FLOAT | NULLABLE |  |
| `Order_Total` | FLOAT | NULLABLE |  |
| `Date_of_Sale` | DATE | NULLABLE |  |
| `Time_of_Sale` | DATETIME | NULLABLE |  |
| `Tracking_Number` | STRING | NULLABLE |  |
| `Payment` | STRING | NULLABLE |  |
| `Campaign_Id` | STRING | NULLABLE |  |
| `Customer_Number` | STRING | NULLABLE |  |
| `Prospect_Number` | STRING | NULLABLE |  |
| `CNPJ_CPF_ID_Document_ID` | STRING | NULLABLE |  |
| `Credit_Card_Number` | STRING | NULLABLE |  |
| `Credit_Card_Expiration` | STRING | NULLABLE |  |
| `Prepaid_Match` | STRING | NULLABLE |  |
| `Gateway_Id` | STRING | NULLABLE |  |
| `Gateway_Alias` | STRING | NULLABLE |  |
| `Gateway_Processing_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Reserve_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Transaction_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Chargeback_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Descriptor` | STRING | NULLABLE |  |
| `Gateway_Customer_Service_Number` | STRING | NULLABLE |  |
| `Processor_Id` | STRING | NULLABLE |  |
| `IP_Address` | STRING | NULLABLE |  |
| `IP_Address_Lookup` | STRING | NULLABLE |  |
| `Order_Status` | STRING | NULLABLE |  |
| `Decline_Reason` | STRING | NULLABLE |  |
| `Is_Cascaded` | STRING | NULLABLE |  |
| `Original_Gateway_Id` | STRING | NULLABLE |  |
| `Original_Decline_Reason` | STRING | NULLABLE |  |
| `Shipped_Date` | DATE | NULLABLE |  |
| `Is_Fraud` | STRING | NULLABLE |  |
| `Fraud_Date` | DATE | NULLABLE |  |
| `Is_Chargeback` | STRING | NULLABLE |  |
| `Chargeback_Date` | DATE | NULLABLE |  |
| `Chargeback_By` | STRING | NULLABLE |  |
| `Is_RMA` | STRING | NULLABLE |  |
| `RMA_Number` | STRING | NULLABLE |  |
| `RMA_Reason` | STRING | NULLABLE |  |
| `RMA_Date` | DATE | NULLABLE |  |
| `RMA_Created_By` | STRING | NULLABLE |  |
| `Return` | STRING | NULLABLE |  |
| `Return_Reason` | STRING | NULLABLE |  |
| `Is_Recurring` | STRING | NULLABLE |  |
| `Recurring_Date` | DATE | NULLABLE |  |
| `Retry_Date` | DATE | NULLABLE |  |
| `Total_Installments` | FLOAT | NULLABLE |  |
| `Transaction_Number` | STRING | NULLABLE |  |
| `Auth_Number` | STRING | NULLABLE |  |
| `Retrying` | STRING | NULLABLE |  |
| `Retries_Left` | STRING | NULLABLE |  |
| `Retry_Attempt` | STRING | NULLABLE |  |
| `Hold_Date` | DATE | NULLABLE |  |
| `Is_Void` | STRING | NULLABLE |  |
| `Void_Amount` | FLOAT | NULLABLE |  |
| `Void_Date` | DATE | NULLABLE |  |
| `Voided_By` | STRING | NULLABLE |  |
| `Is_Refund` | STRING | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Refund_Date` | DATE | NULLABLE |  |
| `Refunded_By` | STRING | NULLABLE |  |
| `Refund_Note` | STRING | NULLABLE |  |
| `AFID` | STRING | NULLABLE |  |
| `SID` | STRING | NULLABLE |  |
| `AFFID` | STRING | NULLABLE |  |
| `C1` | STRING | NULLABLE |  |
| `C2` | STRING | NULLABLE |  |
| `C3` | STRING | NULLABLE |  |
| `BID` | STRING | NULLABLE |  |
| `AID` | STRING | NULLABLE |  |
| `OPT` | STRING | NULLABLE |  |
| `Rebill_Discount` | FLOAT | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `Parent_Order_Id` | STRING | NULLABLE |  |
| `Product_Id` | STRING | NULLABLE |  |
| `Product_Name` | STRING | NULLABLE |  |
| `Product_Attributes` | STRING | NULLABLE |  |
| `Is_Product_Shippable` | STRING | NULLABLE |  |
| `Product_Price` | FLOAT | NULLABLE |  |
| `Product_Sku_#` | STRING | NULLABLE |  |
| `Product_Category` | STRING | NULLABLE |  |
| `Description` | STRING | NULLABLE |  |
| `Quantity` | FLOAT | NULLABLE |  |
| `Declared_Value` | FLOAT | NULLABLE |  |
| `Confirmation` | STRING | NULLABLE |  |
| `Confirmation_Date` | DATE | NULLABLE |  |
| `Next_Recurring_Product` | STRING | NULLABLE |  |
| `Next_Recurring_Product_Id` | STRING | NULLABLE |  |
| `Acquisition_Date_Time` | DATETIME | NULLABLE |  |
| `Blacklisted` | STRING | NULLABLE |  |
| `Ancestor_Order_Id` | STRING | NULLABLE |  |
| `Decline_Salvage_Discount` | FLOAT | NULLABLE |  |
| `Decline_Salvage_Discount_%` | FLOAT | NULLABLE |  |
| `Test` | STRING | NULLABLE |  |
| `Is_Cancel` | STRING | NULLABLE |  |
| `Hold_Type` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Offer_Id` | STRING | NULLABLE |  |
| `Billing_Model_Id` | STRING | NULLABLE |  |
| `Notes` | STRING | NULLABLE |  |
| `Promo_Code` | STRING | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `last_1_word` | STRING | NULLABLE |  |
| `last_2_words` | STRING | NULLABLE |  |
| `last_3_words` | STRING | NULLABLE |  |
| `IP_Country_Name` | STRING | NULLABLE |  |
| `CAMPAIGN_KEY` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Updated_Cust_ID` | STRING | NULLABLE |  |
| `Updated_Order_ID` | STRING | NULLABLE |  |
| `Spend_Country` | STRING | NULLABLE |  |
| `Tax_Country` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Product_Name_updated` | STRING | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle_Updated` | INTEGER | NULLABLE |  |
| `Tax_Country_Code` | STRING | NULLABLE |  |
| `Spend_Country_Code` | STRING | NULLABLE |  |
| `Exchange_Rate` | FLOAT | NULLABLE |  |
| `Sales_Tax_Rate_Non_US` | FLOAT | NULLABLE |  |
| `Plan_Price_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Total_Native_Currency` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_USD` | FLOAT | NULLABLE |  |
| `Order_Total_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `FINAL_ORDER_STATUS` | INTEGER | NULLABLE |  |
| `AFID_CHANNEL` | INTEGER | NULLABLE |  |
| `Refund_Amount_USD` | FLOAT | NULLABLE |  |

---

## View Name: Sticky_Sales_V_CN_W_EC {#sticky-sales-v-cn-w-ec}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-08-26T07:20:35.641000+00:00  
**Modified**: 2025-08-26T07:20:35.641000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Order_Id` | STRING | NULLABLE |  |
| `Created_By` | STRING | NULLABLE |  |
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
| `Ship_Phone` | STRING | NULLABLE |  |
| `Ship_Email` | STRING | NULLABLE |  |
| `Ship_Method_Name` | STRING | NULLABLE |  |
| `Ship_Method_Description` | STRING | NULLABLE |  |
| `Ship_Group_Name` | STRING | NULLABLE |  |
| `Ship_Group_Code` | STRING | NULLABLE |  |
| `Ship_Price` | FLOAT | NULLABLE |  |
| `Weight` | STRING | NULLABLE |  |
| `Delivery_Confirmation` | STRING | NULLABLE |  |
| `Signature_Confirmation` | STRING | NULLABLE |  |
| `Non_Taxable_Total` | FLOAT | NULLABLE |  |
| `Taxable_Total` | FLOAT | NULLABLE |  |
| `Sub_Total` | FLOAT | NULLABLE |  |
| `Sales_Tax_Percent` | FLOAT | NULLABLE |  |
| `Sales_Tax_Factor` | FLOAT | NULLABLE |  |
| `Order_Total` | FLOAT | NULLABLE |  |
| `Date_of_Sale` | DATE | NULLABLE |  |
| `Time_of_Sale` | DATETIME | NULLABLE |  |
| `Tracking_Number` | STRING | NULLABLE |  |
| `Payment` | STRING | NULLABLE |  |
| `Campaign_Id` | STRING | NULLABLE |  |
| `Customer_Number` | STRING | NULLABLE |  |
| `Prospect_Number` | STRING | NULLABLE |  |
| `CNPJ_CPF_ID_Document_ID` | STRING | NULLABLE |  |
| `Credit_Card_Number` | STRING | NULLABLE |  |
| `Credit_Card_Expiration` | STRING | NULLABLE |  |
| `Prepaid_Match` | STRING | NULLABLE |  |
| `Gateway_Id` | STRING | NULLABLE |  |
| `Gateway_Alias` | STRING | NULLABLE |  |
| `Gateway_Processing_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Reserve_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Transaction_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Chargeback_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Descriptor` | STRING | NULLABLE |  |
| `Gateway_Customer_Service_Number` | STRING | NULLABLE |  |
| `Processor_Id` | STRING | NULLABLE |  |
| `IP_Address` | STRING | NULLABLE |  |
| `IP_Address_Lookup` | STRING | NULLABLE |  |
| `Order_Status` | STRING | NULLABLE |  |
| `Decline_Reason` | STRING | NULLABLE |  |
| `Is_Cascaded` | STRING | NULLABLE |  |
| `Original_Gateway_Id` | STRING | NULLABLE |  |
| `Original_Decline_Reason` | STRING | NULLABLE |  |
| `Shipped_Date` | DATE | NULLABLE |  |
| `Is_Fraud` | STRING | NULLABLE |  |
| `Fraud_Date` | DATE | NULLABLE |  |
| `Is_Chargeback` | STRING | NULLABLE |  |
| `Chargeback_Date` | DATE | NULLABLE |  |
| `Chargeback_By` | STRING | NULLABLE |  |
| `Is_RMA` | STRING | NULLABLE |  |
| `RMA_Number` | STRING | NULLABLE |  |
| `RMA_Reason` | STRING | NULLABLE |  |
| `RMA_Date` | DATE | NULLABLE |  |
| `RMA_Created_By` | STRING | NULLABLE |  |
| `Return` | STRING | NULLABLE |  |
| `Return_Reason` | STRING | NULLABLE |  |
| `Is_Recurring` | STRING | NULLABLE |  |
| `Recurring_Date` | DATE | NULLABLE |  |
| `Retry_Date` | DATE | NULLABLE |  |
| `Total_Installments` | FLOAT | NULLABLE |  |
| `Transaction_Number` | STRING | NULLABLE |  |
| `Auth_Number` | STRING | NULLABLE |  |
| `Retrying` | STRING | NULLABLE |  |
| `Retries_Left` | STRING | NULLABLE |  |
| `Retry_Attempt` | STRING | NULLABLE |  |
| `Hold_Date` | DATE | NULLABLE |  |
| `Is_Void` | STRING | NULLABLE |  |
| `Void_Amount` | FLOAT | NULLABLE |  |
| `Void_Date` | DATE | NULLABLE |  |
| `Voided_By` | STRING | NULLABLE |  |
| `Is_Refund` | STRING | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Refund_Date` | DATE | NULLABLE |  |
| `Refunded_By` | STRING | NULLABLE |  |
| `Refund_Note` | STRING | NULLABLE |  |
| `AFID` | STRING | NULLABLE |  |
| `SID` | STRING | NULLABLE |  |
| `AFFID` | STRING | NULLABLE |  |
| `C1` | STRING | NULLABLE |  |
| `C2` | STRING | NULLABLE |  |
| `C3` | STRING | NULLABLE |  |
| `BID` | STRING | NULLABLE |  |
| `AID` | STRING | NULLABLE |  |
| `OPT` | STRING | NULLABLE |  |
| `Rebill_Discount` | FLOAT | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `Parent_Order_Id` | STRING | NULLABLE |  |
| `Product_Id` | STRING | NULLABLE |  |
| `Product_Name` | STRING | NULLABLE |  |
| `Product_Attributes` | STRING | NULLABLE |  |
| `Is_Product_Shippable` | STRING | NULLABLE |  |
| `Product_Price` | FLOAT | NULLABLE |  |
| `Product_Sku_#` | STRING | NULLABLE |  |
| `Product_Category` | STRING | NULLABLE |  |
| `Description` | STRING | NULLABLE |  |
| `Quantity` | FLOAT | NULLABLE |  |
| `Declared_Value` | FLOAT | NULLABLE |  |
| `Confirmation` | STRING | NULLABLE |  |
| `Confirmation_Date` | DATE | NULLABLE |  |
| `Next_Recurring_Product` | STRING | NULLABLE |  |
| `Next_Recurring_Product_Id` | STRING | NULLABLE |  |
| `Acquisition_Date_Time` | DATE | NULLABLE |  |
| `Blacklisted` | STRING | NULLABLE |  |
| `Ancestor_Order_Id` | STRING | NULLABLE |  |
| `Decline_Salvage_Discount` | FLOAT | NULLABLE |  |
| `Decline_Salvage_Discount_%` | FLOAT | NULLABLE |  |
| `Test` | STRING | NULLABLE |  |
| `Is_Cancel` | STRING | NULLABLE |  |
| `Hold_Type` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Offer_Id` | STRING | NULLABLE |  |
| `Billing_Model_Id` | STRING | NULLABLE |  |
| `Notes` | STRING | NULLABLE |  |
| `Promo_Code` | STRING | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `last_1_word` | STRING | NULLABLE |  |
| `last_2_words` | STRING | NULLABLE |  |
| `last_3_words` | STRING | NULLABLE |  |
| `IP_Country_Name` | STRING | NULLABLE |  |
| `CAMPAIGN_KEY` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Updated_Cust_ID` | STRING | NULLABLE |  |
| `Updated_Order_ID` | STRING | NULLABLE |  |
| `Spend_Country` | STRING | NULLABLE |  |
| `Tax_Country` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Product_Name_updated` | STRING | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle_Updated` | INTEGER | NULLABLE |  |
| `Tax_Country_Code` | STRING | NULLABLE |  |
| `Spend_Country_Code` | STRING | NULLABLE |  |
| `Exchange_Rate` | FLOAT | NULLABLE |  |
| `Sales_Tax_Rate_Non_US` | FLOAT | NULLABLE |  |
| `Plan_Price_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Total_Native_Currency` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_USD` | FLOAT | NULLABLE |  |
| `Order_Total_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `FINAL_ORDER_STATUS` | INTEGER | NULLABLE |  |
| `AFID_CHANNEL` | INTEGER | NULLABLE |  |
| `Refund_Amount_USD` | FLOAT | NULLABLE |  |

---

## View Name: Sticky_Sales_V_CT_W_EC {#sticky-sales-v-ct-w-ec}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-08-26T07:20:55.738000+00:00  
**Modified**: 2025-08-26T07:20:55.738000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Order_Id` | STRING | NULLABLE |  |
| `Created_By` | STRING | NULLABLE |  |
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
| `Ship_Phone` | STRING | NULLABLE |  |
| `Ship_Email` | STRING | NULLABLE |  |
| `Ship_Method_Name` | STRING | NULLABLE |  |
| `Ship_Method_Description` | STRING | NULLABLE |  |
| `Ship_Group_Name` | STRING | NULLABLE |  |
| `Ship_Group_Code` | STRING | NULLABLE |  |
| `Ship_Price` | FLOAT | NULLABLE |  |
| `Weight` | STRING | NULLABLE |  |
| `Delivery_Confirmation` | STRING | NULLABLE |  |
| `Signature_Confirmation` | STRING | NULLABLE |  |
| `Non_Taxable_Total` | FLOAT | NULLABLE |  |
| `Taxable_Total` | FLOAT | NULLABLE |  |
| `Sub_Total` | FLOAT | NULLABLE |  |
| `Sales_Tax_Percent` | FLOAT | NULLABLE |  |
| `Sales_Tax_Factor` | FLOAT | NULLABLE |  |
| `Order_Total` | FLOAT | NULLABLE |  |
| `Date_of_Sale` | DATE | NULLABLE |  |
| `Time_of_Sale` | DATETIME | NULLABLE |  |
| `Tracking_Number` | STRING | NULLABLE |  |
| `Payment` | STRING | NULLABLE |  |
| `Campaign_Id` | STRING | NULLABLE |  |
| `Customer_Number` | STRING | NULLABLE |  |
| `Prospect_Number` | STRING | NULLABLE |  |
| `CNPJ_CPF_ID_Document_ID` | STRING | NULLABLE |  |
| `Credit_Card_Number` | STRING | NULLABLE |  |
| `Credit_Card_Expiration` | STRING | NULLABLE |  |
| `Prepaid_Match` | STRING | NULLABLE |  |
| `Gateway_Id` | STRING | NULLABLE |  |
| `Gateway_Alias` | STRING | NULLABLE |  |
| `Gateway_Processing_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Reserve_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Transaction_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Chargeback_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Descriptor` | STRING | NULLABLE |  |
| `Gateway_Customer_Service_Number` | STRING | NULLABLE |  |
| `Processor_Id` | STRING | NULLABLE |  |
| `IP_Address` | STRING | NULLABLE |  |
| `IP_Address_Lookup` | STRING | NULLABLE |  |
| `Order_Status` | STRING | NULLABLE |  |
| `Decline_Reason` | STRING | NULLABLE |  |
| `Is_Cascaded` | STRING | NULLABLE |  |
| `Original_Gateway_Id` | STRING | NULLABLE |  |
| `Original_Decline_Reason` | STRING | NULLABLE |  |
| `Shipped_Date` | DATE | NULLABLE |  |
| `Is_Fraud` | STRING | NULLABLE |  |
| `Fraud_Date` | DATE | NULLABLE |  |
| `Is_Chargeback` | STRING | NULLABLE |  |
| `Chargeback_Date` | DATE | NULLABLE |  |
| `Chargeback_By` | STRING | NULLABLE |  |
| `Is_RMA` | STRING | NULLABLE |  |
| `RMA_Number` | STRING | NULLABLE |  |
| `RMA_Reason` | STRING | NULLABLE |  |
| `RMA_Date` | DATE | NULLABLE |  |
| `RMA_Created_By` | STRING | NULLABLE |  |
| `Return` | STRING | NULLABLE |  |
| `Return_Reason` | STRING | NULLABLE |  |
| `Is_Recurring` | STRING | NULLABLE |  |
| `Recurring_Date` | DATE | NULLABLE |  |
| `Retry_Date` | DATE | NULLABLE |  |
| `Total_Installments` | FLOAT | NULLABLE |  |
| `Transaction_Number` | STRING | NULLABLE |  |
| `Auth_Number` | STRING | NULLABLE |  |
| `Retrying` | STRING | NULLABLE |  |
| `Retries_Left` | STRING | NULLABLE |  |
| `Retry_Attempt` | STRING | NULLABLE |  |
| `Hold_Date` | DATE | NULLABLE |  |
| `Is_Void` | STRING | NULLABLE |  |
| `Void_Amount` | FLOAT | NULLABLE |  |
| `Void_Date` | DATE | NULLABLE |  |
| `Voided_By` | STRING | NULLABLE |  |
| `Is_Refund` | STRING | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Refund_Date` | DATE | NULLABLE |  |
| `Refunded_By` | STRING | NULLABLE |  |
| `Refund_Note` | STRING | NULLABLE |  |
| `AFID` | STRING | NULLABLE |  |
| `SID` | STRING | NULLABLE |  |
| `AFFID` | STRING | NULLABLE |  |
| `C1` | STRING | NULLABLE |  |
| `C2` | STRING | NULLABLE |  |
| `C3` | STRING | NULLABLE |  |
| `BID` | STRING | NULLABLE |  |
| `AID` | STRING | NULLABLE |  |
| `OPT` | STRING | NULLABLE |  |
| `Rebill_Discount` | FLOAT | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `Parent_Order_Id` | STRING | NULLABLE |  |
| `Product_Id` | STRING | NULLABLE |  |
| `Product_Name` | STRING | NULLABLE |  |
| `Product_Attributes` | STRING | NULLABLE |  |
| `Is_Product_Shippable` | STRING | NULLABLE |  |
| `Product_Price` | FLOAT | NULLABLE |  |
| `Product_Sku_#` | STRING | NULLABLE |  |
| `Product_Category` | STRING | NULLABLE |  |
| `Description` | STRING | NULLABLE |  |
| `Quantity` | FLOAT | NULLABLE |  |
| `Declared_Value` | FLOAT | NULLABLE |  |
| `Confirmation` | STRING | NULLABLE |  |
| `Confirmation_Date` | DATE | NULLABLE |  |
| `Next_Recurring_Product` | STRING | NULLABLE |  |
| `Next_Recurring_Product_Id` | STRING | NULLABLE |  |
| `Acquisition_Date_Time` | DATE | NULLABLE |  |
| `Blacklisted` | STRING | NULLABLE |  |
| `Ancestor_Order_Id` | STRING | NULLABLE |  |
| `Decline_Salvage_Discount` | FLOAT | NULLABLE |  |
| `Decline_Salvage_Discount_%` | FLOAT | NULLABLE |  |
| `Test` | STRING | NULLABLE |  |
| `Is_Cancel` | STRING | NULLABLE |  |
| `Hold_Type` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Offer_Id` | STRING | NULLABLE |  |
| `Billing_Model_Id` | STRING | NULLABLE |  |
| `Notes` | STRING | NULLABLE |  |
| `Promo_Code` | STRING | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `last_1_word` | STRING | NULLABLE |  |
| `last_2_words` | STRING | NULLABLE |  |
| `last_3_words` | STRING | NULLABLE |  |
| `IP_Country_Name` | STRING | NULLABLE |  |
| `CAMPAIGN_KEY` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Updated_Cust_ID` | STRING | NULLABLE |  |
| `Updated_Order_ID` | STRING | NULLABLE |  |
| `Spend_Country` | STRING | NULLABLE |  |
| `Tax_Country` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Product_Name_updated` | STRING | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle_Updated` | INTEGER | NULLABLE |  |
| `Tax_Country_Code` | STRING | NULLABLE |  |
| `Spend_Country_Code` | STRING | NULLABLE |  |
| `Exchange_Rate` | FLOAT | NULLABLE |  |
| `Sales_Tax_Rate_Non_US` | FLOAT | NULLABLE |  |
| `Plan_Price_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Total_Native_Currency` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_USD` | FLOAT | NULLABLE |  |
| `Order_Total_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `FINAL_ORDER_STATUS` | INTEGER | NULLABLE |  |
| `AFID_CHANNEL` | INTEGER | NULLABLE |  |
| `Refund_Amount_USD` | FLOAT | NULLABLE |  |

---

## View Name: Sticky_Sales_V_FS_W_EC {#sticky-sales-v-fs-w-ec}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-08-26T07:21:16.533000+00:00  
**Modified**: 2025-08-26T07:21:16.533000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Order_Id` | STRING | NULLABLE |  |
| `Created_By` | STRING | NULLABLE |  |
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
| `Ship_Phone` | STRING | NULLABLE |  |
| `Ship_Email` | STRING | NULLABLE |  |
| `Ship_Method_Name` | STRING | NULLABLE |  |
| `Ship_Method_Description` | STRING | NULLABLE |  |
| `Ship_Group_Name` | STRING | NULLABLE |  |
| `Ship_Group_Code` | STRING | NULLABLE |  |
| `Ship_Price` | FLOAT | NULLABLE |  |
| `Weight` | STRING | NULLABLE |  |
| `Delivery_Confirmation` | STRING | NULLABLE |  |
| `Signature_Confirmation` | STRING | NULLABLE |  |
| `Non_Taxable_Total` | FLOAT | NULLABLE |  |
| `Taxable_Total` | FLOAT | NULLABLE |  |
| `Sub_Total` | FLOAT | NULLABLE |  |
| `Sales_Tax_Percent` | FLOAT | NULLABLE |  |
| `Sales_Tax_Factor` | FLOAT | NULLABLE |  |
| `Order_Total` | FLOAT | NULLABLE |  |
| `Date_of_Sale` | DATE | NULLABLE |  |
| `Time_of_Sale` | DATETIME | NULLABLE |  |
| `Tracking_Number` | STRING | NULLABLE |  |
| `Payment` | STRING | NULLABLE |  |
| `Campaign_Id` | STRING | NULLABLE |  |
| `Customer_Number` | STRING | NULLABLE |  |
| `Prospect_Number` | STRING | NULLABLE |  |
| `CNPJ_CPF_ID_Document_ID` | STRING | NULLABLE |  |
| `Credit_Card_Number` | STRING | NULLABLE |  |
| `Credit_Card_Expiration` | STRING | NULLABLE |  |
| `Prepaid_Match` | STRING | NULLABLE |  |
| `Gateway_Id` | STRING | NULLABLE |  |
| `Gateway_Alias` | STRING | NULLABLE |  |
| `Gateway_Processing_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Reserve_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Transaction_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Chargeback_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Descriptor` | STRING | NULLABLE |  |
| `Gateway_Customer_Service_Number` | STRING | NULLABLE |  |
| `Processor_Id` | STRING | NULLABLE |  |
| `IP_Address` | STRING | NULLABLE |  |
| `IP_Address_Lookup` | STRING | NULLABLE |  |
| `Order_Status` | STRING | NULLABLE |  |
| `Decline_Reason` | STRING | NULLABLE |  |
| `Is_Cascaded` | STRING | NULLABLE |  |
| `Original_Gateway_Id` | STRING | NULLABLE |  |
| `Original_Decline_Reason` | STRING | NULLABLE |  |
| `Shipped_Date` | DATE | NULLABLE |  |
| `Is_Fraud` | STRING | NULLABLE |  |
| `Fraud_Date` | DATE | NULLABLE |  |
| `Is_Chargeback` | STRING | NULLABLE |  |
| `Chargeback_Date` | DATE | NULLABLE |  |
| `Chargeback_By` | STRING | NULLABLE |  |
| `Is_RMA` | STRING | NULLABLE |  |
| `RMA_Number` | STRING | NULLABLE |  |
| `RMA_Reason` | STRING | NULLABLE |  |
| `RMA_Date` | DATE | NULLABLE |  |
| `RMA_Created_By` | STRING | NULLABLE |  |
| `Return` | STRING | NULLABLE |  |
| `Return_Reason` | STRING | NULLABLE |  |
| `Is_Recurring` | STRING | NULLABLE |  |
| `Recurring_Date` | DATE | NULLABLE |  |
| `Retry_Date` | DATE | NULLABLE |  |
| `Total_Installments` | FLOAT | NULLABLE |  |
| `Transaction_Number` | STRING | NULLABLE |  |
| `Auth_Number` | STRING | NULLABLE |  |
| `Retrying` | STRING | NULLABLE |  |
| `Retries_Left` | STRING | NULLABLE |  |
| `Retry_Attempt` | STRING | NULLABLE |  |
| `Hold_Date` | DATE | NULLABLE |  |
| `Is_Void` | STRING | NULLABLE |  |
| `Void_Amount` | FLOAT | NULLABLE |  |
| `Void_Date` | DATE | NULLABLE |  |
| `Voided_By` | STRING | NULLABLE |  |
| `Is_Refund` | STRING | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Refund_Date` | DATE | NULLABLE |  |
| `Refunded_By` | STRING | NULLABLE |  |
| `Refund_Note` | STRING | NULLABLE |  |
| `AFID` | STRING | NULLABLE |  |
| `SID` | STRING | NULLABLE |  |
| `AFFID` | STRING | NULLABLE |  |
| `C1` | STRING | NULLABLE |  |
| `C2` | STRING | NULLABLE |  |
| `C3` | STRING | NULLABLE |  |
| `BID` | STRING | NULLABLE |  |
| `AID` | STRING | NULLABLE |  |
| `OPT` | STRING | NULLABLE |  |
| `Rebill_Discount` | FLOAT | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `Parent_Order_Id` | STRING | NULLABLE |  |
| `Product_Id` | STRING | NULLABLE |  |
| `Product_Name` | STRING | NULLABLE |  |
| `Product_Attributes` | STRING | NULLABLE |  |
| `Is_Product_Shippable` | STRING | NULLABLE |  |
| `Product_Price` | FLOAT | NULLABLE |  |
| `Product_Sku_#` | STRING | NULLABLE |  |
| `Product_Category` | STRING | NULLABLE |  |
| `Description` | STRING | NULLABLE |  |
| `Quantity` | FLOAT | NULLABLE |  |
| `Declared_Value` | FLOAT | NULLABLE |  |
| `Confirmation` | STRING | NULLABLE |  |
| `Confirmation_Date` | DATE | NULLABLE |  |
| `Next_Recurring_Product` | STRING | NULLABLE |  |
| `Next_Recurring_Product_Id` | STRING | NULLABLE |  |
| `Acquisition_Date_Time` | DATE | NULLABLE |  |
| `Blacklisted` | STRING | NULLABLE |  |
| `Ancestor_Order_Id` | STRING | NULLABLE |  |
| `Decline_Salvage_Discount` | FLOAT | NULLABLE |  |
| `Decline_Salvage_Discount_%` | FLOAT | NULLABLE |  |
| `Test` | STRING | NULLABLE |  |
| `Is_Cancel` | STRING | NULLABLE |  |
| `Hold_Type` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Offer_Id` | STRING | NULLABLE |  |
| `Billing_Model_Id` | STRING | NULLABLE |  |
| `Notes` | STRING | NULLABLE |  |
| `Promo_Code` | STRING | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `last_1_word` | STRING | NULLABLE |  |
| `last_2_words` | STRING | NULLABLE |  |
| `last_3_words` | STRING | NULLABLE |  |
| `IP_Country_Name` | STRING | NULLABLE |  |
| `CAMPAIGN_KEY` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Updated_Cust_ID` | STRING | NULLABLE |  |
| `Updated_Order_ID` | STRING | NULLABLE |  |
| `Spend_Country` | STRING | NULLABLE |  |
| `Tax_Country` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Product_Name_updated` | STRING | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle_Updated` | INTEGER | NULLABLE |  |
| `Tax_Country_Code` | STRING | NULLABLE |  |
| `Spend_Country_Code` | STRING | NULLABLE |  |
| `Exchange_Rate` | FLOAT | NULLABLE |  |
| `Sales_Tax_Rate_Non_US` | FLOAT | NULLABLE |  |
| `Plan_Price_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Total_Native_Currency` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_USD` | FLOAT | NULLABLE |  |
| `Order_Total_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `FINAL_ORDER_STATUS` | INTEGER | NULLABLE |  |
| `AFID_CHANNEL` | INTEGER | NULLABLE |  |
| `Refund_Amount_USD` | FLOAT | NULLABLE |  |

---

## View Name: Sticky_Sales_V_JF_W_EC {#sticky-sales-v-jf-w-ec}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-08-26T07:21:48.196000+00:00  
**Modified**: 2025-08-26T07:21:48.196000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Order_Id` | STRING | NULLABLE |  |
| `Created_By` | STRING | NULLABLE |  |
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
| `Ship_Phone` | STRING | NULLABLE |  |
| `Ship_Email` | STRING | NULLABLE |  |
| `Ship_Method_Name` | STRING | NULLABLE |  |
| `Ship_Method_Description` | STRING | NULLABLE |  |
| `Ship_Group_Name` | STRING | NULLABLE |  |
| `Ship_Group_Code` | STRING | NULLABLE |  |
| `Ship_Price` | FLOAT | NULLABLE |  |
| `Weight` | STRING | NULLABLE |  |
| `Delivery_Confirmation` | STRING | NULLABLE |  |
| `Signature_Confirmation` | STRING | NULLABLE |  |
| `Non_Taxable_Total` | FLOAT | NULLABLE |  |
| `Taxable_Total` | FLOAT | NULLABLE |  |
| `Sub_Total` | FLOAT | NULLABLE |  |
| `Sales_Tax_Percent` | FLOAT | NULLABLE |  |
| `Sales_Tax_Factor` | FLOAT | NULLABLE |  |
| `Order_Total` | FLOAT | NULLABLE |  |
| `Date_of_Sale` | DATE | NULLABLE |  |
| `Time_of_Sale` | DATETIME | NULLABLE |  |
| `Tracking_Number` | STRING | NULLABLE |  |
| `Payment` | STRING | NULLABLE |  |
| `Campaign_Id` | STRING | NULLABLE |  |
| `Customer_Number` | STRING | NULLABLE |  |
| `Prospect_Number` | STRING | NULLABLE |  |
| `CNPJ_CPF_ID_Document_ID` | STRING | NULLABLE |  |
| `Credit_Card_Number` | STRING | NULLABLE |  |
| `Credit_Card_Expiration` | STRING | NULLABLE |  |
| `Prepaid_Match` | STRING | NULLABLE |  |
| `Gateway_Id` | STRING | NULLABLE |  |
| `Gateway_Alias` | STRING | NULLABLE |  |
| `Gateway_Processing_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Reserve_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Transaction_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Chargeback_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Descriptor` | STRING | NULLABLE |  |
| `Gateway_Customer_Service_Number` | STRING | NULLABLE |  |
| `Processor_Id` | STRING | NULLABLE |  |
| `IP_Address` | STRING | NULLABLE |  |
| `IP_Address_Lookup` | STRING | NULLABLE |  |
| `Order_Status` | STRING | NULLABLE |  |
| `Decline_Reason` | STRING | NULLABLE |  |
| `Is_Cascaded` | STRING | NULLABLE |  |
| `Original_Gateway_Id` | STRING | NULLABLE |  |
| `Original_Decline_Reason` | STRING | NULLABLE |  |
| `Shipped_Date` | DATE | NULLABLE |  |
| `Is_Fraud` | STRING | NULLABLE |  |
| `Fraud_Date` | DATE | NULLABLE |  |
| `Is_Chargeback` | STRING | NULLABLE |  |
| `Chargeback_Date` | DATE | NULLABLE |  |
| `Chargeback_By` | STRING | NULLABLE |  |
| `Is_RMA` | STRING | NULLABLE |  |
| `RMA_Number` | STRING | NULLABLE |  |
| `RMA_Reason` | STRING | NULLABLE |  |
| `RMA_Date` | DATE | NULLABLE |  |
| `RMA_Created_By` | STRING | NULLABLE |  |
| `Return` | STRING | NULLABLE |  |
| `Return_Reason` | STRING | NULLABLE |  |
| `Is_Recurring` | STRING | NULLABLE |  |
| `Recurring_Date` | DATE | NULLABLE |  |
| `Retry_Date` | DATE | NULLABLE |  |
| `Total_Installments` | FLOAT | NULLABLE |  |
| `Transaction_Number` | STRING | NULLABLE |  |
| `Auth_Number` | STRING | NULLABLE |  |
| `Retrying` | STRING | NULLABLE |  |
| `Retries_Left` | STRING | NULLABLE |  |
| `Retry_Attempt` | STRING | NULLABLE |  |
| `Hold_Date` | DATE | NULLABLE |  |
| `Is_Void` | STRING | NULLABLE |  |
| `Void_Amount` | FLOAT | NULLABLE |  |
| `Void_Date` | DATE | NULLABLE |  |
| `Voided_By` | STRING | NULLABLE |  |
| `Is_Refund` | STRING | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Refund_Date` | DATE | NULLABLE |  |
| `Refunded_By` | STRING | NULLABLE |  |
| `Refund_Note` | STRING | NULLABLE |  |
| `AFID` | STRING | NULLABLE |  |
| `SID` | STRING | NULLABLE |  |
| `AFFID` | STRING | NULLABLE |  |
| `C1` | STRING | NULLABLE |  |
| `C2` | STRING | NULLABLE |  |
| `C3` | STRING | NULLABLE |  |
| `BID` | STRING | NULLABLE |  |
| `AID` | STRING | NULLABLE |  |
| `OPT` | STRING | NULLABLE |  |
| `Rebill_Discount` | FLOAT | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `Parent_Order_Id` | STRING | NULLABLE |  |
| `Product_Id` | STRING | NULLABLE |  |
| `Product_Name` | STRING | NULLABLE |  |
| `Product_Attributes` | STRING | NULLABLE |  |
| `Is_Product_Shippable` | STRING | NULLABLE |  |
| `Product_Price` | FLOAT | NULLABLE |  |
| `Product_Sku_#` | STRING | NULLABLE |  |
| `Product_Category` | STRING | NULLABLE |  |
| `Description` | STRING | NULLABLE |  |
| `Quantity` | FLOAT | NULLABLE |  |
| `Declared_Value` | FLOAT | NULLABLE |  |
| `Confirmation` | STRING | NULLABLE |  |
| `Confirmation_Date` | DATE | NULLABLE |  |
| `Next_Recurring_Product` | STRING | NULLABLE |  |
| `Next_Recurring_Product_Id` | STRING | NULLABLE |  |
| `Acquisition_Date_Time` | DATETIME | NULLABLE |  |
| `Blacklisted` | STRING | NULLABLE |  |
| `Ancestor_Order_Id` | STRING | NULLABLE |  |
| `Decline_Salvage_Discount` | FLOAT | NULLABLE |  |
| `Decline_Salvage_Discount_%` | FLOAT | NULLABLE |  |
| `Test` | STRING | NULLABLE |  |
| `Is_Cancel` | STRING | NULLABLE |  |
| `Hold_Type` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Offer_Id` | STRING | NULLABLE |  |
| `Billing_Model_Id` | STRING | NULLABLE |  |
| `Notes` | STRING | NULLABLE |  |
| `Promo_Code` | STRING | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `last_1_word` | STRING | NULLABLE |  |
| `last_2_words` | STRING | NULLABLE |  |
| `last_3_words` | STRING | NULLABLE |  |
| `IP_Country_Name` | STRING | NULLABLE |  |
| `CAMPAIGN_KEY` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Updated_Cust_ID` | STRING | NULLABLE |  |
| `Updated_Order_ID` | STRING | NULLABLE |  |
| `Spend_Country` | STRING | NULLABLE |  |
| `Tax_Country` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Product_Name_updated` | STRING | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle_Updated` | INTEGER | NULLABLE |  |
| `Tax_Country_Code` | STRING | NULLABLE |  |
| `Spend_Country_Code` | STRING | NULLABLE |  |
| `Exchange_Rate` | FLOAT | NULLABLE |  |
| `Sales_Tax_Rate_Non_US` | FLOAT | NULLABLE |  |
| `Plan_Price_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Total_Native_Currency` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_USD` | FLOAT | NULLABLE |  |
| `Order_Total_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `FINAL_ORDER_STATUS` | INTEGER | NULLABLE |  |
| `AFID_CHANNEL` | INTEGER | NULLABLE |  |
| `Refund_Amount_USD` | FLOAT | NULLABLE |  |

---

## View Name: Sticky_Sales_V_Merged {#sticky-sales-v-merged}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-08-14T14:30:13.171000+00:00  
**Modified**: 2025-08-14T14:30:13.171000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Order_Id` | STRING | NULLABLE |  |
| `Created_By` | STRING | NULLABLE |  |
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
| `Ship_Phone` | STRING | NULLABLE |  |
| `Ship_Email` | STRING | NULLABLE |  |
| `Ship_Method_Name` | STRING | NULLABLE |  |
| `Ship_Method_Description` | STRING | NULLABLE |  |
| `Ship_Group_Name` | STRING | NULLABLE |  |
| `Ship_Group_Code` | STRING | NULLABLE |  |
| `Ship_Price` | FLOAT | NULLABLE |  |
| `Weight` | STRING | NULLABLE |  |
| `Delivery_Confirmation` | STRING | NULLABLE |  |
| `Signature_Confirmation` | STRING | NULLABLE |  |
| `Non_Taxable_Total` | FLOAT | NULLABLE |  |
| `Taxable_Total` | FLOAT | NULLABLE |  |
| `Sub_Total` | FLOAT | NULLABLE |  |
| `Sales_Tax_Percent` | FLOAT | NULLABLE |  |
| `Sales_Tax_Factor` | FLOAT | NULLABLE |  |
| `Order_Total` | FLOAT | NULLABLE |  |
| `Date_of_Sale` | DATE | NULLABLE |  |
| `Time_of_Sale` | TIME | NULLABLE |  |
| `Tracking_Number` | STRING | NULLABLE |  |
| `Payment` | STRING | NULLABLE |  |
| `Campaign_Id` | STRING | NULLABLE |  |
| `Customer_Number` | STRING | NULLABLE |  |
| `Prospect_Number` | STRING | NULLABLE |  |
| `CNPJ_CPF_ID_Document_ID` | STRING | NULLABLE |  |
| `Credit_Card_Number` | STRING | NULLABLE |  |
| `Credit_Card_Expiration` | STRING | NULLABLE |  |
| `Prepaid_Match` | STRING | NULLABLE |  |
| `Gateway_Id` | STRING | NULLABLE |  |
| `Gateway_Alias` | STRING | NULLABLE |  |
| `Gateway_Processing_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Reserve_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Transaction_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Chargeback_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Descriptor` | STRING | NULLABLE |  |
| `Gateway_Customer_Service_Number` | STRING | NULLABLE |  |
| `Processor_Id` | STRING | NULLABLE |  |
| `IP_Address` | STRING | NULLABLE |  |
| `IP_Address_Lookup` | STRING | NULLABLE |  |
| `Order_Status` | STRING | NULLABLE |  |
| `Decline_Reason` | STRING | NULLABLE |  |
| `Is_Cascaded` | STRING | NULLABLE |  |
| `Original_Gateway_Id` | STRING | NULLABLE |  |
| `Original_Decline_Reason` | STRING | NULLABLE |  |
| `Shipped_Date` | DATE | NULLABLE |  |
| `Is_Fraud` | STRING | NULLABLE |  |
| `Fraud_Date` | DATE | NULLABLE |  |
| `Is_Chargeback` | STRING | NULLABLE |  |
| `Chargeback_Date` | DATE | NULLABLE |  |
| `Chargeback_By` | STRING | NULLABLE |  |
| `Is_RMA` | STRING | NULLABLE |  |
| `RMA_Number` | STRING | NULLABLE |  |
| `RMA_Reason` | STRING | NULLABLE |  |
| `RMA_Date` | DATE | NULLABLE |  |
| `RMA_Created_By` | STRING | NULLABLE |  |
| `Return` | STRING | NULLABLE |  |
| `Return_Reason` | STRING | NULLABLE |  |
| `Is_Recurring` | STRING | NULLABLE |  |
| `Recurring_Date` | DATE | NULLABLE |  |
| `Retry_Date` | DATE | NULLABLE |  |
| `Total_Installments` | FLOAT | NULLABLE |  |
| `Transaction_Number` | STRING | NULLABLE |  |
| `Auth_Number` | STRING | NULLABLE |  |
| `Retrying` | STRING | NULLABLE |  |
| `Retries_Left` | STRING | NULLABLE |  |
| `Retry_Attempt` | STRING | NULLABLE |  |
| `Hold_Date` | DATE | NULLABLE |  |
| `Is_Void` | STRING | NULLABLE |  |
| `Void_Amount` | FLOAT | NULLABLE |  |
| `Void_Date` | DATE | NULLABLE |  |
| `Voided_By` | STRING | NULLABLE |  |
| `Is_Refund` | STRING | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Refund_Date` | DATE | NULLABLE |  |
| `Refunded_By` | STRING | NULLABLE |  |
| `Refund_Note` | STRING | NULLABLE |  |
| `AFID` | STRING | NULLABLE |  |
| `SID` | STRING | NULLABLE |  |
| `AFFID` | STRING | NULLABLE |  |
| `C1` | STRING | NULLABLE |  |
| `C2` | STRING | NULLABLE |  |
| `C3` | STRING | NULLABLE |  |
| `BID` | STRING | NULLABLE |  |
| `AID` | STRING | NULLABLE |  |
| `OPT` | STRING | NULLABLE |  |
| `Rebill_Discount` | FLOAT | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `Parent_Order_Id` | STRING | NULLABLE |  |
| `Product_Id` | STRING | NULLABLE |  |
| `Product_Name` | STRING | NULLABLE |  |
| `Product_Attributes` | STRING | NULLABLE |  |
| `Is_Product_Shippable` | STRING | NULLABLE |  |
| `Product_Price` | FLOAT | NULLABLE |  |
| `Product_Sku_#` | STRING | NULLABLE |  |
| `Product_Category` | STRING | NULLABLE |  |
| `Description` | STRING | NULLABLE |  |
| `Quantity` | FLOAT | NULLABLE |  |
| `Declared_Value` | FLOAT | NULLABLE |  |
| `Confirmation` | STRING | NULLABLE |  |
| `Confirmation_Date` | DATE | NULLABLE |  |
| `Next_Recurring_Product` | STRING | NULLABLE |  |
| `Next_Recurring_Product_Id` | STRING | NULLABLE |  |
| `Acquisition_Date_Time` | DATETIME | NULLABLE |  |
| `Blacklisted` | STRING | NULLABLE |  |
| `Ancestor_Order_Id` | STRING | NULLABLE |  |
| `Decline_Salvage_Discount` | FLOAT | NULLABLE |  |
| `Decline_Salvage_Discount_%` | FLOAT | NULLABLE |  |
| `Test` | STRING | NULLABLE |  |
| `Is_Cancel` | STRING | NULLABLE |  |
| `Hold_Type` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Offer_Id` | STRING | NULLABLE |  |
| `Billing_Model_Id` | STRING | NULLABLE |  |
| `Notes` | STRING | NULLABLE |  |
| `Promo_Code` | STRING | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `last_1_word` | STRING | NULLABLE |  |
| `last_2_words` | STRING | NULLABLE |  |
| `last_3_words` | STRING | NULLABLE |  |
| `IP_Country_Name` | STRING | NULLABLE |  |
| `CAMPAIGN_KEY` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Updated_Cust_ID` | STRING | NULLABLE |  |
| `Updated_Order_ID` | STRING | NULLABLE |  |
| `Spend_Country` | STRING | NULLABLE |  |
| `Tax_Country` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Product_Name_updated` | INTEGER | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle_Updated` | INTEGER | NULLABLE |  |
| `Tax_Country_Code` | STRING | NULLABLE |  |
| `Spend_Country_Code` | STRING | NULLABLE |  |
| `Exchange_Rate` | FLOAT | NULLABLE |  |
| `Sales_Tax_Rate_Non_US` | FLOAT | NULLABLE |  |
| `Plan_Price_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Total_Native_Currency` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_USD` | FLOAT | NULLABLE |  |
| `Order_Total_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `FINAL_ORDER_STATUS` | INTEGER | NULLABLE |  |
| `AFID_CHANNEL` | INTEGER | NULLABLE |  |
| `Refund_Amount_USD` | FLOAT | NULLABLE |  |
| `Prev_Date_of_Sale` | DATE | NULLABLE |  |
| `Next_Date_of_Sale` | DATE | NULLABLE |  |
| `Reg_BC_Period` | INTEGER | NULLABLE |  |
| `Privious_BC_date_SOT` | DATE | NULLABLE |  |
| `Actual_BC_days_SOT` | INTEGER | NULLABLE |  |
| `Expected_BC_days_SOT` | INTEGER | NULLABLE |  |
| `Delay_days_SOT` | INTEGER | NULLABLE |  |
| `Next_BC_date_Actual` | DATE | NULLABLE |  |
| `Next_BC_Date_Calculated` | DATE | NULLABLE |  |
| `Delay_Crystal_Ball` | INTEGER | NULLABLE |  |

---

## View Name: Sticky_Sales_V_PD_API_W_EC {#sticky-sales-v-pd-api-w-ec}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-08-31T05:46:45.822000+00:00  
**Modified**: 2025-08-31T05:46:45.822000+00:00  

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
| `Entity_Name` | STRING | NULLABLE |  |
| `last_1_word` | STRING | NULLABLE |  |
| `last_2_words` | STRING | NULLABLE |  |
| `last_3_words` | STRING | NULLABLE |  |
| `IP_Country_Code` | STRING | NULLABLE |  |
| `Bill_Country_Code` | STRING | NULLABLE |  |
| `Ship_Country_Code` | STRING | NULLABLE |  |
| `CAMPAIGN_KEY` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Updated_Cust_ID` | STRING | NULLABLE |  |
| `Updated_Order_ID` | STRING | NULLABLE |  |
| `Spend_Country` | STRING | NULLABLE |  |
| `Tax_Country` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Product_Name_updated` | STRING | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle_Updated` | INTEGER | NULLABLE |  |
| `Spend_Country_Code` | STRING | NULLABLE |  |
| `Tax_Country_Code` | STRING | NULLABLE |  |
| `Exchange_Rate` | FLOAT | NULLABLE |  |
| `Sales_Tax_Rate_Non_US` | FLOAT | NULLABLE |  |
| `Plan_Price_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Total_Native_Currency` | INTEGER | NULLABLE |  |
| `Sales_Tax_Amount_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_USD` | FLOAT | NULLABLE |  |
| `Order_Total_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `AFID_CHANNEL` | INTEGER | NULLABLE |  |
| `Refund_Amount_USD` | FLOAT | NULLABLE |  |

---

## View Name: Sticky_Sales_V_PD_API_W_EC_test {#sticky-sales-v-pd-api-w-ec-test}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-01T07:25:15.458000+00:00  
**Modified**: 2025-09-01T07:25:15.458000+00:00  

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
| `Entity_Name` | STRING | NULLABLE |  |
| `last_1_word` | STRING | NULLABLE |  |
| `last_2_words` | STRING | NULLABLE |  |
| `last_3_words` | STRING | NULLABLE |  |
| `IP_Country_Code` | STRING | NULLABLE |  |
| `Bill_Country_Code` | STRING | NULLABLE |  |
| `Ship_Country_Code` | STRING | NULLABLE |  |
| `CAMPAIGN_KEY` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Updated_Cust_ID` | STRING | NULLABLE |  |
| `Updated_Order_ID` | STRING | NULLABLE |  |
| `Spend_Country` | STRING | NULLABLE |  |
| `Tax_Country` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Product_Name_updated` | STRING | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle_Updated` | INTEGER | NULLABLE |  |
| `Spend_Country_Code` | STRING | NULLABLE |  |
| `Tax_Country_Code` | STRING | NULLABLE |  |
| `Exchange_Rate` | FLOAT | NULLABLE |  |
| `Sales_Tax_Rate_Non_US` | FLOAT | NULLABLE |  |
| `Plan_Price_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Total_Native_Currency` | INTEGER | NULLABLE |  |
| `Sales_Tax_Amount_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_USD` | FLOAT | NULLABLE |  |
| `Order_Total_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `AFID_CHANNEL` | INTEGER | NULLABLE |  |
| `Refund_Amount_USD` | FLOAT | NULLABLE |  |

---

## View Name: Sticky_Sales_V_PD_W_EC {#sticky-sales-v-pd-w-ec}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-08-26T06:35:21.427000+00:00  
**Modified**: 2025-08-26T06:35:21.427000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Order_Id` | STRING | NULLABLE |  |
| `Created_By` | STRING | NULLABLE |  |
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
| `Ship_Phone` | STRING | NULLABLE |  |
| `Ship_Email` | STRING | NULLABLE |  |
| `Ship_Method_Name` | STRING | NULLABLE |  |
| `Ship_Method_Description` | STRING | NULLABLE |  |
| `Ship_Group_Name` | STRING | NULLABLE |  |
| `Ship_Group_Code` | STRING | NULLABLE |  |
| `Ship_Price` | FLOAT | NULLABLE |  |
| `Weight` | STRING | NULLABLE |  |
| `Delivery_Confirmation` | STRING | NULLABLE |  |
| `Signature_Confirmation` | STRING | NULLABLE |  |
| `Non_Taxable_Total` | FLOAT | NULLABLE |  |
| `Taxable_Total` | FLOAT | NULLABLE |  |
| `Sub_Total` | FLOAT | NULLABLE |  |
| `Sales_Tax_Percent` | FLOAT | NULLABLE |  |
| `Sales_Tax_Factor` | FLOAT | NULLABLE |  |
| `Order_Total` | FLOAT | NULLABLE |  |
| `Date_of_Sale` | DATE | NULLABLE |  |
| `Time_of_Sale` | TIME | NULLABLE |  |
| `Tracking_Number` | STRING | NULLABLE |  |
| `Payment` | STRING | NULLABLE |  |
| `Campaign_Id` | STRING | NULLABLE |  |
| `Customer_Number` | STRING | NULLABLE |  |
| `Prospect_Number` | STRING | NULLABLE |  |
| `CNPJ_CPF_ID_Document_ID` | STRING | NULLABLE |  |
| `Credit_Card_Number` | STRING | NULLABLE |  |
| `Credit_Card_Expiration` | STRING | NULLABLE |  |
| `Prepaid_Match` | STRING | NULLABLE |  |
| `Gateway_Id` | STRING | NULLABLE |  |
| `Gateway_Alias` | STRING | NULLABLE |  |
| `Gateway_Processing_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Reserve_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Transaction_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Chargeback_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Descriptor` | STRING | NULLABLE |  |
| `Gateway_Customer_Service_Number` | STRING | NULLABLE |  |
| `Processor_Id` | STRING | NULLABLE |  |
| `IP_Address` | STRING | NULLABLE |  |
| `IP_Address_Lookup` | STRING | NULLABLE |  |
| `Order_Status` | STRING | NULLABLE |  |
| `Decline_Reason` | STRING | NULLABLE |  |
| `Is_Cascaded` | STRING | NULLABLE |  |
| `Original_Gateway_Id` | STRING | NULLABLE |  |
| `Original_Decline_Reason` | STRING | NULLABLE |  |
| `Shipped_Date` | DATE | NULLABLE |  |
| `Is_Fraud` | STRING | NULLABLE |  |
| `Fraud_Date` | DATE | NULLABLE |  |
| `Is_Chargeback` | STRING | NULLABLE |  |
| `Chargeback_Date` | DATE | NULLABLE |  |
| `Chargeback_By` | STRING | NULLABLE |  |
| `Is_RMA` | STRING | NULLABLE |  |
| `RMA_Number` | STRING | NULLABLE |  |
| `RMA_Reason` | STRING | NULLABLE |  |
| `RMA_Date` | DATE | NULLABLE |  |
| `RMA_Created_By` | STRING | NULLABLE |  |
| `Return` | STRING | NULLABLE |  |
| `Return_Reason` | STRING | NULLABLE |  |
| `Is_Recurring` | STRING | NULLABLE |  |
| `Recurring_Date` | DATE | NULLABLE |  |
| `Retry_Date` | DATE | NULLABLE |  |
| `Total_Installments` | FLOAT | NULLABLE |  |
| `Transaction_Number` | STRING | NULLABLE |  |
| `Auth_Number` | STRING | NULLABLE |  |
| `Retrying` | STRING | NULLABLE |  |
| `Retries_Left` | STRING | NULLABLE |  |
| `Retry_Attempt` | STRING | NULLABLE |  |
| `Hold_Date` | DATE | NULLABLE |  |
| `Is_Void` | STRING | NULLABLE |  |
| `Void_Amount` | FLOAT | NULLABLE |  |
| `Void_Date` | DATE | NULLABLE |  |
| `Voided_By` | STRING | NULLABLE |  |
| `Is_Refund` | STRING | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Refund_Date` | DATE | NULLABLE |  |
| `Refunded_By` | STRING | NULLABLE |  |
| `Refund_Note` | STRING | NULLABLE |  |
| `AFID` | STRING | NULLABLE |  |
| `SID` | STRING | NULLABLE |  |
| `AFFID` | STRING | NULLABLE |  |
| `C1` | STRING | NULLABLE |  |
| `C2` | STRING | NULLABLE |  |
| `C3` | STRING | NULLABLE |  |
| `BID` | STRING | NULLABLE |  |
| `AID` | STRING | NULLABLE |  |
| `OPT` | STRING | NULLABLE |  |
| `Rebill_Discount` | FLOAT | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `Parent_Order_Id` | STRING | NULLABLE |  |
| `Product_Id` | STRING | NULLABLE |  |
| `Product_Name` | STRING | NULLABLE |  |
| `Product_Attributes` | STRING | NULLABLE |  |
| `Is_Product_Shippable` | STRING | NULLABLE |  |
| `Product_Price` | FLOAT | NULLABLE |  |
| `Product_Sku_#` | STRING | NULLABLE |  |
| `Product_Category` | STRING | NULLABLE |  |
| `Description` | STRING | NULLABLE |  |
| `Quantity` | FLOAT | NULLABLE |  |
| `Declared_Value` | FLOAT | NULLABLE |  |
| `Confirmation` | STRING | NULLABLE |  |
| `Confirmation_Date` | DATE | NULLABLE |  |
| `Next_Recurring_Product` | STRING | NULLABLE |  |
| `Next_Recurring_Product_Id` | STRING | NULLABLE |  |
| `Acquisition_Date_Time` | DATETIME | NULLABLE |  |
| `Blacklisted` | STRING | NULLABLE |  |
| `Ancestor_Order_Id` | STRING | NULLABLE |  |
| `Decline_Salvage_Discount` | FLOAT | NULLABLE |  |
| `Decline_Salvage_Discount_%` | FLOAT | NULLABLE |  |
| `Test` | STRING | NULLABLE |  |
| `Is_Cancel` | STRING | NULLABLE |  |
| `Hold_Type` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Offer_Id` | STRING | NULLABLE |  |
| `Billing_Model_Id` | STRING | NULLABLE |  |
| `Notes` | STRING | NULLABLE |  |
| `Promo_Code` | STRING | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `last_1_word` | STRING | NULLABLE |  |
| `last_2_words` | STRING | NULLABLE |  |
| `last_3_words` | STRING | NULLABLE |  |
| `IP_Country_Name` | STRING | NULLABLE |  |
| `CAMPAIGN_KEY` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Updated_Cust_ID` | STRING | NULLABLE |  |
| `Updated_Order_ID` | STRING | NULLABLE |  |
| `Spend_Country` | STRING | NULLABLE |  |
| `Tax_Country` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Product_Name_updated` | STRING | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle_Updated` | INTEGER | NULLABLE |  |
| `Tax_Country_Code` | STRING | NULLABLE |  |
| `Spend_Country_Code` | STRING | NULLABLE |  |
| `Exchange_Rate` | FLOAT | NULLABLE |  |
| `Sales_Tax_Rate_Non_US` | FLOAT | NULLABLE |  |
| `Plan_Price_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Total_Native_Currency` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_USD` | FLOAT | NULLABLE |  |
| `Order_Total_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `FINAL_ORDER_STATUS` | INTEGER | NULLABLE |  |
| `AFID_CHANNEL` | INTEGER | NULLABLE |  |
| `Refund_Amount_USD` | FLOAT | NULLABLE |  |

---

## View Name: Sticky_Sales_V_W_EC {#sticky-sales-v-w-ec}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-08-26T07:24:14.310000+00:00  
**Modified**: 2025-08-26T07:24:14.310000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Order_Id` | STRING | NULLABLE |  |
| `Created_By` | STRING | NULLABLE |  |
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
| `Ship_Phone` | STRING | NULLABLE |  |
| `Ship_Email` | STRING | NULLABLE |  |
| `Ship_Method_Name` | STRING | NULLABLE |  |
| `Ship_Method_Description` | STRING | NULLABLE |  |
| `Ship_Group_Name` | STRING | NULLABLE |  |
| `Ship_Group_Code` | STRING | NULLABLE |  |
| `Ship_Price` | FLOAT | NULLABLE |  |
| `Weight` | STRING | NULLABLE |  |
| `Delivery_Confirmation` | STRING | NULLABLE |  |
| `Signature_Confirmation` | STRING | NULLABLE |  |
| `Non_Taxable_Total` | FLOAT | NULLABLE |  |
| `Taxable_Total` | FLOAT | NULLABLE |  |
| `Sub_Total` | FLOAT | NULLABLE |  |
| `Sales_Tax_Percent` | FLOAT | NULLABLE |  |
| `Sales_Tax_Factor` | FLOAT | NULLABLE |  |
| `Order_Total` | FLOAT | NULLABLE |  |
| `Date_of_Sale` | DATE | NULLABLE |  |
| `Time_of_Sale` | TIME | NULLABLE |  |
| `Tracking_Number` | STRING | NULLABLE |  |
| `Payment` | STRING | NULLABLE |  |
| `Campaign_Id` | STRING | NULLABLE |  |
| `Customer_Number` | STRING | NULLABLE |  |
| `Prospect_Number` | STRING | NULLABLE |  |
| `CNPJ_CPF_ID_Document_ID` | STRING | NULLABLE |  |
| `Credit_Card_Number` | STRING | NULLABLE |  |
| `Credit_Card_Expiration` | STRING | NULLABLE |  |
| `Prepaid_Match` | STRING | NULLABLE |  |
| `Gateway_Id` | STRING | NULLABLE |  |
| `Gateway_Alias` | STRING | NULLABLE |  |
| `Gateway_Processing_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Reserve_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Transaction_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Chargeback_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Descriptor` | STRING | NULLABLE |  |
| `Gateway_Customer_Service_Number` | STRING | NULLABLE |  |
| `Processor_Id` | STRING | NULLABLE |  |
| `IP_Address` | STRING | NULLABLE |  |
| `IP_Address_Lookup` | STRING | NULLABLE |  |
| `Order_Status` | STRING | NULLABLE |  |
| `Decline_Reason` | STRING | NULLABLE |  |
| `Is_Cascaded` | STRING | NULLABLE |  |
| `Original_Gateway_Id` | STRING | NULLABLE |  |
| `Original_Decline_Reason` | STRING | NULLABLE |  |
| `Shipped_Date` | DATE | NULLABLE |  |
| `Is_Fraud` | STRING | NULLABLE |  |
| `Fraud_Date` | DATE | NULLABLE |  |
| `Is_Chargeback` | STRING | NULLABLE |  |
| `Chargeback_Date` | DATE | NULLABLE |  |
| `Chargeback_By` | STRING | NULLABLE |  |
| `Is_RMA` | STRING | NULLABLE |  |
| `RMA_Number` | STRING | NULLABLE |  |
| `RMA_Reason` | STRING | NULLABLE |  |
| `RMA_Date` | DATE | NULLABLE |  |
| `RMA_Created_By` | STRING | NULLABLE |  |
| `Return` | STRING | NULLABLE |  |
| `Return_Reason` | STRING | NULLABLE |  |
| `Is_Recurring` | STRING | NULLABLE |  |
| `Recurring_Date` | DATE | NULLABLE |  |
| `Retry_Date` | DATE | NULLABLE |  |
| `Total_Installments` | FLOAT | NULLABLE |  |
| `Transaction_Number` | STRING | NULLABLE |  |
| `Auth_Number` | STRING | NULLABLE |  |
| `Retrying` | STRING | NULLABLE |  |
| `Retries_Left` | STRING | NULLABLE |  |
| `Retry_Attempt` | STRING | NULLABLE |  |
| `Hold_Date` | DATE | NULLABLE |  |
| `Is_Void` | STRING | NULLABLE |  |
| `Void_Amount` | FLOAT | NULLABLE |  |
| `Void_Date` | DATE | NULLABLE |  |
| `Voided_By` | STRING | NULLABLE |  |
| `Is_Refund` | STRING | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Refund_Date` | DATE | NULLABLE |  |
| `Refunded_By` | STRING | NULLABLE |  |
| `Refund_Note` | STRING | NULLABLE |  |
| `AFID` | STRING | NULLABLE |  |
| `SID` | STRING | NULLABLE |  |
| `AFFID` | STRING | NULLABLE |  |
| `C1` | STRING | NULLABLE |  |
| `C2` | STRING | NULLABLE |  |
| `C3` | STRING | NULLABLE |  |
| `BID` | STRING | NULLABLE |  |
| `AID` | STRING | NULLABLE |  |
| `OPT` | STRING | NULLABLE |  |
| `Rebill_Discount` | FLOAT | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `Parent_Order_Id` | STRING | NULLABLE |  |
| `Product_Id` | STRING | NULLABLE |  |
| `Product_Name` | STRING | NULLABLE |  |
| `Product_Attributes` | STRING | NULLABLE |  |
| `Is_Product_Shippable` | STRING | NULLABLE |  |
| `Product_Price` | FLOAT | NULLABLE |  |
| `Product_Sku_#` | STRING | NULLABLE |  |
| `Product_Category` | STRING | NULLABLE |  |
| `Description` | STRING | NULLABLE |  |
| `Quantity` | FLOAT | NULLABLE |  |
| `Declared_Value` | FLOAT | NULLABLE |  |
| `Confirmation` | STRING | NULLABLE |  |
| `Confirmation_Date` | DATE | NULLABLE |  |
| `Next_Recurring_Product` | STRING | NULLABLE |  |
| `Next_Recurring_Product_Id` | STRING | NULLABLE |  |
| `Acquisition_Date_Time` | DATETIME | NULLABLE |  |
| `Blacklisted` | STRING | NULLABLE |  |
| `Ancestor_Order_Id` | STRING | NULLABLE |  |
| `Decline_Salvage_Discount` | FLOAT | NULLABLE |  |
| `Decline_Salvage_Discount_%` | FLOAT | NULLABLE |  |
| `Test` | STRING | NULLABLE |  |
| `Is_Cancel` | STRING | NULLABLE |  |
| `Hold_Type` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Offer_Id` | STRING | NULLABLE |  |
| `Billing_Model_Id` | STRING | NULLABLE |  |
| `Notes` | STRING | NULLABLE |  |
| `Promo_Code` | STRING | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `last_1_word` | STRING | NULLABLE |  |
| `last_2_words` | STRING | NULLABLE |  |
| `last_3_words` | STRING | NULLABLE |  |
| `IP_Country_Name` | STRING | NULLABLE |  |
| `CAMPAIGN_KEY` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Updated_Cust_ID` | STRING | NULLABLE |  |
| `Updated_Order_ID` | STRING | NULLABLE |  |
| `Spend_Country` | STRING | NULLABLE |  |
| `Tax_Country` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Product_Name_updated` | STRING | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle_Updated` | INTEGER | NULLABLE |  |
| `Tax_Country_Code` | STRING | NULLABLE |  |
| `Spend_Country_Code` | STRING | NULLABLE |  |
| `Exchange_Rate` | FLOAT | NULLABLE |  |
| `Sales_Tax_Rate_Non_US` | FLOAT | NULLABLE |  |
| `Plan_Price_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Total_Native_Currency` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_USD` | FLOAT | NULLABLE |  |
| `Order_Total_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `FINAL_ORDER_STATUS` | INTEGER | NULLABLE |  |
| `AFID_CHANNEL` | INTEGER | NULLABLE |  |
| `Refund_Amount_USD` | FLOAT | NULLABLE |  |

---

## View Name: Sticky_Sales_V_W_EC_Merged {#sticky-sales-v-w-ec-merged}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-08-14T14:23:43.535000+00:00  
**Modified**: 2025-08-14T14:23:43.535000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Order_Id` | STRING | NULLABLE |  |
| `Created_By` | STRING | NULLABLE |  |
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
| `Ship_Phone` | STRING | NULLABLE |  |
| `Ship_Email` | STRING | NULLABLE |  |
| `Ship_Method_Name` | STRING | NULLABLE |  |
| `Ship_Method_Description` | STRING | NULLABLE |  |
| `Ship_Group_Name` | STRING | NULLABLE |  |
| `Ship_Group_Code` | STRING | NULLABLE |  |
| `Ship_Price` | FLOAT | NULLABLE |  |
| `Weight` | STRING | NULLABLE |  |
| `Delivery_Confirmation` | STRING | NULLABLE |  |
| `Signature_Confirmation` | STRING | NULLABLE |  |
| `Non_Taxable_Total` | FLOAT | NULLABLE |  |
| `Taxable_Total` | FLOAT | NULLABLE |  |
| `Sub_Total` | FLOAT | NULLABLE |  |
| `Sales_Tax_Percent` | FLOAT | NULLABLE |  |
| `Sales_Tax_Factor` | FLOAT | NULLABLE |  |
| `Order_Total` | FLOAT | NULLABLE |  |
| `Date_of_Sale` | DATE | NULLABLE |  |
| `Time_of_Sale` | TIME | NULLABLE |  |
| `Tracking_Number` | STRING | NULLABLE |  |
| `Payment` | STRING | NULLABLE |  |
| `Campaign_Id` | STRING | NULLABLE |  |
| `Customer_Number` | STRING | NULLABLE |  |
| `Prospect_Number` | STRING | NULLABLE |  |
| `CNPJ_CPF_ID_Document_ID` | STRING | NULLABLE |  |
| `Credit_Card_Number` | STRING | NULLABLE |  |
| `Credit_Card_Expiration` | STRING | NULLABLE |  |
| `Prepaid_Match` | STRING | NULLABLE |  |
| `Gateway_Id` | STRING | NULLABLE |  |
| `Gateway_Alias` | STRING | NULLABLE |  |
| `Gateway_Processing_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Reserve_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Transaction_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Chargeback_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Descriptor` | STRING | NULLABLE |  |
| `Gateway_Customer_Service_Number` | STRING | NULLABLE |  |
| `Processor_Id` | STRING | NULLABLE |  |
| `IP_Address` | STRING | NULLABLE |  |
| `IP_Address_Lookup` | STRING | NULLABLE |  |
| `Order_Status` | STRING | NULLABLE |  |
| `Decline_Reason` | STRING | NULLABLE |  |
| `Is_Cascaded` | STRING | NULLABLE |  |
| `Original_Gateway_Id` | STRING | NULLABLE |  |
| `Original_Decline_Reason` | STRING | NULLABLE |  |
| `Shipped_Date` | DATE | NULLABLE |  |
| `Is_Fraud` | STRING | NULLABLE |  |
| `Fraud_Date` | DATE | NULLABLE |  |
| `Is_Chargeback` | STRING | NULLABLE |  |
| `Chargeback_Date` | DATE | NULLABLE |  |
| `Chargeback_By` | STRING | NULLABLE |  |
| `Is_RMA` | STRING | NULLABLE |  |
| `RMA_Number` | STRING | NULLABLE |  |
| `RMA_Reason` | STRING | NULLABLE |  |
| `RMA_Date` | DATE | NULLABLE |  |
| `RMA_Created_By` | STRING | NULLABLE |  |
| `Return` | STRING | NULLABLE |  |
| `Return_Reason` | STRING | NULLABLE |  |
| `Is_Recurring` | STRING | NULLABLE |  |
| `Recurring_Date` | DATE | NULLABLE |  |
| `Retry_Date` | DATE | NULLABLE |  |
| `Total_Installments` | FLOAT | NULLABLE |  |
| `Transaction_Number` | STRING | NULLABLE |  |
| `Auth_Number` | STRING | NULLABLE |  |
| `Retrying` | STRING | NULLABLE |  |
| `Retries_Left` | STRING | NULLABLE |  |
| `Retry_Attempt` | STRING | NULLABLE |  |
| `Hold_Date` | DATE | NULLABLE |  |
| `Is_Void` | STRING | NULLABLE |  |
| `Void_Amount` | FLOAT | NULLABLE |  |
| `Void_Date` | DATE | NULLABLE |  |
| `Voided_By` | STRING | NULLABLE |  |
| `Is_Refund` | STRING | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Refund_Date` | DATE | NULLABLE |  |
| `Refunded_By` | STRING | NULLABLE |  |
| `Refund_Note` | STRING | NULLABLE |  |
| `AFID` | STRING | NULLABLE |  |
| `SID` | STRING | NULLABLE |  |
| `AFFID` | STRING | NULLABLE |  |
| `C1` | STRING | NULLABLE |  |
| `C2` | STRING | NULLABLE |  |
| `C3` | STRING | NULLABLE |  |
| `BID` | STRING | NULLABLE |  |
| `AID` | STRING | NULLABLE |  |
| `OPT` | STRING | NULLABLE |  |
| `Rebill_Discount` | FLOAT | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `Parent_Order_Id` | STRING | NULLABLE |  |
| `Product_Id` | STRING | NULLABLE |  |
| `Product_Name` | STRING | NULLABLE |  |
| `Product_Attributes` | STRING | NULLABLE |  |
| `Is_Product_Shippable` | STRING | NULLABLE |  |
| `Product_Price` | FLOAT | NULLABLE |  |
| `Product_Sku_#` | STRING | NULLABLE |  |
| `Product_Category` | STRING | NULLABLE |  |
| `Description` | STRING | NULLABLE |  |
| `Quantity` | FLOAT | NULLABLE |  |
| `Declared_Value` | FLOAT | NULLABLE |  |
| `Confirmation` | STRING | NULLABLE |  |
| `Confirmation_Date` | DATE | NULLABLE |  |
| `Next_Recurring_Product` | STRING | NULLABLE |  |
| `Next_Recurring_Product_Id` | STRING | NULLABLE |  |
| `Acquisition_Date_Time` | DATETIME | NULLABLE |  |
| `Blacklisted` | STRING | NULLABLE |  |
| `Ancestor_Order_Id` | STRING | NULLABLE |  |
| `Decline_Salvage_Discount` | FLOAT | NULLABLE |  |
| `Decline_Salvage_Discount_%` | FLOAT | NULLABLE |  |
| `Test` | STRING | NULLABLE |  |
| `Is_Cancel` | STRING | NULLABLE |  |
| `Hold_Type` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Offer_Id` | STRING | NULLABLE |  |
| `Billing_Model_Id` | STRING | NULLABLE |  |
| `Notes` | STRING | NULLABLE |  |
| `Promo_Code` | STRING | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `last_1_word` | STRING | NULLABLE |  |
| `last_2_words` | STRING | NULLABLE |  |
| `last_3_words` | STRING | NULLABLE |  |
| `IP_Country_Name` | STRING | NULLABLE |  |
| `CAMPAIGN_KEY` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Updated_Cust_ID` | STRING | NULLABLE |  |
| `Updated_Order_ID` | STRING | NULLABLE |  |
| `Spend_Country` | STRING | NULLABLE |  |
| `Tax_Country` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Product_Name_updated` | INTEGER | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle_Updated` | INTEGER | NULLABLE |  |
| `Tax_Country_Code` | STRING | NULLABLE |  |
| `Spend_Country_Code` | STRING | NULLABLE |  |
| `Exchange_Rate` | FLOAT | NULLABLE |  |
| `Sales_Tax_Rate_Non_US` | FLOAT | NULLABLE |  |
| `Plan_Price_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Total_Native_Currency` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_USD` | FLOAT | NULLABLE |  |
| `Order_Total_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `FINAL_ORDER_STATUS` | INTEGER | NULLABLE |  |
| `AFID_CHANNEL` | INTEGER | NULLABLE |  |
| `Refund_Amount_USD` | FLOAT | NULLABLE |  |

---

## View Name: Sticky_Sales_V_test {#sticky-sales-v-test}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-08-08T13:24:51.351000+00:00  
**Modified**: 2025-08-08T13:24:51.351000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Order_Id` | STRING | NULLABLE |  |
| `Created_By` | STRING | NULLABLE |  |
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
| `Ship_Phone` | STRING | NULLABLE |  |
| `Ship_Email` | STRING | NULLABLE |  |
| `Ship_Method_Name` | STRING | NULLABLE |  |
| `Ship_Method_Description` | STRING | NULLABLE |  |
| `Ship_Group_Name` | STRING | NULLABLE |  |
| `Ship_Group_Code` | STRING | NULLABLE |  |
| `Ship_Price` | FLOAT | NULLABLE |  |
| `Weight` | STRING | NULLABLE |  |
| `Delivery_Confirmation` | STRING | NULLABLE |  |
| `Signature_Confirmation` | STRING | NULLABLE |  |
| `Non_Taxable_Total` | FLOAT | NULLABLE |  |
| `Taxable_Total` | FLOAT | NULLABLE |  |
| `Sub_Total` | FLOAT | NULLABLE |  |
| `Sales_Tax_Percent` | FLOAT | NULLABLE |  |
| `Sales_Tax_Factor` | FLOAT | NULLABLE |  |
| `Order_Total` | FLOAT | NULLABLE |  |
| `Date_of_Sale` | DATE | NULLABLE |  |
| `Time_of_Sale` | TIME | NULLABLE |  |
| `Tracking_Number` | STRING | NULLABLE |  |
| `Payment` | STRING | NULLABLE |  |
| `Campaign_Id` | STRING | NULLABLE |  |
| `Customer_Number` | STRING | NULLABLE |  |
| `Prospect_Number` | STRING | NULLABLE |  |
| `CNPJ_CPF_ID_Document_ID` | STRING | NULLABLE |  |
| `Credit_Card_Number` | STRING | NULLABLE |  |
| `Credit_Card_Expiration` | STRING | NULLABLE |  |
| `Prepaid_Match` | STRING | NULLABLE |  |
| `Gateway_Id` | STRING | NULLABLE |  |
| `Gateway_Alias` | STRING | NULLABLE |  |
| `Gateway_Processing_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Reserve_Percent` | FLOAT | NULLABLE |  |
| `Gateway_Transaction_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Chargeback_Fee` | FLOAT | NULLABLE |  |
| `Gateway_Descriptor` | STRING | NULLABLE |  |
| `Gateway_Customer_Service_Number` | STRING | NULLABLE |  |
| `Processor_Id` | STRING | NULLABLE |  |
| `IP_Address` | STRING | NULLABLE |  |
| `IP_Address_Lookup` | STRING | NULLABLE |  |
| `Order_Status` | STRING | NULLABLE |  |
| `Decline_Reason` | STRING | NULLABLE |  |
| `Is_Cascaded` | STRING | NULLABLE |  |
| `Original_Gateway_Id` | STRING | NULLABLE |  |
| `Original_Decline_Reason` | STRING | NULLABLE |  |
| `Shipped_Date` | DATE | NULLABLE |  |
| `Is_Fraud` | STRING | NULLABLE |  |
| `Fraud_Date` | DATE | NULLABLE |  |
| `Is_Chargeback` | STRING | NULLABLE |  |
| `Chargeback_Date` | DATE | NULLABLE |  |
| `Chargeback_By` | STRING | NULLABLE |  |
| `Is_RMA` | STRING | NULLABLE |  |
| `RMA_Number` | STRING | NULLABLE |  |
| `RMA_Reason` | STRING | NULLABLE |  |
| `RMA_Date` | DATE | NULLABLE |  |
| `RMA_Created_By` | STRING | NULLABLE |  |
| `Return` | STRING | NULLABLE |  |
| `Return_Reason` | STRING | NULLABLE |  |
| `Is_Recurring` | STRING | NULLABLE |  |
| `Recurring_Date` | DATE | NULLABLE |  |
| `Retry_Date` | DATE | NULLABLE |  |
| `Total_Installments` | FLOAT | NULLABLE |  |
| `Transaction_Number` | STRING | NULLABLE |  |
| `Auth_Number` | STRING | NULLABLE |  |
| `Retrying` | STRING | NULLABLE |  |
| `Retries_Left` | STRING | NULLABLE |  |
| `Retry_Attempt` | STRING | NULLABLE |  |
| `Hold_Date` | DATE | NULLABLE |  |
| `Is_Void` | STRING | NULLABLE |  |
| `Void_Amount` | FLOAT | NULLABLE |  |
| `Void_Date` | DATE | NULLABLE |  |
| `Voided_By` | STRING | NULLABLE |  |
| `Is_Refund` | STRING | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Refund_Date` | DATE | NULLABLE |  |
| `Refunded_By` | STRING | NULLABLE |  |
| `Refund_Note` | STRING | NULLABLE |  |
| `AFID` | STRING | NULLABLE |  |
| `SID` | STRING | NULLABLE |  |
| `AFFID` | STRING | NULLABLE |  |
| `C1` | STRING | NULLABLE |  |
| `C2` | STRING | NULLABLE |  |
| `C3` | STRING | NULLABLE |  |
| `BID` | STRING | NULLABLE |  |
| `AID` | STRING | NULLABLE |  |
| `OPT` | STRING | NULLABLE |  |
| `Rebill_Discount` | FLOAT | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `Parent_Order_Id` | STRING | NULLABLE |  |
| `Product_Id` | STRING | NULLABLE |  |
| `Product_Name` | STRING | NULLABLE |  |
| `Product_Attributes` | STRING | NULLABLE |  |
| `Is_Product_Shippable` | STRING | NULLABLE |  |
| `Product_Price` | FLOAT | NULLABLE |  |
| `Product_Sku_#` | STRING | NULLABLE |  |
| `Product_Category` | STRING | NULLABLE |  |
| `Description` | STRING | NULLABLE |  |
| `Quantity` | FLOAT | NULLABLE |  |
| `Declared_Value` | FLOAT | NULLABLE |  |
| `Confirmation` | STRING | NULLABLE |  |
| `Confirmation_Date` | DATE | NULLABLE |  |
| `Next_Recurring_Product` | STRING | NULLABLE |  |
| `Next_Recurring_Product_Id` | STRING | NULLABLE |  |
| `Acquisition_Date_Time` | DATETIME | NULLABLE |  |
| `Blacklisted` | STRING | NULLABLE |  |
| `Ancestor_Order_Id` | STRING | NULLABLE |  |
| `Decline_Salvage_Discount` | FLOAT | NULLABLE |  |
| `Decline_Salvage_Discount_%` | FLOAT | NULLABLE |  |
| `Test` | STRING | NULLABLE |  |
| `Is_Cancel` | STRING | NULLABLE |  |
| `Hold_Type` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Offer_Id` | STRING | NULLABLE |  |
| `Billing_Model_Id` | STRING | NULLABLE |  |
| `Notes` | STRING | NULLABLE |  |
| `Promo_Code` | STRING | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `last_1_word` | STRING | NULLABLE |  |
| `last_2_words` | STRING | NULLABLE |  |
| `last_3_words` | STRING | NULLABLE |  |
| `IP_Country_Name` | STRING | NULLABLE |  |
| `CAMPAIGN_KEY` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Updated_Cust_ID` | STRING | NULLABLE |  |
| `Updated_Order_ID` | STRING | NULLABLE |  |
| `Spend_Country` | STRING | NULLABLE |  |
| `Tax_Country` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Product_Name_updated` | INTEGER | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle_Updated` | INTEGER | NULLABLE |  |
| `Tax_Country_Code` | STRING | NULLABLE |  |
| `Spend_Country_Code` | STRING | NULLABLE |  |
| `Exchange_Rate` | FLOAT | NULLABLE |  |
| `Sales_Tax_Rate_Non_US` | FLOAT | NULLABLE |  |
| `Plan_Price_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Total_Native_Currency` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_USD` | FLOAT | NULLABLE |  |
| `Order_Total_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `FINAL_ORDER_STATUS` | INTEGER | NULLABLE |  |
| `AFID_CHANNEL` | INTEGER | NULLABLE |  |
| `Refund_Amount_USD` | FLOAT | NULLABLE |  |
| `Prev_Date_of_Sale` | DATE | NULLABLE |  |
| `Next_Date_of_Sale` | DATE | NULLABLE |  |
| `Reg_BC_Period` | INTEGER | NULLABLE |  |
| `Privious_BC_date_SOT` | DATE | NULLABLE |  |
| `Actual_BC_days_SOT` | INTEGER | NULLABLE |  |
| `Expected_BC_days_SOT` | INTEGER | NULLABLE |  |
| `Delay_days_SOT` | INTEGER | NULLABLE |  |
| `Next_BC_date_Actual` | DATE | NULLABLE |  |
| `Next_BC_Date_Calculated` | DATE | NULLABLE |  |
| `Delay_Crystal_Ball` | INTEGER | NULLABLE |  |

---

## View Name: Sticky_data_API_Original_V_W_EC_Merged {#sticky-data-api-original-v-w-ec-merged}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-10-10T07:05:47.961000+00:00  
**Modified**: 2025-10-10T07:05:47.961000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `last_updated` | STRING | NULLABLE |  |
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
| `Entity_Name` | STRING | NULLABLE |  |
| `last_1_word` | STRING | NULLABLE |  |
| `last_2_words` | STRING | NULLABLE |  |
| `last_3_words` | STRING | NULLABLE |  |
| `IP_Country_Code` | STRING | NULLABLE |  |
| `Bill_Country_Code` | STRING | NULLABLE |  |
| `Ship_Country_Code` | STRING | NULLABLE |  |
| `CAMPAIGN_KEY` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Country_Code` | STRING | NULLABLE |  |
| `AFID_CHANNEL` | INTEGER | NULLABLE |  |
| `Updated_Cust_ID` | STRING | NULLABLE |  |
| `Updated_Order_ID` | STRING | NULLABLE |  |
| `Spend_Country` | STRING | NULLABLE |  |
| `Tax_Country` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Product_Name_updated` | STRING | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle_Updated` | INTEGER | NULLABLE |  |
| `Spend_Country_Code` | STRING | NULLABLE |  |
| `Tax_Country_Code` | STRING | NULLABLE |  |
| `Exchange_Rate` | FLOAT | NULLABLE |  |
| `Sales_Tax_Rate_Non_US` | FLOAT | NULLABLE |  |
| `Plan_Price_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Total_Native_Currency` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_USD` | FLOAT | NULLABLE |  |
| `Order_Total_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Refund_Amount_USD` | FLOAT | NULLABLE |  |

---

## View Name: Sticky_data_API_original_AT {#sticky-data-api-original-at}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-24T10:56:39.423000+00:00  
**Modified**: 2025-09-24T10:56:39.423000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `last_updated` | STRING | NULLABLE |  |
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

## Table Name: Sticky_data_API_original_AT_1 {#sticky-data-api-original-at-1}
**Type**: TABLE  
**Rows**: 838,234  
**Size**: 1,519,382,736 bytes  
**Created**: 2025-09-10T11:42:17.459000+00:00  
**Modified**: 2025-11-29T05:45:51.759000+00:00  
**Partitioned by**: _airbyte_extracted_at  
**Clustered by**: order_id, _airbyte_extracted_at  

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
| `source` | STRING | NULLABLE |  |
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
| `prd_billing_model_id` | STRING | NULLABLE |  |
| `shipping_method_name` | STRING | NULLABLE |  |
| `breakdown_vat_tax_pct` | STRING | NULLABLE |  |
| `main_product_quantity` | STRING | NULLABLE |  |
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
| `prd_subscription_desc` | STRING | NULLABLE |  |
| `prd_subscription_type` | STRING | NULLABLE |  |

---

## View Name: Sticky_data_API_original_AT_11 {#sticky-data-api-original-at-11}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-24T10:54:33.887000+00:00  
**Modified**: 2025-09-24T10:54:33.887000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `last_updated` | STRING | NULLABLE |  |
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

## Table Name: Sticky_data_API_original_AT_2 {#sticky-data-api-original-at-2}
**Type**: TABLE  
**Rows**: 598,754  
**Size**: 1,114,677,021 bytes  
**Created**: 2025-09-07T05:06:48.959000+00:00  
**Modified**: 2025-09-07T05:07:07.037000+00:00  
**Partitioned by**: _airbyte_extracted_at  
**Clustered by**: order_id, _airbyte_extracted_at  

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
| `gift` | JSON | NULLABLE |  |
| `affid` | STRING | NULLABLE |  |
| `is_rma` | STRING | NULLABLE |  |
| `source` | STRING | NULLABLE |  |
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

## Table Name: Sticky_data_API_original_AT_3 {#sticky-data-api-original-at-3}
**Type**: TABLE  
**Rows**: 478,949  
**Size**: 891,898,356 bytes  
**Created**: 2025-09-07T04:19:01.030000+00:00  
**Modified**: 2025-09-07T04:19:01.030000+00:00  
**Partitioned by**: _airbyte_extracted_at  
**Clustered by**: order_id, _airbyte_extracted_at  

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
| `source` | STRING | NULLABLE |  |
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
| `prd_billing_model_id` | STRING | NULLABLE |  |
| `shipping_method_name` | STRING | NULLABLE |  |
| `breakdown_vat_tax_pct` | STRING | NULLABLE |  |
| `main_product_quantity` | STRING | NULLABLE |  |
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

## Table Name: Sticky_data_API_original_AT_4 {#sticky-data-api-original-at-4}
**Type**: TABLE  
**Rows**: 618,675  
**Size**: 1,152,219,374 bytes  
**Created**: 2025-09-07T22:33:12.568000+00:00  
**Modified**: 2025-09-07T22:33:12.568000+00:00  
**Partitioned by**: _airbyte_extracted_at  
**Clustered by**: order_id, _airbyte_extracted_at  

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
| `source` | STRING | NULLABLE |  |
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
| `prd_billing_model_id` | STRING | NULLABLE |  |
| `shipping_method_name` | STRING | NULLABLE |  |
| `breakdown_vat_tax_pct` | STRING | NULLABLE |  |
| `main_product_quantity` | STRING | NULLABLE |  |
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

## Table Name: Sticky_data_API_original_AT_5 {#sticky-data-api-original-at-5}
**Type**: TABLE  
**Rows**: 370,076  
**Size**: 749,216,421 bytes  
**Created**: 2025-09-07T13:41:12.451000+00:00  
**Modified**: 2025-09-07T13:41:27.030000+00:00  
**Partitioned by**: _airbyte_extracted_at  
**Clustered by**: order_id, _airbyte_extracted_at  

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
| `source` | STRING | NULLABLE |  |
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
| `prd_billing_model_id` | STRING | NULLABLE |  |
| `shipping_method_name` | STRING | NULLABLE |  |
| `breakdown_vat_tax_pct` | STRING | NULLABLE |  |
| `main_product_quantity` | STRING | NULLABLE |  |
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

## Table Name: Sticky_data_API_original_AT_6 {#sticky-data-api-original-at-6}
**Type**: TABLE  
**Rows**: 624,758  
**Size**: 1,283,312,218 bytes  
**Created**: 2025-09-07T16:03:42.782000+00:00  
**Modified**: 2025-09-07T16:04:00.666000+00:00  
**Partitioned by**: _airbyte_extracted_at  
**Clustered by**: order_id, _airbyte_extracted_at  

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
| `source` | STRING | NULLABLE |  |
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
| `prd_billing_model_id` | STRING | NULLABLE |  |
| `shipping_method_name` | STRING | NULLABLE |  |
| `breakdown_vat_tax_pct` | STRING | NULLABLE |  |
| `main_product_quantity` | STRING | NULLABLE |  |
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

## Table Name: Sticky_data_API_original_AT_7 {#sticky-data-api-original-at-7}
**Type**: TABLE  
**Rows**: 584,306  
**Size**: 1,201,720,042 bytes  
**Created**: 2025-09-07T15:52:42.622000+00:00  
**Modified**: 2025-09-07T15:52:58.107000+00:00  
**Partitioned by**: _airbyte_extracted_at  
**Clustered by**: order_id, _airbyte_extracted_at  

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
| `source` | STRING | NULLABLE |  |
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

## Table Name: Sticky_data_API_original_AT_8 {#sticky-data-api-original-at-8}
**Type**: TABLE  
**Rows**: 532,833  
**Size**: 1,022,778,524 bytes  
**Created**: 2025-09-16T02:30:47.325000+00:00  
**Modified**: 2025-09-16T02:52:21.522000+00:00  
**Partitioned by**: _airbyte_extracted_at  
**Clustered by**: order_id, _airbyte_extracted_at  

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
| `source` | STRING | NULLABLE |  |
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

## Table Name: Sticky_data_API_original_AT_9 {#sticky-data-api-original-at-9}
**Type**: TABLE  
**Rows**: 152,073  
**Size**: 314,314,919 bytes  
**Created**: 2025-09-07T11:40:08.843000+00:00  
**Modified**: 2025-09-07T11:40:19.381000+00:00  
**Partitioned by**: _airbyte_extracted_at  
**Clustered by**: order_id, _airbyte_extracted_at  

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
| `gift` | JSON | NULLABLE |  |
| `affid` | STRING | NULLABLE |  |
| `is_rma` | STRING | NULLABLE |  |
| `source` | STRING | NULLABLE |  |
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

## Table Name: Sticky_data_API_original_AT_Incremental {#sticky-data-api-original-at-incremental}
**Type**: TABLE  
**Rows**: 3,693  
**Size**: 5,468,647 bytes  
**Created**: 2025-11-21T14:55:54.001000+00:00  
**Modified**: 2025-11-29T06:51:45.935000+00:00  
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
| `source` | STRING | NULLABLE |  |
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

## View Name: Sticky_data_API_original_AT_W_EC {#sticky-data-api-original-at-w-ec}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-10-05T15:10:00.396000+00:00  
**Modified**: 2025-10-05T15:10:00.396000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `last_updated` | STRING | NULLABLE |  |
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
| `Entity_Name` | STRING | NULLABLE |  |
| `last_1_word` | STRING | NULLABLE |  |
| `last_2_words` | STRING | NULLABLE |  |
| `last_3_words` | STRING | NULLABLE |  |
| `IP_Country_Code` | STRING | NULLABLE |  |
| `Bill_Country_Code` | STRING | NULLABLE |  |
| `Ship_Country_Code` | STRING | NULLABLE |  |
| `CAMPAIGN_KEY` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Country_Code` | STRING | NULLABLE |  |
| `AFID_CHANNEL` | INTEGER | NULLABLE |  |
| `Updated_Cust_ID` | STRING | NULLABLE |  |
| `Updated_Order_ID` | STRING | NULLABLE |  |
| `Spend_Country` | STRING | NULLABLE |  |
| `Tax_Country` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Product_Name_updated` | STRING | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle_Updated` | INTEGER | NULLABLE |  |
| `Spend_Country_Code` | STRING | NULLABLE |  |
| `Tax_Country_Code` | STRING | NULLABLE |  |
| `Exchange_Rate` | FLOAT | NULLABLE |  |
| `Sales_Tax_Rate_Non_US` | FLOAT | NULLABLE |  |
| `Plan_Price_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Total_Native_Currency` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_USD` | FLOAT | NULLABLE |  |
| `Order_Total_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Refund_Amount_USD` | FLOAT | NULLABLE |  |

---

## View Name: Sticky_data_API_original_AT_W_EC_1 {#sticky-data-api-original-at-w-ec-1}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-17T11:19:09.007000+00:00  
**Modified**: 2025-09-17T11:19:09.007000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `last_updated` | STRING | NULLABLE |  |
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
| `Sales_Tax_Factor` | FLOAT | NULLABLE |  |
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
| `Entity_Name` | STRING | NULLABLE |  |
| `last_1_word` | STRING | NULLABLE |  |
| `last_2_words` | STRING | NULLABLE |  |
| `last_3_words` | STRING | NULLABLE |  |
| `IP_Country_Code` | STRING | NULLABLE |  |
| `Bill_Country_Code` | STRING | NULLABLE |  |
| `Ship_Country_Code` | STRING | NULLABLE |  |
| `CAMPAIGN_KEY` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Updated_Cust_ID` | STRING | NULLABLE |  |
| `Updated_Order_ID` | STRING | NULLABLE |  |
| `Spend_Country` | STRING | NULLABLE |  |
| `Tax_Country` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Product_Name_updated` | STRING | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle_Updated` | INTEGER | NULLABLE |  |
| `Spend_Country_Code` | STRING | NULLABLE |  |
| `Tax_Country_Code` | STRING | NULLABLE |  |
| `Exchange_Rate` | FLOAT | NULLABLE |  |
| `Sales_Tax_Rate_Non_US` | FLOAT | NULLABLE |  |
| `Plan_Price_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Total_Native_Currency` | INTEGER | NULLABLE |  |
| `Sales_Tax_Amount_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_USD` | FLOAT | NULLABLE |  |
| `Order_Total_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `AFID_CHANNEL` | INTEGER | NULLABLE |  |
| `Refund_Amount_USD` | FLOAT | NULLABLE |  |

---

## View Name: Sticky_data_API_original_CN {#sticky-data-api-original-cn}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-24T11:47:18.796000+00:00  
**Modified**: 2025-09-24T11:47:18.796000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `last_updated` | STRING | NULLABLE |  |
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

## Table Name: Sticky_data_API_original_CN_1 {#sticky-data-api-original-cn-1}
**Type**: TABLE  
**Rows**: 187,443  
**Size**: 363,142,136 bytes  
**Created**: 2025-09-08T02:43:18.468000+00:00  
**Modified**: 2025-09-10T08:43:22.024000+00:00  
**Partitioned by**: _airbyte_extracted_at  
**Clustered by**: order_id, _airbyte_extracted_at  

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
| `source` | STRING | NULLABLE |  |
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

## Table Name: Sticky_data_API_original_CN_2 {#sticky-data-api-original-cn-2}
**Type**: TABLE  
**Rows**: 191,055  
**Size**: 368,640,780 bytes  
**Created**: 2025-09-10T17:25:27.725000+00:00  
**Modified**: 2025-11-29T05:41:37.761000+00:00  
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
| `source` | STRING | NULLABLE |  |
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
| `custom_fields` | JSON | NULLABLE |  |

---

## Table Name: Sticky_data_API_original_CN_2-2025-09-20T13_21_45 {#sticky-data-api-original-cn-2-2025-09-20t13-21-45}
**Type**: SNAPSHOT  
**Rows**: 187,969  
**Size**: 363,981,557 bytes  
**Created**: 2025-09-20T07:58:23.879000+00:00  
**Modified**: 2025-09-20T07:58:23.879000+00:00  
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
| `source` | STRING | NULLABLE |  |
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

## Table Name: Sticky_data_API_original_CN_Incremental {#sticky-data-api-original-cn-incremental}
**Type**: TABLE  
**Rows**: 406  
**Size**: 545,205 bytes  
**Created**: 2025-11-21T14:59:36.039000+00:00  
**Modified**: 2025-11-29T06:56:46.784000+00:00  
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
| `source` | STRING | NULLABLE |  |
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
| `custom_fields` | JSON | NULLABLE |  |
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

## View Name: Sticky_data_API_original_CN_W_EC {#sticky-data-api-original-cn-w-ec}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-19T12:51:09.285000+00:00  
**Modified**: 2025-09-19T12:51:09.285000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `last_updated` | STRING | NULLABLE |  |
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
| `Entity_Name` | STRING | NULLABLE |  |
| `last_1_word` | STRING | NULLABLE |  |
| `last_2_words` | STRING | NULLABLE |  |
| `last_3_words` | STRING | NULLABLE |  |
| `IP_Country_Code` | STRING | NULLABLE |  |
| `Bill_Country_Code` | STRING | NULLABLE |  |
| `Ship_Country_Code` | STRING | NULLABLE |  |
| `CAMPAIGN_KEY` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Country_Code` | STRING | NULLABLE |  |
| `AFID_CHANNEL` | INTEGER | NULLABLE |  |
| `Updated_Cust_ID` | STRING | NULLABLE |  |
| `Updated_Order_ID` | STRING | NULLABLE |  |
| `Spend_Country` | STRING | NULLABLE |  |
| `Tax_Country` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Product_Name_updated` | STRING | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle_Updated` | INTEGER | NULLABLE |  |
| `Spend_Country_Code` | STRING | NULLABLE |  |
| `Tax_Country_Code` | STRING | NULLABLE |  |
| `Exchange_Rate` | FLOAT | NULLABLE |  |
| `Sales_Tax_Rate_Non_US` | FLOAT | NULLABLE |  |
| `Plan_Price_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Total_Native_Currency` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_USD` | FLOAT | NULLABLE |  |
| `Order_Total_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Refund_Amount_USD` | FLOAT | NULLABLE |  |

---

## View Name: Sticky_data_API_original_CT {#sticky-data-api-original-ct}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-24T12:13:06.887000+00:00  
**Modified**: 2025-09-24T12:13:06.887000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `last_updated` | STRING | NULLABLE |  |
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

## Table Name: Sticky_data_API_original_CT_1 {#sticky-data-api-original-ct-1}
**Type**: TABLE  
**Rows**: 994,223  
**Size**: 1,702,740,107 bytes  
**Created**: 2025-09-10T11:58:44.390000+00:00  
**Modified**: 2025-11-29T05:37:44.048000+00:00  
**Partitioned by**: _airbyte_extracted_at  
**Clustered by**: order_id, _airbyte_extracted_at  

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
| `source` | STRING | NULLABLE |  |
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
| `custom_fields` | JSON | NULLABLE |  |

---

## Table Name: Sticky_data_API_original_CT_2 {#sticky-data-api-original-ct-2}
**Type**: TABLE  
**Rows**: 520,483  
**Size**: 950,147,367 bytes  
**Created**: 2025-09-07T04:15:17.513000+00:00  
**Modified**: 2025-09-15T16:12:18.154000+00:00  
**Partitioned by**: _airbyte_extracted_at  
**Clustered by**: order_id, _airbyte_extracted_at  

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
| `source` | STRING | NULLABLE |  |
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

## Table Name: Sticky_data_API_original_CT_3 {#sticky-data-api-original-ct-3}
**Type**: TABLE  
**Rows**: 737,749  
**Size**: 1,392,013,475 bytes  
**Created**: 2025-09-06T20:00:22.048000+00:00  
**Modified**: 2025-09-06T20:00:40.981000+00:00  
**Partitioned by**: _airbyte_extracted_at  
**Clustered by**: order_id, _airbyte_extracted_at  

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
| `source` | STRING | NULLABLE |  |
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

## Table Name: Sticky_data_API_original_CT_4 {#sticky-data-api-original-ct-4}
**Type**: TABLE  
**Rows**: 488,534  
**Size**: 947,751,775 bytes  
**Created**: 2025-09-06T18:21:42.579000+00:00  
**Modified**: 2025-09-06T18:21:58.690000+00:00  
**Partitioned by**: _airbyte_extracted_at  
**Clustered by**: order_id, _airbyte_extracted_at  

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
| `source` | STRING | NULLABLE |  |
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

## Table Name: Sticky_data_API_original_CT_5 {#sticky-data-api-original-ct-5}
**Type**: TABLE  
**Rows**: 479,123  
**Size**: 939,150,122 bytes  
**Created**: 2025-09-06T21:13:38.610000+00:00  
**Modified**: 2025-09-06T21:13:38.610000+00:00  
**Partitioned by**: _airbyte_extracted_at  
**Clustered by**: order_id, _airbyte_extracted_at  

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
| `source` | STRING | NULLABLE |  |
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

## Table Name: Sticky_data_API_original_CT_Incremental {#sticky-data-api-original-ct-incremental}
**Type**: TABLE  
**Rows**: 65,117  
**Size**: 105,335,608 bytes  
**Created**: 2025-11-21T15:05:54.726000+00:00  
**Modified**: 2025-11-29T07:53:23.363000+00:00  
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
| `source` | STRING | NULLABLE |  |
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
| `custom_fields` | JSON | NULLABLE |  |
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

## View Name: Sticky_data_API_original_CT_W_EC {#sticky-data-api-original-ct-w-ec}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-11-11T07:25:42.838000+00:00  
**Modified**: 2025-11-11T07:25:42.838000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `last_updated` | STRING | NULLABLE |  |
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
| `Entity_Name` | STRING | NULLABLE |  |
| `last_1_word` | STRING | NULLABLE |  |
| `last_2_words` | STRING | NULLABLE |  |
| `last_3_words` | STRING | NULLABLE |  |
| `IP_Country_Code` | STRING | NULLABLE |  |
| `Bill_Country_Code` | STRING | NULLABLE |  |
| `Ship_Country_Code` | STRING | NULLABLE |  |
| `CAMPAIGN_KEY` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Country_Code` | STRING | NULLABLE |  |
| `AFID_CHANNEL` | INTEGER | NULLABLE |  |
| `Updated_Cust_ID` | STRING | NULLABLE |  |
| `Updated_Order_ID` | STRING | NULLABLE |  |
| `Spend_Country` | STRING | NULLABLE |  |
| `Tax_Country` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Product_Name_updated` | STRING | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle_Updated` | INTEGER | NULLABLE |  |
| `Spend_Country_Code` | STRING | NULLABLE |  |
| `Tax_Country_Code` | STRING | NULLABLE |  |
| `Exchange_Rate` | FLOAT | NULLABLE |  |
| `Sales_Tax_Rate_Non_US` | FLOAT | NULLABLE |  |
| `Plan_Price_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Total_Native_Currency` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_USD` | FLOAT | NULLABLE |  |
| `Order_Total_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Refund_Amount_USD` | FLOAT | NULLABLE |  |

---

## Table Name: Sticky_data_API_original_DT {#sticky-data-api-original-dt}
**Type**: TABLE  
**Rows**: 6,067  
**Size**: 11,517,103 bytes  
**Created**: 2025-09-30T17:39:36.784000+00:00  
**Modified**: 2025-11-29T05:37:29.352000+00:00  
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
| `source` | STRING | NULLABLE |  |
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
| `custom_fields` | JSON | NULLABLE |  |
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

## Table Name: Sticky_data_API_original_DT_Incremental {#sticky-data-api-original-dt-incremental}
**Type**: TABLE  
**Rows**: 941  
**Size**: 1,484,207 bytes  
**Created**: 2025-11-22T13:07:56.583000+00:00  
**Modified**: 2025-11-29T07:51:13.429000+00:00  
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
| `source` | STRING | NULLABLE |  |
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
| `custom_fields` | JSON | NULLABLE |  |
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

## View Name: Sticky_data_API_original_FS {#sticky-data-api-original-fs}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-24T12:40:10.727000+00:00  
**Modified**: 2025-09-24T12:40:10.727000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `last_updated` | STRING | NULLABLE |  |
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

## Table Name: Sticky_data_API_original_FS_1 {#sticky-data-api-original-fs-1}
**Type**: TABLE  
**Rows**: 517,218  
**Size**: 1,027,927,810 bytes  
**Created**: 2025-09-07T11:38:19.111000+00:00  
**Modified**: 2025-09-16T03:33:18.467000+00:00  
**Partitioned by**: _airbyte_extracted_at  
**Clustered by**: order_id, _airbyte_extracted_at  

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
| `source` | STRING | NULLABLE |  |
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

## Table Name: Sticky_data_API_original_FS_2 {#sticky-data-api-original-fs-2}
**Type**: TABLE  
**Rows**: 261,583  
**Size**: 519,169,245 bytes  
**Created**: 2025-09-07T09:41:33.663000+00:00  
**Modified**: 2025-09-07T09:41:56.677000+00:00  
**Partitioned by**: _airbyte_extracted_at  
**Clustered by**: order_id, _airbyte_extracted_at  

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
| `source` | STRING | NULLABLE |  |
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

## Table Name: Sticky_data_API_original_FS_3 {#sticky-data-api-original-fs-3}
**Type**: TABLE  
**Rows**: 449,708  
**Size**: 918,469,886 bytes  
**Created**: 2025-09-07T10:58:11.294000+00:00  
**Modified**: 2025-09-07T10:58:22.953000+00:00  
**Partitioned by**: _airbyte_extracted_at  
**Clustered by**: order_id, _airbyte_extracted_at  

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
| `source` | STRING | NULLABLE |  |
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

## Table Name: Sticky_data_API_original_FS_4 {#sticky-data-api-original-fs-4}
**Type**: TABLE  
**Rows**: 249,615  
**Size**: 462,248,818 bytes  
**Created**: 2025-09-10T11:48:54.316000+00:00  
**Modified**: 2025-11-29T05:40:18.673000+00:00  
**Partitioned by**: _airbyte_extracted_at  
**Clustered by**: order_id, _airbyte_extracted_at  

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
| `source` | STRING | NULLABLE |  |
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
| `custom_fields` | JSON | NULLABLE |  |

---

## Table Name: Sticky_data_API_original_FS_Incremental {#sticky-data-api-original-fs-incremental}
**Type**: TABLE  
**Rows**: 7,232  
**Size**: 12,084,210 bytes  
**Created**: 2025-11-21T15:11:34.798000+00:00  
**Modified**: 2025-11-29T07:01:20.029000+00:00  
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
| `source` | STRING | NULLABLE |  |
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
| `custom_fields` | JSON | NULLABLE |  |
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

## View Name: Sticky_data_API_original_FS_W_EC {#sticky-data-api-original-fs-w-ec}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-19T12:52:23.234000+00:00  
**Modified**: 2025-09-19T12:52:23.234000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `last_updated` | STRING | NULLABLE |  |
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
| `Entity_Name` | STRING | NULLABLE |  |
| `last_1_word` | STRING | NULLABLE |  |
| `last_2_words` | STRING | NULLABLE |  |
| `last_3_words` | STRING | NULLABLE |  |
| `IP_Country_Code` | STRING | NULLABLE |  |
| `Bill_Country_Code` | STRING | NULLABLE |  |
| `Ship_Country_Code` | STRING | NULLABLE |  |
| `CAMPAIGN_KEY` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Country_Code` | STRING | NULLABLE |  |
| `AFID_CHANNEL` | INTEGER | NULLABLE |  |
| `Updated_Cust_ID` | STRING | NULLABLE |  |
| `Updated_Order_ID` | STRING | NULLABLE |  |
| `Spend_Country` | STRING | NULLABLE |  |
| `Tax_Country` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Product_Name_updated` | STRING | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle_Updated` | INTEGER | NULLABLE |  |
| `Spend_Country_Code` | STRING | NULLABLE |  |
| `Tax_Country_Code` | STRING | NULLABLE |  |
| `Exchange_Rate` | FLOAT | NULLABLE |  |
| `Sales_Tax_Rate_Non_US` | FLOAT | NULLABLE |  |
| `Plan_Price_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Total_Native_Currency` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_USD` | FLOAT | NULLABLE |  |
| `Order_Total_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Refund_Amount_USD` | FLOAT | NULLABLE |  |

---

## View Name: Sticky_data_API_original_JF {#sticky-data-api-original-jf}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-10-10T06:59:43.707000+00:00  
**Modified**: 2025-10-10T06:59:43.707000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `last_updated` | STRING | NULLABLE |  |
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
| `custom_fields` | JSON | NULLABLE |  |

---

## Table Name: Sticky_data_API_original_JF_1 {#sticky-data-api-original-jf-1}
**Type**: TABLE  
**Rows**: 1,632,904  
**Size**: 4,011,883,955 bytes  
**Created**: 2025-10-04T11:55:13.851000+00:00  
**Modified**: 2025-11-29T05:57:53.591000+00:00  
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
| `source` | STRING | NULLABLE |  |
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
| `custom_fields` | JSON | NULLABLE |  |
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
| `prd_billing_model_id` | STRING | NULLABLE |  |
| `shipping_method_name` | STRING | NULLABLE |  |
| `breakdown_vat_tax_pct` | STRING | NULLABLE |  |
| `main_product_quantity` | STRING | NULLABLE |  |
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
| `prd_subscription_desc` | STRING | NULLABLE |  |
| `prd_subscription_type` | STRING | NULLABLE |  |

---

## Table Name: Sticky_data_API_original_JF_2 {#sticky-data-api-original-jf-2}
**Type**: TABLE  
**Rows**: 970,614  
**Size**: 2,384,357,925 bytes  
**Created**: 2025-09-04T22:57:15.592000+00:00  
**Modified**: 2025-10-01T05:29:58.811000+00:00  
**Partitioned by**: _airbyte_extracted_at  
**Clustered by**: order_id, _airbyte_extracted_at  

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
| `source` | STRING | NULLABLE |  |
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
| `prd_billing_model_id` | STRING | NULLABLE |  |
| `shipping_method_name` | STRING | NULLABLE |  |
| `breakdown_vat_tax_pct` | STRING | NULLABLE |  |
| `main_product_quantity` | STRING | NULLABLE |  |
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
| `custom_fields` | JSON | NULLABLE |  |

---

## Table Name: Sticky_data_API_original_JF_3 {#sticky-data-api-original-jf-3}
**Type**: TABLE  
**Rows**: 971,560  
**Size**: 2,126,108,881 bytes  
**Created**: 2025-10-10T06:59:06.568000+00:00  
**Modified**: 2025-10-10T06:59:06.568000+00:00  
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
| `source` | STRING | NULLABLE |  |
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
| `custom_fields` | JSON | NULLABLE |  |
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
| `prd_billing_model_id` | STRING | NULLABLE |  |
| `shipping_method_name` | STRING | NULLABLE |  |
| `breakdown_vat_tax_pct` | STRING | NULLABLE |  |
| `main_product_quantity` | STRING | NULLABLE |  |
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

## Table Name: Sticky_data_API_original_JF_4 {#sticky-data-api-original-jf-4}
**Type**: TABLE  
**Rows**: 857,650  
**Size**: 1,876,638,748 bytes  
**Created**: 2025-10-14T02:15:15.997000+00:00  
**Modified**: 2025-10-14T02:15:15.997000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `_airbyte_raw_id` | STRING | NULLABLE |  |
| `_airbyte_extracted_at` | TIMESTAMP | NULLABLE |  |
| `_airbyte_meta` | JSON | NULLABLE |  |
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
| `source` | STRING | NULLABLE |  |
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
| `custom_fields` | JSON | NULLABLE |  |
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

## Table Name: Sticky_data_API_original_JF_5 {#sticky-data-api-original-jf-5}
**Type**: TABLE  
**Rows**: 857,695  
**Size**: 1,870,737,672 bytes  
**Created**: 2025-09-05T01:07:31.724000+00:00  
**Modified**: 2025-10-04T01:38:07.962000+00:00  
**Partitioned by**: _airbyte_extracted_at  
**Clustered by**: order_id, _airbyte_extracted_at  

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
| `source` | STRING | NULLABLE |  |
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
| `prd_billing_model_id` | STRING | NULLABLE |  |
| `shipping_method_name` | STRING | NULLABLE |  |
| `breakdown_vat_tax_pct` | STRING | NULLABLE |  |
| `main_product_quantity` | STRING | NULLABLE |  |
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
| `custom_fields` | JSON | NULLABLE |  |
| `prd_subscription_desc` | STRING | NULLABLE |  |
| `prd_subscription_type` | STRING | NULLABLE |  |

---

## Table Name: Sticky_data_API_original_JF_6 {#sticky-data-api-original-jf-6}
**Type**: TABLE  
**Rows**: 462,884  
**Size**: 993,959,800 bytes  
**Created**: 2025-09-07T06:51:21.361000+00:00  
**Modified**: 2025-10-03T23:28:41.749000+00:00  
**Partitioned by**: _airbyte_extracted_at  
**Clustered by**: order_id, _airbyte_extracted_at  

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
| `source` | STRING | NULLABLE |  |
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
| `prd_billing_model_id` | STRING | NULLABLE |  |
| `shipping_method_name` | STRING | NULLABLE |  |
| `breakdown_vat_tax_pct` | STRING | NULLABLE |  |
| `main_product_quantity` | STRING | NULLABLE |  |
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
| `custom_fields` | JSON | NULLABLE |  |
| `prd_subscription_desc` | STRING | NULLABLE |  |
| `prd_subscription_type` | STRING | NULLABLE |  |

---

## Table Name: Sticky_data_API_original_JF_7 {#sticky-data-api-original-jf-7}
**Type**: TABLE  
**Rows**: 153,010  
**Size**: 412,323,144 bytes  
**Created**: 2025-10-14T02:15:56.729000+00:00  
**Modified**: 2025-10-14T02:15:56.729000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `_airbyte_raw_id` | STRING | NULLABLE |  |
| `_airbyte_extracted_at` | TIMESTAMP | NULLABLE |  |
| `_airbyte_meta` | JSON | NULLABLE |  |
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
| `source` | STRING | NULLABLE |  |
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
| `custom_fields` | JSON | NULLABLE |  |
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

## Table Name: Sticky_data_API_original_JF_8 {#sticky-data-api-original-jf-8}
**Type**: TABLE  
**Rows**: 1,202,840  
**Size**: 3,017,640,397 bytes  
**Created**: 2025-10-03T19:12:09.585000+00:00  
**Modified**: 2025-10-05T22:07:32.853000+00:00  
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
| `source` | STRING | NULLABLE |  |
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
| `custom_fields` | JSON | NULLABLE |  |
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
| `prd_billing_model_id` | STRING | NULLABLE |  |
| `shipping_method_name` | STRING | NULLABLE |  |
| `breakdown_vat_tax_pct` | STRING | NULLABLE |  |
| `main_product_quantity` | STRING | NULLABLE |  |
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
| `prd_subscription_desc` | STRING | NULLABLE |  |
| `prd_subscription_type` | STRING | NULLABLE |  |

---

## Table Name: Sticky_data_API_original_JF_8-2025-10-06T04_08_06 {#sticky-data-api-original-jf-8-2025-10-06t04-08-06}
**Type**: SNAPSHOT  
**Rows**: 1,202,840  
**Size**: 3,017,640,397 bytes  
**Created**: 2025-10-05T22:38:11.575000+00:00  
**Modified**: 2025-10-05T22:38:11.575000+00:00  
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
| `source` | STRING | NULLABLE |  |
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
| `custom_fields` | JSON | NULLABLE |  |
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
| `prd_billing_model_id` | STRING | NULLABLE |  |
| `shipping_method_name` | STRING | NULLABLE |  |
| `breakdown_vat_tax_pct` | STRING | NULLABLE |  |
| `main_product_quantity` | STRING | NULLABLE |  |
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
| `prd_subscription_desc` | STRING | NULLABLE |  |
| `prd_subscription_type` | STRING | NULLABLE |  |

---

## View Name: Sticky_data_API_original_JF_W_EC {#sticky-data-api-original-jf-w-ec}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-10-18T07:05:13.947000+00:00  
**Modified**: 2025-10-18T07:05:13.947000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `last_updated` | STRING | NULLABLE |  |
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
| `custom_fields` | JSON | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `last_1_word` | STRING | NULLABLE |  |
| `last_2_words` | STRING | NULLABLE |  |
| `last_3_words` | STRING | NULLABLE |  |
| `IP_Country_Code` | STRING | NULLABLE |  |
| `Bill_Country_Code` | STRING | NULLABLE |  |
| `Ship_Country_Code` | STRING | NULLABLE |  |
| `CAMPAIGN_KEY` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Country_Code` | STRING | NULLABLE |  |
| `AFID_CHANNEL` | INTEGER | NULLABLE |  |
| `Updated_Cust_ID` | STRING | NULLABLE |  |
| `Updated_Order_ID` | STRING | NULLABLE |  |
| `Spend_Country` | STRING | NULLABLE |  |
| `Tax_Country` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Product_Name_updated` | STRING | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle_Updated` | INTEGER | NULLABLE |  |
| `Spend_Country_Code` | STRING | NULLABLE |  |
| `Tax_Country_Code` | STRING | NULLABLE |  |
| `Exchange_Rate` | FLOAT | NULLABLE |  |
| `Sales_Tax_Rate_Non_US` | FLOAT | NULLABLE |  |
| `Plan_Price_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Total_Native_Currency` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_USD` | FLOAT | NULLABLE |  |
| `Order_Total_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Refund_Amount_USD` | FLOAT | NULLABLE |  |

---

## Table Name: Sticky_data_API_original_PD {#sticky-data-api-original-pd}
**Type**: TABLE  
**Rows**: 763,046  
**Size**: 1,349,353,639 bytes  
**Created**: 2025-09-02T12:26:50.150000+00:00  
**Modified**: 2025-11-29T05:59:31.242000+00:00  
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
| `source` | STRING | NULLABLE |  |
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
| `custom_fields` | JSON | NULLABLE |  |

---

## Table Name: Sticky_data_API_original_PD_Incremental {#sticky-data-api-original-pd-incremental}
**Type**: TABLE  
**Rows**: 67,436  
**Size**: 111,924,360 bytes  
**Created**: 2025-11-21T15:13:04.555000+00:00  
**Modified**: 2025-11-29T07:10:54.550000+00:00  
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
| `source` | STRING | NULLABLE |  |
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
| `custom_fields` | JSON | NULLABLE |  |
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

## View Name: Sticky_data_API_original_PD_V {#sticky-data-api-original-pd-v}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-24T13:08:03.800000+00:00  
**Modified**: 2025-09-24T13:08:03.800000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `last_updated` | STRING | NULLABLE |  |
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

## View Name: Sticky_data_API_original_PD_V_W_EC {#sticky-data-api-original-pd-v-w-ec}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-19T17:09:04.457000+00:00  
**Modified**: 2025-09-19T17:09:04.457000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `last_updated` | STRING | NULLABLE |  |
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
| `Entity_Name` | STRING | NULLABLE |  |
| `last_1_word` | STRING | NULLABLE |  |
| `last_2_words` | STRING | NULLABLE |  |
| `last_3_words` | STRING | NULLABLE |  |
| `IP_Country_Code` | STRING | NULLABLE |  |
| `Bill_Country_Code` | STRING | NULLABLE |  |
| `Ship_Country_Code` | STRING | NULLABLE |  |
| `CAMPAIGN_KEY` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Country_Code` | STRING | NULLABLE |  |
| `AFID_CHANNEL` | INTEGER | NULLABLE |  |
| `Updated_Cust_ID` | STRING | NULLABLE |  |
| `Updated_Order_ID` | STRING | NULLABLE |  |
| `Spend_Country` | STRING | NULLABLE |  |
| `Tax_Country` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Product_Name_updated` | STRING | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle_Updated` | INTEGER | NULLABLE |  |
| `Spend_Country_Code` | STRING | NULLABLE |  |
| `Tax_Country_Code` | STRING | NULLABLE |  |
| `Exchange_Rate` | FLOAT | NULLABLE |  |
| `Sales_Tax_Rate_Non_US` | FLOAT | NULLABLE |  |
| `Plan_Price_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Total_Native_Currency` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_USD` | FLOAT | NULLABLE |  |
| `Order_Total_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Refund_Amount_USD` | FLOAT | NULLABLE |  |

---

## View Name: Sticky_data_API_original_V_Merged {#sticky-data-api-original-v-merged}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-19T17:12:01.220000+00:00  
**Modified**: 2025-09-19T17:12:01.220000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `last_updated` | STRING | NULLABLE |  |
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
| `Entity_Name` | STRING | NULLABLE |  |
| `last_1_word` | STRING | NULLABLE |  |
| `last_2_words` | STRING | NULLABLE |  |
| `last_3_words` | STRING | NULLABLE |  |
| `IP_Country_Code` | STRING | NULLABLE |  |
| `Bill_Country_Code` | STRING | NULLABLE |  |
| `Ship_Country_Code` | STRING | NULLABLE |  |
| `CAMPAIGN_KEY` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Country_Code` | STRING | NULLABLE |  |
| `AFID_CHANNEL` | INTEGER | NULLABLE |  |
| `Updated_Cust_ID` | STRING | NULLABLE |  |
| `Updated_Order_ID` | STRING | NULLABLE |  |
| `Spend_Country` | STRING | NULLABLE |  |
| `Tax_Country` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Product_Name_updated` | STRING | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle_Updated` | INTEGER | NULLABLE |  |
| `Spend_Country_Code` | STRING | NULLABLE |  |
| `Tax_Country_Code` | STRING | NULLABLE |  |
| `Exchange_Rate` | FLOAT | NULLABLE |  |
| `Sales_Tax_Rate_Non_US` | FLOAT | NULLABLE |  |
| `Plan_Price_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Total_Native_Currency` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_USD` | FLOAT | NULLABLE |  |
| `Order_Total_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Refund_Amount_USD` | FLOAT | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Refund_Date` | DATE | NULLABLE |  |
| `Prev_Date_of_Sale` | DATE | NULLABLE |  |
| `Next_Date_of_Sale` | DATE | NULLABLE |  |
| `Reg_BC_Period` | INTEGER | NULLABLE |  |
| `Privious_BC_date_SOT` | DATE | NULLABLE |  |
| `Actual_BC_days_SOT` | INTEGER | NULLABLE |  |
| `Expected_BC_days_SOT` | INTEGER | NULLABLE |  |
| `Delay_days_SOT` | INTEGER | NULLABLE |  |
| `Next_BC_date_Actual` | DATE | NULLABLE |  |
| `Next_BC_Date_Calculated` | DATE | NULLABLE |  |
| `Delay_Crystal_Ball` | INTEGER | NULLABLE |  |

---

## Table Name: Sticky_data_API_original_V_Merged_TBL {#sticky-data-api-original-v-merged-tbl}
**Type**: TABLE  
**Rows**: 7,669,406  
**Size**: 5,824,466,228 bytes  
**Created**: 2025-11-29T07:11:12.080000+00:00  
**Modified**: 2025-11-29T07:11:12.081000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `last_updated` | STRING | NULLABLE |  |
| `Order_Id` | STRING | NULLABLE |  |
| `Bill_Country` | STRING | NULLABLE |  |
| `Bill_Email` | STRING | NULLABLE |  |
| `Ship_Country` | STRING | NULLABLE |  |
| `Sub_Total` | STRING | NULLABLE |  |
| `Sales_Tax_Percent` | STRING | NULLABLE |  |
| `Sales_Tax_Factor` | STRING | NULLABLE |  |
| `Order_Total` | STRING | NULLABLE |  |
| `Date_of_Sale` | DATE | NULLABLE |  |
| `Payment` | STRING | NULLABLE |  |
| `Campaign_Id` | STRING | NULLABLE |  |
| `Customer_Number` | STRING | NULLABLE |  |
| `Gateway_Id` | STRING | NULLABLE |  |
| `Gateway_Descriptor` | STRING | NULLABLE |  |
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
| `Transaction_Number` | STRING | NULLABLE |  |
| `Is_Void` | STRING | NULLABLE |  |
| `Void_Amount` | STRING | NULLABLE |  |
| `Void_Date` | STRING | NULLABLE |  |
| `Is_Refund` | STRING | NULLABLE |  |
| `AFID` | STRING | NULLABLE |  |
| `Billing_Cycle` | STRING | NULLABLE |  |
| `Parent_Order_Id` | STRING | NULLABLE |  |
| `Product_Id` | STRING | NULLABLE |  |
| `Product_Name` | STRING | NULLABLE |  |
| `Product_Price` | STRING | NULLABLE |  |
| `Product_Sku` | STRING | NULLABLE |  |
| `Quantity` | STRING | NULLABLE |  |
| `Acquisition_Date_Time` | STRING | NULLABLE |  |
| `Ancestor_Order_Id` | STRING | NULLABLE |  |
| `Decline_Salvage_Discount_per` | STRING | NULLABLE |  |
| `Test` | STRING | NULLABLE |  |
| `Hold_Type` | STRING | NULLABLE |  |
| `Offer_Id` | STRING | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `last_1_word` | STRING | NULLABLE |  |
| `last_2_words` | STRING | NULLABLE |  |
| `last_3_words` | STRING | NULLABLE |  |
| `IP_Country_Code` | STRING | NULLABLE |  |
| `Bill_Country_Code` | STRING | NULLABLE |  |
| `Ship_Country_Code` | STRING | NULLABLE |  |
| `CAMPAIGN_KEY` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Country_Code` | STRING | NULLABLE |  |
| `AFID_CHANNEL` | INTEGER | NULLABLE |  |
| `Updated_Cust_ID` | STRING | NULLABLE |  |
| `Updated_Order_ID` | STRING | NULLABLE |  |
| `Spend_Country` | STRING | NULLABLE |  |
| `Tax_Country` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Product_Name_updated` | STRING | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle_Updated` | INTEGER | NULLABLE |  |
| `Spend_Country_Code` | STRING | NULLABLE |  |
| `Tax_Country_Code` | STRING | NULLABLE |  |
| `Exchange_Rate` | FLOAT | NULLABLE |  |
| `Sales_Tax_Rate_Non_US` | FLOAT | NULLABLE |  |
| `Plan_Price_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Total_Native_Currency` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_Native_Currency` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_Native_Currency` | FLOAT | NULLABLE |  |
| `Plan_Price_USD` | FLOAT | NULLABLE |  |
| `Order_Total_USD` | FLOAT | NULLABLE |  |
| `Sales_Tax_Amount_USD` | FLOAT | NULLABLE |  |
| `Order_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Plan_Price_Net_of_Tax_USD` | FLOAT | NULLABLE |  |
| `Refund_Amount_USD` | FLOAT | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Refund_Date` | DATE | NULLABLE |  |
| `Prev_Date_of_Sale` | DATE | NULLABLE |  |
| `Next_Date_of_Sale` | DATE | NULLABLE |  |
| `Reg_BC_Period` | INTEGER | NULLABLE |  |
| `Privious_BC_date_SOT` | DATE | NULLABLE |  |
| `Actual_BC_days_SOT` | INTEGER | NULLABLE |  |
| `Expected_BC_days_SOT` | INTEGER | NULLABLE |  |
| `Delay_days_SOT` | INTEGER | NULLABLE |  |
| `Next_BC_date_Actual` | DATE | NULLABLE |  |
| `Next_BC_Date_Calculated` | DATE | NULLABLE |  |
| `Delay_Crystal_Ball` | INTEGER | NULLABLE |  |
| `Spend_Country_Code_AFID` | STRING | NULLABLE |  |
| `Product_Name_Final_Merged` | STRING | NULLABLE |  |

---

## View Name: Sticky_data_API_original_merged_TEST_Q {#sticky-data-api-original-merged-test-q}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-15T10:58:17.115000+00:00  
**Modified**: 2025-09-15T10:58:17.115000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `last_updated` | STRING | NULLABLE |  |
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
| `source_table` | STRING | NULLABLE |  |

---

## Table Name: Sticky_data_API_updated_AT {#sticky-data-api-updated-at}
**Type**: TABLE  
**Rows**: 916  
**Size**: 1,683,193 bytes  
**Created**: 2025-09-10T18:36:13.243000+00:00  
**Modified**: 2025-11-29T06:15:48.262000+00:00  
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
| `source` | STRING | NULLABLE |  |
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

## Table Name: Sticky_data_API_updated_CN {#sticky-data-api-updated-cn}
**Type**: TABLE  
**Rows**: 73  
**Size**: 120,921 bytes  
**Created**: 2025-09-10T19:44:38.070000+00:00  
**Modified**: 2025-11-29T06:04:16.977000+00:00  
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
| `source` | STRING | NULLABLE |  |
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

## Table Name: Sticky_data_API_updated_CT {#sticky-data-api-updated-ct}
**Type**: TABLE  
**Rows**: 19,838  
**Size**: 37,519,036 bytes  
**Created**: 2025-09-10T18:51:50.639000+00:00  
**Modified**: 2025-11-29T06:09:24.902000+00:00  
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
| `source` | STRING | NULLABLE |  |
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
| `custom_fields` | JSON | NULLABLE |  |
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

## Table Name: Sticky_data_API_updated_FS {#sticky-data-api-updated-fs}
**Type**: TABLE  
**Rows**: 704  
**Size**: 1,602,816 bytes  
**Created**: 2025-09-10T19:50:42.829000+00:00  
**Modified**: 2025-11-29T06:21:49.565000+00:00  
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
| `source` | STRING | NULLABLE |  |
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
| `custom_fields` | JSON | NULLABLE |  |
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

## Table Name: Sticky_data_API_updated_JF {#sticky-data-api-updated-jf}
**Type**: TABLE  
**Rows**: 14,486  
**Size**: 40,716,266 bytes  
**Created**: 2025-09-10T20:01:21.962000+00:00  
**Modified**: 2025-11-29T06:15:43.524000+00:00  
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
| `source` | STRING | NULLABLE |  |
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
| `custom_fields` | JSON | NULLABLE |  |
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

## Table Name: Sticky_data_API_updated_PD {#sticky-data-api-updated-pd}
**Type**: TABLE  
**Rows**: 10,155  
**Size**: 18,290,469 bytes  
**Created**: 2025-09-02T20:14:49.475000+00:00  
**Modified**: 2025-11-29T06:17:35.042000+00:00  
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
| `source` | STRING | NULLABLE |  |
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
| `custom_fields` | JSON | NULLABLE |  |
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

## Table Name: User_Count_by_Day {#user-count-by-day}
**Type**: TABLE  
**Rows**: 81,639  
**Size**: 4,130,304 bytes  
**Created**: 2025-11-28T10:00:04.475000+00:00  
**Modified**: 2025-11-28T10:00:04.476000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Date_of_Sale` | DATE | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `AFID_CHANNEL` | INTEGER | NULLABLE |  |
| `Spend_Country_Code_AFID` | STRING | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `BC` | INTEGER | NULLABLE |  |
| `Daily_Users` | INTEGER | NULLABLE |  |

---

## Table Name: V1_Sticky_data_API_original_JF_3 {#v1-sticky-data-api-original-jf-3}
**Type**: TABLE  
**Rows**: 971,560  
**Size**: 2,126,108,881 bytes  
**Created**: 2025-10-09T17:03:57.833000+00:00  
**Modified**: 2025-10-10T02:04:51.604000+00:00  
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
| `source` | STRING | NULLABLE |  |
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
| `custom_fields` | JSON | NULLABLE |  |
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
| `prd_billing_model_id` | STRING | NULLABLE |  |
| `shipping_method_name` | STRING | NULLABLE |  |
| `breakdown_vat_tax_pct` | STRING | NULLABLE |  |
| `main_product_quantity` | STRING | NULLABLE |  |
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

## Table Name: V1_Sticky_data_API_original_JF_3-2025-10-10T12_28_00 {#v1-sticky-data-api-original-jf-3-2025-10-10t12-28-00}
**Type**: SNAPSHOT  
**Rows**: 971,560  
**Size**: 2,126,108,881 bytes  
**Created**: 2025-10-10T06:58:09.777000+00:00  
**Modified**: 2025-10-10T06:58:09.777000+00:00  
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
| `source` | STRING | NULLABLE |  |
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
| `custom_fields` | JSON | NULLABLE |  |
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
| `prd_billing_model_id` | STRING | NULLABLE |  |
| `shipping_method_name` | STRING | NULLABLE |  |
| `breakdown_vat_tax_pct` | STRING | NULLABLE |  |
| `main_product_quantity` | STRING | NULLABLE |  |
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

## Table Name: V1_Sticky_data_API_original_JF_4 {#v1-sticky-data-api-original-jf-4}
**Type**: TABLE  
**Rows**: 857,650  
**Size**: 1,876,638,748 bytes  
**Created**: 2025-10-09T17:24:15.403000+00:00  
**Modified**: 2025-10-11T01:50:54.367000+00:00  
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
| `source` | STRING | NULLABLE |  |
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
| `custom_fields` | JSON | NULLABLE |  |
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

## Table Name: V1_Sticky_data_API_original_JF_4-2025-10-12T18_56_26 {#v1-sticky-data-api-original-jf-4-2025-10-12t18-56-26}
**Type**: SNAPSHOT  
**Rows**: 857,650  
**Size**: 1,876,638,748 bytes  
**Created**: 2025-10-12T13:26:55.280000+00:00  
**Modified**: 2025-10-12T13:26:55.280000+00:00  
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
| `source` | STRING | NULLABLE |  |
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
| `custom_fields` | JSON | NULLABLE |  |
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

## Table Name: V1_Sticky_data_API_original_JF_7 {#v1-sticky-data-api-original-jf-7}
**Type**: TABLE  
**Rows**: 153,010  
**Size**: 412,323,144 bytes  
**Created**: 2025-10-11T06:43:17.849000+00:00  
**Modified**: 2025-10-12T15:27:05.497000+00:00  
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
| `source` | STRING | NULLABLE |  |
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
| `custom_fields` | JSON | NULLABLE |  |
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

## Table Name: V1_Sticky_data_API_original_JF_7-2025-10-14T07_32_07 {#v1-sticky-data-api-original-jf-7-2025-10-14t07-32-07}
**Type**: SNAPSHOT  
**Rows**: 153,010  
**Size**: 412,323,144 bytes  
**Created**: 2025-10-14T02:02:20.397000+00:00  
**Modified**: 2025-10-14T02:02:20.397000+00:00  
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
| `source` | STRING | NULLABLE |  |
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
| `custom_fields` | JSON | NULLABLE |  |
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

## Table Name: daily_report_all_Rebill {#daily-report-all-rebill}
**Type**: TABLE  
**Rows**: 536  
**Size**: 22,763 bytes  
**Created**: 2025-11-20T12:03:04.800000+00:00  
**Modified**: 2025-11-20T12:03:04.801000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `report_date` | DATE | NULLABLE |  |
| `app` | STRING | NULLABLE |  |
| `billing_cycle` | STRING | NULLABLE |  |
| `initial_users` | INTEGER | NULLABLE |  |
| `rebill_users_t7d` | INTEGER | NULLABLE |  |
| `initial_rebill_pct_t7d` | FLOAT | NULLABLE |  |

---

## View Name: sticky_data_merge_data_view_for_validation {#sticky-data-merge-data-view-for-validation}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-15T14:52:06.835000+00:00  
**Modified**: 2025-09-15T14:52:07.527000+00:00  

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
| `Date_of_Sale` | STRING | NULLABLE |  |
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
| `Final_Order_Status` | STRING | NULLABLE |  |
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
| `source_sub_table` | STRING | NULLABLE |  |
| `source_table` | STRING | NULLABLE |  |

---

## Table Name: test20250904ulolf {#test20250904ulolf}
**Type**: TABLE  
**Rows**: 1  
**Size**: 70 bytes  
**Created**: 2025-09-04T14:49:56.168000+00:00  
**Modified**: 2025-09-04T14:50:00.345000+00:00  
**Partitioned by**: _airbyte_extracted_at  
**Clustered by**: _airbyte_extracted_at  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `_airbyte_raw_id` | STRING | REQUIRED |  |
| `_airbyte_extracted_at` | TIMESTAMP | REQUIRED |  |
| `_airbyte_meta` | JSON | REQUIRED |  |
| `_airbyte_generation_id` | INTEGER | NULLABLE |  |
| `test` | INTEGER | NULLABLE |  |

---

## Table Name: test_Sticky_data_API_original_JF_Incremental {#test-sticky-data-api-original-jf-incremental}
**Type**: TABLE  
**Rows**: 127,832  
**Size**: 294,439,265 bytes  
**Created**: 2025-11-14T04:18:50.743000+00:00  
**Modified**: 2025-11-29T07:30:37.641000+00:00  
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
| `source` | STRING | NULLABLE |  |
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
| `custom_fields` | JSON | NULLABLE |  |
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

