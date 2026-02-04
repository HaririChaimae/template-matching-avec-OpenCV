# 🃏 Détection de cartes à jouer par Template Matching

[![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-5C3EE8?logo=opencv)](https://opencv.org/)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)

> **Détectez automatiquement les symboles et les figures sur des cartes à jouer** grâce à la reconnaissance par template avec OpenCV — de l’introduction au matching jusqu’à la détection des quatre familles (Cœur ♥, Pique ♠, Carreau ♦, Trèfle ♣).

---

## 📖 Description

Ce projet illustre pas à pas la **mise en correspondance par template (Template Matching)** en vision par ordinateur. Il commence par un exemple classique (recherche d’un logo sur une image), puis l’applique à la **détection des symboles sur des cartes à jouer** : d’abord les cœurs rouges et noirs, puis l’ensemble des enseignes et des figures (Valet, Dame, Roi).

Idéal pour apprendre OpenCV, la détection d’objets par template et la préparation à des applications (comptage de cartes, jeux, tri automatique).

---

## ✨ Fonctionnalités

- **Comparaison de plusieurs méthodes** de template matching (CCOEFF, CCORR, SQDIFF, etc.)
- **Détection des cœurs** (rouge et noir) sur des images de cartes
- **Détection multi-enseignes** : Cœur, Pique, Carreau, Trèfle
- **Gestion des figures** : Valet (J), Dame (Q), Roi (K) pour chaque famille
- **Suppression des chevauchements** (NMS) pour des encadrements propres
- **Templates retournés** (rotation 180°) pour gérer les cartes à l’envers

---

## 🖼️ Étapes du projet

### Étape 1 — Introduction au Template Matching (exemple Coca-Cola)

On cherche un **logo cible** dans une image plus grande. L’image de la bouteille sert de scène, le logo de modèle. Le notebook compare plusieurs méthodes OpenCV pour trouver la meilleure correspondance.

| Image scène (bouteille) | Template (logo) |
|-------------------------|-----------------|
| ![Image bouteille](template_matching_coke_bottle.png) | ![Logo](template_matching_coke_logo.png) |

**Méthodes testées :** `TM_CCOEFF`, `TM_CCOEFF_NORMED`, `TM_CCORR`, `TM_CCORR_NORMED`, `TM_SQDIFF`, `TM_SQDIFF_NORMED`.

---

### Étape 2 — Détection des cœurs rouges ♥

On applique le template matching sur une **carte tirée aléatoirement** du jeu. Le template est le symbole **cœur rouge**. Les cartes pouvant être orientées dans les deux sens, on utilise aussi le template retourné à 180°.

![Template Cœur rouge](red_heart.jpg)  
*Template utilisé : symbole cœur rouge.*

---

### Étape 3 — Détection des cœurs noirs (Piques) ♠

Même principe avec le symbole **cœur noir (pique)**. On affiche la carte aléatoire, la carte de corrélation (heatmap) et les zones détectées entourées.

![Template Cœur noir (Pique)](black_heart.jpg)  
*Template utilisé : symbole pique.*

---

### Étape 4 — Détection de toutes les enseignes et figures

Détection **complète** des quatre familles et de leurs figures :

| Enseigne | Template (symbole) | Figures (J, Q, K) |
|----------|--------------------|-------------------|
| ♥ Cœur   | `red_heart.jpg`    | J_red_heart, Q_red_heart, K_red_heart |
| ♠ Pique  | `black_heart.jpg`  | J_black_heart, Q_black_heart, K_black_heart |
| ♦ Carreau| `losange.jpg`      | J_losange, Q_losange, K_losange |
| ♣ Trèfle | `flower.jpg`       | J_flower, Q_flower, K_flower |

- **NMS (Non-Maximum Suppression)** pour limiter les encadrements qui se chevauchent.
- **Seuil de similarité** réglable (ex. 0.94).
- Résultat : image avec rectangles colorés + affichage du type de cartes détectées.

![Exemple de sortie détection](output.png)  
*Exemple de sortie : détection des symboles sur une carte.*

---

## 📁 Structure du projet

```
TemplateData/
├── README.md
├── tp.ipynb                    # Notebook principal (toutes les étapes)
├── template_matching_coke_bottle.png   # Scène Étape 1
├── template_matching_coke_logo.png     # Template Étape 1
├── output.png                  # Exemple de résultat (détection cartes)
├── red_heart.jpg               # Template ♥
├── black_heart.jpg             # Template ♠
├── losange.jpg                 # Template ♦
├── flower.jpg                  # Template ♣
├── J_red_heart.jpg, Q_red_heart.jpg, K_red_heart.jpg
├── J_black_heart.jpg, Q_black_heart.jpg, K_black_heart.jpg
├── J_losange.jpg, Q_losange.jpg, K_losange.jpg
├── J_flower.jpg, Q_flower.jpg, K_flower.jpg
└── cartes/                     # Images de cartes (c1–c20, ca*, cc*, figures)
    ├── c1.png ... c20.jpg
    ├── ca1.jpg ... ca10.jpg
    ├── cc1.jpg ... cc10.jpg
    └── J_*.jpg, Q_*.jpg, K_*.jpg
```

---

## 🛠️ Prérequis et installation

- **Python 3.x**
- **OpenCV** (`opencv-python`)
- **NumPy**
- **Matplotlib**
- **Jupyter** (pour exécuter le notebook)

```bash
pip install opencv-python numpy matplotlib jupyter
```

Cloner ou télécharger le dépôt, puis lancer Jupyter dans le dossier du projet :

```bash
cd TemplateData
jupyter notebook tp.ipynb
```

---

## 🚀 Utilisation

1. Ouvrir **`tp.ipynb`** dans Jupyter.
2. Exécuter les cellules **dans l’ordre** :
   - **Étape 1** : Template matching sur l’exemple bouteille / logo.
   - **Étape 2** : Détection des cœurs rouges sur une carte aléatoire.
   - **Étape 3** : Détection des piques (cœurs noirs).
   - **Étape 4** : Détection de toutes les enseignes et figures avec NMS.
3. Pour l’étape 4, une carte est tirée aléatoirement dans `cartes/` ; relancer la cellule pour tester d’autres cartes.

---

## 📜 Licence

Ce projet est fourni à des fins pédagogiques. Libre d’utilisation et de modification.

---

## 🤝 Contribution

Les suggestions et les pull requests sont les bienvenues. Ouvrez une issue pour toute idée d’amélioration.

---

**⭐ Si ce projet vous a été utile, n’hésitez pas à lui donner une étoile sur GitHub.**
