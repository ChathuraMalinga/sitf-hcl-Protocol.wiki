# 3. Standardization & Schemas

## 3.1 The Importance of Schema

The success of SITF-HCL relies entirely on the universal adoption of its data structure. If every employer and NGO uses the same "language" to describe a job, our verification becomes instantly comparable and scalable.

## 3.2 Commitment-Proof Voucher (CPV) Data Schema

The CPV payload is a JSON object. All contributions must adhere to the current schema definition.

**File:** `voucher_schema.json`

| Field | Type | Description |
| :--- | :--- | :--- |
| `voucher_id` | String | Unique UUID for the voucher record. |
| `issuer_id` | String | ID of the trusted institution (employer, NGO) issuing the CPV. |
| `worker_public_id` | String | Non-reversible hash/ID tied to the worker (never PII). |
| `milestone_type` | Enum | E.g., `12M_RETENTION`, `SKILL_CERTIFICATION`. |
| `milestone_date` | Date/Timestamp | The date the achievement was successfully completed. |
| `sdg_target_code` | String | The relevant UN SDG sub-target (e.g., `8.6` for youth employment). |

## 3.3 SDG Mapping Taxonomy

We maintain a specific taxonomy for linking job roles and skills to UN SDG targets. Contributions are needed here!

* **Goal:** Expand the official list of `milestone_type` and `sdg_target_code` mappings for various industries and regions.
* **Contribution:** This is a non-code contribution welcomed via the **[5. Contributing Guide]**.
---