# Werkzeugverschleiß aus Sensordaten vorhersagen

Übungsprojekt zur Zustandserkennung und Restlebensdauer-Prognose von Fräswerkzeugen auf Basis von Spindelstrom-, Schwingungs- und Körperschallsignalen.

## Inhalt

Das Notebook `werkzeugverschleiss_uebung.ipynb` geht den kompletten Weg durch:

1. **Daten laden** und Aufbau des Datensatzes verstehen
2. **Datenqualität prüfen:** defekte Läufe und ausgefallene Sensorkanäle finden und mit begründeten Grenzen aussortieren
3. **Signale ansehen:** Auswertefenster pro Lauf am Eintritt des Fräsers ausrichten und prüfen, ob es im stationären Schnitt liegt; der Spindelstrom `smcDC` ist in vielen Läufen am Messbereichsende abgeschnitten
4. **Verschleißverlauf:** fehlende VB-Messungen interpolieren, Vergleich der Zwillings-Versuche
5. **Merkmale berechnen** und ihren Zusammenhang mit dem Verschleiß einordnen
6. **Verschleiß schätzen (Regression)** mit Random Forest, inklusive Ablation und Permutationswichtigkeit
7. **Ampel „Werkzeug wechseln?“ (Klassifikation)**
8. **Unsicherheit und Prüfplanung:** wann das Modell selbst entscheidet und wann nachgemessen werden muss
9. **Restlebensdauer** vorhersagen
10. **Fazit** mit den wichtigsten Ergebnissen und möglichen nächsten Schritten

Bewertet wird mit einer Aufteilung nach Werkzeug (`GroupKFold`), damit die Ergebnisse für ungesehene Werkzeuge gelten. Zusätzlich gibt es einen strengeren Test, bei dem jeweils eine ganze Versuchseinstellung unbekannt ist.

## Zentrales Ergebnis

Alle Modelle werden gegen zwei Baselines ohne Sensoren verglichen: den Mittelwert raten, und ein Modell, das nur die Schnittzeit und die Schnittbedingungen kennt. Die Sensor-Modelle schlagen die erste Baseline deutlich, **die zweite aber in keinem Kapitel**:

| Aufgabe | Sensoren + Bedingungen | nur Schnittzeit + Bedingungen |
|---|---|---|
| Verschleiß VB (MAE) | 0,139 mm | 0,089 mm |
| Ampel (Balanced Accuracy) | 0,83 | 0,87 |
| Restlebensdauer (MAE) | 8,2 min | 4,7 min |

Mit einfachen Kennwerten (Mittelwert, Streuung, Maximum, Kurtosis) liefern die Sensoren in diesem Datensatz also keinen Vorteil gegenüber der bekannten Einsatzzeit. Mögliche Gründe und Ansätze zur Verbesserung sind im Notebook beschrieben (Kapitel 6).

## Entstehung

Das Ausgangsnotebook wurde mit Claude (Anthropic) erstellt. Anschließend habe ich es mit Claude Code systematisch geprüft und überarbeitet. Meine Rückfragen haben dabei unter anderem defekte Messkanäle, ein abgeschnittenes Stromsignal und eine fehlende ehrliche Baseline aufgedeckt. Ich habe die Analysen nachvollzogen und über alle Änderungen entschieden.

## Daten

Der Datensatz ist nicht im Repository enthalten. Bitte herunterladen und `mill.mat` in diesen Ordner legen:

- NASA Prognostics Center of Excellence – Data Set Repository, Eintrag 3 „Milling“:
  https://www.nasa.gov/content/prognostics-center-of-excellence-data-set-repository

**Quellenangabe:**
A. Agogino and K. Goebel (2007). BEST Lab, UC Berkeley. "Milling Data Set", NASA Prognostics Data Repository, NASA Ames Research Center, Moffett Field, CA.

Die Versuche sind beschrieben in: K. Goebel (1996). *Management of Uncertainty in Sensor Validation, Sensor Fusion, and Diagnosis of Mechanical Systems Using Soft Computing Techniques.* Dissertation, Department of Mechanical Engineering, University of California at Berkeley.

## Ausführen

```
conda create -n werkzeug -c conda-forge python=3.12 numpy scipy pandas matplotlib scikit-learn ipykernel
```

Danach das Notebook in VS Code oder JupyterLab öffnen, den Kernel `werkzeug` wählen und alle Zellen von oben nach unten ausführen. Einige Zellen in Kapitel 6 trainieren mehrere Modelle und brauchen etwas länger.
