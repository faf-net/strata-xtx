# strata-xtx

Strata für eine Radeon RX 7900 XTX unter Linux: liest Prompts 1,3- bis 2,0-mal so schnell wie das offizielle Release, ohne einen einzigen Schalter in der Laufkonfiguration.

[English version](README.md)

| Gegenüber dem Release 0.2.23, auf derselben Karte gemessen | Release | strata-xtx `0.2.23-xtx3` |
|---|---:|---:|
| Prompt mit 4.000 Token einlesen | 846 Token/s | **1.693 Token/s** |
| Prompt mit 32.000 Token einlesen | 2.428 Token/s | **3.243 Token/s** |
| Prompt mit 250.000 Token einlesen | 104 s¹ | **76 s** |
| Schreiben im Chat | 71,3 Token/s | 81,8 Token/s |
| Schreiben im Agent-Test | 80,9 Token/s | 83,6 Token/s |
| Qualität (eigener Aufgabensatz, 102 Aufgaben) | gleich | gleich |

¹ Auf 0.2.22 gemessen: 0.2.23 bringt für Linux kein neues Engine-Paket, das Release läuft hier mit derselben Engine 0.1.69.

**Stand 02.12.2026:** Aktuell ist `0.2.23-xtx3` auf Strata v0.2.23 (Zweig `xtx-0.2.23`). Der Patch greift auch auf 0.2.24 unverändert. Weil dessen Engine 0.1.72 in etwa jeder sechsten Ladung langsamer schreibt, auch im unveränderten Release-Paket, bleibe ich vorerst bei 0.2.23 und baue keinen Zweig für 0.2.24 in `main` ein. Was sich je Strata-Version für den Patch geändert hat, steht unter [Versionen](#versionen).

Einzustellen ist nichts: Die Engine erkennt die Karte und schaltet die Beschleunigung selbst ein. Ein Schalter stellt sie ab, und meldet die Engine nicht-endliche Werte, startet der Server sie von selbst im exakten Modus neu. Der Preis: Die Antworten sind nicht Bit für Bit dieselben wie beim Release, und die Karte zieht beim Einlesen 25 bis 30 W mehr (Einzelheiten unter „Was ich gemessen habe“).

**Die ganze Anlage mit allen Messungen und Diagrammen:** [faf.net/lokale-ki](https://faf.net/lokale-ki/) (English: [faf.net/local-ai](https://faf.net/local-ai/)).

Dies ist ein inoffizieller Ableger von [Strata](https://github.com/Niko1221/Strata) (MIT). Es ist kein Strata-Release, und Fragen dazu gehören hierher, nicht zum Original. Die Änderung umfasst 215 Zeilen in fünf Dateien und liegt als Patch und als fertiger Zweig je Strata-Version vor; v0.2.22 bis v0.2.15 lassen sich mit dem damaligen Patch weiter bauen (Zweige `xtx-0.2.22` bis `xtx-0.2.15`). Die Bauten heißen `<Strata-Release>-xtx<Patchstand>`; die Zahl hinter xtx steigt nur, wenn sich der Patch selbst ändert.

## Was er tut

Stratas Engine bringt eine Reihe von Schaltern (Umgebungsvariablen) für das Einlesen des Prompts mit, die auf dieser Kartengeneration ausgeschaltet sind, weil mehrere davon die Rundung ändern. Auf neueren Karten schaltet Strata vergleichbare von selbst ein. Dieser Bau tut dasselbe für einen Fall:

- Linux, genau eine sichtbare Grafikkarte, und diese ist eine eigenständige `gfx1100`-Karte (RX 7900 XTX oder XT).
- Dann gilt eine Tabelle mit 28 Schaltern der Engine. 27 davon setzt die Engine neu, einer (`PF_FUSED`) ist im Release schon an. Dazu darf ein bloßes `--prefill auto` Stücke bis 32.768 Token nehmen; ab 0.2.19 sorgt Stratas eigenes `STRATA_GFX11_CHUNK=1` in der Tabelle dafür, dass sein RAM-Wächter sie nicht wieder verkleinert.
- Alles andere läuft wie bisher: zwei Karten, jede andere Architektur, eine integrierte Grafik, Windows.
- Die Tabelle gehört nur zu Stratas Haupt-Engine. Die eigenen Engines für Tencent Hy4-Flash (`strata-hy4`, seit 0.2.18, [gemessen](https://github.com/faf-net/ugreen-idx6011-egpu-llm/blob/main/messen/daten/2026-11-22-hy4-flash/README.de.md)) und Inkling 2 Mini (`strata-inkling`, seit 0.2.19) lesen keinen dieser Schalter; an ihnen ändert dieser Bau also nichts.

Dazu kommt:

- **Eigene Schalter haben Vorrang.** Ein Schalter, den man selbst setzt, wird nie überschrieben, gleich mit welchem Wert.
- **Abschalten.** `STRATA_GFX1100_DEFAULTS=0` schaltet die ganze Tabelle ab und mit ihr die Regel für die Stückgröße.
- **Neustart bei Rechenfehlern (Selbstrettung).** Meldet die Engine nicht-endliche Werte und hilft Stratas eigener zweiter Versuch nicht, startet der Server die Engine einmal ohne die Tabelle (und ab 0.2.19 ohne Stratas eigene RDNA3-Voreinstellungen, `STRATA_GFX11_DEFAULTS=0`) neu und läuft im langsameren, exakten Modus weiter. Die Anfrage, die das auslöst, endet selbst mit einem Fehler (HTTP 503); die folgenden werden beantwortet. `STRATA_GFX1100_RESCUE=0` im `env` der Laufkonfiguration schaltet diesen Neustart ab.

Die Engine schreibt beim Start eine Zeile mit dem Namen des Baus (`0.2.23-xtx3`) und eine Zeile mit den Schaltern, die sie gesetzt hat. Ein Protokoll sagt damit immer, was gelaufen ist. `strata --version` bleibt unverändert.

## Was ich gemessen habe

Hardware: RX 7900 XTX in einem OCuLink-x4-Dock an einer UGREEN iDX6011 Pro (62 GiB RAM), Karte in meiner leisen Leistungseinstellung. Modell: Qwen3.8-Flash-Next IQ3_XXS, einmal unverändert und einmal als Variante mit Steuervektor und Bildeingang. Alle Werte sind am 28. und 29.11.2026 auf Strata 0.2.23 (`0.2.23-xtx3`) gemessen, wo nichts anderes dabeisteht; der Aufbau ist in [ugreen-idx6011-egpu-llm](https://github.com/faf-net/ugreen-idx6011-egpu-llm) beschrieben.

Einlesen eines frischen Prompts in Token je Sekunde (Median aus zwei bis drei Läufen):

| Prompt-Token | Normales Modell | Mit Steuervektor | Dauer, normales Modell |
|---|---:|---:|---:|
| 4.077 | 1.554 | 1.518 | 2,6 s |
| 16.254 | 2.539 | 2.394 | 6,4 s |
| 65.025 | 3.545 | 3.509 | 18,3 s |
| 130.026 | 3.536 | 3.458 | 36,8 s |
| 248.054 | 3.294 | 3.373 | 75,3 s |

Bei 128K las das Modell mit Steuervektor einmal nur 2.860 Token je Sekunde. Langsame Ausreißer wiederhole ich: Drei weitere Läufe lasen 3.558, 3.532 und 3.457; die Tabelle zeigt den Median aller fünf.

Gegen das unveränderte Release 0.2.23, im Wechsel gemessen (Stratas `tools/strata_bench.py --long`, drei Runden, jede Engine frisch geladen, normales Modell):

| Median | Release 0.2.23 | Dieser Bau |
|---|---:|---:|
| Prompt 4K, Token/s | 846 | 1.693 |
| Prompt 16K, Token/s | 2.008 | 2.544 |
| Prompt 32K, Token/s | 2.428 | 3.243 |
| Schreiben im Chat, Token/s | 71,3 | 81,8 |
| Schreiben im Agent-Test, Token/s | 80,9 | 83,6 |

- **Die Tabelle ist der ganze Unterschied.** Derselbe Bau mit `STRATA_GFX1100_DEFAULTS=0` liest 16K mit 2.001 bis 2.015 Token je Sekunde, also wie das Release in Stücken von 16K; 58K in drei von sechs Ladungen mit 2.031 bis 2.081 und in den übrigen drei mit rund 2.540 (der RAM-Wächter des Release steht hier genau auf der Kante zu 32K-Stücken); mit der Tabelle liest das Modell mit Steuervektor 16K mit 2.415 und 58K mit 3.437. Auf 0.2.20 waren es ohne Tabelle 1.454 und 1.427 in Stücken von 8K.
- **Ein Prompt von 250.000 Token:** 76 s mit diesem Bau, 104 s auf dem unveränderten Release (gemessen auf 0.2.22, gleiche Engine; 0.2.21: 103 s, 0.2.20: 175 s); bei 128.000 Token 33 gegen 54 s. Der Prompt des Aufgabensatzes mit 247.954 Token brauchte 70,9 bis 72,1 s (beide Modelle; auf 0.2.22 73,6 bis 74,8 s). Die im Prompt versteckte Zahl wurde jedes Mal gefunden.
- **Schreiben: gleich bis schneller.** Im Wechselvergleich lag dieser Bau im Chat-Teil 15 % und im Agent-Teil 3 % über dem Release; bei voller Kartenleistung (eine Runde) lief der Chat-Teil mit 80,7 gegen 73,0 Token je Sekunde. Nach langen Prompts schreibt er mit 61 bis 68 und bei langen Antworten mit 69 bis 72 Token je Sekunde; Vergleichswerte des Release gibt es dafür auf 0.2.23 nicht.
- **Qualität:** Mein Aufgabensatz ergibt auf 0.2.23 96 von 102 (normal) und 97 (mit Steuervektor); auf den Bauten von 0.2.15 bis 0.2.23 lagen beide Modelle zwischen 96 und 98 (auf 0.2.24 das normale Modell 95). Diese Zahlen sind am 03.12.2026 neu bewertet, weil die Prüfung richtige Antworten „gibt es nicht“ übersehen hatte ([Einzelheiten](https://github.com/faf-net/ugreen-idx6011-egpu-llm/blob/main/docs/releases.de.md#korrektur-03122026-aufgabensatz-neu-bewertet)). Auf dem unveränderten Release 0.2.16 war es dasselbe wie auf diesem Bau: Einzelne Aufgaben besteht das Modell mal ja, mal nein, auf beiden Fassungen (je fünfmal wiederholt). Einen Unterschied von wenigen Punkten kann ein Satz von 102 Aufgaben allerdings nicht zeigen; ein größerer gepaarter Vergleich mit dem Release steht noch aus.
- **Dauerlauf:** 90 Minuten gemischte Anfragen auf dem Modell mit Steuervektor: 1.323 Anfragen, keine fehlgeschlagen, 189 von 189 versteckten Zahlen gefunden, kein nicht-endlicher Wert im Engine-Protokoll, verfügbarer RAM nie unter 6,7 GiB.
- **Selbstrettung:** Mit Stratas eingebauter Fehlerinjektion endete die auslösende Anfrage mit einem Fehler (HTTP 503), der Server startete die Engine einmal ohne die Tabelle neu und beantwortete die folgenden Anfragen, auf 0.2.17 mit beiden Modellen, auf 0.2.18 bis 0.2.23 mit dem Modell mit Steuervektor. Ein Prompt von 16K wurde danach mit rund 1.300 bis 1.350 Token je Sekunde gelesen, also im langsamen Modus, und die Zahl gefunden.
- **Strom:** Beim Einlesen zieht die Karte mit der Tabelle 25 bis 30 W mehr (292 bis 300 W gegen 267 bis 270 W, am 18.11.2026 gegen das Release 0.2.14 gemessen). Weil das Einlesen halb so lange dauert, ist die Energie je gelesenem Token trotzdem rund halb so hoch: 0,033 bis 0,047 gegen 0,070 bis 0,087 Wh je 1.000 Token (0,033 beim Modell mit Steuervektor auf 0.2.23, 0,041 beim normalen). Beim Schreiben ist die Leistung gleich.
- **Preis:** Die Antworten sind nicht Bit für Bit gleich wie ohne die Tabelle. Dazu kommen rund 0,6 GiB mehr Arbeitsspeicher nach dem Laden; das habe ich am 18.11.2026 mit denselben Schaltern auf dem Release 0.2.14 gemessen und auf späteren Versionen nicht neu aufgeschlüsselt.

Nicht gemessen habe ich: die RX 7900 XT, eine Karte in einem vollen PCIe-x16-Steckplatz, ein anderes Modell oder Quant, Windows.

## Versionen

| Strata | Bau | Was sich für den Patch geändert hat |
|---|---|---|
| 0.2.24 | `0.2.24-xtx3`, nicht in `main` | Patch unverändert, alle Prüfungen bestanden, drei Stunden in Betrieb. Zurückgenommen, weil die Engine 0.1.72 in etwa jeder sechsten Ladung 14 bis 24 % langsamer schreibt; das trifft auch das unveränderte Release-Paket, die Ursache liegt also nicht im Patch. |
| 0.2.23 | `0.2.23-xtx3` | Patch unverändert. Strata liefert für Linux kein neues Engine-Paket; dieser Bau übersetzt den neuen Quelltext (Engine 0.1.70). Die neuen 4-Zeilen-Kernel der Experten auf der CPU ([#7075](https://github.com/Niko1221/Strata/issues/7075)) ändern auf meiner Maschine nichts Messbares. |
| 0.2.22 | `0.2.22-xtx3` | Patch unverändert. Control gibt einer Anfrage ohne Sampling-Angabe wieder das Sampling der Modellkarte ([#7070](https://github.com/Niko1221/Strata/issues/7070)), bei Flash-Next Temperatur 1,0 statt greedy. Wer weiter greedy antworten lassen will, trägt `"sampling": {"temperature": 0}` in die Laufkonfiguration ein. |
| 0.2.21 | `0.2.21-xtx3` | Patch unverändert. Das Release lockert seinen RAM-Wächter ([#6687](https://github.com/Niko1221/Strata/issues/6687)) und liest in Stücken von 16K statt 8K; der Vorsprung schrumpft vom rund Doppelten auf das 1,3- bis 1,9-Fache. Folgeanfragen eines Agenten gegen die Stream-Schwelle gemessen, die Grenze bleibt bei 4.096. |
| 0.2.20 | `0.2.20-xtx3` | Patch unverändert. CPU-Anteil bei kurzen Prompts neu gemessen, die Tabelle bleibt, wie sie ist. |
| 0.2.19 | `0.2.19-xtx3` | Stratas neue Voreinstellungen für RDNA3 bringen einen RAM-Wächter ([#2090](https://github.com/Niko1221/Strata/issues/2090)) mit, der die Prompt-Stücke auf einer Maschine mit 64 GB klein hält: Der bisherige Patch las 58K nur noch mit 1.497 statt 3.206 Token/s. Seitdem trägt die Tabelle Stratas eigenen Schalter `STRATA_GFX11_CHUNK=1` und liest 58K mit 3.433, und jede Prüfung liest die Stückgröße aus dem Engine-Log. |
| 0.2.17, 0.2.18 | `xtx-2` | Einlesepuffer 384 statt 192 |
| 0.2.15, 0.2.16 | `xtx-1` | erster Bau; mit 0.2.16 zogen die Ordner im Quelltext um, und Bauoptionen entfielen |

Messungen, Tabellen und Rohdaten zu jeder Version stehen im Repository der Anlage: [docs/releases.de.md](https://github.com/faf-net/ugreen-idx6011-egpu-llm/blob/main/docs/releases.de.md).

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
python3 xtx_bauen.py v0.2.23 --quelle Strata --paket <paket> --ziel <ausgabe>
```

Das Ergebnis sind `<ausgabe>/engine` und `<ausgabe>/control`, zu verwenden wie die Release-Pakete. `xtx_bauen.py` legt im Klon den Zweig `xtx-<version>` an und schreibt den Patch dort als Commit hinein; Git braucht dafür im Klon einen Namen und eine E-Mail-Adresse (`git config user.name`, `user.email`). Für v0.2.23 gibt es kein Paket `hip-rx7900`: Als `<paket>` dient dann ein Ordner mit `engine/` aus dem Paket von v0.2.22 (die Engine 0.1.69 ist dieselbe) und `control/` aus `strata-control-0.1.70-linux-x86_64.tar.gz` von v0.2.23; die Engine selbst baut `xtx_bauen.py` ohnehin neu. Die Zweige `xtx-0.2.23` bis `xtx-0.2.15` dieses Repositorys sind der gepatchte Quelltext, falls man lieber den liest oder baut.

Seit v0.2.16 hat Strata eine neue Ordnerstruktur: Die Engine liegt unter `engine/`, der Server unter `terminal/`. `patch/anwenden.py`, `bau/bauen.sh` und `xtx_bauen.py` erkennen beide Strukturen selbst. Nur das Bau-Image braucht den richtigen Ordner, weil es Stratas `requirements.txt` einliest: ab v0.2.16 `Strata/terminal`, bis v0.2.15 `Strata`. Das Image enthält nur Werkzeuge und lässt sich für beide Versionen verwenden.

## Eine neue Strata-Version

```sh
python3 xtx_bauen.py v<neu> --quelle Strata --paket <paket-neu> --ziel <ausgabe>
```

`patch/anwenden.py` setzt die Änderung an Ankerzeilen des Originals ein. Fehlt ein Anker im neuen Quelltext, bricht es ab und nennt ihn, statt halb zu patchen, und es wird nichts gebaut.

Ein Release kann mehr ändern als Ankerzeilen. Mit v0.2.16 sind die Ordner umgezogen, und Bauoptionen sind entfallen; beides musste ich im Bauskript nachziehen. Nach jedem Wechsel messe ich deshalb neu, bevor ich den Bau nutze: Tempo mit und ohne Tabelle, den Aufgabensatz und die Selbstrettung mit beiden Modellen, dazu einen Dauerlauf. Warum, zeigt v0.2.19: Der Patch ließ sich sauber anwenden, und der Bau bestand seine schnellen Prüfungen, las lange Prompts aber nur mit halbem Tempo. Erst der Vergleich mit dem laufenden Bau hat das gezeigt.

## Aufbau

| Pfad | Inhalt |
|---|---|
| `patch/` | die beiden neuen Quelldateien und `anwenden.py`, das sie in einen Strata-Quelltext einsetzt |
| `bau/` | Bau-Image und Bauskript (ROCm-7.10-Wheels für gfx110X) |
| `xtx_bauen.py` | holen, patchen, bauen, zusammenstellen |
| Zweig `xtx-<version>` | Strata am Tag `v<version>` mit eingesetztem Patch |

## Lizenz

MIT, wie Strata. Strata ist das Werk von Niko1221 und den Strata-Mitwirkenden; siehe `LICENSE`.
