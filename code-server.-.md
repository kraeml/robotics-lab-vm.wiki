# VS Code im Browser: code-server, und wie eine Robotik-VM es einsetzt

Dein Laptop ist vier Jahre alt, der Lüfter klingt wie ein Staubsauger, und der Akku hält bis zur ersten Kompilierung. Dazu kommt ein Klassenraum mit 25 Rechnern, auf denen alles ein bisschen anders installiert ist. Jemand hat ROS 2 in der falschen Version, jemand anderes gar kein Python.

code-server löst das Grundproblem: VS Code läuft auf einer beliebigen Maschine, du bedienst es im Browser. Der Editor sieht aus wie immer, gerechnet wird woanders.

**Was code-server bringt**

- Eine einheitliche Entwicklungsumgebung auf jedem Gerät.
- Tests, Builds und Downloads laufen auf dem Server/VM.

## Praxisbeispiel: code-server in der robotics-lab-vm

Wie sieht das im echten Einsatz aus? Das Projekt [robotics-lab-vm auf Codeberg](https://codeberg.org/kraeml/robotics-lab-vm) liefert eine fertige virtuelle Maschine für Robotik-Software. Sie enthält Ubuntu 24.04 Desktop, ROS 2 Jazzy, JupyterLab, PlatformIO und eben code-server. Das README richtet sich ausdrücklich an Leute ohne Vorerfahrung mit Git, Vagrant oder ROS 2.

**Wo code-server dort sitzt**

Die VM ist der Server, dein Host-Rechner ist der Client:

```
 Host-Rechner (Windows/macOS/Linux)
 ┌──────────────────────────────────────────────┐
 │  Browser                                     │
 │    ├─ http://192.168.33.10:8080  (code-server)│
 │    └─ http://192.168.33.10:8888  (JupyterLab) │
 │                  │                           │
 │   VirtualBox     ▼                           │
 │   ┌────────────────────────────────────┐     │
 │   │ VM "robotics" (Ubuntu 24.04)       │     │
 │   │  code-server · JupyterLab · ROS 2  │     │
 │   │  PlatformIO · ~/workspace          │     │
 │   └────────────────────────────────────┘     │
 └──────────────────────────────────────────────┘
```

Hier läuft code-server also nicht auf einem entfernten Cloud-Server, sondern in einer VM auf deinem eigenen Rechner. Der Nutzen ist ein anderer: Alle Teilnehmer arbeiten in derselben, vorkonfigurierten Umgebung, und niemand muss ROS 2 selbst installieren. Laut README sind alle Werkzeuge bereits in der VM-Vorlage (der "Box") enthalten.

**Der Weg zur laufenden Umgebung**

Du brauchst [VirtualBox](https://www.virtualbox.org/wiki/Downloads), [Vagrant](https://developer.hashicorp.com/vagrant/downloads) (startet und konfiguriert die VM anhand einer Textdatei, dem `Vagrantfile`) und [Git](https://git-scm.com/downloads). Dann:

```bash
git clone https://codeberg.org/kraeml/robotics-lab-vm.git
cd robotics-lab-vm
vagrant up
```

Beim ersten Start wird die Box heruntergeladen (mehrere GB), danach öffnet sich ein Fenster mit dem Ubuntu-Desktop. Am Ende jedes Starts druckt das Terminal eine Übersicht mit Adressen und Zugangsdaten. Als Faustregel nennt das README mindestens 8 bis 10 GB freien Arbeitsspeicher und mehrere zehn GB Festplattenplatz.

**Was du in code-server tust**

Im Browser öffnest du `http://192.168.33.10:8080`, gibst das Passwort ein und startest mit ``Strg + ` `` ein Terminal. Das läuft direkt in der VM, ROS 2 ist dort bereits aktiviert:

```bash
ros2 run demo_nodes_cpp talker   # Demo-Sender starten
ros2 topic echo /chatter         # in einem zweiten Terminal mitlesen
```

Eigene ROS-Pakete (ROS: Robot Operating System, ein Framework für Robotik-Software) legst du in `~/workspace/src` an und baust sie mit `colcon` (Build-Werkzeug von ROS 2). Für Mikrocontroller ist PlatformIO (Entwicklungsumgebung für Arduino, ESP32 und STM32) in code-server integriert: Seitenleiste, PlatformIO-Symbol, "New Project".

**Arbeitsordner mit System**

- `~/workspace` ist mit dem Host geteilt und bleibt über `.gitignore` aus dem Repository draußen.
- `~/notebooks` ist eine Kopie des Unterrichtsmaterials, damit das bloße Ausführen eines Notebooks nicht das Git verschmutzt.
- `/vagrant/examples` enthält Beispielprojekte, die du nach `~/workspace/src/` kopierst.

Laut README ist colcon in geteilten Ordnern etwas langsamer. Bei größeren Projekten lohnt sich ein nicht geteilter Workspace direkt in der VM, etwa `~/ros2_ws`.

**Sicherheit: bitte ändern**

Das Standardpasswort für code-server lautet `change_me`, JupyterLab läuft ganz ohne Passwort. Das ist fürs Heim- oder Schulnetz gedacht, nicht fürs offene WLAN. Ändern kannst du das Passwort in `~/.config/code-server/config.yaml`, danach:

```bash
sudo systemctl restart code-server@vagrant
```

Für den Betrieb in fremden Netzen verweist das Projekt auf die Datei `INTERNET-ACCESS.md` im Repository. Lies sie, bevor du die VM irgendwo exponierst.

**Wenn es klemmt**

Die typischen Stolpersteine laut README: eine bereits existierende VirtualBox-Maschine namens `robotics` (löschen oder umbenennen per `VBoxManage`), deaktivierte Virtualisierung im BIOS/UEFI, und unter Windows Hyper-V (durch WSL2 oder Docker Desktop), das VirtualBox die Virtualisierung wegnimmt. Wer Arduino- oder ESP32-Boards flashen will, braucht außerdem das VirtualBox Extension Pack in exakt derselben Version wie VirtualBox.

---

## Fazit

code-server ist im Kern ein Werkzeug, um VS Code von dem Gerät zu lösen, an dem du sitzt. Die robotics-lab-vm zeigt eine zweite, ziemlich clevere Anwendung: Die Umgebung wird einmal gebaut und dann an alle verteilt. Das ist für Unterricht und Workshops deutlich robuster als 25 individuelle Installationen.

Probier's selbst aus: Starte erst mit `--dry-run` oder mit der VM, und ändere danach als Erstes das Passwort.

---

## Schlagworte

code-server, VS Code, Browser-IDE, Remote-Entwicklung, Vagrant, VirtualBox, ROS 2, Robotik, PlatformIO, JupyterLab, Ubuntu, Devcontainer, Arduino, ESP32, Unterricht

## Glossar

- **colcon**: Build-Werkzeug von ROS 2, das Pakete übersetzt und verlinkt.
- **code-server**: Software, die VS Code auf einem Server betreibt und im Browser zugänglich macht.
- **Box**: Fertige VM-Vorlage, aus der Vagrant eine virtuelle Maschine erzeugt.
- **Devcontainer**: Containerisierte Entwicklungsumgebung, per Konfigurationsdatei im Projekt beschrieben.
- **PlatformIO**: Entwicklungsumgebung zum Programmieren und Flashen von Mikrocontrollern wie Arduino, ESP32 und STM32.
- **ROS (Robot Operating System)**: Framework für Robotik-Software, hier in der Version ROS 2 Jazzy.
- **Vagrant**: Werkzeug, das VMs anhand eines `Vagrantfile` automatisch erstellt und startet.
- **vCPU**: Virtueller Prozessorkern.
- **WebSocket**: Protokoll für dauerhafte Zwei-Wege-Verbindungen zwischen Browser und Server.
