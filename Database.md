# Description

WIP

# Data model

For readability purpose, only the columns that define the entities can be found below in the model.

<br>
<img width="918" height="673" alt="rescue_db_entity_relationships_diagram" src="https://github.com/user-attachments/assets/315de40d-b04d-479b-9dff-5cc4f31dde4a" />


# Tables

## `asset_kinds`

**Description**

An asset kind is the extension of the file (aka. asset) that contains the data we want to rescue. For example, it can be either `txt` or `csv`.

**Columns**

| Name | Description | PK | Nullable |
| ---- | ----------- | -- | -------- |
| id | Auto-incremented identifier of the asset kind. | ✅ | |
| name | Name of the file (aka. asset) extension like `pdf` or `doc`. | | |
| created_at | Date and time when the asset kind was created in the table. | | |
| updated_at | Date and time when the asset kind was updated for the last time in the table. | | |

## `asset_resource`

**Description**

This is an intermediary table that represents the many-to-many relationship between `assets` and `resources`. Use this table to join them.

**Columns**

| Name | Description | PK | Nullable |
| ---- | ----------- | -- | -------- |
| id | Auto-incremented identifier asset-resource relationship. | ✅ | |
| asset_id | Identifier of the asset in the relationship. Use this column to join with the `assets` on `assets.id`. | | |
| resource_id | Identifier of the resource in the relationship. Use this column to join with the `resources` on `resources.id`. | | |
| created_at | Date and time when the asset-resource relationship was created in the table. | | |
| updated_at | Date and time when the asset-resource relationship was updated for the last time in the table. | | |

## `assets`

**Description**

**Columns**

## `dataset_rankings`

**Description**

**Columns**

## `dataset_ranks`

**Description**

**Columns**

## `datasets`

**Description**

**Columns**

## `datasets_json`

**Description**

**Columns**

## `organizations`

**Description**

**Columns**

## `resources`

**Description**

**Columns**