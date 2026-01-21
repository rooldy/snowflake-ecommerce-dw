# 📦 dbt E-commerce Analytics

Transformations dbt pour le data warehouse e-commerce.

## Structure

```
models/
├── staging/       # Sources (1:1 avec tables staging)
├── intermediate/  # Transformations intermédiaires
└── marts/         # Tables finales (facts, dims, aggs)
```

## Installation

```bash
pip install dbt-snowflake
dbt deps
```

## Configuration

Créer `profiles.yml`:

```yaml
ecommerce_dw:
  target: dev
  outputs:
    dev:
      type: snowflake
      account: your_account
      user: your_username
      password: your_password
      role: DATA_ENGINEER
      warehouse: ETL_WH
      database: ECOMMERCE_DW
      schema: ANALYTICS
```

## Usage

```bash
# Run all models
dbt run

# Run specific models
dbt run --select marts.fct_sales

# Test data quality
dbt test

# Generate documentation
dbt docs generate
dbt docs serve
```

