# Dataset: LMC
*Generated: 2025-11-29 13:27:54*
---
## Summary
- **Total Tables**: 37
- **Total Views**: 0
- **Total Rows**: 308,451
- **Total Size**: 21,707,754 bytes (0.02 GB)

---

# Tables & Views

- [Table: AT_refund_data](#at-refund-data)
- [Table: AT_retention_data](#at-retention-data)
- [Table: AT_spend_data](#at-spend-data)
- [Table: CL_refund_data](#cl-refund-data)
- [Table: CL_retention_data](#cl-retention-data)
- [Table: CL_spend_data](#cl-spend-data)
- [Table: CN_refund_data](#cn-refund-data)
- [Table: CN_retention_data](#cn-retention-data)
- [Table: CN_spend_data](#cn-spend-data)
- [Table: CT_refund_data](#ct-refund-data)
- [Table: CT_retention_data](#ct-retention-data)
- [Table: CT_spend_data](#ct-spend-data)
- [Table: CV_refund_data](#cv-refund-data)
- [Table: CV_retention_data](#cv-retention-data)
- [Table: CV_spend_data](#cv-spend-data)
- [Table: CV_trial](#cv-trial)
- [Table: EN_refund_data](#en-refund-data)
- [Table: EN_retention_data](#en-retention-data)
- [Table: EN_spend_data](#en-spend-data)
- [Table: FS_refund_data](#fs-refund-data)
- [Table: FS_retention_data](#fs-retention-data)
- [Table: FS_spend_data](#fs-spend-data)
- [Table: IQ_refund_data](#iq-refund-data)
- [Table: IQ_retention_data](#iq-retention-data)
- [Table: IQ_spend_data](#iq-spend-data)
- [Table: JF_refund_data](#jf-refund-data)
- [Table: JF_retention_data](#jf-retention-data)
- [Table: JF_spend_data](#jf-spend-data)
- [Table: PD_refund_data](#pd-refund-data)
- [Table: PD_retention_data](#pd-retention-data)
- [Table: PD_spend_data](#pd-spend-data)
- [Table: RL_refund_data](#rl-refund-data)
- [Table: RL_retention_data](#rl-retention-data)
- [Table: RL_spend_data](#rl-spend-data)
- [Table: RT_refund_data](#rt-refund-data)
- [Table: RT_retention_data](#rt-retention-data)
- [Table: RT_spend_data](#rt-spend-data)

## Table Name: AT_refund_data {#at-refund-data}
**Type**: TABLE  
**Rows**: 83,893  
**Size**: 5,581,726 bytes  
**Created**: 2025-11-24T09:14:57.371000+00:00  
**Modified**: 2025-11-24T09:14:57.372000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Plan_Start_Month` | DATE | NULLABLE |  |
| `billing_cycle` | INTEGER | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Plan_Concat` | STRING | NULLABLE |  |
| `Cohort_Concat` | STRING | NULLABLE |  |
| `Cohort` | STRING | NULLABLE |  |
| `Current_Month` | DATE | NULLABLE |  |

---

## Table Name: AT_retention_data {#at-retention-data}
**Type**: TABLE  
**Rows**: 61,845  
**Size**: 4,823,910 bytes  
**Created**: 2025-11-24T09:15:01.169000+00:00  
**Modified**: 2025-11-24T09:15:01.170000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Plan_Start_Month` | DATE | NULLABLE |  |
| `billing_cycle` | INTEGER | NULLABLE |  |
| `order_id_count` | INTEGER | NULLABLE |  |
| `Plan_Concat` | STRING | NULLABLE |  |
| `Cohort_Concat` | STRING | NULLABLE |  |
| `Cohort` | STRING | NULLABLE |  |
| `Start_Month_Copy` | DATE | NULLABLE |  |
| `Current_Month` | DATE | NULLABLE |  |

---

## Table Name: AT_spend_data {#at-spend-data}
**Type**: TABLE  
**Rows**: 354  
**Size**: 7,421 bytes  
**Created**: 2025-11-24T09:15:03.916000+00:00  
**Modified**: 2025-11-24T09:15:03.917000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `AdNetworkCode` | STRING | NULLABLE |  |
| `Spent_Amount` | FLOAT | NULLABLE |  |

---

## Table Name: CL_refund_data {#cl-refund-data}
**Type**: TABLE  
**Rows**: 6,874  
**Size**: 449,564 bytes  
**Created**: 2025-11-24T09:16:40.652000+00:00  
**Modified**: 2025-11-24T09:16:40.653000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Plan_Start_Month` | DATE | NULLABLE |  |
| `billing_cycle` | INTEGER | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Plan_Concat` | STRING | NULLABLE |  |
| `Cohort_Concat` | STRING | NULLABLE |  |
| `Cohort` | STRING | NULLABLE |  |
| `Current_Month` | DATE | NULLABLE |  |

---

## Table Name: CL_retention_data {#cl-retention-data}
**Type**: TABLE  
**Rows**: 6,941  
**Size**: 541,350 bytes  
**Created**: 2025-11-24T09:16:45.644000+00:00  
**Modified**: 2025-11-24T09:16:45.645000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Plan_Start_Month` | DATE | NULLABLE |  |
| `billing_cycle` | INTEGER | NULLABLE |  |
| `order_id_count` | INTEGER | NULLABLE |  |
| `Plan_Concat` | STRING | NULLABLE |  |
| `Cohort_Concat` | STRING | NULLABLE |  |
| `Cohort` | STRING | NULLABLE |  |
| `Start_Month_Copy` | DATE | NULLABLE |  |
| `Current_Month` | DATE | NULLABLE |  |

---

## Table Name: CL_spend_data {#cl-spend-data}
**Type**: TABLE  
**Rows**: 176  
**Size**: 3,696 bytes  
**Created**: 2025-11-24T09:16:48.335000+00:00  
**Modified**: 2025-11-24T09:16:48.336000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `AdNetworkCode` | STRING | NULLABLE |  |
| `Spent_Amount` | FLOAT | NULLABLE |  |

---

## Table Name: CN_refund_data {#cn-refund-data}
**Type**: TABLE  
**Rows**: 1,990  
**Size**: 130,060 bytes  
**Created**: 2025-11-24T09:17:24.396000+00:00  
**Modified**: 2025-11-24T09:17:24.397000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Plan_Start_Month` | DATE | NULLABLE |  |
| `billing_cycle` | INTEGER | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Plan_Concat` | STRING | NULLABLE |  |
| `Cohort_Concat` | STRING | NULLABLE |  |
| `Cohort` | STRING | NULLABLE |  |
| `Current_Month` | DATE | NULLABLE |  |

---

## Table Name: CN_retention_data {#cn-retention-data}
**Type**: TABLE  
**Rows**: 2,112  
**Size**: 164,736 bytes  
**Created**: 2025-11-24T09:17:28.679000+00:00  
**Modified**: 2025-11-24T09:17:28.680000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Plan_Start_Month` | DATE | NULLABLE |  |
| `billing_cycle` | INTEGER | NULLABLE |  |
| `order_id_count` | INTEGER | NULLABLE |  |
| `Plan_Concat` | STRING | NULLABLE |  |
| `Cohort_Concat` | STRING | NULLABLE |  |
| `Cohort` | STRING | NULLABLE |  |
| `Start_Month_Copy` | DATE | NULLABLE |  |
| `Current_Month` | DATE | NULLABLE |  |

---

## Table Name: CN_spend_data {#cn-spend-data}
**Type**: TABLE  
**Rows**: 37  
**Size**: 764 bytes  
**Created**: 2025-11-24T09:17:32.817000+00:00  
**Modified**: 2025-11-24T09:17:32.818000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `AdNetworkCode` | STRING | NULLABLE |  |
| `Spent_Amount` | FLOAT | NULLABLE |  |

---

## Table Name: CT_refund_data {#ct-refund-data}
**Type**: TABLE  
**Rows**: 25,644  
**Size**: 1,703,349 bytes  
**Created**: 2025-11-24T09:15:30.381000+00:00  
**Modified**: 2025-11-24T09:15:30.382000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Plan_Start_Month` | DATE | NULLABLE |  |
| `billing_cycle` | INTEGER | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Plan_Concat` | STRING | NULLABLE |  |
| `Cohort_Concat` | STRING | NULLABLE |  |
| `Cohort` | STRING | NULLABLE |  |
| `Current_Month` | DATE | NULLABLE |  |

---

## Table Name: CT_retention_data {#ct-retention-data}
**Type**: TABLE  
**Rows**: 22,656  
**Size**: 1,767,165 bytes  
**Created**: 2025-11-24T09:15:32.238000+00:00  
**Modified**: 2025-11-24T09:15:32.239000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Plan_Start_Month` | DATE | NULLABLE |  |
| `billing_cycle` | INTEGER | NULLABLE |  |
| `order_id_count` | INTEGER | NULLABLE |  |
| `Plan_Concat` | STRING | NULLABLE |  |
| `Cohort_Concat` | STRING | NULLABLE |  |
| `Cohort` | STRING | NULLABLE |  |
| `Start_Month_Copy` | DATE | NULLABLE |  |
| `Current_Month` | DATE | NULLABLE |  |

---

## Table Name: CT_spend_data {#ct-spend-data}
**Type**: TABLE  
**Rows**: 272  
**Size**: 7,480 bytes  
**Created**: 2025-11-24T09:15:36.191000+00:00  
**Modified**: 2025-11-24T09:15:36.192000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `AdNetworkCode` | STRING | NULLABLE |  |
| `Spent_Amount` | FLOAT | NULLABLE |  |

---

## Table Name: CV_refund_data {#cv-refund-data}
**Type**: TABLE  
**Rows**: 914  
**Size**: 59,028 bytes  
**Created**: 2025-11-24T09:17:14.148000+00:00  
**Modified**: 2025-11-24T09:17:14.149000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Plan_Start_Month` | DATE | NULLABLE |  |
| `billing_cycle` | INTEGER | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Plan_Concat` | STRING | NULLABLE |  |
| `Cohort_Concat` | STRING | NULLABLE |  |
| `Cohort` | STRING | NULLABLE |  |
| `Current_Month` | DATE | NULLABLE |  |

---

## Table Name: CV_retention_data {#cv-retention-data}
**Type**: TABLE  
**Rows**: 884  
**Size**: 68,952 bytes  
**Created**: 2025-11-24T09:17:09.894000+00:00  
**Modified**: 2025-11-24T09:17:09.895000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Plan_Start_Month` | DATE | NULLABLE |  |
| `billing_cycle` | INTEGER | NULLABLE |  |
| `order_id_count` | INTEGER | NULLABLE |  |
| `Plan_Concat` | STRING | NULLABLE |  |
| `Cohort_Concat` | STRING | NULLABLE |  |
| `Cohort` | STRING | NULLABLE |  |
| `Start_Month_Copy` | DATE | NULLABLE |  |
| `Current_Month` | DATE | NULLABLE |  |

---

## Table Name: CV_spend_data {#cv-spend-data}
**Type**: TABLE  
**Rows**: 27  
**Size**: 567 bytes  
**Created**: 2025-11-24T09:17:18.261000+00:00  
**Modified**: 2025-11-24T09:17:18.262000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `AdNetworkCode` | STRING | NULLABLE |  |
| `Spent_Amount` | FLOAT | NULLABLE |  |

---

## Table Name: CV_trial {#cv-trial}
**Type**: TABLE  
**Rows**: 1,966  
**Size**: 110,096 bytes  
**Created**: 2025-11-23T12:00:04.185000+00:00  
**Modified**: 2025-11-23T12:00:04.186000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Plan_Start_Month` | DATE | NULLABLE |  |
| `Date_of_Sale` | DATE | NULLABLE |  |
| `billing_cycle` | INTEGER | NULLABLE |  |
| `order_id_count` | INTEGER | NULLABLE |  |
| `Plan_Concat` | STRING | NULLABLE |  |
| `Cohort_Concat` | STRING | NULLABLE |  |

---

## Table Name: EN_refund_data {#en-refund-data}
**Type**: TABLE  
**Rows**: 3,538  
**Size**: 169,824 bytes  
**Created**: 2025-11-23T12:00:07.850000+00:00  
**Modified**: 2025-11-23T12:00:07.851000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Plan_Start_Month` | DATE | NULLABLE |  |
| `billing_cycle` | INTEGER | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Plan_Concat` | STRING | NULLABLE |  |
| `Cohort_Concat` | STRING | NULLABLE |  |

---

## Table Name: EN_retention_data {#en-retention-data}
**Type**: TABLE  
**Rows**: 3,538  
**Size**: 169,824 bytes  
**Created**: 2025-11-23T12:00:05.536000+00:00  
**Modified**: 2025-11-23T12:00:05.537000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Plan_Start_Month` | DATE | NULLABLE |  |
| `billing_cycle` | INTEGER | NULLABLE |  |
| `order_id_count` | INTEGER | NULLABLE |  |
| `Plan_Concat` | STRING | NULLABLE |  |
| `Cohort_Concat` | STRING | NULLABLE |  |

---

## Table Name: EN_spend_data {#en-spend-data}
**Type**: TABLE  
**Rows**: 207  
**Size**: 4,334 bytes  
**Created**: 2025-11-23T12:00:07.272000+00:00  
**Modified**: 2025-11-23T12:00:07.273000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `AdNetworkCode` | STRING | NULLABLE |  |
| `Spent_Amount` | FLOAT | NULLABLE |  |

---

## Table Name: FS_refund_data {#fs-refund-data}
**Type**: TABLE  
**Rows**: 10,448  
**Size**: 677,664 bytes  
**Created**: 2025-11-24T09:15:45.138000+00:00  
**Modified**: 2025-11-24T09:15:45.139000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Plan_Start_Month` | DATE | NULLABLE |  |
| `billing_cycle` | INTEGER | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Plan_Concat` | STRING | NULLABLE |  |
| `Cohort_Concat` | STRING | NULLABLE |  |
| `Cohort` | STRING | NULLABLE |  |
| `Current_Month` | DATE | NULLABLE |  |

---

## Table Name: FS_retention_data {#fs-retention-data}
**Type**: TABLE  
**Rows**: 13,970  
**Size**: 1,089,660 bytes  
**Created**: 2025-11-24T09:15:49.284000+00:00  
**Modified**: 2025-11-24T09:15:49.285000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Plan_Start_Month` | DATE | NULLABLE |  |
| `billing_cycle` | INTEGER | NULLABLE |  |
| `order_id_count` | INTEGER | NULLABLE |  |
| `Plan_Concat` | STRING | NULLABLE |  |
| `Cohort_Concat` | STRING | NULLABLE |  |
| `Cohort` | STRING | NULLABLE |  |
| `Start_Month_Copy` | DATE | NULLABLE |  |
| `Current_Month` | DATE | NULLABLE |  |

---

## Table Name: FS_spend_data {#fs-spend-data}
**Type**: TABLE  
**Rows**: 111  
**Size**: 2,331 bytes  
**Created**: 2025-11-24T09:15:53.132000+00:00  
**Modified**: 2025-11-24T09:15:53.133000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `AdNetworkCode` | STRING | NULLABLE |  |
| `Spent_Amount` | FLOAT | NULLABLE |  |

---

## Table Name: IQ_refund_data {#iq-refund-data}
**Type**: TABLE  
**Rows**: 1,301  
**Size**: 62,448 bytes  
**Created**: 2025-11-23T12:00:07.410000+00:00  
**Modified**: 2025-11-23T12:00:07.411000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Plan_Start_Month` | DATE | NULLABLE |  |
| `billing_cycle` | INTEGER | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Plan_Concat` | STRING | NULLABLE |  |
| `Cohort_Concat` | STRING | NULLABLE |  |

---

## Table Name: IQ_retention_data {#iq-retention-data}
**Type**: TABLE  
**Rows**: 1,301  
**Size**: 62,448 bytes  
**Created**: 2025-11-23T12:00:08.275000+00:00  
**Modified**: 2025-11-23T12:00:08.276000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Plan_Start_Month` | DATE | NULLABLE |  |
| `billing_cycle` | INTEGER | NULLABLE |  |
| `order_id_count` | INTEGER | NULLABLE |  |
| `Plan_Concat` | STRING | NULLABLE |  |
| `Cohort_Concat` | STRING | NULLABLE |  |

---

## Table Name: IQ_spend_data {#iq-spend-data}
**Type**: TABLE  
**Rows**: 116  
**Size**: 2,436 bytes  
**Created**: 2025-11-23T12:00:07.872000+00:00  
**Modified**: 2025-11-23T12:00:07.873000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `AdNetworkCode` | STRING | NULLABLE |  |
| `Spent_Amount` | FLOAT | NULLABLE |  |

---

## Table Name: JF_refund_data {#jf-refund-data}
**Type**: TABLE  
**Rows**: 23,447  
**Size**: 1,537,551 bytes  
**Created**: 2025-11-24T09:16:13.660000+00:00  
**Modified**: 2025-11-24T09:16:13.661000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Plan_Start_Month` | DATE | NULLABLE |  |
| `billing_cycle` | INTEGER | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Plan_Concat` | STRING | NULLABLE |  |
| `Cohort_Concat` | STRING | NULLABLE |  |
| `Cohort` | STRING | NULLABLE |  |
| `Current_Month` | DATE | NULLABLE |  |

---

## Table Name: JF_retention_data {#jf-retention-data}
**Type**: TABLE  
**Rows**: 22,684  
**Size**: 1,768,836 bytes  
**Created**: 2025-11-24T09:16:18.002000+00:00  
**Modified**: 2025-11-24T09:16:18.003000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Plan_Start_Month` | DATE | NULLABLE |  |
| `billing_cycle` | INTEGER | NULLABLE |  |
| `order_id_count` | INTEGER | NULLABLE |  |
| `Plan_Concat` | STRING | NULLABLE |  |
| `Cohort_Concat` | STRING | NULLABLE |  |
| `Cohort` | STRING | NULLABLE |  |
| `Start_Month_Copy` | DATE | NULLABLE |  |
| `Current_Month` | DATE | NULLABLE |  |

---

## Table Name: JF_spend_data {#jf-spend-data}
**Type**: TABLE  
**Rows**: 498  
**Size**: 10,458 bytes  
**Created**: 2025-11-24T09:16:22.320000+00:00  
**Modified**: 2025-11-24T09:16:22.321000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `AdNetworkCode` | STRING | NULLABLE |  |
| `Spent_Amount` | FLOAT | NULLABLE |  |

---

## Table Name: PD_refund_data {#pd-refund-data}
**Type**: TABLE  
**Rows**: 5,010  
**Size**: 327,012 bytes  
**Created**: 2025-11-24T09:18:01.074000+00:00  
**Modified**: 2025-11-24T09:18:01.075000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Plan_Start_Month` | DATE | NULLABLE |  |
| `billing_cycle` | INTEGER | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Plan_Concat` | STRING | NULLABLE |  |
| `Cohort_Concat` | STRING | NULLABLE |  |
| `Cohort` | STRING | NULLABLE |  |
| `Current_Month` | DATE | NULLABLE |  |

---

## Table Name: PD_retention_data {#pd-retention-data}
**Type**: TABLE  
**Rows**: 4,361  
**Size**: 340,158 bytes  
**Created**: 2025-11-24T09:17:56.259000+00:00  
**Modified**: 2025-11-24T09:17:56.260000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Plan_Start_Month` | DATE | NULLABLE |  |
| `billing_cycle` | INTEGER | NULLABLE |  |
| `order_id_count` | INTEGER | NULLABLE |  |
| `Plan_Concat` | STRING | NULLABLE |  |
| `Cohort_Concat` | STRING | NULLABLE |  |
| `Cohort` | STRING | NULLABLE |  |
| `Start_Month_Copy` | DATE | NULLABLE |  |
| `Current_Month` | DATE | NULLABLE |  |

---

## Table Name: PD_spend_data {#pd-spend-data}
**Type**: TABLE  
**Rows**: 125  
**Size**: 2,625 bytes  
**Created**: 2025-11-24T09:18:04.390000+00:00  
**Modified**: 2025-11-24T09:18:04.391000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `AdNetworkCode` | STRING | NULLABLE |  |
| `Spent_Amount` | FLOAT | NULLABLE |  |

---

## Table Name: RL_refund_data {#rl-refund-data}
**Type**: TABLE  
**Rows**: 70  
**Size**: 3,360 bytes  
**Created**: 2025-11-23T12:00:06.390000+00:00  
**Modified**: 2025-11-23T12:00:06.391000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Plan_Start_Month` | DATE | NULLABLE |  |
| `billing_cycle` | INTEGER | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Plan_Concat` | STRING | NULLABLE |  |
| `Cohort_Concat` | STRING | NULLABLE |  |

---

## Table Name: RL_retention_data {#rl-retention-data}
**Type**: TABLE  
**Rows**: 116  
**Size**: 9,048 bytes  
**Created**: 2025-11-24T17:45:29.181000+00:00  
**Modified**: 2025-11-24T17:45:29.182000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Plan_Start_Month` | DATE | NULLABLE |  |
| `billing_cycle` | INTEGER | NULLABLE |  |
| `order_id_count` | INTEGER | NULLABLE |  |
| `Plan_Concat` | STRING | NULLABLE |  |
| `Cohort_Concat` | STRING | NULLABLE |  |
| `Cohort` | STRING | NULLABLE |  |
| `Start_Month_Copy` | DATE | NULLABLE |  |
| `Current_Month` | DATE | NULLABLE |  |

---

## Table Name: RL_spend_data {#rl-spend-data}
**Type**: TABLE  
**Rows**: 8  
**Size**: 168 bytes  
**Created**: 2025-11-23T12:00:04.868000+00:00  
**Modified**: 2025-11-23T12:00:04.869000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `AdNetworkCode` | STRING | NULLABLE |  |
| `Spent_Amount` | FLOAT | NULLABLE |  |

---

## Table Name: RT_refund_data {#rt-refund-data}
**Type**: TABLE  
**Rows**: 488  
**Size**: 23,422 bytes  
**Created**: 2025-11-23T12:00:07.763000+00:00  
**Modified**: 2025-11-23T12:00:07.764000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Plan_Start_Month` | DATE | NULLABLE |  |
| `billing_cycle` | INTEGER | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Plan_Concat` | STRING | NULLABLE |  |
| `Cohort_Concat` | STRING | NULLABLE |  |

---

## Table Name: RT_retention_data {#rt-retention-data}
**Type**: TABLE  
**Rows**: 488  
**Size**: 23,422 bytes  
**Created**: 2025-11-23T12:00:07.887000+00:00  
**Modified**: 2025-11-23T12:00:07.888000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Plan_Start_Month` | DATE | NULLABLE |  |
| `billing_cycle` | INTEGER | NULLABLE |  |
| `order_id_count` | INTEGER | NULLABLE |  |
| `Plan_Concat` | STRING | NULLABLE |  |
| `Cohort_Concat` | STRING | NULLABLE |  |

---

## Table Name: RT_spend_data {#rt-spend-data}
**Type**: TABLE  
**Rows**: 41  
**Size**: 861 bytes  
**Created**: 2025-11-23T12:00:07.104000+00:00  
**Modified**: 2025-11-23T12:00:07.105000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `AdNetworkCode` | STRING | NULLABLE |  |
| `Spent_Amount` | FLOAT | NULLABLE |  |

---

