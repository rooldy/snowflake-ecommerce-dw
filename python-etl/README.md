# 🐍 Python ETL Framework

Framework ETL production-ready pour Snowflake.

## Structure

```
python-etl/
├── config/         # Configuration et credentials
├── etl/            # Extract, Transform, Load
├── udfs/           # User Defined Functions
├── snowpark_jobs/  # Snowpark transformations
├── utils/          # Utilitaires (logging, errors)
├── tests/          # Tests unitaires
└── main.py         # Point d'entrée
```

## Installation

```bash
pip install -r requirements.txt
cp .env.example .env  # Configurer vos credentials
```

## Usage

```bash
# ETL complet
python main.py

# Avec logging détaillé
LOG_LEVEL=DEBUG python main.py
```

## Tests

```bash
pytest tests/ -v --cov=etl
```

