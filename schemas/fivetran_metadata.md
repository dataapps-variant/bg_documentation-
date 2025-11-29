# Dataset: fivetran_metadata
*Generated: 2025-11-29 13:28:36*
---
## Summary
- **Total Tables**: 27
- **Total Views**: 0
- **Total Rows**: 20,498
- **Total Size**: 2,814,817 bytes (0.00 GB)

---

# Tables & Views

- [Table: account](#account)
- [Table: column_lineage](#column-lineage)
- [Table: connection](#connection)
- [Table: connector_type](#connector-type)
- [Table: destination](#destination)
- [Table: destination_column](#destination-column)
- [Table: destination_column_change_event](#destination-column-change-event)
- [Table: destination_schema](#destination-schema)
- [Table: destination_schema_change_event](#destination-schema-change-event)
- [Table: destination_table](#destination-table)
- [Table: destination_table_change_event](#destination-table-change-event)
- [Table: incremental_mar](#incremental-mar)
- [Table: log](#log)
- [Table: resource_membership](#resource-membership)
- [Table: role](#role)
- [Table: role_permission](#role-permission)
- [Table: schema_lineage](#schema-lineage)
- [Table: source_column](#source-column)
- [Table: source_column_change_event](#source-column-change-event)
- [Table: source_foreign_key](#source-foreign-key)
- [Table: source_schema](#source-schema)
- [Table: source_schema_change_event](#source-schema-change-event)
- [Table: source_table](#source-table)
- [Table: source_table_change_event](#source-table-change-event)
- [Table: table_lineage](#table-lineage)
- [Table: transformation_runs](#transformation-runs)
- [Table: user](#user)

## Table Name: account {#account}
**Type**: TABLE  
**Rows**: 1  
**Size**: 68 bytes  
**Created**: 2025-09-14T08:02:54.255000+00:00  
**Modified**: 2025-10-01T08:02:56.579000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `id` | STRING | NULLABLE |  |
| `name` | STRING | NULLABLE |  |
| `created_at` | TIMESTAMP | NULLABLE |  |
| `status` | STRING | NULLABLE |  |
| `country` | STRING | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: column_lineage {#column-lineage}
**Type**: TABLE  
**Rows**: 1,539  
**Size**: 49,248 bytes  
**Created**: 2025-09-14T08:02:45.588000+00:00  
**Modified**: 2025-09-20T08:03:03.485000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `destination_column_id` | INTEGER | NULLABLE |  |
| `source_column_id` | INTEGER | NULLABLE |  |
| `created_at` | TIMESTAMP | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: connection {#connection}
**Type**: TABLE  
**Rows**: 9  
**Size**: 1,087 bytes  
**Created**: 2025-09-14T08:02:46.894000+00:00  
**Modified**: 2025-10-01T08:02:55.048000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `connection_id` | STRING | NULLABLE |  |
| `connecting_user_id` | STRING | NULLABLE |  |
| `connector_type_id` | STRING | NULLABLE |  |
| `connection_name` | STRING | NULLABLE |  |
| `signed_up` | TIMESTAMP | NULLABLE |  |
| `paused` | BOOLEAN | NULLABLE |  |
| `sync_frequency` | INTEGER | NULLABLE |  |
| `deployment_type` | STRING | NULLABLE |  |
| `_fivetran_deleted` | BOOLEAN | NULLABLE |  |
| `destination_id` | STRING | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: connector_type {#connector-type}
**Type**: TABLE  
**Rows**: 4  
**Size**: 364 bytes  
**Created**: 2025-09-14T08:02:48.533000+00:00  
**Modified**: 2025-10-01T08:02:53.084000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `id` | STRING | NULLABLE |  |
| `official_connector_name` | STRING | NULLABLE |  |
| `type` | STRING | NULLABLE |  |
| `availability` | STRING | NULLABLE |  |
| `created_at` | TIMESTAMP | NULLABLE |  |
| `public_beta_at` | TIMESTAMP | NULLABLE |  |
| `release_at` | TIMESTAMP | NULLABLE |  |
| `deleted` | BOOLEAN | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: destination {#destination}
**Type**: TABLE  
**Rows**: 1  
**Size**: 94 bytes  
**Created**: 2025-09-14T08:02:56.042000+00:00  
**Modified**: 2025-10-01T08:02:54.915000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `id` | STRING | NULLABLE |  |
| `name` | STRING | NULLABLE |  |
| `account_id` | STRING | NULLABLE |  |
| `created_at` | TIMESTAMP | NULLABLE |  |
| `region` | STRING | NULLABLE |  |
| `is_active` | BOOLEAN | NULLABLE |  |
| `deployment_type` | STRING | NULLABLE |  |
| `destination_type` | STRING | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: destination_column {#destination-column}
**Type**: TABLE  
**Rows**: 2,124  
**Size**: 212,077 bytes  
**Created**: 2025-09-14T08:02:45.546000+00:00  
**Modified**: 2025-10-01T08:02:53.711000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `id` | INTEGER | NULLABLE |  |
| `destination_id` | STRING | NULLABLE |  |
| `table_id` | INTEGER | NULLABLE |  |
| `connection_id` | STRING | NULLABLE |  |
| `name` | STRING | NULLABLE |  |
| `type` | STRING | NULLABLE |  |
| `created_at` | TIMESTAMP | NULLABLE |  |
| `updated_at` | TIMESTAMP | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: destination_column_change_event {#destination-column-change-event}
**Type**: TABLE  
**Rows**: 2,135  
**Size**: 145,293 bytes  
**Created**: 2025-09-14T08:02:45.553000+00:00  
**Modified**: 2025-10-01T08:02:56.326000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `attribute_name` | STRING | NULLABLE |  |
| `column_id` | INTEGER | NULLABLE |  |
| `detected_at` | TIMESTAMP | NULLABLE |  |
| `destination_id` | STRING | NULLABLE |  |
| `connection_id` | STRING | NULLABLE |  |
| `change_type` | STRING | NULLABLE |  |
| `new_value` | STRING | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: destination_schema {#destination-schema}
**Type**: TABLE  
**Rows**: 8  
**Size**: 618 bytes  
**Created**: 2025-09-14T08:02:53.134000+00:00  
**Modified**: 2025-10-01T08:02:58.796000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `id` | INTEGER | NULLABLE |  |
| `destination_id` | STRING | NULLABLE |  |
| `connection_id` | STRING | NULLABLE |  |
| `name` | STRING | NULLABLE |  |
| `created_at` | TIMESTAMP | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: destination_schema_change_event {#destination-schema-change-event}
**Type**: TABLE  
**Rows**: 8  
**Size**: 518 bytes  
**Created**: 2025-09-14T08:02:55.183000+00:00  
**Modified**: 2025-10-01T08:03:00.871000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `detected_at` | TIMESTAMP | NULLABLE |  |
| `schema_id` | INTEGER | NULLABLE |  |
| `destination_id` | STRING | NULLABLE |  |
| `connection_id` | STRING | NULLABLE |  |
| `change_type` | STRING | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: destination_table {#destination-table}
**Type**: TABLE  
**Rows**: 92  
**Size**: 7,996 bytes  
**Created**: 2025-09-14T08:02:47.076000+00:00  
**Modified**: 2025-10-01T08:02:58.782000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `id` | INTEGER | NULLABLE |  |
| `destination_id` | STRING | NULLABLE |  |
| `schema_id` | INTEGER | NULLABLE |  |
| `connection_id` | STRING | NULLABLE |  |
| `name` | STRING | NULLABLE |  |
| `created_at` | TIMESTAMP | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: destination_table_change_event {#destination-table-change-event}
**Type**: TABLE  
**Rows**: 92  
**Size**: 6,126 bytes  
**Created**: 2025-09-14T08:02:48.348000+00:00  
**Modified**: 2025-10-01T08:03:00.597000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `detected_at` | TIMESTAMP | NULLABLE |  |
| `table_id` | INTEGER | NULLABLE |  |
| `destination_id` | STRING | NULLABLE |  |
| `connection_id` | STRING | NULLABLE |  |
| `change_type` | STRING | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: incremental_mar {#incremental-mar}
**Type**: TABLE  
**Rows**: 1,322  
**Size**: 171,179 bytes  
**Created**: 2025-09-14T08:02:46.804000+00:00  
**Modified**: 2025-10-01T08:02:51.150000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `connection_name` | STRING | NULLABLE |  |
| `destination_id` | STRING | NULLABLE |  |
| `measured_date` | DATE | NULLABLE |  |
| `schema_name` | STRING | NULLABLE |  |
| `sync_type` | STRING | NULLABLE |  |
| `table_name` | STRING | NULLABLE |  |
| `free_type` | STRING | NULLABLE |  |
| `updated_at` | TIMESTAMP | NULLABLE |  |
| `incremental_rows` | INTEGER | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: log {#log}
**Type**: TABLE  
**Rows**: 8,618  
**Size**: 1,900,038 bytes  
**Created**: 2025-09-14T08:02:45.278000+00:00  
**Modified**: 2025-10-01T08:02:51.037000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `id` | STRING | NULLABLE |  |
| `time_stamp` | TIMESTAMP | NULLABLE |  |
| `connection_id` | STRING | NULLABLE |  |
| `event` | STRING | NULLABLE |  |
| `message_event` | STRING | NULLABLE |  |
| `message_data` | STRING | NULLABLE |  |
| `sync_id` | STRING | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: resource_membership {#resource-membership}
**Type**: TABLE  
**Rows**: 2  
**Size**: 166 bytes  
**Created**: 2025-09-14T08:02:52.852000+00:00  
**Modified**: 2025-10-01T08:03:00.408000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `id` | INTEGER | NULLABLE |  |
| `role_id` | STRING | NULLABLE |  |
| `team_id` | STRING | NULLABLE |  |
| `user_id` | STRING | NULLABLE |  |
| `account_id` | STRING | NULLABLE |  |
| `destination_id` | STRING | NULLABLE |  |
| `connection_id` | STRING | NULLABLE |  |
| `organization_id` | STRING | NULLABLE |  |
| `created_at` | TIMESTAMP | NULLABLE |  |
| `_fivetran_deleted` | BOOLEAN | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: role {#role}
**Type**: TABLE  
**Rows**: 14  
**Size**: 2,727 bytes  
**Created**: 2025-09-14T08:02:45.831000+00:00  
**Modified**: 2025-10-01T08:02:55.139000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `id` | STRING | NULLABLE |  |
| `name` | STRING | NULLABLE |  |
| `description` | STRING | NULLABLE |  |
| `account_id` | STRING | NULLABLE |  |
| `connector_types` | JSON | NULLABLE |  |
| `_fivetran_deleted` | BOOLEAN | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: role_permission {#role-permission}
**Type**: TABLE  
**Rows**: 82  
**Size**: 4,232 bytes  
**Created**: 2025-09-14T08:02:45.539000+00:00  
**Modified**: 2025-10-01T08:03:00.502000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `role_id` | STRING | NULLABLE |  |
| `permission` | STRING | NULLABLE |  |
| `_fivetran_deleted` | BOOLEAN | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: schema_lineage {#schema-lineage}
**Type**: TABLE  
**Rows**: 8  
**Size**: 256 bytes  
**Created**: 2025-09-14T08:02:57.211000+00:00  
**Modified**: 2025-10-01T08:03:02.215000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `destination_schema_id` | INTEGER | NULLABLE |  |
| `source_schema_id` | INTEGER | NULLABLE |  |
| `created_at` | TIMESTAMP | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: source_column {#source-column}
**Type**: TABLE  
**Rows**: 2,025  
**Size**: 170,297 bytes  
**Created**: 2025-09-14T08:02:45.279000+00:00  
**Modified**: 2025-10-01T08:02:56.847000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `id` | INTEGER | NULLABLE |  |
| `connection_id` | STRING | NULLABLE |  |
| `table_id` | INTEGER | NULLABLE |  |
| `name` | STRING | NULLABLE |  |
| `type` | STRING | NULLABLE |  |
| `is_primary_key` | BOOLEAN | NULLABLE |  |
| `created_at` | TIMESTAMP | NULLABLE |  |
| `updated_at` | TIMESTAMP | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: source_column_change_event {#source-column-change-event}
**Type**: TABLE  
**Rows**: 2,097  
**Size**: 124,760 bytes  
**Created**: 2025-09-14T08:02:45.407000+00:00  
**Modified**: 2025-10-01T08:02:53.452000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `attribute_name` | STRING | NULLABLE |  |
| `column_id` | INTEGER | NULLABLE |  |
| `detected_at` | TIMESTAMP | NULLABLE |  |
| `entity_type` | STRING | NULLABLE |  |
| `connection_id` | STRING | NULLABLE |  |
| `change_type` | STRING | NULLABLE |  |
| `new_value` | STRING | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: source_foreign_key {#source-foreign-key}
**Type**: TABLE  
**Rows**: 72  
**Size**: 4,700 bytes  
**Created**: 2025-09-14T08:02:47.184000+00:00  
**Modified**: 2025-10-01T08:02:57.123000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `column_id` | INTEGER | NULLABLE |  |
| `ordinal` | INTEGER | NULLABLE |  |
| `foreign_key_reference` | STRING | NULLABLE |  |
| `created_at` | TIMESTAMP | NULLABLE |  |
| `updated_at` | TIMESTAMP | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: source_schema {#source-schema}
**Type**: TABLE  
**Rows**: 7  
**Size**: 427 bytes  
**Created**: 2025-09-14T08:02:56.275000+00:00  
**Modified**: 2025-10-01T08:02:57.803000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `id` | INTEGER | NULLABLE |  |
| `connection_id` | STRING | NULLABLE |  |
| `name` | STRING | NULLABLE |  |
| `created_at` | TIMESTAMP | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: source_schema_change_event {#source-schema-change-event}
**Type**: TABLE  
**Rows**: 7  
**Size**: 338 bytes  
**Created**: 2025-09-14T08:02:56.809000+00:00  
**Modified**: 2025-10-01T08:03:16.233000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `detected_at` | TIMESTAMP | NULLABLE |  |
| `schema_id` | INTEGER | NULLABLE |  |
| `connection_id` | STRING | NULLABLE |  |
| `change_type` | STRING | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: source_table {#source-table}
**Type**: TABLE  
**Rows**: 63  
**Size**: 4,496 bytes  
**Created**: 2025-09-14T08:02:48.764000+00:00  
**Modified**: 2025-10-01T08:02:52.530000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `id` | INTEGER | NULLABLE |  |
| `connection_id` | STRING | NULLABLE |  |
| `schema_id` | INTEGER | NULLABLE |  |
| `name` | STRING | NULLABLE |  |
| `created_at` | TIMESTAMP | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: source_table_change_event {#source-table-change-event}
**Type**: TABLE  
**Rows**: 63  
**Size**: 3,146 bytes  
**Created**: 2025-09-14T08:02:48.359000+00:00  
**Modified**: 2025-10-01T08:02:55.972000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `detected_at` | TIMESTAMP | NULLABLE |  |
| `table_id` | INTEGER | NULLABLE |  |
| `connection_id` | STRING | NULLABLE |  |
| `change_type` | STRING | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: table_lineage {#table-lineage}
**Type**: TABLE  
**Rows**: 92  
**Size**: 2,944 bytes  
**Created**: 2025-09-14T08:02:50.773000+00:00  
**Modified**: 2025-10-01T08:03:08.893000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `destination_table_id` | INTEGER | NULLABLE |  |
| `source_table_id` | INTEGER | NULLABLE |  |
| `created_at` | TIMESTAMP | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: transformation_runs {#transformation-runs}
**Type**: TABLE  
**Rows**: 12  
**Size**: 1,548 bytes  
**Created**: 2025-09-19T08:02:56.569000+00:00  
**Modified**: 2025-10-01T08:02:57.228000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `destination_id` | STRING | NULLABLE |  |
| `job_id` | STRING | NULLABLE |  |
| `measured_date` | DATE | NULLABLE |  |
| `project_type` | STRING | NULLABLE |  |
| `free_type` | STRING | NULLABLE |  |
| `job_name` | STRING | NULLABLE |  |
| `updated_at` | TIMESTAMP | NULLABLE |  |
| `model_runs` | INTEGER | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

## Table Name: user {#user}
**Type**: TABLE  
**Rows**: 1  
**Size**: 74 bytes  
**Created**: 2025-09-14T08:03:01.315000+00:00  
**Modified**: 2025-10-01T08:02:58.045000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `id` | STRING | NULLABLE |  |
| `given_name` | STRING | NULLABLE |  |
| `family_name` | STRING | NULLABLE |  |
| `email` | STRING | NULLABLE |  |
| `email_disabled` | BOOLEAN | NULLABLE |  |
| `verified` | BOOLEAN | NULLABLE |  |
| `created_at` | TIMESTAMP | NULLABLE |  |
| `phone` | STRING | NULLABLE |  |
| `_fivetran_deleted` | BOOLEAN | NULLABLE |  |
| `_fivetran_synced` | TIMESTAMP | NULLABLE |  |

---

