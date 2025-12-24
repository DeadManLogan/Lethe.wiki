# Privacy Classification
In this page we document how data fields, handled by Lethe, are classified and which security transformations are applied.

The goal is to ensure that all data exposed in the safe layer are protected against re-identification while retaining analytical usefulness.

## Data Classification Levels
| Level | Category | Definition | Example Fields | Default Action |
| ----- | ----- | ----- | ----- | ----- |
| CRITICAL | Direct PII | Uniquely identifies individuals | Account IDs, IP addresses | Pseudonymize or Suppress |
| HIGH | Quasi-identifiers | Can identify individuals when combined | Location + Timestamp | Generalize |
| MEDIUM | Sensitive attributes | Reveal behavior but don't identify | Transaction amounts | Keep or Add Noise |
| LOW | Non-sensitive | Cannot identify or reveal sensitive info | Categories, types | Keep As-Is |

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

3. **Generalize**
    - **Purpose:** Reduce precision while preserving patterns
    - **Method:** Group into broader categories or ranges
    - **Key Property:** Maintains distributional characteristics
    - **Use Case:** Geographic locations, timestamps

4. **Keep As-Is**
    - **Purpose:** No transformation needed
    - **Method:** Pass through unchanged
    - **Key Property:** Maximum utility, minimal privacy risk
    - **Use Case:** Labels, categories, derived metrics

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

Device Hash (`device_hash`)
- **Risk:** Device fingerprinting can track individuals across transactions
- **Attack:** Cross-device tracking, browser fingerprinting correlation
- **Mitigation:** Pseudonymization maintains device reuse patterns without exposing real hashes
- **Trade-off:** Cannot identify actual device models/browsers

### Quasi-Identifiers
Location (`location`)
- **Risk:** City-level data + timestamp + amount = potential re-identification
- **Attack:** "Only 3 people in Tokyo spent $343.78 at 9:22am on Aug 22"
- **Mitigation:** Generalize to region (Tokyo → Asia-Pacific)
- **Trade-off:** Cannot analyze city-specific fraud hotspots, but regional patterns preserved

Timestamp (`timestamp`)
- **Risk:** Exact timing combined with location and amount increases re-identification risk
- **Attack:** Match to publicly known events, social media check-ins
- **Mitigation:** Truncate to day (removes hours/minutes/seconds)
- **Trade-off:** Cannot analyze sub-daily patterns

ℹ️ You can adapt the generalization detail based on your analytic scope and the size of your dataset.