# TomateScan : reconnaissance des maladies de la tomate

Application de Deep Learning qui reconnaît, à partir de la photo d'une feuille de tomate, neuf maladies ou ravageurs et la feuille saine. Elle affiche la classe prédite, le niveau de confiance, les zones importantes de l'image et des recommandations générales.

**Sujet choisi :** projet 6, reconnaissance de maladies végétales.
**Équipe :** Étudiant 1, Étudiant 2, Étudiant 3 (à compléter).

> Prototype pédagogique. Les prédictions sont produites par une intelligence artificielle et ne remplacent pas l'avis d'un technicien agricole.

## Fonctionnement

```
Utilisateur -> Interface Streamlit -> (HTTP + fichier) -> API FastAPI -> Prétraitement -> Modèle Keras
                      ^                                                                        |
                      +---------------------------- JSON (classe + confiance) <----------------+
```

## Installation

Il faut Python 3.11, 3.12 ou 3.13 (64 bits). À exécuter à la racine du projet.

Windows (PowerShell) :

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r backend/requirements.txt
```

Linux ou macOS (Apple Silicon) :

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements.txt
```

## Lancement

Ouvrir deux terminaux, avec l'environnement activé dans chacun.

Terminal 1, l'API :

```bash
cd backend
uvicorn app:app --port 8000
```

Attendre le message `Application startup complete`. La documentation est sur http://127.0.0.1:8000/docs.

Terminal 2, l'interface :

```bash
cd interface
streamlit run main.py
```

L'interface s'ouvre sur http://localhost:8501. Le dossier `samples` contient des photos d'essai, ainsi que `fichier_invalide.jpg` pour montrer la gestion des erreurs.

Si l'API utilise une autre adresse, l'indiquer dans la variable d'environnement `API_URL` avant de lancer l'interface.

## API

| Méthode | Adresse | Rôle |
|---|---|---|
| GET | `/health` | Vérifier que le serveur fonctionne et que le modèle est chargé |
| GET | `/model-info` | Framework, architecture, classes, entrée, normalisation, métriques, limites |
| POST | `/predict` | Recevoir une image (`file`) et renvoyer la prédiction ; `?gradcam=true` ajoute la carte Grad-CAM |
| GET | `/history` | Lire l'historique des prédictions |
| DELETE | `/history` | Effacer l'historique |

Exemple :

```bash
curl -F "file=@samples/exemple_1.jpg" http://127.0.0.1:8000/predict
```

Erreurs gérées : fichier vide, illisible, de mauvais format ou trop petit (400), plus de 10 Mo (413), fichier absent (422), modèle non chargé (503). L'interface affiche aussi un message clair quand l'API est arrêtée.

## Fonctions complémentaires

1. Visualisation Grad-CAM des zones importantes.
2. Historique des prédictions, enregistré dans une base de données SQLite.
3. Export du résultat en PDF et de l'historique en CSV.
4. Capture de la photo par la caméra.

## Modèle

| Modèle | Exactitude, laboratoire (2 761 images) | Exactitude, photos réelles (69 images) |
|---|---|---|
| CNN de référence | 94,6 % | 14,5 % |
| MobileNetV2, PlantVillage seul | 92,9 % | 34,8 % |
| **MobileNetV2 et photos réelles (modèle final)** | **94,6 %** | **52,2 %** |

Le modèle final n'est pas meilleur que la référence en laboratoire. Son intérêt est sa progression sur les photos réelles, où il se trompe encore presque une fois sur deux. Les métriques complètes sont dans `results/comparison.csv`.


- **Entrée** : image couleur redimensionnée à 160 × 160 pixels.
- **Normalisation** : `pixels / 127,5 - 1`, soit des valeurs entre -1 et 1.
- **Code partagé** : l'entraînement et l'API utilisent le même fichier `backend/preprocessing.py`.
- **Classes** : tache bactérienne, alternariose, mildiou, cladosporiose, septoriose, acariens, corynesporiose, virus de l'enroulement jaune, virus de la mosaïque, feuille saine.

## Tests

```bash
pytest tests -v
```

## Refaire l'entraînement

Télécharger les deux bases à côté du dossier du projet, puis exécuter `notebooks/entrainement_evaluation.ipynb` :

```bash
git clone --depth 1 https://github.com/spMohanty/PlantVillage-Dataset
git clone --depth 1 https://github.com/pratikkayal/PlantDoc-Dataset
```

L'entraînement complet a duré environ 46 minutes sur un ordinateur à 4 cœurs, sans carte graphique. Les résultats peuvent varier légèrement d'une machine à l'autre.

## Organisation

```
backend/      API, prétraitement et liste des dépendances
interface/    interface Streamlit
models/       best_model.keras et model_info.json (classes, entrée, métriques)
notebooks/    entraînement et évaluation, avec les sorties
tests/        tests de l'API
samples/      photos d'essai
rapport.pdf, rapport.docx, presentation.pptx, demo.mp4
results/      matrices de confusion, comparaison des modèles, courbes
```

## Données et licences

- PlantVillage, Hughes et Salathé, CC BY-SA 3.0 : https://github.com/spMohanty/PlantVillage-Dataset
- PlantDoc, Singh et al., 2020, CC BY 4.0 : https://github.com/pratikkayal/PlantDoc-Dataset
- MobileNetV2, Sandler et al., 2018, poids ImageNet fournis par Keras.

Photos d'essai, toutes issues des jeux de test :

| Fichier | Base | Classe réelle | Réponse du modèle |
|---|---|---|---|
| `exemple_1.jpg` | PlantVillage | Mildiou | Mildiou |
| `exemple_2.jpg` | PlantVillage | Feuille saine | Feuille saine |
| `exemple_3.jpg` | PlantDoc | Mildiou | Mildiou |
| `exemple_4.jpg` | PlantDoc | Tache bactérienne | Alternariose, confiance de 46 % : l'application avertit que le modèle hésite |

`interface/assets/illustration.jpg` est dérivée d'une photo de PlantVillage (CC BY-SA 3.0).
