# Mini Project 2: Machine Learning for Car Market Analysis

Dette repository indeholder løsningen til mini-projektet om bilmarkedsanalyse og -prædiktion, herunder data-rensning, regression, clustering, klassifikation og model-deployment.

## Opsætning

```bash
pip install -r requirements.txt
```

## Sådan køres projektet

Åbn `car_ml_project.ipynb` i Jupyter og kør **alle celler (Run All)**. Det er alt.  
Modellerne trænes automatisk under kørsel – ingen ekstra skridt nødvendige. Notebooken indeholder hele analysen, modellering, lagring og demonstration.

---

## Svar på projektspørgsmålene

### 1) Hvilke faktorer er mest afgørende for bilens pris?

Baseret på korrelationsanalyse og feature importance fra Random Forest-regressionsmodellen:
- **Alder** – stærk negativ korrelation: nyere biler koster mere
- **Kilometerstand** – negativ korrelation: lavere km betyder typisk højere pris
- **ccm2 (motorens slagvolume)** – positiv korrelation for premium/større motorer
- **mpg (brændstoføkonomi)** – ofte negativt korreleret med pris (effektive småbiler vs. kraftfulde dyre biler)
- **Mærke og region** – brand og geografisk placering påvirker prisen markant

Random Forests feature importance viser, at **alder** og **kilometerstand** typisk er de stærkeste prædiktorer, efterfulgt af tekniske specifikationer som ccm2 og mpg.

---

### 2) Hvilket mærke og model er mest populær i datakilden? Hvad er dens tekniske egenskaber?

Ud fra frekvensanalysen:
- **Ford Fiesta** er mest populær (511 annoncer), efterfulgt af **Toyota Aygo** (447), Ford Focus (431), Toyota Yaris (257) og Toyota Avensis (135).

Typiske egenskaber for Ford Fiesta / Toyota Aygo:
- Motor: ca. 1,0 L (1000 ccm), 5 døre
- Brændstoføkonomi: ca. 25–29 mpg
- Typisk prisinterval: 60.000–150.000 kr.
- Ofte 3–7 år gammel ved salg

---

### 3) Er der en tydelig tendens i præferencer for bilmodeller i de sidste 5–10 år?

- Mindre, brændstoføkonomiske modeller (fx Aygo, Fiesta, Yaris) dominerer annoncerne
- Præferencer har skiftet mod **mindre motorer** (1,0–1,5 L) og **bedre brændstoføkonomi**
- **SUV-lignende modeller** (fx Kuga, RAV4, XC40) er blevet mere populære i nyere år
- Data tyder på en tendens mod **mindre, mere effektive biler** samt vækst i kompakte SUV'er

---

### 4) Foretrækker danskerne store eller små biler? Hvor pålidelig er svaret?

Med motorens slagvolume (ccm2) som mål for bilstørrelse:
- En opdeling omkring medianen (ca. 1500–1600 ccm) viser, at **små biler** (under median) er talmæssigt flest i datasættet
- Præferencen peger mod **små biler** (fx Aygo, Fiesta, Yaris) med 1,0–1,5 L motorer

**Pålidelighed:**
- Konklusionen bygger på **annoncer**, ikke faktiske køb
- Datasættet kan være skævt mod visse mærker (Ford, Toyota, Volvo) og annonceplatforme
- Regionale og demografiske effekter er ikke fuldt kontrolleret
- **Pålidelighed: moderat** – retningen er plausibel, men ekstern data vil styrke konklusionen

---

### 5) Er der regioner i Danmark, hvor dyre biler foretrækkes?

Ud fra gennemsnitspris pr. region:
- **København** og **Nordsjælland** har typisk højere gennemsnitspriser
- **Region Hovedstaden** har tendens til dyrere annoncer
- Mindre bymæssige regioner (fx Nordjylland, Syd- og Sønderjylland) har ofte lavere gennemsnitspriser

Disse mønstre kan afspejle indkomst, by vs. land samt forskellige bilpræferencer, men data beviser ikke årsagssammenhænge.

---

### 6) Hvilke maskinlæringsmetoder valgte vi, og hvorfor?

| Opgave | Metode | Begrundelse |
|--------|--------|-------------|
| **Regression (pris, mpg)** | Random Forest Regressor | Håndterer blandede features, ikke-linearitet og giver feature importance; robust over for outliers |
| **Clustering** | K-Means | Enkel, skalerbar, velegnet til at segmentere biler efter lignende attributter |
| **Klassifikation** | Random Forest Classifier | God præstation på tabeldata, håndterer kategorisk encoding og giver fortolkbarhed |
| **Evalueringsmetrik** | Silhouette Score (clustering) | Standardmetrik for clusterkvalitet uden labels |
| **Forberedelse** | StandardScaler, LabelEncoder | Numerisk skalerning og kategorisk encoding til ensartet modelinput |

---

### 7) Hvor nøjagtige er løsningerne? Betydning af kvalitetsmålerne

**Regression – pris og økonomi (mpg):**
- **RMSE (Root Mean Squared Error)**: Gennemsnitlig prædiktionsfejl i samme enheder (kr. eller mpg). Straffer store fejl mere. Prismodellen: RMSE ≈ 32.200 kr.
- **MAE (Mean Absolute Error)**: Gennemsnitlig absolut fejl; mindre følsom over for outliers
- **R² (R-squared)**: Andel af variansen forklaret (0–1). Højere R² = bedre fit. Prismodellen: R² ≈ 0,91 (se notebook for mpg)

**Klassifikation – prissegment:**
- **Accuracy**: Andel korrekt klassificerede biler. Vores model: ca. 84 % accuracy på de 4 prissegmenter (Budget, Economy, Mid-range, Premium)
- **Precision, Recall, F1**: Per-klasse metrikker; nyttige ved ubalancerede klasser
- **Confusion matrix**: Viser hvilke segmenter der forveksles med hinanden

**Clustering:**
- **Silhouette score**: Mål for sammenhæng vs. separation. Interval -1 til 1; højere er bedre. Bruges til at vælge antal clusters

---

### 8) Hvad kunne forbedre modellernes nøjagtighed?

1. **Flere features**: Motorstyrke, brændstoftype, gearkasse, udstyr
2. **Feature engineering**: Interaktioner (fx alder×km), log(pris), pris pr. km
3. **Mere data**: Flere kilder og tidsperioder
4. **Outlier-håndtering**: Winsorisering, robust skalerning eller dedikerede outlier-modeller
5. **Hyperparameter-tuning**: Grid search eller bayesiansk optimering
6. **Andre algoritmer**: Gradient boosting (XGBoost, LightGBM), neurale netværk ved store datasæt
7. **Krydsvalidering**: Stratificeret K-fold til mere stabile præstationsestimer
8. **Imputation**: Smartere håndtering af manglende mpg-værdier

---

### 9) Hvad var udfordringerne i projektet?

- **Manglende værdier**: Mange mpg-værdier manglede; håndteret med median-imputation
- **Blandede data**: Kombination af numeriske og kategoriske features krævede encoding og skalerning
- **Outliers**: Ekstreme priser og kilometerstand; håndteret med simpel filtrering
- **Regional heterogenitet**: Forskellige regioner har forskellige bilmix; modellen kan være mindre præcis i underrepræsenterede områder
- **Klasebalance**: Prissegmenterne kan være ubalancerede; stratificering og per-klasse metrikker hjælper
- **Reproducerbarhed**: Faste random seeds og tydelig pipeline til reproducerbarhed

---

## Projektstruktur

```
assignment2/
├── car_ml_project.ipynb   # Hovedaflevering – al analyse, modeller og demonstration
├── requirements.txt       # Python-afhængigheder
├── README.md              # Denne fil (svarende på projektspørgsmål)
└── models/                # Gemte modeller
    ├── price_regression.pkl
    ├── mpg_regression.pkl
    ├── kmeans_cluster.pkl
    ├── price_classifier.pkl
    ├── scaler.pkl
    └── encoders.pkl
```
