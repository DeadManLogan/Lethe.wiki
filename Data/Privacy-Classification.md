# Privacy Classification
In this page we document how data fields, handled by Lethe, are classified and which security transformations are applied.

The goal is to ensure that all data exposed in the safe layer are protected against re-identification while retaining analytical usefulness.

## Data Classification Levels
| Level | Category | Definition | Example Fields | Default Action |
| ----- | ----- | ----- | ----- | ----- |
| CRITICAL | Direct PII | Uniquely identifies individuals | Account IDs, IP addresses | Pseudonymize or Suppress |
| HIGH | Quasi-identifiers |
| MEDIUM | Sensitive attributes | 
| LOW | Non-sensitive |

## Transformation Strategies
1. **Suppress**
    - **Purpose:** Remove column entirely
    - **Method:**: Drop from dataset
    - **Key Property:** Maximum privacy, zero analytical value
    - **Use Case:** Redundant PII (e.g. IP addresses)

2. **Pseudonymize (Hash)**
    - **Purpose:** Replace identifiers with consistent anonymous values
    - **Method:** HMAC-SHA256 with secret key
    - **Key Property:** Maintains referential integrity (same input → same output)
    - **Use Case:** Account IDs, device identifiers

## Mapping Field-Transformations
| Field | Sensitivity | Transform | Method | Rationale |
|-------|-------------|-----------|--------|-----------------------|
| `transaction_id` | CRITICAL | Pseudonymize | Hash | Transaction tracking without exposing real IDs |
| `timestamp` | HIGH | Generalize | Truncate to hour | Preserves temporal patterns, removes exact timing |
| `sender_account` | CRITICAL | Pseudonymize | Hash | Network analysis requires consistent account mapping |
| `receiver_account` | CRITICAL | Pseudonymize | Hash | Network analysis requires consistent account mapping |
| `amount` | MEDIUM | Keep As-Is | None | Essential for fraud detection, low re-identification risk after other transforms |
| `transaction_type` | PUBLIC | Keep As-Is | None | Categorical, non-identifying |
| `merchant_category` | PUBLIC | Keep As-Is | None | Categorical, non-identifying |
| `location` | HIGH | Generalize | City → Region | Preserves geographic fraud patterns without pinpointing exact city |
| `device_used` | PUBLIC | Keep As-Is | None | Generic category (mobile, ATM, etc.) |
| `is_fraud` | PUBLIC | Keep As-Is | None | Label - required for analytics |
| `fraud_type` | PUBLIC | Keep As-Is | None | Label - required for analytics |
| `time_since_last_transaction` | LOW | Keep As-Is | None | Derived metric, already anonymized |
| `spending_deviation_score` | LOW | Keep As-Is | None | Derived metric, already anonymized |
| `velocity_score` | LOW | Keep As-Is | None | Derived metric, already anonymized |
| `geo_anomaly_score` | LOW | Keep As-Is | None | Derived metric, already anonymized |
| `payment_channel` | PUBLIC | Keep As-Is | None | Categorical, non-identifying |
| `ip_address` | CRITICAL | Suppress | Drop column | Redundant (covered by location + geo_anomaly_score), high PII risk |
| `device_hash` | CRITICAL | Pseudonymize | Hash | Device tracking patterns require consistent hashing |

## Risk Reasoning
### Direct PII (Personal Identifiable Information)
IP Addresses (`ip_address`)
- **Risk:** Can identify household/individual, especially when combined with timestamp
- **Attack:** ISP records correlation, geolocation tracking
- **Mitigation:** Complete suppression (redundant with location and geo_anomaly_score)
- **Trade-off:** Cannot perform IP-specific network analysis (acceptable loss)

Accounts (`sender_account`, `receiver_account`)
- **Risk:** Direct identifiers linking to real individuals
- **Attack:** Cross-reference with leaked databases
- **Mitigation:** Consistent pseudonymization preserves transaction network analysis while preventing individual identification
- **Trade-off:** Cannot reverse-engineer real account numbers


# TODO

Contents:

- Field sensitivity levels

- Mapping to transformations

- Risk reasoning