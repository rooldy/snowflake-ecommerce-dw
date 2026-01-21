# 🚀 Guide de Setup Complet

## Prérequis

- Compte Snowflake (trial 30 jours gratuit)
- Python 3.8+
- Git
- (Optionnel) AWS Account pour S3

## Étape 1: Setup Snowflake

### 1.1 Créer un compte
1. Aller sur https://signup.snowflake.com
2. Choisir région (Europe recommandé)
3. Noter votre **account identifier**

### 1.2 Exécuter les scripts SQL

Dans Snowflake Web UI (worksheets):

```bash
# Dans l'ordre :
1. sql/00_setup/init_database.sql
2. sql/01_architecture/*.sql
3. sql/02_tables/*.sql
4. sql/03_data/*.sql
5. sql/04_analytics/*.sql
6. sql/05_finops/*.sql
7. sql/06_governance/*.sql
```

## Étape 2: Setup Python ETL

```bash
cd python-etl
pip install -r requirements.txt
cp .env.example .env

# Éditer .env avec vos credentials
nano .env

# Tester la connexion
python -c "from config.snowflake_config import test_connection; test_connection()"

# Lancer ETL
python main.py
```

## Étape 3: Setup dbt

```bash
cd dbt-project

# Installer dbt
pip install dbt-snowflake

# Configurer profiles.yml
nano ~/.dbt/profiles.yml

# Tester connexion
dbt debug

# Run models
dbt run
dbt test
```

## Étape 4: Setup Streamlit

```bash
cd streamlit-app
pip install -r requirements.txt

# Créer secrets
mkdir .streamlit
nano .streamlit/secrets.toml

# Launch
streamlit run app.py
```

## Étape 5: (Optionnel) Setup AWS + Terraform

```bash
cd terraform/aws

# Initialiser Terraform
terraform init

# Planifier
terraform plan

# Appliquer
terraform apply
```

## Troubleshooting

### Erreur connexion Snowflake
- Vérifier account identifier
- Vérifier username/password
- Vérifier que le warehouse est démarré

### Erreur dbt
- Vérifier profiles.yml
- `dbt debug` pour diagnostiquer

### Erreur Streamlit
- Vérifier secrets.toml
- Tester connexion Snowflake séparément

