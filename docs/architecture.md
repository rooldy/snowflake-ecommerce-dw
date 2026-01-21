# 🏗️ Architecture Data Warehouse

## Vue d'ensemble

Architecture en couches (Medallion):
- **Bronze** (Staging): Données brutes
- **Silver** (Dimensions): Données nettoyées et enrichies
- **Gold** (Fact/Analytics): Données agrégées et business

## Schémas Snowflake

### STAGING
Tables sources avec données brutes
- STG_CUSTOMERS
- STG_PRODUCTS
- STG_SUPPLIERS
- STG_SALES
- STG_CUSTOMER_FEEDBACK

### DIM (Dimensions)
Tables de référence avec SCD Type 2
- DIM_CUSTOMER (SCD Type 2)
- DIM_PRODUCT
- DIM_SUPPLIER
- DIM_DATE

### FACT (Faits)
Tables transactionnelles
- FACT_SALES (clustered par date_key, customer_key)

### ANALYTICS
Vues et agrégations
- VW_SALES_COMPLETE
- VW_DASHBOARD_KPI
- AGG_MONTHLY_SALES
- AGG_DAILY_KPI

### FINOPS
Monitoring et optimisation coûts
- VW_CREDIT_USAGE
- VW_EXPENSIVE_QUERIES
- VW_STORAGE_COSTS
- VW_WAREHOUSE_SIZING

### ML
Machine Learning et IA
- VW_FEEDBACK_SENTIMENT
- Tables features ML

### QUALITY
Data Quality
- VW_DATA_QUALITY_METRICS

## Star Schema

```
        DIM_DATE
            |
            |
    DIM_CUSTOMER --- FACT_SALES --- DIM_PRODUCT
            |                            |
            |                            |
        (time)                    DIM_SUPPLIER
```

## Warehouses

| Warehouse | Size | Usage | Auto-Suspend |
|-----------|------|-------|--------------|
| DEV_WH | XSMALL | Development | 60s |
| ETL_WH | SMALL | Data loading | 120s |
| ANALYTICS_WH | MEDIUM | Analytics | 300s |
| PROD_WH | MEDIUM | Production | 180s |

## Data Flow

1. **Ingestion**: CSV/JSON → Stages → STG_*
2. **Transformation**: STG_* → DIM_*, FACT_*
3. **Analytics**: FACT_* + DIM_* → Views
4. **Consumption**: Views → Streamlit/BI Tools

