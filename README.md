# Fruit Classification (Apple, Banana, Grape)

Dieses Projekt wurde im Rahmen einer Bewerbung bei **Bosch** erstellt.

Es handelt sich um ein Kurzprojekt zur Mehrklassen-Klassifikation mit zwei Modellen:
- Logistic Regression
- Decision Tree

Die komplette Analyse ist im Notebook enthalten:
- `Fruit_Classifier_Project.ipynb`

## Ziel
Aus Merkmalsdaten von Früchten ein Modell trainieren, das zwischen **Apfel**, **Banane** und **Traube** unterscheidet.

## Kontext
Die Analyse ist als praktische Fallstudie im Bewerbungsprozess umgesetzt worden. Fokus war eine saubere, nachvollziehbare Pipeline von der Datenaufbereitung bis zur Modellbewertung.

## Datensatz
Datei: `fruit_data.xlsx`

Im Notebook werden u. a. dokumentiert:
- Datenverständnis und Datenqualität
- Umgang mit fehlenden Werten
- Ausreißerprüfung (IQR-Methode)
- Feature-Encoding und Skalierung

## Vorgehen (kurz)
1. Daten laden und explorieren
2. Daten bereinigen und vorbereiten
3. Features standardisieren
4. Train/Test-Split (80/20, stratified)
5. Logistic Regression trainieren
6. Decision Tree trainieren
7. Modelle vergleichen (Accuracy, F1, ROC-AUC, Confusion Matrix)
8. Feature-Importance interpretieren

## Ergebnisse (Test-Set)
- **Logistic Regression**
  - Accuracy: **0.675**
  - Weighted F1: **0.656**
- **Decision Tree**
  - Accuracy: **0.825**
  - Weighted F1: **0.822**

**Fazit:** Für diesen Datensatz liefert der Decision Tree die bessere Test-Performance.

## Projektstruktur
```text
.
├─ Fruit_Classifier_Project.ipynb
├─ fruit_data.xlsx
├─ requirements.txt
├─ .gitignore
└─ README.md
```

## Setup
```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

## Notebook ausführen
```bash
jupyter notebook
```
Dann `Fruit_Classifier_Project.ipynb` öffnen und von oben nach unten ausführen.

## Hinweise
- Ergebnisse sind durch `random_state=42` reproduzierbar.
- Die Trennschärfe ist besonders stark über das Merkmal `weight`.
