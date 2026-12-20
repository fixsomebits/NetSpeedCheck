# FixSomeBits NetSpeedCheck

🌐 [Deutsch](README.de.md) · [English](README.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Polski](README.pl.md) · [Nederlands](README.nl.md)

**How fast is the connection to a device really?**
NetSpeedCheck measures network throughput with **iperf3** and the read/write speed on shares or drives with **Microsoft DiskSpd**. It also checks latency via ping. All results are compared graphically with the common network speeds **10 Mbit/s, 100 Mbit/s, 1 Gbit/s, (2.5/5/7.5 Gbit/s), 10 Gbit/s and 40 Gbit/s** and rated.

![User interface](docs/images/gui_en.png)

## Features

- **Network throughput (iperf3, optional):** upload and download separately, TCP or UDP (with jitter and packet loss), several parallel streams. The ramp-up time is omitted. The data rate actually received is evaluated. The measurement needs an iperf3 server on the device and is therefore off by default. If no server is reachable, only a note appears, not an error.
- **One target for everything:** host name, IPv4 or IPv6 address; ping, iperf3 and the share test all refer to it. For host names optionally automatic, IPv4 only, IPv6 only or both in turn for a direct comparison.
- **Share/drive test (DiskSpd):** sequential write/read (large files) and random write/read (4K IOPS). The test runs without the Windows cache and with random data against compression/deduplication. UNC paths are optionally mapped as a drive temporarily, optionally with user and password. The test file is deleted automatically afterwards.
- **Ping:** avg/min/max and packet loss.
- **Graphical evaluation:**
  - gauge with logarithmic scale (1 Mbit/s to 10 Gbit/s, up to 100 Gbit/s if needed or by setting)
  - bar chart of all results with reference lines for the common speeds
  - marker for the expected link
- **Rating:** against the *expected link*. Default is 1 Gbit/s; alternatively fixed 10 Mbit/s to 40 Gbit/s or automatically via the network adapter used to reach the target. Net values apply: 1 Gbit/s ≈ 950 Mbit/s TCP payload. The expected link can be changed at any time – also during or after the measurement – and the rating updates immediately.
- **Automatic notes:** e.g. strong upload/download asymmetry, many TCP retransmits, packet loss, share much slower than the network, adapter slower than expected, bottleneck at a lower standard speed.
- **Profiles:** Quick, Standard, Thorough or Custom. The estimated duration is shown in advance.
- **Export:** HTML report (one file with embedded chart), PNG chart, CSV and text summary for tickets/e-mails.
- **History:** every measurement is stored in a CSV file and can be shown again at any time.
- **iperf3 server mode:** one click turns this PC into the remote end for other computers. The server runs invisibly in the background, its messages appear in the log. The Windows firewall is checked first; if it blocks, NetSpeedCheck offers to create matching rules.
- **Command line:** automatable, e.g. for acceptance or before/after measurements with report and exit code.
- **Multilingual:** German, English, French, Spanish, Italian, Polish and Dutch built in. The language follows Windows automatically and can be set under *Settings → Language* or with `/lang=`. More languages via `lang\<code>.lng`.
- Runs **portable** (INI next to the program) or with data under `%APPDATA%`.

## Quick start

Download `NetSpeedCheck-<version>.zip` from the [releases page](https://github.com/fixsomebits/NetSpeedCheck/releases) and extract it anywhere, e.g. to `C:\Tools\NetSpeedCheck\` or a USB stick. iperf3 and DiskSpd are **not included** for licensing reasons – they are free downloads and only need to be copied once (step 1).

1. **Provide the tools**: the folders are already prepared (details in [tools/README.md](tools/README.md)).
   - `tools\iperf3\`: content of `iperf-<version>-win64.zip` (`iperf3.exe` + `cygwin1.dll`) from <https://github.com/ar51an/iperf3-win-builds/releases>. The variant **without** "auth" is sufficient.
   - `tools\diskspd\`: `diskspd.exe` from `DiskSpd.zip` (folder `amd64`) from <https://github.com/microsoft/diskspd/releases>
2. **Measure:** start NetSpeedCheck, enter the target (host name, IPv4 or IPv6 address) and the share on it (e.g. `data\test`) and click *Start measurement*. By default ping and the share test run.
3. **Optional – pure network throughput:** start `iperf3 -s` on the device (NAS, Linux server or second PC; on a PC the button *Start this PC as iperf3 server* is sufficient) and tick *Network throughput (iperf3, optional)* in NetSpeedCheck.

The detailed [manual](docs/Manual.md) describes all settings, the command line and troubleshooting. Background on measurement and rating is in [Methodology](docs/Methodology.md).

## Command line (example)

```bat
NetSpeedCheck.exe /host=nas01 /share=data\test /profile=quick /run /report=C:\Reports\nas01.html /exit
```

Exit codes: `0` = OK (also if no iperf3 server was reachable), `1` = at least one measurement failed, `2` = canceled, `3` = invalid input.

## Project structure

```
NetSpeedCheck.au3           main program (GUI)
include\
  NSC_Globals.au3           constants, data structures
  NSC_Util.au3              log, formatting, paths, Base64
  NSC_Settings.au3          INI settings, profiles, tool search
  NSC_NetInfo.au3           target (name/IPv4/IPv6), name resolution, UNC, local adapter, port test, ping
  NSC_Firewall.au3          checks the Windows firewall, creates rules for the iperf3 server
  NSC_IPerf.au3             iperf3 command line and JSON parsing
  NSC_DiskSpd.au3           DiskSpd command line and text parsing
  NSC_Runner.au3            non-blocking run control (queue)
  NSC_Rating.au3            rating, level, automatic notes
  NSC_Chart.au3             GDI+ chart
  NSC_Report.au3            HTML report, text summary
  NSC_History.au3           history / CSV
  NSC_Lang.au3              multilingual support (_T/_TF, language detection, lang\*.lng)
  NSC_LangData.au3          embedded languages (generated by _genlang.au3)
lang\                         language files (source of the embedded texts)
_genlang.au3                  generates include\NSC_LangData.au3 from lang\*.lng
_release.au3                  packaging: tests, compiling, release ZIP
resources\                    program icon
tools\iperf3\                 place for iperf3.exe + DLLs (not included in the repository)
tools\diskspd\                place for diskspd.exe (not included in the repository)
tests\                        self-test with sample outputs (runs without a network)
docs\                         manual and methodology in 7 languages, images
```

## Requirements

- Windows 10/11 (64-bit) or Windows Server 2016 or newer
- For measuring: iperf3 (3.8 or newer recommended) and DiskSpd (2.0.21 or newer)
- For compiling: AutoIt 3.3.16 or newer with SciTE4AutoIt3 (AutoIt3Wrapper)

## License

GPL-3.0-or-later with additional terms under section 7 of the GPL:
attribution of the author (7(b)) and marking of modified versions (7(c)).
An additional permission allows compiled programs to contain the AutoIt
runtime and the AutoIt standard include files.
See [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE) for the exact wording.

iperf3 (BSD-3-Clause, ESnet/LBNL), the Cygwin DLL (LGPL-3.0-or-later) and DiskSpd (Microsoft; source code MIT, binaries under the Microsoft license terms) are independent programs. They are not part of this repository and are only run as separate processes. They are not included in the release package and are downloaded by the user from their official sources.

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
