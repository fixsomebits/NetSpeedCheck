# FixSomeBits NetSpeedCheck

🌐 [Deutsch](README.de.md) · [English](README.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Polski](README.pl.md) · [Nederlands](README.nl.md)

**Wie schnell ist die Verbindung zu einem Gerät wirklich?**
NetSpeedCheck misst den Netzwerkdurchsatz mit **iperf3** und die Lese-/Schreibgeschwindigkeit auf Freigaben oder Laufwerken mit **Microsoft DiskSpd**. Außerdem prüft es die Latenz per Ping. Alle Ergebnisse werden grafisch mit den üblichen Netzwerkgeschwindigkeiten **10 Mbit/s, 100 Mbit/s, 1 Gbit/s, (2,5/5/7,5 Gbit/s), 10 Gbit/s und 40 Gbit/s** verglichen und bewertet.

![Oberfläche](docs/images/gui.png)

## Funktionen

- **Netzwerkdurchsatz (iperf3, optional):** Upload und Download getrennt, TCP oder UDP (mit Jitter und Paketverlust), mehrere parallele Streams. Die Einschwingzeit wird ausgeblendet. Ausgewertet wird die tatsächlich empfangene Datenrate. Die Messung braucht auf dem Gerät einen iperf3-Server und ist deshalb standardmäßig aus. Ist kein Server erreichbar, erscheint nur ein Hinweis, kein Fehler.
- **Ein Ziel für alles:** Hostname, IPv4- oder IPv6-Adresse; Ping, iperf3 und Freigabe-Test beziehen sich darauf. Bei Hostnamen wahlweise automatisch, nur IPv4, nur IPv6 oder beide nacheinander im direkten Vergleich.
- **Freigabe-/Laufwerkstest (DiskSpd):** sequenziell schreiben/lesen (große Dateien) und zufällig schreiben/lesen (4K-IOPS). Der Test läuft ohne Windows-Cache und mit Zufallsdaten gegen Kompression/Deduplizierung. UNC-Pfade werden auf Wunsch temporär als Laufwerk verbunden, optional mit Benutzer und Kennwort. Die Testdatei wird danach automatisch gelöscht.
- **Ping:** Ø/min/max und Paketverlust.
- **Grafische Auswertung:**
  - Tacho mit logarithmischer Skala (1 Mbit/s bis 10 Gbit/s, bei Bedarf oder per Einstellung bis 100 Gbit/s)
  - Balkendiagramm aller Messwerte mit Referenzlinien für die üblichen Geschwindigkeiten
  - Markierung der erwarteten Verbindung
- **Bewertung:** gegen die *erwartete Verbindung*. Standard ist 1 Gbit/s; alternativ fest 10 Mbit/s bis 40 Gbit/s oder automatisch über den Netzwerkadapter, über den das Ziel erreicht wird. Es gelten Netto-Werte: 1 Gbit/s ≈ 950 Mbit/s TCP-Nutzdaten. Die Erwartung lässt sich jederzeit ändern – auch während oder nach der Messung – die Bewertung passt sich sofort an.
- **Automatische Hinweise:** z. B. starke Upload-/Download-Asymmetrie, viele TCP-Retransmits, Paketverlust, Freigabe deutlich langsamer als das Netz, Adapter langsamer als erwartet.
- **Profile:** Schnell, Standard, Gründlich oder benutzerdefiniert. Die geschätzte Dauer wird vorab angezeigt.
- **Export:** HTML-Bericht (eine Datei mit eingebettetem Diagramm), PNG-Grafik, CSV und Text-Zusammenfassung für Tickets/E-Mails.
- **Verlauf:** Jede Messung wird in einer CSV-Datei gespeichert und kann jederzeit wieder angezeigt werden.
- **iperf3-Server-Modus:** Mit einem Klick wird dieser PC zur Gegenstelle für andere Rechner. Der Server läuft unsichtbar im Hintergrund, seine Meldungen erscheinen im Protokoll. Vorher wird die Windows-Firewall geprüft; blockiert sie, legt NetSpeedCheck auf Wunsch passende Regeln an.
- **Befehlszeile:** automatisierbar, z. B. für Abnahme- oder Vorher/Nachher-Messungen mit Bericht und Exitcode.
- **Mehrsprachig:** Deutsch, Englisch, Französisch, Spanisch, Italienisch, Polnisch und Niederländisch eingebaut; die Sprache folgt automatisch Windows und lässt sich unter *Einstellungen → Sprache* oder mit `/lang=` festlegen. Weitere Sprachen per `lang\<code>.lng`.
- Läuft **portabel** (INI neben dem Programm) oder mit Daten unter `%APPDATA%`.

## Schnellstart

`NetSpeedCheck-<Version>.zip` von der [Release-Seite](https://github.com/fixsomebits/NetSpeedCheck/releases) herunterladen und an einen beliebigen Ort entpacken, z. B. nach `C:\Tools\NetSpeedCheck\` oder auf einen USB-Stick. iperf3 und DiskSpd sind aus Lizenzgründen **nicht enthalten** – sie sind kostenlos erhältlich und müssen nur einmal hineinkopiert werden (Schritt 1).

1. **Werkzeuge bereitlegen**: Die Ordner dafür sind bereits angelegt (Details in [tools/README.de.md](tools/README.de.md)).
   - `tools\iperf3\`: Inhalt von `iperf-<Version>-win64.zip` (`iperf3.exe` + `cygwin1.dll`) von <https://github.com/ar51an/iperf3-win-builds/releases>. Die Variante **ohne** „auth“ genügt.
   - `tools\diskspd\`: `diskspd.exe` aus `DiskSpd.zip` (Ordner `amd64`) von <https://github.com/microsoft/diskspd/releases>
2. **Messen:** NetSpeedCheck starten, das Ziel (Hostname, IPv4- oder IPv6-Adresse) und die Freigabe darauf (z. B. `daten\test`) eintragen und auf *Messung starten* klicken. Standardmäßig laufen Ping und der Freigabe-Test.
3. **Optional – reiner Netzwerkdurchsatz:** Auf dem Gerät `iperf3 -s` starten (NAS, Linux-Server oder zweiter PC; auf einem PC genügt die Schaltfläche *Diesen PC als iperf3-Server starten*) und in NetSpeedCheck *Netzwerkdurchsatz (iperf3, optional)* anhaken.

Das ausführliche [Handbuch](docs/Handbuch.md) beschreibt alle Einstellungen, die Befehlszeile und die Fehlersuche. Hintergründe zur Messung und Bewertung stehen in [Messmethodik](docs/Messmethodik.md).

## Befehlszeile (Beispiel)

```bat
NetSpeedCheck.exe /host=nas01 /share=daten\test /profile=quick /run /report=C:\Berichte\nas01.html /exit
```

Die Exitcodes lauten: `0` = OK (auch wenn kein iperf3-Server erreichbar war), `1` = mindestens eine Messung fehlgeschlagen, `2` = abgebrochen, `3` = ungültige Eingabe.

## Projektstruktur

```
NetSpeedCheck.au3           Hauptprogramm (GUI)
include\
  NSC_Globals.au3           Konstanten, Datenstrukturen
  NSC_Util.au3              Protokoll, Formatierung, Pfade, Base64
  NSC_Settings.au3          INI-Einstellungen, Profile, Werkzeugsuche
  NSC_NetInfo.au3           Ziel (Name/IPv4/IPv6), Namensauflösung, UNC, lokaler Adapter, Port-Test, Ping
  NSC_Firewall.au3          Windows-Firewall prüfen, Regeln für den iperf3-Server anlegen
  NSC_IPerf.au3             iperf3-Befehlszeile und JSON-Auswertung
  NSC_DiskSpd.au3           DiskSpd-Befehlszeile und Textauswertung
  NSC_Runner.au3            nicht blockierende Ablaufsteuerung (Warteschlange)
  NSC_Rating.au3            Bewertung, Niveau, automatische Hinweise
  NSC_Chart.au3             GDI+-Diagramm
  NSC_Report.au3            HTML-Bericht, Text-Zusammenfassung
  NSC_History.au3           Verlauf / CSV
  NSC_Lang.au3              Mehrsprachigkeit (_T/_TF, Spracherkennung, lang\*.lng)
  NSC_LangData.au3          eingebettete Sprachen (erzeugt von _genlang.au3)
lang\                         Sprachdateien (Quelle der eingebetteten Texte)
_genlang.au3                  erzeugt include\NSC_LangData.au3 aus lang\*.lng
_release.au3                  Paketierung: Tests, Kompilieren, Release-ZIP
resources\                    Programmsymbol
tools\iperf3\                Ablage für iperf3.exe + DLLs (nicht enthalten)
tools\diskspd\               Ablage für diskspd.exe (nicht enthalten)
tests\                        Selbsttest mit Beispielausgaben (ohne Netzwerk lauffähig)
docs\                         Handbuch und Messmethodik in 7 Sprachen, Bilder
```

## Voraussetzungen

- Windows 10/11 (64 Bit) bzw. Windows Server 2016 oder neuer
- Für die Messung: iperf3 (ab 3.8 empfohlen) und DiskSpd (ab 2.0.21)
- Zum Kompilieren: AutoIt 3.3.16 oder neuer mit SciTE4AutoIt3 (AutoIt3Wrapper)

## Lizenz

Copyright © 2026 Markus Debus

Dieses Programm ist freie Software unter der **GNU General Public License v3.0 oder neuer** (`GPL-3.0-or-later`). Nach Abschnitt 7 der GPL gelten Zusatzbedingungen: Das Projekt und sein Urheber müssen genannt werden (7(b)), und veränderte Fassungen sind als solche zu kennzeichnen (7(c)). Eine zusätzliche Erlaubnis gestattet, dass das kompilierte Programm die AutoIt-Laufzeit und die AutoIt-Standard-Includes enthält. Details stehen in [LICENSE](LICENSE) und [NOTICE](NOTICE).

iperf3 (BSD-3-Clause, ESnet/LBNL), die Cygwin-DLL (LGPL-3.0-or-later) und DiskSpd (Microsoft; Quelltext MIT, Programmdateien unter den Microsoft-Lizenzbedingungen) sind eigenständige Programme. Sie sind nicht Bestandteil dieses Repositorys und werden nur als eigene Prozesse aufgerufen. Sie sind nicht im Release-Paket enthalten und werden vom Anwender aus den offiziellen Quellen heruntergeladen.

## Disclaimer / Haftungsausschluss

**EN:** This software is provided free of charge as a private, non-commercial
project, **without any warranty**. Use it at your own risk and keep backups.
Liability is limited to intent and gross negligence as far as the law allows;
mandatory statutory liability remains unaffected. Sections 15 to 17 of the GNU GPL v3 apply in addition.

**DE:** Diese Software wird unentgeltlich als privates, nicht-kommerzielles
Projekt bereitgestellt, **ohne Gewähr** für Fehlerfreiheit, Eignung für einen
bestimmten Zweck oder ununterbrochenen Betrieb. Die Nutzung erfolgt auf eigenes
Risiko; legen Sie vor dem Einsatz Datensicherungen an. Der Autor haftet nur für
Vorsatz und grobe Fahrlässigkeit (§§ 521, 523, 524 BGB); zwingende gesetzliche
Haftung bleibt unberührt. Ergänzend gelten die Abschnitte 15 bis 17 der GNU GPL v3.

## Contact

fixsomebits is a private, non-commercial hobby project.
Website: [www.fixsomebits.net](https://www.fixsomebits.net) · E-Mail: [info@fixsomebits.net](mailto:info@fixsomebits.net)
