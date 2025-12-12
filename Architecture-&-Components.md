# 2. Architecture & Components

## 2.1 Overview: DLT Protocol

The SITF-HCL is a highly efficient, permissioned Distributed Ledger Technology (DLT) protocol. It is **not** a public cryptocurrency blockchain. It acts as an immutable, shared database for cryptographic proof.

### The DLT Principle: Fingerprinting, Not Storage

* **What we store:** Only the mathematically unique fingerprint (cryptographic hash) of the achievement.
* **What we DO NOT store:** Any sensitive private data (names, salary, location).

## 2.2 Core Component: Commitment-Proof Voucher (CPV)

A CPV is the technical proof of an achievement.

| Element | Description | Format |
| :--- | :--- | :--- |
| **Data Payload** | A JSON object containing standardized, verified facts (e.g., job start date, job end date, skill code). | Defined by the **[3. Standardization & Schemas]** page. |
| **Cryptographic Hash** | The unique, irreversible SHA-256 fingerprint of the Data Payload. | 64-character hexadecimal string. |
| **CPV (Voucher)** | The Hash and the Metadata (issuer ID, timestamp) recorded permanently on the DLT. | Immutable Record. |

## 2.3 Core Mechanism: Micro-Audit Protocol (MAP)

The MAP is the core verification function exposed via the API. It uses a lightweight consensus mechanism to instantly confirm the integrity of a CPV.

* **Purpose:** To guarantee that the worker's achievement data has not been tampered with since the CPV was issued.
* **Verification:** A successful MAP check confirms that the hash presented by the worker matches the hash permanently recorded by the trusted network.
---