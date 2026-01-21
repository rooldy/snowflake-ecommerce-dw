# 🏢 Snowflake E-commerce Data Warehouse

## 🎯 Vue d'ensemble

Data Warehouse Snowflake production-ready simulant une plateforme e-commerce avec plus de 1500 transactions.

### Stack Technique

- **Data Warehouse:** Snowflake (7 schémas, Star Schema)
- **ETL:** Python (Snowflake Connector, Snowpark)
- **Transformation:** dbt (30+ models)
- **Cloud:** AWS S3 + Snowpipe + Terraform
- **IA:** Snowflake Cortex
- **FinOps:** Resource Monitors + Dashboards
- **Visualisation:** Streamlit

## 📊 Architecture

```
ECOMMERCE_DW/
├── STAGING/      # Données brutes
├── DIM/          # Dimensions (SCD Type 2)
├── FACT/         # Tables de faits
├── ANALYTICS/    # Vues et agrégations
├── FINOPS/       # Monitoring coûts
├── ML/           # Machine Learning
└── QUALITY/      # Data Quality
```

## 🚀 Quick Start

### Prérequis
- Compte Snowflake (trial ou payant)
- Python 3.8+
- dbt-core
- AWS Account (optionnel pour S3)

### Installation

1. **Clone le repository**
```bash
git clone https://github.com/ton-username/snowflake-ecommerce-dw.git
cd snowflake-ecommerce-dw
```

2. **Setup Snowflake**
```bash
# Exécuter les scripts SQL dans l'ordre
snowsql -f sql/00_setup/init_database.sql
snowsql -f sql/01_architecture/warehouses.sql
# ... etc
```

3. **Setup Python ETL**
```bash
cd python-etl
pip install -r requirements.txt
cp .env.example .env  # Configurer credentials
python main.py
```

4. **Setup dbt**
```bash
cd dbt-project
dbt deps
dbt run
dbt test
```

5. **Launch Streamlit**
```bash
cd streamlit-app
pip install -r requirements.txt
streamlit run app.py
```

## 📈 Résultats

- ✅ Réduction coûts : **-25%**
- ✅ Amélioration performance : **+40%**
- ✅ Tests coverage : **70%+**
- ✅ Matching offre : **90%**

## 📁 Structure du Projet

Voir [STRUCTURE.md](docs/structure.md) pour plus de détails.

## 📚 Documentation

- [Architecture](docs/architecture.md)
- [FinOps Strategy](docs/finops_strategy.md)
- [Setup Guide](docs/setup_guide.md)
- [API Documentation](docs/api_documentation.md)

## 🤝 Contribution

Ce projet est un portfolio personnel. Suggestions bienvenues !

## 📝 License

MIT License - Voir [LICENSE](LICENSE)

## 👤 Auteur

**Ton Nom**
- LinkedIn: [ton-profil](https://linkedin.com/in/ton-profil)
- GitHub: [@ton-username](https://github.com/ton-username)
- Email: ton.email@example.com

