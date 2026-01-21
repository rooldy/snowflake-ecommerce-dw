# 📊 Streamlit Analytics Dashboard

Dashboard interactif multi-pages pour analytics e-commerce.

## Pages

1. **Overview** - KPIs principaux
2. **FinOps** - Monitoring coûts
3. **Products** - Analyse produits
4. **Customers** - Analyse clients
5. **AI Insights** - Insights IA

## Installation

```bash
pip install -r requirements.txt
```

## Configuration

Créer `.streamlit/secrets.toml`:

```toml
[snowflake]
account = "your_account"
user = "your_username"
password = "your_password"
warehouse = "ANALYTICS_WH"
database = "ECOMMERCE_DW"
schema = "ANALYTICS"
```

## Launch

```bash
streamlit run app.py
```

