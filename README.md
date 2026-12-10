![Patrizier II Gold Enhanced 2027](docs/banner.png)

# Patrizier II Gold Enhanced 2027

Diese Mod- und Fix-Sammlung holt **Patrizier II Gold** (die deutsche CD-Version) ins Jahr 2026: moderne
Bildschirmgrößen, ein echter Fenstermodus, Forschung in der Schule, die Karacke als fünfter Schiffstyp, bessere
Handelsrouten und viele Fehlerkorrekturen. **Jede einzelne Änderung lässt sich abschalten** - in einer
einzigen Einstellungsdatei.

Version **2026.12.10**

- Läuft mit **Patrizier II Gold** mit Add-On 1.1 (`Patrizier 2.exe` vom 06.01.2003). Für die englische
  Steam-Version *Patrician III* gibt es dieselbe Mod auf Englisch:
  [patrician3-enhanced-2027](https://github.com/hutzi/patrician3-enhanced-2027).
- Die Mod ändert das laufende Spiel im Speicher. Die exe des Spiels, seine Archive und Eure Spielstände werden
  nie verändert, und keine Datei des Spiels wird überschrieben - es kommen nur Dateien hinzu.

<p align="center">
  <img src="docs/screens/1_forschung.jpg" width="49%" alt="Das Forschungsfenster">
  <img src="docs/screens/2_neue_stadt.jpg" width="49%" alt="Die Waren einer neuen Stadt wählen">
  <img src="docs/screens/3_breitbild.jpg" width="49%" alt="Die Stadtansicht bei 4636 Pixeln Breite">
  <img src="docs/screens/4_seekarte.jpg" width="49%" alt="Die Seekarte füllt einen breiten Bildschirm">
</p>

## Installation

1. Ladet die Zip-Datei des [neuesten Release](https://github.com/hutzi/patrizier2-gold-enhanced-2027/releases/latest)
   herunter (`Patrizier2-Gold-Enhanced-2027-v<Version>.zip` unter **Assets**) und entpackt sie.
2. Öffnet den Ordner, in dem Patrizier II Gold installiert ist (dort liegt `Patrizier 2.exe`).
3. Kopiert **alles aus dem Ordner `Patrizier II Gold`** der Zip-Datei in diesen Ordner (mit den
   Unterordnern; Windows fragt nichts, weil keine Datei des Spiels ersetzt wird).
4. Startet das Spiel mit **`Patrizier starten.cmd`**. Sie startet `Patrizier 2.exe` mit `/norescheck`, damit
   das Spiel nicht "Bitte starten Sie P2Setup.exe" meldet.

So seht Ihr, dass es läuft: nach dem ersten Start gibt es `p3mod\p3mod.log`, die erste Zeile lautet
"running in the German Patrizier II Gold", und darunter steht jeder eingeschaltete Teil. Eine Zeile mit "NOT"
heißt, dass dieser Teil ausgelassen wurde, weil der Code des Spiels nicht wie erwartet war - das Spiel verhält
sich dort einfach wie das Original. Bei jeder anderen Fassung des Spiels bleibt die Mod völlig untätig.

| Datei | Was sie ist |
|---|---|
| `version.dll` | die Mod selbst |
| `ddraw.dll` | [DDrawCompat](https://github.com/narzoul/DDrawCompat) 0.7.2 von narzoul, unverändert (frei, 0BSD-Lizenz) - lässt das alte Spiel unter aktuellem Windows laufen und lädt `version.dll`. **Ohne sie wird die Mod nicht geladen.** |
| `DDrawCompat.ini` | Einstellungen von DDrawCompat |
| `Patrizier starten.cmd` | startet das Spiel mit `/norescheck` |
| `p3mod\p3mod.ini` | alle Einstellungen der Mod |
| `p3mod\karacke\lcr_files.lst`, `images\...`, `iso\lcr\...`, `Videos\Karacke.sks` | Bilder, Sprites und Stapellauf-Video der Karacke (nur neue Dateien) |

Die Mod legt `p3mod\p3mod.log`, `p3mod\display\` (Bildschirmdateien für Eure Größe) und `p3mod\research\`
(Forschungsstand je Spielstand) selbst an.

**Wer früher das Programm "Auflösung ändern" benutzt hat:** Die Mod ersetzt es. Startet das Spiel mit der
Original-`Patrizier 2.exe` (über `Patrizier starten.cmd`), nicht mit der vom Programm erzeugten exe. Die
Dateien, die das Programm in `scripts\` und `images\` hinterlassen hat, dürfen bleiben: die Mod passt sie an
die Größe aus `p3mod.ini` an. (Ohne die Mod stürzt die Original-exe mit diesen Dateien ab.)

## Einstellungen

Öffnet `p3mod\p3mod.ini`. Der Abschnitt `[mods]` ganz oben hat eine Zeile je Teil: `1` = an, `0` = aus. Ein
abgeschalteter Teil wird gar nicht angefasst. `All=0` schaltet die ganze Mod ab. Änderungen gelten ab dem
nächsten Spielstart. Weiter unten stehen die Feineinstellungen (Zahlen, Grenzen, Protokoll).

### Bildschirmgröße

`[display] Width` und `Height` (Standard 1920 x 1080) ersetzen die beiden großen Bildschirmmodi des Spiels,
1024x768 und 1280x1024: wählt einen davon in den Optionen des Spiels. Die Mod erzeugt die Bildschirmdateien
für diese Größe selbst - obere Leiste, Seitenleiste und Gesamtkarte passen zur neuen Größe. `Width=0` /
`Height=0` behält die Größen des Spiels.

Die Obergrenze setzt die Engine: die Stadtkarte ist 4352 Pixel breit, und die Stadtansicht (`Width` minus die
284 Pixel der Seitenleiste) darf nicht breiter sein, sonst stürzt das Spiel in der Stadtansicht ab. Die größte
Breite ist also **4636**; ein größeres `Width` nimmt die Mod als 4636 (`p3mod.log` sagt es). Höhen bis 2160
sind getestet. Im Fenstermodus zeichnet die Engine höchstens so hoch wie der Monitor - wählt `Height` nicht
größer als die Höhe Eures Monitors. Größere Bildschirme nutzt Ihr am besten mit der Skalierung des
Fenstermodus (unten). Getestet (neues Spiel, Stadtansicht Lübeck): 2560x1080, 1920x1080 im Fenster,
4636x1440 und 3840x1620 mit `WindowScale=fit`.

**Seekarte bei hohen Auflösungen:** Das Bild der Seekarte ist nur 2400 x 1800 Pixel groß. Bei mehr als
**2684 Pixeln Breite oder 1842 Pixeln Höhe** (zum Beispiel 4K) vergrößert die Mod die Seekarte, bis sie die
Ansicht füllt. Briefe, Fenster und Seitenleiste behalten ihre Größe; Klicks und Schiffsbefehle landen dort, wo
Ihr klickt. Darunter ändert sich nichts. Das ist eine Fehlerkorrektur: das Original zeigte rechts eine zweite
Kopie der Karte, und ihre unteren Reihen waren nicht erreichbar. (`[display] SeaMapZoom=0` bringt das alte
Verhalten zurück.)

Im Vollbild muss die Größe auch in `DDrawCompat.ini` unter `SupportedResolutions` stehen (die Datei enthält die
üblichen Größen; fehlt Eure, tragt sie ein). Mit `DisplayResolution = desktop` behält der Monitor seine eigene
Auflösung, und DDrawCompat skaliert das Bild darauf. Für eine scharfe Skalierung um ganze Faktoren (z. B.
2560x1080 auf einem 5120x2160-Monitor) nehmt `DisplayFilter = integer`. Alle Optionen:
https://github.com/narzoul/DDrawCompat/wiki/Configuration

### Fenstermodus und Skalierung

`[display] Window=1` lässt das Spiel in einem echten Fenster statt im Vollbild laufen. Die Grafik-Engine des
Spiels hat einen versteckten Fenstermodus; die Mod schaltet ihn ein. Damit wechselt Ihr mit Alt+Tab zu anderen
Programmen, ohne dass das Bild schwarz wird.

- `WindowFrame=1` (Standard): ein normales Fenster mit Titelleiste. `WindowFrame=0`: ohne Titelleiste, mittig
  auf dem ganzen Monitor - so groß wie der Monitor sieht es aus wie Vollbild.
- `WindowMouseLock`: `1` (Standard) hält die Maus im Spielfenster, solange es aktiv ist (hilft bei mehreren
  Monitoren); nach Alt+Tab, Minimieren oder Schließen ist die Maus wieder frei. `0` = aus.
- `WindowScale`: das Fenster ist so viel mal größer als die Auflösung; das Bild wird hineinvergrößert, die Maus
  funktioniert wie gewohnt.
  - `0` (Standard) = automatisch ein ganzer Faktor: ohne Rahmen der größte, der auf den Monitor passt, mit
    Rahmen 1. Schärfstes Bild.
  - `fit` = der größte Faktor, der passt, auch mit Nachkommastellen, bei gleicher Bildform. Eine Auflösung mit
    der Form des Monitors füllt ihn dann ganz aus; das Bild ist etwas weicher.
  - eine Zahl wie `1.5` = genau dieser Faktor (0.25 bis 8). `1` = keine Skalierung.
- `WindowX` / `WindowY`: die linke obere Ecke des Fensters, `-1` = mittig.

Beispiele für einen 5120x2160-Monitor mit `Window=1`, `WindowFrame=0`:
- `Width=2560`, `Height=1080`, `WindowScale=0` - gezeichnet in 2560x1080 und genau doppelt so groß gezeigt:
  scharf, große Schrift.
- `Width=3840`, `Height=1620`, `WindowScale=fit` - gezeichnet in 3840x1620 und 1,333-fach gezeigt: füllt den
  Monitor ebenfalls und zeigt mehr von der Karte, kleinere Schrift.

Für den Fenstermodus muss in `DDrawCompat.ini` nichts geändert werden.

## Was die Mod ändert

Bauen in den Städten
- **NoAutoStreets** - das Spiel baut beim Setzen eines Gebäudes keine Straßen mehr von selbst (keine
  Zufahrten, keine Querstraßen am Reihenende). Es gibt nur noch die Straßen des Stadtplans.
- **NoReservedPlots** - ein neuer Betrieb hält den Platz neben sich nicht mehr frei.
- **NoOverflow** - sehr große Gruppen eines Betriebs in einer Stadt (etwa 158 Sägewerke, 211 Hanfanbauten,
  237 Weingüter) verlieren ihre Produktion und ihr Lager nicht mehr durch einen Überlauf.

Schiffe und See
- **Pirates** - Piraten greifen kein Ziel an, das stärker ist als sie (Original: bis zu 43 % stärker, und
  angeheuerte Piraten greifen alles an). `[pirates] MaxTargetStrength`.
- **Karacke** - ein fünfter Schiffstyp nach dem Holk in der Werft: 800-1000 Last je nach Werft, eigene
  Besatzungs- und Ausbauwerte, eigene Bilder, Sprites und Stapellauf-Video (für diese Mod aus einem 3D-Modell
  gemacht - keine Original-Grafik wiederverwendet). Werften, die gute Holks bauen, bieten sie an, nie in
  Flussstädten. `[karacke]`.
- **Captains** - in jeder Kneipe wartet immer ein Kapitän auf Euch.
- **SeaMap** - die Seekarte zeigt jedes fremde Schiff in Sichtweite Eurer Schiffe (das Original zeigt zwei
  "Kontakte" je Schiff), und ein Rechtsklick greift es an.
- **HarbourShips** - die Seekarte zählt bis zu 99 Schiffe an einer Stadt (das Original hört bei 9 auf).
- **Weapons** - Waffenschmiede stellen Schiffswaffen und Entermesser dreimal so schnell her. `[weapons] Speed`.
  Mit Forschung beginnen sie mit dem Tempo des Spiels, und die Forschung "Waffenschmiede" steigert es.
- **WeaponPlaces** - andere Anzahl von Waffenplätzen je Schiffstyp und Ausbaustufe (groß+klein: Schnigge
  0 / 0+2 / 0+4, Kraier 0 / 0+2 / 2+2, Kogge 2+2 / 4 / 6+2, Holk 4 / 6 / 8+2, Karacke 6 / 8 / 12). `[battle]`.
- **WeaponDamage** - alle Schiffswaffen richten 150 % Schaden an, damit Gefechte mit weniger Waffen nicht länger
  dauern. `[battle] DamagePercent`.

Handelsrouten
- **RepairEveryStop** - ein Routenschiff unter 90 % Rumpf wird an jedem Halt mit Werft ausgebessert.
- **RepairDetour** - ein beschädigtes Schiff läuft auch einen Halt an, an dem es nichts zu handeln hat, um
  ausgebessert zu werden.
- **IceKeepRoutes** - ein zugefrorener Hafen bricht keine Handelsrouten mehr ab; die Schiffe handeln in ihrer
  Stadt weiter oder warten auf das Tauwetter.
- **FillShip / FillOffice** (standardmäßig aus) - "lade N" heißt: bis N an Bord sind; "entlade N" heißt: bis
  das Kontor N hat. Sie ändern das Verhalten aller Routen, schaltet sie also bewusst ein.
- **RouteManager** - für Versorgungsrouten von einem zentralen Lager: auf Routen, deren Schiffsname mit `#`
  beginnt, werden feste Lademengen jeden Spieltag aus dem Bedarf der belieferten Stadt neu berechnet. Mit
  `[routes] Apply=0` schreibt er nur `p3mod\report.txt` und ändert nichts.

Städte und Hanse
- **TownLimit** - der Auftrag "Niederlassung gründen" des Eldermanns wird bis zu 40 Städten angeboten
  (Original 26).
- **TownWareFix** - eine neue Stadt bekommt die Betriebe für die Waren, die der Hanse fehlen (das Original
  liegt um einen Betrieb daneben).
- **TownPicker** - wenn Ihr den Auftrag annehmt, wählt Ihr in einem Fenster im Stil des Spiels die Waren der
  Stadt und ihre Importe (Felle, Salz, Wein, Gewürze). Grenzen: `[towns] Effective`, `Normal`, `Imports`. Das X
  übernimmt die Wahl des Spiels.
- **NoRivalTowns** - die anderen Kaufleute nehmen den Auftrag "Niederlassung gründen" nicht mehr an (sie bauen
  solche Städte nie aus).
- **NoAccusations** - keine Anklagen aus heiterem Himmel mehr (unsittliches Verhalten, Ketzerei). Anklagen, die
  Ihr Euch verdient, bleiben.
- **SameDayAuctions** - ein Schiff oder Gebäude, das Ihr in der Gilde versteigern lasst, kommt noch am selben
  Tag unter den Hammer, `[auctions] StartHours` Spielstunden später (das Spiel wartet 14 bis 20 Tage).
- **Messages** - `p3mod\letters.log` listet jeden Brief, den Ihr bekommt, mit seiner Art als Zahl;
  `[messages] Hide=` nimmt die Arten, die Ihr nicht mehr bekommen wollt (z. B. 77 = "Kapitän gewinnt an
  Erfahrung").
- **JoinRichtfest** - die Richtfest-Briefe eines Spieltags werden zu einem Brief ("12 Fachwerkhäuser und
  3 Kaufmannshäuser wurden heute in Lübeck fertiggestellt.").
- **Workers** - Betriebe bekommen ihre Arbeiter schneller: bis zu 24 Arbeiter am Tag statt 12
  (`[workers] HireFactor`).

Bild und Start
- **Display** - Bildschirmgröße und Fenstermodus, siehe oben.
- **NoIntro** - die Videos beim Start werden übersprungen.

## Forschung

Ein Klick auf eine Schule, die Ihr gestiftet habt, öffnet das Forschungsfenster. Es gibt 24 Forschungen in
vier Gruppen; jede hat Stufen, kostet beim Start Gold und dauert Spieltage. Es läuft immer eine Forschung zur
Zeit. Mehr Schulen machen sie schneller: 1 Schule 100 %, 4 Schulen 200 %, 9 Schulen 300 %. Ist eine Stufe
fertig, kommt ein Brief "Forschung abgeschlossen". Das Schulfenster des Spiels öffnet sich danach nicht; wollt
Ihr es sehen, klickt die Schule binnen einer halben Sekunde nach dem Schließen des Forschungsfensters noch
einmal an. Das Spiel läuft weiter, solange das Fenster offen ist; Esc oder X schließt es. In einem skalierten
Fenster (`WindowScale`) werden die Fenster der Mod mitvergrößert.

| Gruppe | Forschungen |
|---|---|
| Seefahrt | Geschützguss (Schaden), Geschützdrill (Ladezeit), Segelkunde (Fahrt auf der Seekarte), Manöver (Wendigkeit im Seegefecht), Verstärkter Rumpf (weniger Trefferschaden), Ballistik (Reichweite), Enterkampf, Ausguck (Sichtweite) |
| Schiffbau | Werftwesen (Schiffspreis), Zimmerleute (Bau- und Reparaturzeit), Stauerei (Laderaum), Seemannschaft (nötige Besatzung), Karackenbau |
| Wirtschaft | Landwirtschaft, Rohstoffe, Handwerk (Produktion), Buchhaltung (Löhne), Baukunst (Baukosten), Lagerhaltung (Lager im Kontor), Kaufmannslehre (Handelspreise) |
| Hanse | Waffenschmiede (bis dreimal so schnell), Stadtplanung (Importe und normale Waren bei der Gründung), Hansetag (bis 30 / 34 / 37 / 40 Städte), Zuwanderung (mehr Bettler, wo Betriebe Arbeiter suchen) |

Mit Forschung (`[mods] Research=1`) beginnt jedes Spiel mit den Grenzen des Originals, und die Forschung
schaltet den Rest frei: Karacken, Städte über 26, schnellere Waffenschmiede, Importe bei der Stadtgründung.

Kaufmannslehre: Ihr kauft je Stufe 2 % billiger und verkauft 2 % teurer - aber nie über die Mitte zwischen
An- und Verkaufspreis der Stadt für dieselbe Ware hinaus.

Der Forschungsstand eines Spielstands steht in `p3mod\research\m<Spielart>_<Name des Spielstands>.txt` und wird
bei jedem Speichern geschrieben. Wer Spielstände auf einen anderen PC mitnimmt, nimmt diese Dateien mit.

## Entfernen

Löscht `version.dll`, `ddraw.dll`, `DDrawCompat.ini`, `Patrizier starten.cmd`, den Ordner `p3mod` und die
Dateien mit "karacke" im Namen unter `images`, `iso\lcr` und `Videos`. Spielstände bleiben ladbar; schon gebaute
Karacken bleiben als sehr große Holks, gegründete Städte bleiben.

## Änderungen

**2026.12.10** - erste Version in diesem Repository
- Alles aus der englischen Steam-Fassung bis 2026.12.9 jetzt auch für Patrizier II Gold, auf Deutsch:
  Bildschirmgröße ohne Auflösungs-Programm, Fenstermodus mit Skalierung, Seekarte bei hohen Auflösungen,
  keine Start-Videos, Forschungsfenster, in dem das Spiel weiterläuft.
- Die Mod-Datei `version.dll` ist dieselbe wie in der englischen Fassung; sie erkennt das Spiel und spricht
  Deutsch, wenn sie in Patrizier II Gold läuft.
- Fehlerkorrektur: ein `Width` über 4636 bringt die Stadtansicht nicht mehr zum Absturz; die Mod nimmt 4636.
- Die Dateien des Programms "Auflösung ändern" in `scripts\` (`accelMap.ini`, `screenGame.ini`,
  `textures.ini`) überstimmen `[display] Width/Height` nicht mehr; die Mod passt sie an.

Frühere Versionen (nur als Paket weitergegeben)
- 2026.12.6 - Forschung "Zuwanderung", schnelleres Anwerben von Arbeitern, der Brief "Forschung
  abgeschlossen", ein Brief für alle Richtfeste eines Tages.
- 2026.12.5 - Eure Versteigerungen finden am selben Tag statt.
- 2026.12.4 - Forschung "Manöver"; die Seekarte zählt bis zu 99 Schiffe an einer Stadt; Klicks neben die
  Fenster der Mod erreichen das Spiel dahinter nicht mehr.
- 2026.12.3 - Forschung "Kaufmannslehre"; die Werft zeigt den Laderaum mit dem Stauerei-Bonus.
- 2026.12.2 - Forschung in der Schule; Waffenplätze und 150 % Schaden; Konkurrenten nehmen den Auftrag
  "Niederlassung gründen" nicht mehr an; das Briefprotokoll und ausgeblendete Briefarten.
- 2026.12.1 - Erste Version: Bauen, die Karacke, Piraten, Kapitäne, Seekarte, Waffenschmiede, Handelsrouten,
  Städte.

## Dank

- [DDrawCompat](https://github.com/narzoul/DDrawCompat) von narzoul (0BSD) - unverändert als `ddraw.dll`
  dabei.
- Patrizier II ist ein Spiel von Ascaron Entertainment. Dies ist eine inoffizielle Fan-Mod; sie enthält keine
  Dateien des Originalspiels.

## Lizenz

Die Mod steht unter der [MIT-Lizenz](LICENSE). DDrawCompat behält seine eigene 0BSD-Lizenz, und Logo und Grafik
des Spiels auf den Bildern bleiben bei ihren Rechteinhabern - siehe
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
