[[_TOC_]]

# 1. Who

- _Author:_ [Tigran Vardanyan](mailto:tigran.vardanyan@emerson.com)
- _Squad:_ PA Solutions Engineering
- _Engineering Manager:_ [Mark Campbell](mailto:mark.campbell@emerson.com)
- _Technical Lead / Architect:_ [Glen Vandenboom](mailto:glen.vandenboom@emerson.com)

# 2. Feature work item

Epic: #2866190

This HLD covers the following features:

- #3861268

- #3821517

# 3. Links to reference material

N/A

# 4. Implementation and design

## Problem statement

When a system/asset is moved from one workspace to another, the tags associated with that system/asset are not
transferred to the new workspace. As a result, the system resides in the correct workspace, but its tags (and their
historical values) remain in the original workspace, causing data inconsistency, incomplete tagging, and potential
reporting issues.

The platform currently does not provide an automated or transactional mechanism to reconcile tag workspace ownership
after a system/asset move.

## Implementation

This feature requires development of a Jupyter notebook for a scheduled routine.

## High-Level Flow

### 1. Query all systems 
Retrieve all systems/assets and their assigned workspaces.

### 2. Query tags associated

#### 2.1 with each system

Query all tags across workspaces using:

Endpoint: `nitag/v2/query-tags-with-values`

Filter:
 ```
{
    "filter": "(path = \"{system.id}.*\")"
}
```
#### 2.2 with each asset

Query all tags across workspaces using:

Endpoint: `nitag/v2/query-tags-with-values`

Filter:
 ```
{
    "filter": "(path = \"{asset.vendor}.{asset.model_name}.{asset.serial_number}*\")"
}
```

### 3. Detect workspace inconsistency

Compare the workspace of each tag with the workspace of its regarding system.
If the tag workspace differs from the system workspace, mark the tag for migration.

### 4. Retrieve historical tag values

For inconsistent tags, query historical values using:

Endpoint: `nitaghistorian/v2/tags/query-history`

Use continuation tokens to ensure all historical data is retrieved.

### 5. Recreate tag in the target workspace

Using the tag metadata, recreate the tag in the system’s current workspace:

Endpoint: `nitag/v2/update-tags`

### 6. Migrate historical values

Transfer historical values from the old workspace to the new workspace:
Batch size: 1000 values
Delay: 1 second between batches (to avoid throttling)

### 7. Validation

Perform a shallow validation to ensure the migration was successful:
Compare the count of historical values in the old and new workspaces.
Counts must match before proceeding.

### 8. Cleanup

After successful validation:
Delete the original tag and its historical values from the old workspace.

# 5. Open issues

## Data Privacy & Access Control

A user may have access to the new workspace but not the original workspace.
