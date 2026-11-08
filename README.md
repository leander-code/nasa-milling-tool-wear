# Werkzeugverschleiß aus Sensordaten vorhersagen

Übungsprojekt zur Zustandserkennung und Restlebensdauer-Prognose von Fräswerkzeugen auf Basis von Spindelstrom-, Schwingungs- und Körperschallsignalen.

Das Notebook `werkzeugverschleiss_uebung.ipynb` geht den kompletten Weg durch: Daten laden, Datenqualität prüfen, Merkmale berechnen, Verschleiß schätzen, Unsicherheit abschätzen und Restlebensdauer vorhersagen. Bewertet wird mit einer Aufteilung nach Werkzeug (`GroupKFold`), damit die Ergebnisse für ungesehene Werkzeuge gelten.

## Entstehung

Das Ausgangsnotebook wurde mit Claude (Anthropic) erstellt. Die Erweiterungen in den folgenden Commits sind eigene Arbeit.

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

Danach das Notebook in VS Code oder JupyterLab öffnen und den Kernel `werkzeug` wählen.
