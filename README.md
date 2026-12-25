# 📈 Optimisation de portefeuille moyenne-variance (Markowitz) — Bourse de Casablanca

Implémentation **propre, testée et documentée** du modèle de Markowitz sur 20 actions de la Bourse de Casablanca
(deux ans de cours quotidiens), avec un **dashboard Streamlit** interactif au style « salle de marchés », pensé pour
être compris par des non-spécialistes.

> Projet réalisé dans le cadre d'un Master en Finance quantitative (PFE).
> **Outil pédagogique et d'analyse — pas un conseil en investissement.**

![Frontière efficiente](docs/images/frontiere_efficiente.png)

<sub>Figures générées sur <b>données simulées</b> (démo). Relancez `python scripts/make_figures.py` après avoir collecté vos cours réels.</sub>

---

## ✨ Ce que fait le projet

| Domaine | Contenu |
|---|---|
| **Méthode de Markowitz** | rendements simples → rendements moyens → matrice Σ → Σ⁻¹ → constantes **A, B, C, D** → poids optimaux → frontière efficiente |
| **Portefeuilles remarquables** | variance minimale (GMV), rendement visé, volatilité visée, **Sharpe maximal** (tangent), équipondéré 1/N |
| **Ventes à découvert** | formules fermées (shorts libres) **ou** solveur numérique avec bornes : long-only, plafond par titre, short limité |
| **Statistiques préalables** | statistiques descriptives, skewness/kurtosis, test de Jarque-Bera, **heatmap de corrélation** (regroupée par classification hiérarchique), distribution des rendements, volatilité glissante |
| **Risque** | VaR / CVaR historiques, drawdown, contributions au risque, ratio de diversification, nombre effectif de positions |
| **Robustesse** | rétrécissement de **Ledoit-Wolf**, conditionnement de Σ, **backtest hors échantillon** vs 1/N |
| **Dashboard** | thème noir « terminal financier », bandeau de cotations, 8 onglets, profils *Prudent / Modéré / Dynamique*, alerte **20 actifs max**, export Excel |

## 🧮 Les formules

Avec Σ la matrice de variance-covariance, μ les rendements moyens et **1** le vecteur de uns :

```
A = 1ᵀ Σ⁻¹ μ      B = μᵀ Σ⁻¹ μ      C = 1ᵀ Σ⁻¹ 1      D = B·C − A²
```

| Résultat | Formule |
|---|---|
| Poids pour un rendement cible *m* | `w*(m) = [(B − A·m) Σ⁻¹1 + (C·m − A) Σ⁻¹μ] / D` |
| Variance sur la frontière | `σ²(m) = (C·m² − 2A·m + B) / D` |
| Variance minimale globale | `w_GMV = Σ⁻¹1 / C` ; rendement `A/C` ; variance `1/C` |
| Portefeuille tangent | `w_T = Σ⁻¹(μ − r_f·1) / (A − r_f·C)` |

Ces formules valent **sans contrainte** (ventes à découvert libres). Dès qu'on ajoute des bornes de poids, il n'existe plus de
solution fermée : le programme quadratique est résolu par SLSQP (`scipy`) et les formules servent de référence — les tests
vérifient que les deux approches **coïncident** quand les bornes sont lâches.

## 🚀 Démarrage rapide

```bash
git clone https://github.com/<stanislashounkanrin2021-eng>/markowitz-bvc.git
cd markowitz-bvc
python -m venv .venv && source .venv/bin/activate      # Windows : .venv\Scripts\activate
pip install -r requirements.txt

streamlit run app/streamlit_app.py
```

Sans données, le dashboard démarre en **mode démo** (cours simulés, bannière d'avertissement affichée).

### Utiliser les cours réels (2 ans, depuis casablanca-bourse.com)

```bash
pip install -r requirements-collect.txt

python scripts/collect_data.py                               # toutes les actions → data/prices.xlsx
python scripts/collect_data.py --symbols IAM ATW BCP CIH     # ou seulement certains codes boursiers
```

Le fichier `data/prices.xlsx` est détecté automatiquement par le dashboard (vous pouvez aussi l'importer depuis la
barre latérale).

**Comment ça marche.** Le collecteur interroge le service JSON utilisé par la page « Cours » du site
(`/api/boursenova/stock-historical`), par fenêtres d'au plus un an et page par page. Le serveur n'envoyant pas son
certificat TLS intermédiaire, celui-ci est fourni dans `markowitz/certs/` : la vérification TLS reste active.
Requêtes séquentielles et espacées ; respectez les conditions d'utilisation du site.

> **Dépannage**
> * Ce service n'est pas une API publique documentée et peut changer : `python scripts/collect_data.py --diagnose IAM`
>   affiche la requête envoyée et la réponse brute.
> * `Certificat TLS refusé` → l'autorité de certification du site a changé, ou un proxy/antivirus intercepte la
>   connexion ; fournissez le certificat manquant avec `--ca-bundle fichier.pem`.
> * La collecte s'arrête après 3 échecs sans aucun succès.

**Voie de secours sans scraping.** Si la collecte automatique est indisponible, exportez un historique par titre
(`IAM.csv`, `ATW.xlsx`…) puis `python scripts/merge_price_files.py <dossier>`. Formats français acceptés (dates
`19/12/2025`, nombres `1 234,56`, séparateur `;`, colonnes `Séance`/`Clôture`/`Dernier cours`).

**Opérations sur titre.** Les cours collectés ne sont pas ajustés : une division du nominal (split) crée un faux
« krach » de −90 %. Le nettoyage écarte automatiquement tout titre dont le cours bouge de plus de 30 % en une séance
(motif affiché ; seuil réglable dans le dashboard).

### Autres commandes

```bash
pytest                                  # tests unitaires et de collecte (hors ligne)
python scripts/make_figures.py          # régénère les images du README
```

## 🗂️ Structure

```
markowitz-bvc/
├── markowitz/            # moteur de calcul (sans dépendance UI)
│   ├── data.py           #   chargement, nettoyage, données simulées
│   ├── scraper.py        #   collecteur casablanca-bourse.com (HTTP)
│   ├── returns.py        #   rendements simples, moyens, matrice Σ (+ Ledoit-Wolf)
│   ├── optimizer.py      #   A,B,C,D · poids · frontière · contraintes
│   ├── stats.py          #   statistiques descriptives, corrélations
│   ├── risk.py           #   VaR, CVaR, drawdown, contributions au risque
│   └── backtest.py       #   test hors échantillon
├── app/                  # dashboard Streamlit
│   ├── streamlit_app.py  #   interface (8 onglets)
│   ├── charts.py         #   graphiques Plotly
│   ├── theme.py          #   CSS « terminal financier »
│   └── logic.py          #   logique de l'interface, testable
├── scripts/              # collect_data.py · merge_price_files.py · make_figures.py
├── notebooks/            # 01 Markowitz pas à pas
├── tests/                # pytest
└── docs/images/
```

## 🖥️ Le dashboard

| Onglet | À quoi il sert |
|---|---|
| 🏠 Synthèse | rendement, volatilité, Sharpe, VaR, composition, **résumé en langage courant** |
| 📊 Données & statistiques | cours en base 100, tableau de stats, distribution, volatilité glissante |
| 🔗 Corrélations | heatmap regroupée, paires les plus / moins corrélées |
| 🧮 Méthode pas à pas | les 7 étapes avec les formules et **vos valeurs réelles** (vérifications numériques incluses) |
| 📈 Frontière efficiente | frontière, nuage aléatoire, actifs, GMV, tangent, droite du taux sans risque, composition le long de la frontière |
| ⚖️ Portefeuille | poids, contributions au risque, export Excel / CSV |
| 🛡️ Risque & backtest | VaR/CVaR, drawdown, test hors échantillon vs 1/N |
| ℹ️ Méthode & limites | hypothèses et limites du modèle |

**Règle des 20 actifs.** Estimer Σ demande N(N+1)/2 paramètres (210 pour 20 actifs, 820 pour 40) ; avec ≈ 500 séances,
au-delà de 20 titres la matrice devient instable. Le dashboard affiche un compteur `n / 20`, une explication (bouton
« ⚠️ Règle des 20 actifs ») et **bloque le calcul** au-delà de 20.

![Dashboard](docs/images/dashboard.png)



## 🔍 Choix de modélisation et points d'attention

* **Rendements simples** (et non logarithmiques) : ils s'agrègent correctement *entre actifs* dans un portefeuille.
* **Annualisation** : μ × 252 et Σ × 252.
* **Nettoyage** : les titres illiquides de la cote (plus de 50 % de séances sans variation) et les titres trop lacunaires sont
  écartés avant l'optimisation ; ils rendraient Σ quasi singulière. Le motif de chaque exclusion est affiché.
* **Sélection des 20 titres** : les 20 plus liquides par défaut, modifiable.
* **Erreur d'estimation** : sans contrainte, l'optimiseur amplifie les erreurs sur μ (portefeuilles à fort levier). C'est
  visible dans le dashboard (*exposition brute*) et illustré dans le notebook.
* **Taux sans risque** : paramètre libre (2,5 % par défaut) ; si `r_f ≥ A/C`, le portefeuille tangent n'existe pas et l'outil
  le signale au lieu de retourner un résultat absurde.

## ⚠️ Limites

Rendements non normaux (queues épaisses), paramètres μ et Σ supposés stables, liquidité limitée de la cote, ventes à
découvert souvent peu praticables en pratique, frais de transaction et fiscalité ignorés, historique de deux ans seulement.

## 🛣️ Pistes d'amélioration

Black-Litterman · contraintes sectorielles · coûts de transaction · rééquilibrage dynamique (fenêtre glissante) ·
Risk Parity / CVaR-optimisation · estimation robuste de μ.

## 📚 Références

Markowitz, H. (1952), *Portfolio Selection*, Journal of Finance · Merton, R. (1972), *An Analytic Derivation of the Efficient
Portfolio Frontier* · Ledoit, O. & Wolf, M. (2004), *A well-conditioned estimator for large-dimensional covariance matrices* ·
Données : [Bourse de Casablanca](https://www.casablanca-bourse.com/).



MIT — voir [LICENSE](LICENSE).
