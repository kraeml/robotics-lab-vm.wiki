### Project Jupyter: interaktive Notizbücher statt Code im Blindflug

Du willst Code ausprobieren, Ergebnisse sofort sehen und gleich dazuschreiben, was du gerade tust? Dafür gibt es Project Jupyter. Ein Notebook bündelt Code, erklärenden Text und Ausgaben in einem Dokument – praktisch für Datenanalyse, Forschung und Lehre. Es ist kein Zauberbuch. Aber ein nützliches Werkzeug.

### Das Problem: Code und Erklärung leben oft getrennt

In einem gewöhnlichen Skript steht der Code. Die Erklärung steckt in Kommentaren, einer Präsentation oder einem zweiten Dokument. Ändert sich das Ergebnis, hinkt die Erklärung gern hinterher.

Ein Jupyter-Notebook hält beides zusammen. Du schreibst Code in eine Zelle, führst sie aus und siehst die Ausgabe direkt darunter. Dazwischen passen Text, Formeln, Tabellen und Diagramme. Je nach Oberfläche und verwendeten Erweiterungen können auch interaktive Inhalte dargestellt werden. ([jupyter.org](https://jupyter.org/))

### Das Prinzip: ein Dokument aus Zellen

Ein **Jupyter-Notebook** besteht aus einzelnen Zellen. Eine Codezelle führt Programmcode aus; eine Markdown-Zelle enthält formatierten Text. So stehen Erklärung, Code und Ergebnis beieinander. ([jupyterlab.readthedocs.io](https://jupyterlab.readthedocs.io/en/stable/user/notebook.html?highlight=mode))

Zum Beispiel: In einer Codezelle berechnest du die Umsätze:

```python
monate = ["Jan", "Feb", "Mär"]
umsatz = [1200, 1500, 1350]

list(zip(monate, umsatz))
```

In der nächsten Markdown-Zelle erklärst du, was die Werte bedeuten:

```markdown
## Umsatz nach Monaten

Die Liste zeigt die Umsätze für Januar bis März.

- Datenquelle: `umsatz.csv`
- Einheit: Euro
```

Markdown ist eine einfache Auszeichnungssprache für formatierten Text. Jupyter stellt die Markdown-Zelle dar, führt sie aber nicht als Python-Code aus. Markdown findest du auch in Readme-Dateien, Wikis und vielen Notizwerkzeugen. ([nbformat.readthedocs.io](https://nbformat.readthedocs.io/en/5.1.2/format_description.html))

### Die Lösung: ein Dokument mit ausführbarem Code

Project Jupyter ist ein Open-Source-Projekt, das Werkzeuge und offene Standards für interaktives Rechnen entwickelt. Es entstand 2014 aus dem IPython-Projekt. Der Name erinnert an Julia, Python und R – Sprachen, die für die Namensgebung wichtig waren. Jupyter unterstützt heute auch viele weitere Sprachen, sofern ein passender Kernel verfügbar ist. ([jupyter.org](https://jupyter.org/))

Das **Jupyter Notebook** ist sowohl der Name einer Webanwendung als auch die Bezeichnung für das Notebook-Dokument, das sie bearbeitet. Solche Dokumente haben die Dateiendung `.ipynb` und beruhen auf JSON (einem textbasierten Format für strukturierte Daten). Sie enthalten Zellen mit Code, Text und gespeicherten Ausgaben. ([jupyter.org](https://jupyter.org/))

```text
Notebook-Oberfläche
        ↓
 Jupyter-Server
        ↓
Jupyter-Protokoll
        ↓
      Kernel
        ↓
Ergebnis zurück zur Oberfläche
```

### Was passiert unter der Haube?

Der **Kernel** (Hintergrundprozess, der Code in einer bestimmten Programmiersprache ausführt) erledigt die Rechenarbeit. Für Python ist `ipykernel` der Referenzkernel; er basiert auf IPython. Die Oberfläche kommuniziert mit dem Kernel über den Jupyter-Server und das Jupyter-Protokoll. ([jupyter.org](https://jupyter.org/))

Wichtig: Jupyter führt Zellen nicht automatisch von oben nach unten aus. Du kannst sie in beliebiger Reihenfolge starten. Das ist bequem – bis eine Zelle von einem Wert abhängt, den eine andere Zelle gesetzt hat. Wenn die Ergebnisse rätselhaft werden, starte den Kernel neu und führe die Zellen der Reihe nach aus.

### Notebook, Lab oder Hub?

- **Jupyter Notebook** bietet die klassische, dokumentorientierte Oberfläche. Sie ist schlicht und auf das Erstellen und Teilen von Notebooks ausgerichtet.
- **JupyterLab** ist die umfangreichere Entwicklungsumgebung mit Tabs und flexibler Anordnung von Notebooks, Dateien und weiteren Werkzeugen.
- **JupyterHub** stellt Jupyter-Umgebungen für mehrere Nutzer bereit. Es eignet sich etwa für Kurse, Forschungsteams und Organisationen, die Installationen zentral verwalten wollen. ([jupyter.org](https://jupyter.org/))

JupyterLab ist nicht einfach nur ein neues Wort für Jupyter Notebook: Es ist eine eigene Oberfläche im Jupyter-Ökosystem. Welche du nimmst, hängt davon ab, ob du eine einfache Notebook-Ansicht oder eine umfangreichere Arbeitsumgebung brauchst.

### Schnellstart mit Python

Für den Einstieg brauchst du Python. Die offiziellen Jupyter-Installationsanleitungen nennen `pip` als Installationsweg; für verwaltete Python-Umgebungen kommen etwa `conda` oder `mamba` infrage. Installiere Jupyter in einer passenden Umgebung, damit Pakete verschiedener Projekte nicht durcheinandergeraten. ([jupyter.org](https://jupyter.org/install))

Für JupyterLab:

```bash
pip install jupyterlab
jupyter lab
```

Für die klassische Jupyter-Notebook-Oberfläche:

```bash
pip install notebook
jupyter notebook
```

Die Befehle entsprechen den derzeitigen Installationsanweisungen des Jupyter-Projekts. Falls das Kommando `jupyter` nach der Installation nicht gefunden wird, prüfe, ob du die richtige Python-Umgebung aktiviert hast und ob deren Skriptverzeichnis im Systempfad liegt. ([jupyter.org](https://jupyter.org/install))

### Ein paar praktische Regeln

- **Führe Zellen nachvollziehbar aus.** Notebooks erlauben beliebige Reihenfolgen; dadurch können Code und gespeicherte Ergebnisse auseinanderlaufen. Ein Neustart des Kernels und anschließendes Ausführen von oben nach unten hilft, solche versteckten Zustände zu entdecken.
- **Prüfe fremde Notebooks, bevor du Code ausführst.** Ein Notebook kann ausführbaren Code und gespeicherte Ausgaben enthalten. Das Öffnen ist nicht dasselbe wie das Ausführen sämtlicher Codezellen; trotzdem solltest du unbekannte Inhalte prüfen, bevor du Zellen startest.
- **Dokumentiere die Umgebung.** Notiere benötigte Pakete und Versionen, wenn andere dein Notebook nachvollziehen oder ausführen sollen.
- **Kontrolliere die Datei vor dem Teilen.** Gespeicherte Ausgaben können vertrauliche Daten enthalten – auch dann, wenn der Code selbst unbedenklich aussieht.
- **Nutze Versionsverwaltung mit Bedacht.** Notebook-Dateien sind JSON, lassen sich aber nicht immer so übersichtlich vergleichen wie gewöhnliche Textdateien.

### Fazit

Jupyter verkürzt den Weg vom Code zum sichtbaren Ergebnis. Das hilft, wenn du Daten untersuchst, Ideen ausprobierst oder Rechenschritte erklären willst. Für größere Softwareprojekte ist ein Notebook nicht automatisch der Ersatz für Tests, Module und Skripte. Als interaktive Werkbank ist es aber schwer zu schlagen. Probier’s selbst aus.

### Verifizierte Links

Die folgenden offiziellen Projektseiten wurden bei der Recherche geprüft:

- [Project Jupyter](https://jupyter.org/)
- [Jupyter installieren](https://jupyter.org/install)
- [Jupyter-Dokumentation](https://docs.jupyter.org/en/latest/)
- [Kernel-Dokumentation](https://docs.jupyter.org/en/latest/projects/kernels.html)
- [JupyterHub](https://jupyter.org/hub)

### Glossar

- **IPython** – interaktive Python-Umgebung und Softwarebasis, auf der `ipykernel` aufbaut.
- **JSON** – textbasiertes Format zur Speicherung strukturierter Daten.
- **Kernel** – Hintergrundprozess, der Code einer bestimmten Programmiersprache ausführt.
- **Open Source** – Software, deren Quellcode offen zugänglich ist und gemäß ihrer Lizenz genutzt werden darf.
- **Versionsverwaltung** – Verfahren, mit dem Änderungen an Dateien gespeichert und verglichen werden.

**Schlagworte:** `Jupyter` `Python` `Datenanalyse` `Notebook` `JupyterLab` `JupyterHub` `Kernel` `OpenSource`
