# TP2 – Analyse de données et apprentissage (ACSIncome)

Binôme : Othmane FATH et Abdelkarim AMEUR  
INSA Toulouse – 5SDBD 2026-2027

## Contenu

- `tp2_apprentissage_supervise_simplifie.ipynb` : notebook du TP
- `fig_tp2/` : figures générées par le notebook
- `requirements.txt` : dépendances Python

## Données

Placer le dossier `Dataset/` du TP1 à côté du notebook (ou un lien symbolique) :

```text
Dataset/Data/California/
Dataset/Data/Colorado/
Dataset/Data/Nebraska/
```

## Installation / exécution

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook tp2_apprentissage_supervise_simplifie.ipynb
```

Graine fixe : `SEED = 42`.
