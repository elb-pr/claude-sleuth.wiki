# Corporate, Financial & Sanctions Intelligence Scripts

The following files were used as context for generating this wiki page:

- [skills/claude-sleuth/scripts/corporate_intel.py](skills/claude-sleuth/scripts/corporate_intel.py)
- [skills/claude-sleuth/scripts/financial_analysis.py](skills/claude-sleuth/scripts/financial_analysis.py)
- [skills/claude-sleuth/scripts/sanctions_screen.py](skills/claude-sleuth/scripts/sanctions_screen.py)





This section details the specialized Python scripts used for gathering and analyzing corporate structures, financial filings, and global sanctions lists. These tools are primarily utilized during **Phase 3 (Collation & Entity Resolution)** and **Phase 4 (Chronological & Relational Processing)** to verify identities and map financial networks.

## Corporate Intelligence Aggregator

The `corporate_intel.py` script provides a unified interface for cross-jurisdictional company research. It aggregates data from multiple international registries to build a comprehensive profile of legal entities.

### Data Source Implementation
The script implements specific wrapper classes for various global data providers:

| Provider | Class Name | Authentication | Data Scope |
| :--- | :--- | :--- | :--- |
| **UK Companies House** | `CompaniesHouse` | API Key (`CH_API_KEY`) | GB Registration, Officers, PSC |
| **US SEC EDGAR** | `SECEdgar` | User-Agent only | US Public Filings (10-K, etc.), CIK |
| **GLEIF** | `GLEIF` | None | Global LEI records, parent entities |
| **ICIJ** | `ICIJOffshoreLeaks` | None | Offshore Leaks reconciliation |

### Key Functions and Data Flow
The primary entry point is the `CorporateIntel` class, which orchestrates searches across all enabled providers [skills/claude-sleuth/scripts/corporate_intel.py:14-17]().

1.  **Entity Search**: `CorporateIntel.investigate(query)` triggers parallel searches.
2.  **Standardization**: Raw responses are mapped to a `CompanyRecord` dataclass [skills/claude-sleuth/scripts/corporate_intel.py:41-53]().
3.  **Deep Dive**: For UK entities, `get_officers` [skills/claude-sleuth/scripts/corporate_intel.py:84-97]() and `get_psc` (Persons with Significant Control) [skills/claude-sleuth/scripts/corporate_intel.py:99-104]() are called to resolve beneficial ownership.

### Corporate Intelligence Architecture
This diagram maps the logical data sources to their respective Python implementation classes.

Title: Corporate Intelligence Data Flow
```mermaid
graph TD
    subgraph "Natural_Language_Space"
        A["Company Name / Query"]
        B["Beneficial Ownership"]
        C["Global Identifier (LEI)"]
    end

    subgraph "Code_Entity_Space"
        D["CorporateIntel.investigate()"]
        E["CompaniesHouse.search()"]
        F["SECEdgar.search()"]
        G["GLEIF.search()"]
        H["CompanyRecord (Dataclass)"]
        I["CompaniesHouse.get_psc()"]
    end

    A --> D
    D --> E
    D --> F
    D --> G
    E --> H
    F --> H
    G --> H
    B --> I
    I --> H
```
Sources: [skills/claude-sleuth/scripts/corporate_intel.py:40-104](), [skills/claude-sleuth/scripts/corporate_intel.py:160-191]()

---

## Financial Analysis & Anomaly Detection

The `financial_analysis.py` script performs forensic accounting on US public company filings retrieved via the SEC EDGAR API. It focuses on identifying statistical anomalies and financial distress.

### Forensic Methods
The script implements three primary analytical frameworks:

*   **Benford's Law Test**: `benfords_law_test(values)` checks the distribution of the first digits in financial data. It calculates a chi-squared statistic to detect potential manual manipulation [skills/claude-sleuth/scripts/financial_analysis.py:33-69]().
*   **Altman Z-Score**: `altman_z_score(...)` predicts bankruptcy risk by weighing five financial ratios (Working Capital, Retained Earnings, EBIT, Market Cap, and Revenue) against Total Assets [skills/claude-sleuth/scripts/financial_analysis.py:90-132]().
*   **YoY Variance**: `yoy_variance(values, labels)` flags year-over-year changes exceeding a 20% threshold [skills/claude-sleuth/scripts/financial_analysis.py:72-87]().

### Data Extraction
The `FinancialAnalyser` class uses `get_company_facts(cik)` to fetch XBRL data directly from the SEC [skills/claude-sleuth/scripts/financial_analysis.py:144-152](). It then uses `extract_metric_series` to normalize disparate taxonomy tags (e.g., `us-gaap:Revenues`) into a time-series list for analysis [skills/claude-sleuth/scripts/financial_analysis.py:169-191]().

Sources: [skills/claude-sleuth/scripts/financial_analysis.py:33-132](), [skills/claude-sleuth/scripts/financial_analysis.py:144-191]()

---

## Sanctions & PEP Screening

The `sanctions_screen.py` script facilitates fuzzy matching of names against global sanctions lists, including OFAC (US) and HMT (UK).

### Matching Engine
The `SanctionsScreener` class employs a multi-tiered matching strategy to account for spelling variations and aliases [skills/claude-sleuth/scripts/sanctions_screen.py:172-210]():

1.  **Normalization**: The `normalise_name` function strips titles (MR, SIR, etc.) and punctuation, converting strings to uppercase [skills/claude-sleuth/scripts/sanctions_screen.py:147-157]().
2.  **Exact Match**: Direct comparison of normalized strings.
3.  **Fuzzy Match**: Uses Jaro-Winkler similarity (via the `jellyfish` library) to generate a score between 0.0 and 1.0 [skills/claude-sleuth/scripts/sanctions_screen.py:204-206]().
4.  **Phonetic Match**: Generates Soundex and Metaphone keys to identify names that sound similar but are spelled differently [skills/claude-sleuth/scripts/sanctions_screen.py:181-182]().

### List Management
The `SanctionsListManager` handles the lifecycle of the data:
*   **`download_lists()`**: Fetches CSV data from official government URLs [skills/claude-sleuth/scripts/sanctions_screen.py:79-97]().
*   **`load_all()`**: Parses OFAC SDN and UK HMT lists into memory-resident entries [skills/claude-sleuth/scripts/sanctions_screen.py:137-144]().

### Sanctions Screening Logic
This diagram bridges the requirement for "Fuzzy Matching" to the specific implementation logic in the script.

Title: Sanctions Matching Pipeline
```mermaid
graph LR
    subgraph "Natural_Language_Space"
        Name["Subject Name"]
        List["Sanctions List (CSV)"]
    end

    subgraph "Code_Entity_Space"
        S1["normalise_name()"]
        S2["SanctionsListManager.load_all()"]
        S3["SanctionsScreener.screen()"]
        S4["jellyfish.jaro_winkler_similarity()"]
        S5["SanctionsMatch (Dataclass)"]
    end

    Name --> S1
    List --> S2
    S1 --> S3
    S2 --> S3
    S3 --> S4
    S4 --> S5
```
Sources: [skills/claude-sleuth/scripts/sanctions_screen.py:44-59](), [skills/claude-sleuth/scripts/sanctions_screen.py:147-210]()

---
