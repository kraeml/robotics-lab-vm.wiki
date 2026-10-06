# Git-`README.md` erstellen: Schreib für die Person, die das Projekt öffnet

Eine gute `README.md` beantwortet drei Fragen: **Was ist das Projekt? Kann ich es verwenden? Wie fange ich an?** Meist ist sie der erste Text, den jemand im Repository sieht. Mach daraus keine zweite Bedienungsanleitung, wenn ein kurzer Einstieg reicht.

### Erst die Zielgruppe, dann die Gliederung

Schreibst du für dein zukünftiges Ich, reichen vielleicht Zweck, Startbefehl und der Ort der Konfigurationsdatei. Bei einer Bibliothek für Kolleginnen und Kollegen kommen interne Abhängigkeiten und Entwicklungsabläufe dazu. Ein öffentliches Plugin braucht vor allem eine verständliche Installations- und Nutzungsanleitung.

Frag dich vor dem Schreiben: **Wer soll nach dem Lesen was tun können?** Die Antwort bestimmt Inhalt und Umfang. Eine README für alle ist oft eine README, die niemandem besonders hilft.

### Was gehört hinein?

GitHub nennt als typische Inhalte den Zweck des Projekts, seinen Nutzen, den Einstieg, Hilfe und Informationen zu den Mitwirkenden. Das ist ein brauchbarer Ausgangspunkt, keine Pflichtliste. Ergänze nur, was deiner Zielgruppe wirklich weiterhilft. ([docs.github.com](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes?c=coisadenerd&utm_source=openai))

Eine praktische Grundstruktur:

1. **Name und Kurzbeschreibung** – Was ist das Projekt, in einem Satz?
2. **Zweck und Einsatzbereich** – Welches Problem löst es, und wofür ist es nicht gedacht?
3. **Voraussetzungen und Installation** – Welche Software oder Abhängigkeiten brauchst du? Wie installierst du das Projekt?
4. **Erster Start** – Ein kurzes, funktionierendes Beispiel ist besser als drei Absätze über die Architektur.
5. **Konfiguration und typische Nutzung** – Wo liegen Einstellungen? Wie sieht der häufigste Anwendungsfall aus?
6. **Hilfe und Mitarbeit** – Wo meldet man Fehler, stellt Fragen oder findet Regeln für Beiträge?
7. **Lizenz und Danksagungen** – Welche Nutzungsbedingungen gelten? Auf welchen Projekten oder Quellen baut deine Arbeit auf?

Bei größeren Projekten gehört die ausführliche Dokumentation oft in einen eigenen Ordner oder auf eine Website. Die README sollte dann dorthin führen, statt sie zu ersetzen. Sie soll den Einstieg erleichtern, nicht mit der Dokumentation konkurrieren.

### Markdown: lesbarer Text mit leichter Auszeichnung

Markdown (eine einfache Auszeichnungssprache für formatierten Text) bleibt auch im Editor gut lesbar. Die Grundregeln sind schnell gelernt:

```markdown
# Projekttitel

Kurze Beschreibung des Projekts.

## Installation

Ein Abschnitt mit einer Überschrift.

- Erster Punkt
- Zweiter Punkt

**Fett**, *kursiv* und `Code` lassen sich markieren.
```

Überschriften beginnen mit `#`; eine Leerzeile trennt Absätze. Listen beginnen mit `-` oder einer Zahl. Für Code verwendest du einzelne Backticks im Fließtext und drei Backticks für einen Codeblock:

````markdown
```bash
git clone https://example.org/team/projekt.git
cd projekt
```
````

Ein Link sieht so aus:

```markdown
[Installationsanleitung](docs/install.md)
```

Relative Links wie `docs/install.md` sind für Dateien im selben Repository praktisch: Sie funktionieren auch dann, wenn jemand das Repository klont. Bilder bekommen einen Alternativtext, damit ihr Inhalt auch ohne Bild verständlich bleibt:

```markdown
![Diagramm des Datenflusses](docs/data-flow.png)
```

### Nicht jede Plattform zeigt Markdown gleich an

GitHub, GitLab, Bitbucket und Codeberg können README-Dateien darstellen. Ihre Markdown-Varianten und Erweiterungen unterscheiden sich aber. Codeberg basiert auf Forgejo; Forgejo verwendet Goldmark als Renderer, der CommonMark 0.30 entspricht. Codeberg weist selbst darauf hin, dass Markdown je nach Plattform unterschiedlich gerendert werden kann. ([docs.codeberg.org](https://docs.codeberg.org/markdown/?utm_source=openai))

Auch Diagramme sind kein Selbstläufer. Forgejo kann Mermaid in Issues, Pull Requests und Kommentaren darstellen; daraus folgt nicht automatisch, dass Mermaid in einer README gleich gerendert wird. Bei GitLab hängt die Darstellung von PlantUML davon ab, ob die Integration aktiviert wurde. Prüfe die fertige Datei daher auf der Plattform, auf der sie tatsächlich gelesen wird. ([docs.codeberg.org](https://docs.codeberg.org/markdown/introduction-to-markdown/?utm_source=openai))

Wenn deine README auf mehreren Plattformen erscheinen soll, bleib bei verbreiteten Markdown-Grundelementen. Markdown, das im Editor hübsch aussieht, ist noch kein Beweis dafür, dass es im Browser genauso ankommt.

### Dateiname und Ablageort

Nimm am besten `README.md` und lege die Datei ins Wurzelverzeichnis des Repositorys. GitHub erkennt README-Dateien im Wurzelverzeichnis, in `.github` oder in `docs`; Codeberg beschreibt die README als erste Datei, die auf der Repository-Seite angezeigt wird. ([docs.github.com](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes?c=coisadenerd&utm_source=openai))

### Vor dem Commit: einmal selbst ausprobieren

Kopiere die Installations- und Startbefehle aus deiner README in ein frisches Terminal. Wenn sie dort nicht funktionieren, ist die Anleitung noch nicht fertig. Prüfe außerdem Links, Bilder, Voraussetzungen und die Lizenzangabe.

Behandle die README wie Code: Ändert sich die Installation oder ein wichtiger Ablauf, aktualisiere auch die Anleitung. Sonst dokumentiert sie irgendwann zuverlässig eine Version des Projekts, die es nicht mehr gibt.

**Fazit:** Es gibt keine universelle README-Schablone. Schreib für eine konkrete Zielgruppe, zeig den schnellsten sinnvollen Einstieg und verlinke ausführliche Dokumentation, wenn sie nötig ist. Probier die Anleitung selbst aus – dein zukünftiges Ich wird es dir danken.

### Quellen

Die offiziellen Dokumentationsseiten wurden aufgerufen und für die Aussagen oben herangezogen:

- [GitHub: About the repository README file](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes) ([docs.github.com](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes?c=coisadenerd&utm_source=openai))
- [GitLab: File management](https://docs.gitlab.com/user/project/repository/files/)
- [Bitbucket Cloud: README content](https://support.atlassian.com/bitbucket-cloud/docs/readme-content/) ([support.atlassian.com](https://support.atlassian.com/bitbucket-cloud/docs/readme-content/?utm_source=openai))
- [Codeberg: Writing in Markdown](https://docs.codeberg.org/markdown/) ([docs.codeberg.org](https://docs.codeberg.org/markdown/?utm_source=openai))
- [Codeberg: Markdown FAQ](https://docs.codeberg.org/markdown/faq/) ([docs.codeberg.org](https://docs.codeberg.org/markdown/faq/?utm_source=openai))
- [Codeberg: Your First Repository](https://docs.codeberg.org/getting-started/first-repository/) ([docs.codeberg.org](https://docs.codeberg.org/getting-started/first-repository/?utm_source=openai))
- [Codeberg: Introduction to Markdown](https://docs.codeberg.org/markdown/introduction-to-markdown/) ([docs.codeberg.org](https://docs.codeberg.org/markdown/introduction-to-markdown/?utm_source=openai))
- [CommonMark: Spezifikation](https://spec.commonmark.org/spec)

**Schlagworte:** `git`, `README`, `Markdown`, `Dokumentation`, `GitHub`, `GitLab`, `Bitbucket`, `Codeberg`

### Glossar

- **Markdown** – Einfache Auszeichnungssprache, mit der sich Text etwa durch Überschriften, Listen, Links und Codeblöcke strukturieren lässt.
- **Repository** – Projektverzeichnis, dessen Dateien und Änderungen mit Git verwaltet werden.
