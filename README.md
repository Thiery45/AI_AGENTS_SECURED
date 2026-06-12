# Sécurisation d'un Agent IA Financier

## Description
Ce projet présente la sécurisation d'un agent IA financier développé en Python. L'agent utilise Gradio pour l'interface utilisateur, récupère des données financières via Yahoo Finance, et analyse ces données avec le modèle Mistral AI.

Le projet met l'accent sur la cybersécurité et la protection des utilisateurs, en intégrant :

- Authentification
- Validation stricte des entrées utilisateur (tickers)
- Protection contre les Prompt Injections
- Journalisation des événements de sécurité
- Limitation du nombre de requêtes (Rate Limiting)

## Installation
pip install -r requirements.txt -t lib/

### 1. Créer un environnement virtuel
```bash
python -m venv env
source env/bin/activate   # Linux / Mac
env\Scripts\activate      # Windows