# strata-xtx

Strata für eine Radeon RX 7900 XTX unter Linux: liest Prompts 1,3- bis 2,1-mal so schnell wie das offizielle Release.

Teil von [Liberbench](https://github.com/faf-net/liberbench-ugreen-idx6011), dem Erfahrungsbericht über ein 125B-Modell auf einem UGREEN iDX6011 Pro mit dieser Karte im OCuLink-Dock.

[English version](README.md)

| Gegenüber dem Release 0.2.46, auf derselben Karte gemessen | Release | strata-xtx `0.2.46-xtx3` |
|---|---:|---:|
| Prompt mit 4.000 Token einlesen | 830 Token/s | **1.737 Token/s** |
| Prompt mit 32.000 Token einlesen | 2.259 Token/s | **3.256 Token/s** |
| Prompt mit 250.000 Token einlesen | 111 s | **79 s** |
| Schreiben im Chat | 83,9 Token/s | 82,7 Token/s |
| Schreiben im Agent-Test | 83,8 Token/s | 86,8 Token/s |
| Qualität (eigener Aufgabensatz, 102 Aufgaben) | nicht gemessen | 98 von 102, normal und mit Steuervektor |

Beide laufen mit `STRATA_ARENA_PIN_GIB=0`, das Release mit der Rechentabelle aus seinem Paket, dieser Bau mit einer selbst gemessenen. Mit meiner Tabelle liest auch das Release 16K und 32K rund 5 % schneller (1.993 und 2.379 Token/s), 4K gleich schnell.

**Stand 30.12.2026:** Der neueste Bau ist `0.2.46-xtx3` auf Strata v0.2.46 (Zweig `xtx-0.2.46`). Er läuft bei mir seit dem 30.12.2026, und ihn empfehle ich. Der Patch greift unverändert. Auf 0.2.37 und 0.2.42 schrieb dieser Bau langsamer als auf 0.2.35, weil Strata seit 0.2.37 unter Linux nur noch einen Teil des Modells fest im RAM bindet; `STRATA_ARENA_PIN_GIB=0` in der Laufkonfiguration behebt das. Was sich je Strata-Version für den Patch geändert hat, steht unter [Versionen](#versionen).

Für das schnelle Einlesen ist nichts einzuschalten: Die Engine erkennt die Karte und tut es selbst. `STRATA_GFX1100_DEFAULTS=0` stellt es ab, und meldet die Engine nicht-endliche Werte, startet der Server sie von selbst im exakten Modus neu. Ab 0.2.45 setze ich dazu drei Einstellungen in der Laufkonfiguration, zwei für das Tempo und eine für den freien RAM ([Einstellungen](#einstellungen)). Der Preis: Die Antworten sind nicht Bit für Bit dieselben wie beim Release, und die Karte zieht beim Einlesen 25 bis 30 W mehr (Einzelheiten unter „Was ich gemessen habe“).

**Die ganze Anlage mit allen Messungen und Diagrammen:** [faf.net/lokale-ki](https://faf.net/lokale-ki/) (English: [faf.net/local-ai](https://faf.net/local-ai/)).

Dies ist ein inoffizieller Ableger von [Strata](https://github.com/Niko1221/Strata) (MIT). Es ist kein Strata-Release, und Fragen dazu gehören hierher, nicht zum Original. Die Änderung umfasst 215 Zeilen in fünf Dateien und liegt als Patch und als fertiger Zweig je Strata-Version vor; v0.2.25 und v0.2.23 bis v0.2.15 lassen sich mit dem damaligen Patch weiter bauen (Zweige `xtx-0.2.25` und `xtx-0.2.23` bis `xtx-0.2.15`). Die Bauten heißen `<Strata-Release>-xtx<Patchstand>`; die Zahl hinter xtx steigt nur, wenn sich der Patch selbst ändert.

## Was er tut

Stratas Engine bringt eine Reihe von Schaltern (Umgebungsvariablen) für das Einlesen des Prompts mit, die auf dieser Kartengeneration ausgeschaltet sind, weil mehrere davon die Rundung ändern. Auf neueren Karten schaltet Strata vergleichbare von selbst ein. Dieser Bau tut dasselbe für einen Fall:

- Linux, genau eine sichtbare Grafikkarte, und diese ist eine eigenständige `gfx1100`-Karte (RX 7900 XTX oder XT).
- Dann gilt eine Tabelle mit 28 Schaltern der Engine. 27 davon setzt die Engine neu, einer (`PF_FUSED`) ist im Release schon an. Dazu darf ein bloßes `--prefill auto` Stücke bis 32.768 Token nehmen; ab 0.2.19 sorgt Stratas eigenes `STRATA_GFX11_CHUNK=1` in der Tabelle dafür, dass sein RAM-Wächter sie nicht wieder verkleinert.
- Alles andere läuft wie bisher: zwei Karten, jede andere Architektur, eine integrierte Grafik, Windows.
- Die Tabelle gehört nur zu Stratas Haupt-Engine. Die eigenen Engines für Tencent Hy4-Flash (`strata-hy4`, seit 0.2.18, [gemessen](https://github.com/faf-net/liberbench-ugreen-idx6011/blob/main/messen/daten/2026-11-22-hy4-flash/README.de.md)) und Inkling 2 Mini (`strata-inkling`, seit 0.2.19) lesen keinen dieser Schalter; an ihnen ändert dieser Bau also nichts.

Dazu kommt:

- **Eigene Schalter haben Vorrang.** Ein Schalter, den man selbst setzt, wird nie überschrieben, gleich mit welchem Wert.
- **Abschalten.** `STRATA_GFX1100_DEFAULTS=0` schaltet die ganze Tabelle ab und mit ihr die Regel für die Stückgröße.
- **Neustart bei Rechenfehlern (Selbstrettung).** Meldet die Engine nicht-endliche Werte und hilft Stratas eigener zweiter Versuch nicht, startet der Server die Engine einmal ohne die Tabelle (und ab 0.2.19 ohne Stratas eigene RDNA3-Voreinstellungen, `STRATA_GFX11_DEFAULTS=0`) neu und läuft im langsameren, exakten Modus weiter. Die Anfrage, die das auslöst, endet selbst mit einem Fehler (HTTP 503); die folgenden werden beantwortet. `STRATA_GFX1100_RESCUE=0` im `env` der Laufkonfiguration schaltet diesen Neustart ab.

Die Engine schreibt beim Start eine Zeile mit dem Namen des Baus (`0.2.46-xtx3`) und eine Zeile mit den Schaltern, die sie gesetzt hat. Ein Protokoll sagt damit immer, was gelaufen ist. `strata --version` bleibt unverändert.

## Was ich gemessen habe

Hardware: RX 7900 XTX in einem OCuLink-x4-Dock an einer UGREEN iDX6011 Pro (62 GiB RAM), Karte bei voller Leistung (so messe ich seit 0.2.35; im Betrieb läuft sie in meiner leisen Einstellung). Modell: Qwen3.8-Flash-Next IQ3_XXS, einmal unverändert und einmal als Variante mit Steuervektor und Bildeingang. Alle Werte sind am 30.12.2026 auf Strata 0.2.46 (`0.2.46-xtx3`) gemessen, wo nichts anderes dabeisteht; der Aufbau ist in [Liberbench](https://github.com/faf-net/liberbench-ugreen-idx6011) beschrieben.

Einlesen eines frischen Prompts in Token je Sekunde (Median aus zwei bis drei Läufen):

| Prompt-Token | Normales Modell | Mit Steuervektor | Dauer, normales Modell |
|---|---:|---:|---:|
| 4.069 | 1.651 | 1.504 | 2,5 s |
| 16.251 | 2.492 | 2.311 | 6,5 s |
| 65.119 | 3.462 | 3.428 | 18,8 s |
| 129.852 | 3.430 | 3.512 | 37,9 s |
| 248.137 | 3.202 | 3.329 | 77,5 s |

Gegen das unveränderte Release 0.2.46, im Wechsel gemessen (Stratas `tools/strata_bench.py --long`, drei Runden, jede Engine frisch geladen, normales Modell):

| Median | Release 0.2.46 | Dieser Bau |
|---|---:|---:|
| Prompt 4K, Token/s | 830 | 1.737 |
| Prompt 16K, Token/s | 1.897 | 2.499 |
| Prompt 32K, Token/s | 2.259 | 3.256 |
| Schreiben im Chat, Token/s | 83,9 | 82,7 |
| Schreiben im Agent-Test, Token/s | 83,8 | 86,8 |

- **Der Unterschied kommt aus der Schaltertabelle im Code.** Derselbe Bau mit `STRATA_GFX1100_DEFAULTS=0` liest 16K mit 1.891 bis 1.910 Token je Sekunde und 58K mit 2.282 bis 2.356, also wie das Release; mit der Tabelle liest dasselbe normale Modell 16K mit 2.485 bis 2.534 und 58K mit 3.355 bis 3.516 (derselbe Bau, derselbe Tag). Die Rechentabelle bringt dem Release bei 16K und 32K rund 5 % und bei 4K nichts. Mit derselben Tabelle auf beiden Seiten liest dieser Bau 4K / 16K / 32K um 108 / 25 / 37 % schneller.
- **Ein Prompt von 250.000 Token:** 79 s mit diesem Bau, 111 s auf dem unveränderten Release (0.2.20: 175 s); bei 128.000 Token 34 gegen 51 s. Der Prompt des Aufgabensatzes mit 247.954 Token brauchte 72,3 bis 74,1 s (beide Modelle). Die im Prompt versteckte Zahl wurde jedes Mal gefunden.
- **Schreiben:** Im Chat schreibt dieser Bau mit 82,7 und das Release mit 83,9 Token/s, im Agentenlauf mit 86,8 gegen 83,8. Die einzelnen Läufe streuen stärker, als diese Werte auseinanderliegen. Direkt gegeneinander gemessen schreibt `0.2.45-xtx3` im Chat mit 79,0 statt 76,0 (mit Steuervektor) und 82,9 statt 78,8 Token je Sekunde (normal) bei `0.2.35-xtx3`; `0.2.46-xtx3` ist so schnell wie `0.2.45-xtx3`. Nach langen Prompts schreibt er mit 62 bis 68 Token je Sekunde.
- **Qualität:** Mein Aufgabensatz ergibt auf 0.2.46 mit beiden Modellen 98 von 102, auf 0.2.37 96 mit dem normalen Modell und 98 mit Steuervektor, auf 0.2.35 98 und 97, auf 0.2.34 mit beiden 98, auf 0.2.31 bis 0.2.33 waren es 97. Auf 0.2.30 waren es in sechs Läufen am selben Tag 96 bis 97 (normal) und 96 bis 98 (mit Steuervektor); zwischen zwei Läufen kippten bis zu drei Aufgaben, auch bei Temperatur 0. Auf den Bauten von 0.2.15 bis 0.2.46 lagen beide Modelle zwischen 95 und 98. Diese Zahlen sind am 03.12.2026 neu bewertet, weil die Prüfung richtige Antworten „gibt es nicht“ übersehen hatte ([Einzelheiten](https://github.com/faf-net/liberbench-ugreen-idx6011/blob/main/docs/releases.de.md#korrektur-03122026-aufgabensatz-neu-bewertet)). Auf dem unveränderten Release 0.2.16 war es dasselbe wie auf diesem Bau: Einzelne Aufgaben besteht das Modell mal ja, mal nein, auf beiden Fassungen (je fünfmal wiederholt). Einen Unterschied von wenigen Punkten kann ein Satz von 102 Aufgaben allerdings nicht zeigen; ein größerer gepaarter Vergleich mit dem Release steht noch aus.
- **Dauerlauf:** 90 Minuten gemischte Anfragen auf dem Modell mit Steuervektor: 1.092 Anfragen, keine fehlgeschlagen, 156 von 156 versteckten Zahlen gefunden, kein nicht-endlicher Wert im Engine-Protokoll, verfügbarer RAM nie unter 6,3 GiB.
- **Selbstrettung:** Mit Stratas eingebauter Fehlerinjektion endete die auslösende Anfrage mit einem Fehler (HTTP 503), der Server startete die Engine einmal ohne die Tabelle neu und beantwortete die folgenden Anfragen, auf 0.2.17 mit beiden Modellen, auf 0.2.18 bis 0.2.46 mit dem Modell mit Steuervektor. Ein Prompt von 16K wurde danach mit rund 1.130 bis 1.360 Token je Sekunde gelesen, also im langsamen Modus, und die Zahl gefunden.
- **Strom:** Beim Einlesen zieht die Karte mit der Tabelle 25 bis 30 W mehr (292 bis 300 W gegen 267 bis 270 W, am 18.11.2026 gegen das Release 0.2.14 gemessen). Weil das Einlesen halb so lange dauert, ist die Energie je gelesenem Token trotzdem rund halb so hoch: 0,032 bis 0,047 gegen 0,070 bis 0,087 Wh je 1.000 Token (0,040 beim Modell mit Steuervektor auf 0.2.34, 0,035 beim normalen). Beim Schreiben ist die Leistung gleich.
- **Preis:** Die Antworten sind nicht Bit für Bit gleich wie ohne die Tabelle. Dazu kommen rund 0,6 GiB mehr Arbeitsspeicher nach dem Laden; das habe ich am 18.11.2026 mit denselben Schaltern auf dem Release 0.2.14 gemessen und auf späteren Versionen nicht neu aufgeschlüsselt.

Nicht gemessen habe ich: die RX 7900 XT, eine Karte in einem vollen PCIe-x16-Steckplatz, ein anderes Modell oder Quant, Windows.

## Versionen

| Strata | Bau | Was sich für den Patch geändert hat |
|---|---|---|
| 0.2.46 | `0.2.46-xtx3` | Patch unverändert. Neues Paket der Haupt-Engine für diese Karte (Engine und Control 0.1.98); laut Release-Notes sind die Linux-Pakete für AMD-Karten neu gepackt, das behebt einen Absturz beim Start von 0.2.45. Der Eigenbau liest 4K / 16K / 32K mit 1.737 / 2.499 / 3.256 Token pro Sekunde gegen 830 / 1.897 / 2.259 beim Release und schreibt im Chat mit 82,7 gegen 83,9. In Betrieb seit dem 30.12.2026, 16:47 Uhr ([Einzelheiten](https://github.com/faf-net/liberbench-ugreen-idx6011/blob/main/docs/releases.de.md)). Auf 0.2.45 lief `0.2.45-xtx3` am 29. und 30.12.2026 im Betrieb; als Zweig gibt es ihn nicht, weil der Bau dieselbe fehlerhafte Bibliothek enthält wie das Paket. 0.2.43 und 0.2.44 habe ich nicht gebaut. |
| 0.2.42 | `0.2.42-xtx3` | Patch unverändert. Ein neues Paket der Haupt-Engine für diese Karte (Engine und Control 0.1.94). Der Eigenbau liest 4K / 16K / 32K mit 1.567 / 2.428 / 3.248 Token pro Sekunde gegen 772 / 1.928 / 2.371 beim Release und schreibt im Chat mit 73,1 gegen 74,8. Direkt gegen `0.2.35-xtx3` schreibt er im Chat mit 70,1 statt 77,3 (mit Steuervektor) und 71,9 statt 81,4 (normal). Ursache: Seit 0.2.37 bindet Strata höchstens 85 % der Kernel-Grenze `ttm.pages_limit`; mit `STRATA_ARENA_PIN_GIB=0` schreibt er in einem kürzeren Test mit 80,2 statt 73,8 (mit Steuervektor) und 77,3 statt 71,8 (normal). In Betrieb am 25.12.2026 von 03:22 bis 11:58 Uhr, dann zurück auf `0.2.35-xtx3` ([Einzelheiten](https://github.com/faf-net/liberbench-ugreen-idx6011/blob/main/docs/releases.de.md)). 0.2.41 habe ich nicht gebaut. |
| 0.2.39 | `0.2.39-xtx3` | Patch unverändert. Ein neues Paket der Haupt-Engine für diese Karte (Engine und Control 0.1.91). Der Eigenbau liest 4K / 16K / 32K mit 1.582 / 2.433 / 3.269 Token pro Sekunde gegen 777 / 1.934 / 2.365 beim Release, schreibt im Chat aber mit 73,6 statt 79,3, und mit Steuervektor schwankt das Schreibtempo von Ladung zu Ladung (58 bis 72; das Release-Paket schwankt genauso). Meine Release-Kette hat am 23.12.2026 deshalb nicht umgestellt, in Betrieb bleibt `0.2.35-xtx3` ([Einzelheiten](https://github.com/faf-net/liberbench-ugreen-idx6011/blob/main/docs/releases.de.md)). 0.2.38 habe ich nicht gebaut; 0.2.40 behält diese Engine. |
| 0.2.37 | `0.2.37-xtx3` | Patch unverändert. Kein neues Paket der Haupt-Engine für diese Karte: Das Release läuft hier mit der Engine 0.1.84 aus 0.2.34 (Control 0.1.89); der Eigenbau übersetzt den Quelltext von 0.2.37 mit der Engine 0.1.89. Er schreibt im Chat 5 bis 8 % langsamer als `0.2.35-xtx3`; zur Ursache siehe 0.2.42. Schwerpunkt der Release-Notes ist Qwen4 (`strata-q4-lite` 0.1.89), für dieses Modell nichts. Meine Release-Kette hat ihn geprüft und am 22.12.2026 um 07:11 Uhr umgestellt; am selben Tag um 14:47 Uhr bin ich auf `0.2.35-xtx3` zurückgegangen ([Einzelheiten](https://github.com/faf-net/liberbench-ugreen-idx6011/blob/main/docs/releases.de.md)). 0.2.36 habe ich nicht gebaut. |
| 0.2.35 | `0.2.35-xtx3` | Patch unverändert. Kein neues Paket der Haupt-Engine für diese Karte: Das Release läuft hier mit der Engine 0.1.84 aus 0.2.34 (Control 0.1.85); der Eigenbau übersetzt den Quelltext von 0.2.35 mit der Engine 0.1.85 und ist so schnell wie auf 0.2.34. Schwerpunkt der Release-Notes ist Qwen4 (`strata-q4-lite` 0.1.85), für dieses Modell nichts. Ab dieser Version messe ich bei voller Leistung der Karte. Meine Release-Kette hat ihn geprüft und am 19.12.2026 um 19:39 Uhr umgestellt ([Einzelheiten](https://github.com/faf-net/liberbench-ugreen-idx6011/blob/main/docs/releases.de.md)). |
| 0.2.34 | `0.2.34-xtx3` | Patch unverändert. Wieder ein neues Paket der Haupt-Engine für diese Karte (Engine 0.1.84 mit Control 0.1.84); laut Release-Notes schneller auf der RX-7900-Klasse, hier lesen Release und Eigenbau so schnell wie mit 0.2.33. Daneben Qwen4 auf der Haupt-Engine auf jeder AMD-Karte und die Radeon 890M, für dieses Modell nichts. Meine Release-Kette hat ihn geprüft und am 18.12.2026 um 15:16 Uhr umgestellt ([Einzelheiten](https://github.com/faf-net/liberbench-ugreen-idx6011/blob/main/docs/releases.de.md)). |
| 0.2.33 | `0.2.33-xtx3` | Patch unverändert. Wieder ein neues Paket der Haupt-Engine für diese Karte (Engine 0.1.83 mit Control 0.1.83), aus dem Quelltext von 0.2.33 gebaut; auf dieser Karte gleich schnell. Schwerpunkt der Release-Notes ist Qwen4-35B-A3B auf der Haupt-Engine auch auf AMD-Karten und DFlash2 für Qwen4, für dieses Modell nichts. Meine Release-Kette hat ihn geprüft und am 16.12.2026 um 20:13 Uhr selbst umgestellt ([Einzelheiten](https://github.com/faf-net/liberbench-ugreen-idx6011/blob/main/docs/releases.de.md)). |
| 0.2.32 | `0.2.32-xtx3` | Patch unverändert. Erstmals seit 0.2.25 ein neues Paket der Haupt-Engine für diese Karte (Engine 0.1.81 mit Control 0.1.82), laut Release-Notes aus dem Quelltext von 0.2.32 neu gebaut; auf dieser Karte gleich schnell wie die alte Engine. Daneben K-Quant-Fassungen von Qwen4-35B-A3B, Qwen4 auf der Haupt-Engine (NVIDIA, Intel, Mac), eigene Kernels für die R9700 und Einstellungen für RX-6000-Karten. Meine Release-Kette hat ihn geprüft und am 16.12.2026 um 03:48 Uhr umgestellt ([Einzelheiten](https://github.com/faf-net/liberbench-ugreen-idx6011/blob/main/docs/releases.de.md)). |
| 0.2.31 | `0.2.31-xtx3` | Patch unverändert. Das Release hat wieder kein Paket der Haupt-Engine für diese Karte (Engine 0.1.73 mit Control 0.1.80); neu sind eine Korrektur für das Update auf die Modelldateien v3, schnellere Engine-Downloads, ModelScope als zweite Download-Quelle, weitere Qwen4-Fassungen und Korrekturen am Bildeingang der schlanken Qwen4-Engine, für dieses Modell nichts. Meine Release-Kette hat ihn geprüft und am 14.12.2026 um 16:41 Uhr selbst umgestellt ([Einzelheiten](https://github.com/faf-net/liberbench-ugreen-idx6011/blob/main/docs/releases.de.md)). |
| 0.2.30 | `0.2.30-xtx3` | Patch unverändert. Das Release hat wieder kein Paket der Haupt-Engine für diese Karte (Engine 0.1.73 mit Control 0.1.79); neu sind Modelldateien v3 für Qwen4-35B-A3B, die Haupt-Engine als Standardweg, wenn eine Stufe nicht auf die Karte passt (NVIDIA, Intel), Pakete 0.1.79 der schlanken Qwen4-Engine, eine Start-Korrektur für AMD bei `--kv-grow` und Korrekturen an App und Terminal, für dieses Modell nichts. Meine Release-Kette hat ihn geprüft und am 13.12.2026 um 02:10 Uhr selbst umgestellt, ohne dass ich eingriff ([Einzelheiten](https://github.com/faf-net/liberbench-ugreen-idx6011/blob/main/docs/releases.de.md)). |
| 0.2.29 | `0.2.29-xtx3` | Patch unverändert. Das Release hat wieder kein Engine-Paket für diese Karte (Engine 0.1.73 mit Control 0.1.77); neu sind eine aktualisierte MTP-Schicht für Qwen4-35B-A3B, DFlash2 für NVIDIA und Korrekturen an der App, für dieses Modell nichts. Meine Release-Kette hat ihn geprüft und selbst umgestellt; im Vergleichsblock schrieb keine der 16 Ladungen dieses Baus langsamer, eine der 10 Ladungen des Pakets 0.2.29 schon ([Einzelheiten](https://github.com/faf-net/liberbench-ugreen-idx6011/blob/main/docs/releases.de.md)). |
| 0.2.28 | `0.2.28-xtx3` | Patch unverändert. Das Release enthält kein Engine-Paket für diese Karte; als Release habe ich das Engine-Paket von 0.2.25 (Engine 0.1.73) mit Control 0.1.75.0 gemessen, dieser Bau übersetzt den Quelltext von 0.2.28. Neu sind ein Download-Dienst, eigene Modelldateien und Änderungen für Qwen4, für dieses Modell nichts. Im ersten Vergleichsblock schrieb die Variante mit Steuervektor in zwei von vier Ladungen langsamer (56,8 und 59,8 statt rund 68 Token/s), das unveränderte Paket 0.2.27 im selben Lauf in drei von vier; in der Wiederholung 40 Minuten später schrieb keine der 10 Ladungen dieses Baus langsamer ([Einzelheiten](https://github.com/faf-net/liberbench-ugreen-idx6011/blob/main/docs/releases.de.md)). |
| 0.2.27 | `0.2.27-xtx3`, nicht in `main` | Patch unverändert, alle Prüfungen bestanden. Nicht übernommen, weil im Vergleichsblock bei beiden Modellen je zwei Ladungen langsamer schrieben; am selben Tag kam 0.2.28. |
| 0.2.25 | `0.2.25-xtx3` | Patch unverändert. Das Release bringt Neues für Ling, Intel-Karten und Inkling, für diese Karte nichts. In meinem Vergleichsblock (je 10 Ladungen des Pakets 0.2.24, des Pakets 0.2.25 und dieses Baus) schrieb keine Ladung von 0.2.25 langsamer; anderswo zeigten sich langsame Ladungen weiter, auf drei Engine-Versionen, Ursache offen ([Einzelheiten](https://github.com/faf-net/liberbench-ugreen-idx6011/blob/main/docs/releases.de.md)). |
| 0.2.24 | `0.2.24-xtx3`, nicht in `main` | Patch unverändert, alle Prüfungen bestanden, drei Stunden in Betrieb. Zurückgenommen, weil die Engine 0.1.72 in etwa jeder sechsten Ladung 14 bis 24 % langsamer schreibt; das trifft auch das unveränderte Release-Paket, die Ursache liegt also nicht im Patch. |
| 0.2.23 | `0.2.23-xtx3` | Patch unverändert. Strata liefert für Linux kein neues Engine-Paket; dieser Bau übersetzt den neuen Quelltext (Engine 0.1.70). Die neuen 4-Zeilen-Kernel der Experten auf der CPU ([#7075](https://github.com/Niko1221/Strata/issues/7075)) ändern auf meiner Maschine nichts Messbares. |
| 0.2.22 | `0.2.22-xtx3` | Patch unverändert. Control gibt einer Anfrage ohne Sampling-Angabe wieder das Sampling der Modellkarte ([#7070](https://github.com/Niko1221/Strata/issues/7070)), bei Flash-Next Temperatur 1,0 statt greedy. Wer weiter greedy antworten lassen will, trägt `"sampling": {"temperature": 0}` in die Laufkonfiguration ein. |
| 0.2.21 | `0.2.21-xtx3` | Patch unverändert. Das Release lockert seinen RAM-Wächter ([#6687](https://github.com/Niko1221/Strata/issues/6687)) und liest in Stücken von 16K statt 8K; der Vorsprung schrumpft vom rund Doppelten auf das 1,3- bis 1,9-Fache. Folgeanfragen eines Agenten gegen die Stream-Schwelle gemessen, die Grenze bleibt bei 4.096. |
| 0.2.20 | `0.2.20-xtx3` | Patch unverändert. CPU-Anteil bei kurzen Prompts neu gemessen, die Tabelle bleibt, wie sie ist. |
| 0.2.19 | `0.2.19-xtx3` | Stratas neue Voreinstellungen für RDNA3 bringen einen RAM-Wächter ([#2090](https://github.com/Niko1221/Strata/issues/2090)) mit, der die Prompt-Stücke auf einer Maschine mit 64 GB klein hält: Der bisherige Patch las 58K nur noch mit 1.497 statt 3.206 Token/s. Seitdem trägt die Tabelle Stratas eigenen Schalter `STRATA_GFX11_CHUNK=1` und liest 58K mit 3.433, und jede Prüfung liest die Stückgröße aus dem Engine-Log. |
| 0.2.17, 0.2.18 | `xtx-2` | Einlesepuffer 384 statt 192 |
| 0.2.15, 0.2.16 | `xtx-1` | erster Bau; mit 0.2.16 zogen die Ordner im Quelltext um, und Bauoptionen entfielen |

Messungen, Tabellen und Rohdaten zu jeder Version stehen im Repository der Anlage: [docs/releases.de.md](https://github.com/faf-net/liberbench-ugreen-idx6011/blob/main/docs/releases.de.md).

## Einstellungen

Ab Strata 0.2.45 stehen bei mir drei Einstellungen im `env` der Laufkonfiguration (Dateien: [`konfig/strata-xtx-0.2.46/`](https://github.com/faf-net/liberbench-ugreen-idx6011/blob/main/konfig/strata-xtx-0.2.46/)):

| Einstellung | Wirkung | Vorsicht |
|---|---|---|
| `STRATA_ARENA_PIN_GIB=0` | bindet alle Modelldaten fest im RAM; ohne sie schreibt der Bau langsamer | hebt einen Schutz vor Hängern auf ([#11607](https://github.com/Niko1221/Strata/issues/11607)); vorher prüfen, wie viel RAM bei langen Prompts frei bleibt |
| `STRATA_HIPBLASLT_TUNING=<datei>` | Rechentabelle, die zur hipBLASLt-Bibliothek passt | die Datei aus dem Paket 0.2.46 trifft auf dieser Karte keine der 8 benötigten Rechenformen; mit Stratas `tools/hip/tune_hipblaslt` ist eine eigene in unter einer Minute gemessen |
| `STRATA_KV_AUTO_RESIDENT=0` | nur mit Steuervektor: hält den Gesprächsspeicher auf der Karte | sonst bleiben bei langen Prompts weniger als 4 GiB RAM frei (62 GiB insgesamt) |

## Die Schalter

`patch/gfx1100_defaults.cpp` ist die Tabelle. Ohne die Vorsilbe `STRATA_`:

- Aufmerksamkeit und Blockauswahl des Prompts auf den Matrixkernen: `HIP_WMMA`, `SELECT_WMMA`, `PA_FAST`
- Experten und Projektionen des Prompts: `PF_FUSED`, `PF_GEMM`, `PF_PAD`, `PF_F16=2`, `PF_HCDOWN`, `HC_UPMIX`, `QFUSE`, `FUSE_CONVAB`, `CVEC_FUSE`
- Die Rekurrenz des Prompts: `GDN_CHUNKED`, `GDN_HEAD`, `GDN_PP`, `GDN_CONVL2`, `GDN_NOY`
- Arbeitsteilung und Puffer: `PREFILL_CPU_SHARE=0.6`, `PREFILL_CPU_SHARE_MAX=4096`, `PREFILL_RING=384`, `STAGER_RING=64`, `KV_HOST_DMA`, `ADAPT_OVERLAP`, `SH_STREAM=0`
- Das Fenster beim Schreiben: `QSA_ROWS`, `VERIFY_QDEDUP`, `HEAD_MIX_MULTI`
- Stratas eigene Obergrenze der Stückgröße für RDNA3 (ab 0.2.19): `GFX11_CHUNK=1`

Jeder davon steckt in der unveränderten Engine. Stratas Dokumentation beschreibt einen Teil; zugesichert ist keiner. Ein Release kann einen umbenennen oder streichen, und die Engine ignoriert einen unbekannten Namen stillschweigend. Deshalb teste ich jede neue Version, bevor ich sie nutze.

## Bauen

Nötig sind Docker, ein Klon von Strata und die beiden Release-Pakete derselben Version (Engine `…-linux-x86_64-hip-rx7900` und Control), entpackt nach `<paket>/engine` und `<paket>/control`. Die gebaute Engine liegt neben den ROCm-Bibliotheken des Release-Pakets.

```sh
git clone https://github.com/Niko1221/Strata.git
docker build -t strata-bau:rocm-7.10 -f bau/Dockerfile Strata/terminal
python3 xtx_bauen.py v0.2.46 --quelle Strata --paket <paket> --ziel <ausgabe>
```

Das Ergebnis sind `<ausgabe>/engine` und `<ausgabe>/control`, zu verwenden wie die Release-Pakete. `xtx_bauen.py` legt im Klon den Zweig `xtx-<version>` an und schreibt den Patch dort als Commit hinein; Git braucht dafür im Klon einen Namen und eine E-Mail-Adresse (`git config user.name`, `user.email`). Für v0.2.28 gibt es kein Paket `hip-rx7900`: Als `<paket>` dient dann ein Ordner mit `engine/` aus dem Paket von v0.2.25 (`strata-engine-0.1.73-linux-x86_64-hip-rx7900.tar.gz`) und `control/` aus `strata-control-0.1.75.0-linux-x86_64.tar.gz` von v0.2.28; die Engine selbst baut `xtx_bauen.py` ohnehin neu. (Für v0.2.23 war es ebenso, mit dem Paket von v0.2.22.) Die Zweige `xtx-0.2.28`, `xtx-0.2.25` und `xtx-0.2.23` bis `xtx-0.2.15` dieses Repositorys sind der gepatchte Quelltext, falls man lieber den liest oder baut.

Seit v0.2.16 hat Strata eine neue Ordnerstruktur: Die Engine liegt unter `engine/`, der Server unter `terminal/`. `patch/anwenden.py`, `bau/bauen.sh` und `xtx_bauen.py` erkennen beide Strukturen selbst. Nur das Bau-Image braucht den richtigen Ordner, weil es Stratas `requirements.txt` einliest: ab v0.2.16 `Strata/terminal`, bis v0.2.15 `Strata`. Das Image enthält nur Werkzeuge und lässt sich für beide Versionen verwenden.

## Eine neue Strata-Version

```sh
python3 xtx_bauen.py v<neu> --quelle Strata --paket <paket-neu> --ziel <ausgabe>
```

`patch/anwenden.py` setzt die Änderung an Ankerzeilen des Originals ein. Fehlt ein Anker im neuen Quelltext, bricht es ab und nennt ihn, statt halb zu patchen, und es wird nichts gebaut.

Ein Release kann mehr ändern als Ankerzeilen. Mit v0.2.16 sind die Ordner umgezogen, und Bauoptionen sind entfallen; beides musste ich im Bauskript nachziehen. Nach jedem Wechsel messe ich deshalb neu, bevor ich den Bau nutze: Tempo mit und ohne Tabelle, den Aufgabensatz mit beiden Modellen, die Selbstrettung mit dem Modell mit Steuervektor, dazu einen Dauerlauf. Warum, zeigt v0.2.19: Der Patch ließ sich sauber anwenden, und der Bau bestand seine schnellen Prüfungen, las lange Prompts aber nur mit halbem Tempo. Erst der Vergleich mit dem laufenden Bau hat das gezeigt.

## Aufbau

| Pfad | Inhalt |
|---|---|
| `patch/` | die beiden neuen Quelldateien und `anwenden.py`, das sie in einen Strata-Quelltext einsetzt |
| `bau/` | Bau-Image und Bauskript (ROCm-7.10-Wheels für gfx110X) |
| `xtx_bauen.py` | holen, patchen, bauen, zusammenstellen |
| Zweig `xtx-<version>` | Strata am Tag `v<version>` mit eingesetztem Patch |

## Lizenz

MIT, wie Strata. Strata ist das Werk von Niko1221 und den Strata-Mitwirkenden; siehe `LICENSE`.
