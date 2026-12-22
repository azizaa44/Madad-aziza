# Madad | Capstone Project

**Prepared by:** Azizah Almutairi

## Project Overview

This project was developed as part of the Modern Data 
Engineering Workshop. It implements a Mini-Lakehouse 
using PySpark and Delta Lake based on the ELT approach.

## Business Problem

The order fulfilment team needs reliable and accurate 
data to monitor shipment status, manage duplicate events, 
and handle invalid and late-arriving records.

## Project Architecture

JSONL Files → Bronze → Silver → Gold

- Bronze: Preserves raw data and source information.
- Silver: Validates data and removes event duplication.
- Gold: Provides reliable point-in-time order snapshots.
- Quarantine: Stores rejected records and rejection reasons.
- Replay Audit: Tracks duplicate event arrivals.
```mermaid
flowchart LR
    A["Raw JSONL Files"] --> B["Bronze"]
    B --> C["Silver"]
    C --> D["Gold"]

    style B fill:#E8C39E,stroke:#A66B32,color:#000
    style C fill:#E2E8EB,stroke:#64748B,color:#000
    style D fill:#FCE49A,stroke:#CA8A04,color:#000
```
## Technologies

- Google Colab
- Python
- PySpark
- Delta Lake
- Spark Structured Streaming
- GitHub
## Key Features

- Medallion Architecture
- Data Quality Validation
- Event Deduplication
- Late-Arriving Data Handling
- Batch and Stream Processing
- Point-in-Time Snapshots
- Data Reconciliation
- Data Recovery and Auditing
## Project Phases

### Day 1: Data Ingestion
Load raw data into Bronze and compare ETL and ELT results.

### Day 2: Data Quality and Transformation
Apply data quality rules, validate events, manage duplicates,
and generate Gold snapshots with a strict 09:00 UTC cutoff
for both event time and arrival time.

### Day 3: Streaming and Reconciliation
Process new arrivals using Structured Streaming and compare
batch and streaming results.

## Final Results

| Metric | Result |
|---|---:|
| Bronze arrivals | 17 |
| Silver unique events | 12 |
| Quarantined records | 3 |
| Replay records | 2 |
| Gold snapshots | 5 |
| Batch and streaming match | Pass |
| Bulk and single extraction match | Pass |

## How to Run
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/azizaa44/Madad-aziza/blob/main/notebooks/aziza_Madad.ipynb)
1. Open notebooks/aziza_Madad.ipynb in Google Colab.
2. Select a CPU runtime.
3. Run the Setup section.
4. Run Day 1, Day 2, and Day 3 in order.
5. Run the Technical Self-Check.
6. Review the generated quality report and test results.

## Project Notebook and Evidence

[Madad Notebook](notebooks/aziza_Madad.ipynb)

The notebook includes implementation code, validation
results, the Gold recovery test, and reconciliation results.

## Limitations

The project uses synthetic data in a local Google Colab
environment. It does not evaluate production scalability,
real-time performance, or operational costs.

## Reference

[Madad Workshop – Modern Data Engineering](https://github.com/almiyead-rgb/madad-ae306-data-engineering-labs)
## Training Program

This project was completed as part of the Modern Data
Engineering Workshop at SDAIA Academy.

[SDAIA Academy GitHub](https://github.com/SDAIAAcademy)
