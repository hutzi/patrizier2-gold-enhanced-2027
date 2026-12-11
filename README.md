![Patrizier II Gold Enhanced 2027](docs/banner.png)

# Patrizier II Gold Enhanced 2027

> **Englische Steam-Version *Patrician III*?** Dieselbe Mod auf Englisch:
> [patrician3-enhanced-2027](https://github.com/hutzi/patrician3-enhanced-2027)

Diese Mod- und Fix-Sammlung holt **Patrizier II Gold** (die deutsche CD-Version, auf Steam als *Patrician III*)
ins Jahr 2026: moderne Bildschirmgrößen, ein echter Fenstermodus, Forschung in der Schule, ein fünfter
Schiffstyp, bessere Handelsrouten und viele Fehlerkorrekturen. **Jede einzelne Änderung lässt sich abschalten** -
in einer einzigen Einstellungsdatei.

Version **2026.12.14**

- Läuft mit **Patrizier II Gold** mit Add-On 1.1 (`Patrizier 2.exe` vom 06.01.2003).
- Die Mod ändert das laufende Spiel im Speicher. Die exe des Spiels, seine Archive und Eure Spielstände werden
  nie verändert, und keine Datei des Spiels wird überschrieben - es kommen nur Dateien hinzu.

<p align="center">
  <img src="docs/screens/1_karacke.jpg" width="49%" alt="Die Karacke im Werftbuch">
  <img src="docs/screens/2_forschung.jpg" width="49%" alt="Das Forschungsfenster">
  <img src="docs/screens/3_neue_stadt.jpg" width="49%" alt="Die Waren einer neuen Stadt wählen">
  <img src="docs/screens/4_breitbild.jpg" width="49%" alt="Die Stadtansicht bei 4636 Pixeln Breite">
  <img src="docs/screens/5_seekarte.jpg" width="49%" alt="Die Seekarte füllt einen breiten Bildschirm">
</p>

## Installation

1. Ladet die Zip-Datei des [neuesten Release](https://github.com/hutzi/patrizier2-gold-enhanced-2027/releases/latest)
   herunter (`Patrizier2-Gold-Enhanced-2027-v<Version>.zip` unter **Assets**) und entpackt sie.
2. Öffnet den Ordner, in dem Patrizier II Gold installiert ist (dort liegt `Patrizier 2.exe`).
3. Kopiert **alles aus dem Ordner `Patrizier II Gold`** der Zip-Datei in diesen Ordner (mit den
   Unterordnern; Windows fragt nichts, weil keine Datei des Spiels ersetzt wird).
4. Startet das Spiel mit **`Patrizier starten.cmd`**.

`Patrizier starten.cmd` startet `Patrizier 2.exe` mit `/norescheck`, damit das Spiel beim Start nicht "Bitte
starten Sie P2Setup.exe, um Ihre Grafikkarte zu testen" meldet.

So seht Ihr, dass es läuft: nach dem ersten Start gibt es `p3mod\p3mod.log`, die erste Zeile lautet "p3mod: läuft
im deutschen Patrizier II Gold", und darunter steht jeder eingeschaltete Teil. Eine Zeile mit "NICHT" heißt, dass
dieser Teil ausgelassen wurde, weil der Code des Spiels nicht wie erwartet war - das Spiel verhält sich dort
einfach wie das Original. Bei jeder anderen Fassung des Spiels bleibt die Mod völlig untätig.

| Datei | Was sie ist |
|---|---|
| `version.dll` | die Mod selbst |
| `ddraw.dll` | [DDrawCompat](https://github.com/narzoul/DDrawCompat) 0.7.2 von narzoul, unverändert (frei, 0BSD-Lizenz) - lässt das alte Spiel unter aktuellem Windows laufen und lädt `version.dll`. **Ohne sie wird die Mod nicht geladen.** |
| `DDrawCompat.ini` | Einstellungen von DDrawCompat |
| `Patrizier starten.cmd` | startet das Spiel mit `/norescheck` |
| `p3mod\p3mod.ini` | alle Einstellungen der Mod |
| `p3mod\karacke\lcr_files.lst`, `images\...`, `iso\lcr\...`, `Videos\Karacke.sks` | Sprites, Bilder und Stapellauf-Video der Karacke (nur neue Dateien) |

Die Mod legt `p3mod\p3mod.log`, `p3mod\display\` (Bildschirmdateien für Eure Größe) und `p3mod\research\`
(Forschungsstand je Spielstand) selbst an. Darf das Spiel nicht in seinen Ordner schreiben, legt sie diese
Dateien in `%LOCALAPPDATA%\p3mod\` ab (die erste Zeile im Protokoll sagt es); `p3mod.ini` liest sie immer im
Spielordner. Fehlt `p3mod.log` ganz, wurde die Mod nicht geladen: Liegen `version.dll` und `ddraw.dll` neben
`Patrizier 2.exe`?

## Einstellungen

Öffnet `p3mod\p3mod.ini`. Der Abschnitt `[mods]` ganz oben hat eine Zeile je Teil: `1` = an, `0` = aus. Ein
abgeschalteter Teil wird gar nicht angefasst. `All=0` schaltet die ganze Mod ab. Änderungen gelten ab dem
nächsten Spielstart. Weiter unten stehen die Feineinstellungen (Zahlen, Grenzen, Protokoll).

### Bildschirmgröße (Auflösung)

`[display] Width` und `Height` (Standard `auto`) ersetzen die beiden großen Bildschirmmodi des Spiels,
1024x768 und 1280x1024: wählt einen davon in den Optionen des Spiels. Die Mod erzeugt die Bildschirmdateien
für diese Größe selbst - obere Leiste, Seitenleiste und Gesamtkarte passen zur neuen Größe. `Width=0` /
`Height=0` behält die Größen des Spiels.

`auto` nimmt die Größe, auf die Euer Monitor gestellt ist (bei jedem Start gelesen). Ist der Monitor breiter
als 4636 (z. B. 5120x1440), nimmt die Mod die größte passende Größe aus `SupportedResolutions` in
`DDrawCompat.ini`. Auf einem 4K-Monitor werden Briefe und Fenster mit `auto` klein - dann lieber eine feste
kleinere Größe eintragen (z. B. `Width=1920`, `Height=1080`), die auf den Bildschirm hochskaliert wird.

Die Obergrenze setzt die Engine: die Stadtkarte ist 4352 Pixel breit, und die Stadtansicht (`Width` minus die
284 Pixel der Seitenleiste) darf nicht breiter sein, sonst stürzt das Spiel in der Stadtansicht ab. Die größte
Breite ist also **4636** (4608 geht, 4672 und 5120 stürzen ab - getestet); ein größeres `Width` nimmt die Mod
als 4636 (`p3mod.log` sagt es). Höhen bis 2160 sind getestet; im Fenstermodus zeichnet die Engine höchstens so
hoch wie der Monitor, wählt `Height` also nicht größer als die Höhe Eures Monitors. Getestet (neues Spiel,
Stadtansicht Lübeck): 1920x1080, 2560x1080, 4636x1440 und 3840x1620 mit `WindowScale=fit`. Größere Auflösungen
zeigen mehr von der Karte, mit kleineren Knöpfen und Schrift; für einen größeren Monitor nehmt die Skalierung
des Fenstermodus (unten).

**Seekarte bei hohen Auflösungen:** Das Bild der Seekarte ist nur 2400 x 1800 Pixel groß. Bei einer Auflösung
über **2684 Pixeln Breite oder 1842 Pixeln Höhe** (zum Beispiel 4K) muss die Seekarte vergrößert werden - und
das wird sie: die Mod vergrößert sie, bis sie die Ansicht füllt (bei 3840 Breite 1,48-fach). Briefe, Fenster
und Seitenleiste behalten ihre Größe; Klicks und Schiffsbefehle landen dort, wo Ihr klickt. Darunter ändert
sich nichts. Das ist eine Fehlerkorrektur: das Original zeigte rechts eine zweite Kopie der Karte, und ihre
unteren Reihen waren nicht erreichbar. (`[display] SeaMapZoom=0` bringt das alte Verhalten zurück.)

Im Vollbild muss die Größe auch in `DDrawCompat.ini` unter `SupportedResolutions` stehen (die Datei enthält die
üblichen Größen; fehlt Eure, tragt sie ein). Mit `DisplayResolution = desktop` behält der Monitor seine eigene
Auflösung, und DDrawCompat skaliert das Bild des Spiels darauf. Für eine genaue Skalierung um ganze Faktoren
(z. B. 2560x1080 auf einem 5120x2160-Monitor) nehmt `DisplayFilter = integer`. Alle Optionen:
https://github.com/narzoul/DDrawCompat/wiki/Configuration

Das ersetzt das Programm "Auflösung ändern" und ähnliche Anleitungen. Dateien, die so ein Programm im
Spielordner hinterlassen hat (`scripts\accelMap.ini`, `screenGame.ini`, `textures.ini`, `images\...`), dürfen
bleiben: die Mod passt sie an ihre eigene Größe an. Startet keine von so einem Programm veränderte exe (etwa
`newPatrizier.exe`), sondern die Original-`Patrizier 2.exe` über `Patrizier starten.cmd`.

### Fenstermodus und Skalierung

`[display] Window=1` lässt das Spiel in einem echten Fenster statt im Vollbild laufen. Die Grafik-Engine des
Spiels hat einen eigenen versteckten Fenstermodus; die Mod schaltet ihn ein. Gedacht ist er, um mit Alt+Tab zu
anderen Programmen zu wechseln, ohne dass das Bild schwarz wird.

- `WindowFrame=1` (Standard): ein normales Fenster mit Titelleiste im Arbeitsbereich des Desktops.
  `WindowFrame=0`: ohne Titelleiste, mittig auf dem ganzen Monitor - so groß wie der Monitor sieht es aus wie
  Vollbild.
- `WindowMouseLock`: `1` (Standard) hält die Maus im Spielfenster, solange es aktiv ist, das hilft bei mehreren
  Monitoren; nach Alt+Tab, Minimieren oder Schließen ist die Maus wieder frei. `0` = aus.
- `WindowScale`: das Fenster ist so viel mal größer als die Auflösung; das Bild wird hineinvergrößert, und die
  Maus funktioniert wie gewohnt.
  - `0` (Standard) = automatisch ein ganzer Faktor: ohne Rahmen der größte, der auf den Monitor passt, mit
    Rahmen 1. Schärfstes Bild.
  - `fit` = der größte Faktor, der passt, auch mit Nachkommastellen, bei gleicher Bildform (ohne Rahmen auf dem
    Monitor, mit Rahmen im Arbeitsbereich). Eine Auflösung mit der Form des Monitors füllt ihn dann ganz aus,
    und Ihr seht mehr von der Karte; das Bild ist etwas weicher.
  - eine Zahl wie `1.5` = genau dieser Faktor (0.25 bis 8). `1` = keine Skalierung.
- `WindowX` / `WindowY`: die linke obere Ecke des Fensters, `-1` = mittig. Ein verschobenes Fenster bleibt, wo
  Ihr es hingestellt habt.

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
- **AutoNames** (aus) - neue Schiffe bekommen den Namen, den das Spiel vorschlägt ("Kogge", "Kogge 2", ...),
  ohne dass das Namensfenster nach dem Stapellauf das Spiel anhält. Umbenennen geht wie immer.
- **PirateBands** (aus) - höchstens so viele Piratenbanden, wie `[pirates] Bands` sagt (0 bis 5; das Spiel hat je
  nach Einstellung 1, 3 oder 5). Überzählige lösen sich in den nächsten Tagen auf. Piraten aus Aufträgen und
  angeheuerte Piraten gibt es weiter.
- **Captains** - in jeder Kneipe wartet immer ein Kapitän auf Euch.
- **SeaMap** - die Seekarte zeigt jedes fremde Schiff in Sichtweite Eurer Schiffe (das Original zeigt zwei
  "Kontakte" je Schiff), und ein Rechtsklick kann es angreifen.
- **HarbourShips** - die Seekarte zählt bis zu 99 Schiffe an einer Stadt (das Original hört bei 9 auf).
- **Weapons** - Waffenschmiede stellen Schiffswaffen und Entermesser dreimal so schnell her. `[weapons] Speed`.
  Mit Forschung beginnen sie mit dem Tempo des Spiels, und die Forschung "Waffenschmiede" steigert es.
- **WeaponPlaces** - andere Anzahl von Waffenplätzen je Schiffstyp und Ausbaustufe (groß+klein: Schnigge
  0 / 0+2 / 0+4, Kraier 0 / 0+2 / 2+2, Kogge 2+2 / 4 / 6+2, Holk 4 / 6 / 8+2, Karacke 6 / 8 / 12). `[battle]`.
  Das Führungsschiff eines Konvois braucht dann Feuerkraft 40 statt 67, so kann ein Kraier weiter einen führen
  (`[battle] ConvoyPower`).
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
- **TripTime** - die Routenseite eines Schiffs zeigt, wie lange eine Rundreise dauert: "Route: 6,5 Tage" statt
  "Handelsroute". Gemessen wird ab dem Laden; der Wert erscheint, sobald das Schiff einmal seine ganze Runde
  gefahren ist (eine Runde zählt nur, wenn es dabei eine andere Stadt angelaufen hat).

Städte und Hanse
- **FeedThePoor** (aus) - eine äußerst großzügige Armenspeisung in der Kirche lockt 30 Tage lang 50 % mehr
  Bettler an (`[church] FeedDays`, `FeedFactor`; das Spiel selbst gibt nur am nächsten Tag einmal einen Schub).
  Die Seite "Armenspeisung" der Kirche zeigt, wie lange es noch wirkt. Mit Forschung bleibt die Wirkung über
  Speichern und Laden erhalten.
- **BuyFreeHint** - bei einer Belagerung zeigt die Seite "Freikaufen" unter der Rede des Anführers, wie gut die
  Aussicht des eingegebenen Gebots ist: keine, gering, mittel, gut oder sicher. Den genauen Preis verrät sie nicht;
  das Spiel verlangt zwischen dem 10- und 15-fachen der Einwohnerzahl (höchstens 10 000 Einwohner gezählt).
- **SpouseSteward** (aus) - nach der Heirat führt der Ehepartner das Kontor in der Heimatstadt: der Verwalter
  dort kostet keinen Lohn.
- **SpouseFeeding** (aus) - verheiratet hat die Seite "Armenspeisung" der Kirche Eurer Heimatstadt ein Kästchen
  "Ehepartner spendet alle 30 Tage dasselbe". Angekreuzt wiederholt Euer Ehepartner Eure letzte Speisung dort alle
  `[church] FeedDays` Tage, mit den Waren aus Eurem Kontor und Euren Schiffen in der Stadt. Kästchen und Speisung
  bleiben auch nach dem Laden erhalten.
- **DowryCarrack** (aus) - die Mitgift einer Hochzeit ist immer eine Karacke, statt eines kleineren Schiffs je
  nach Größe Eurer Flotte (braucht `Karacke=1`).
- **SpouseStanding** (aus) - verheiratet gewinnt Ihr in der Heimatstadt jeden Tag etwas Ansehen, und bei der
  Bürgermeisterwahl dort zählt Ihr ein Zehntel mehr.
- **SiegeWarning** (aus) - fällt die Laune des Landesfürsten gegen eine Stadt mit Eurem Kontor in die letzte Stufe
  (danach kommt die Belagerung), schreibt Euch Euer Verwalter einen Brief, mit ungefähren Tagen bis dahin. Ein
  Brief je Absturz; nach dem Laden höchstens noch einmal.
- **CreditHint** - der Brief, mit dem Ihr eine Anfrage des Landesfürsten annehmt (Warenkredit), nennt die
  voraussichtliche Rückzahlung. Das Spiel zahlt erst am Fälligkeitstag und sagt vorher nichts.
- **WeekSummary** - der Wochenbrief der Kosten endet mit einer Zeile der Ausgaben, der Einnahmen und des Saldos der
  Woche.
- **ThousandsSep** - die Bilanz und der Wochenbrief der Kosten zeigen ihre Zahlen mit Tausenderpunkten
  (2.011.756.416).
- **WASD** - W, A, S und D bewegen die Ansicht der Stadt und der Seekarte wie die Pfeiltasten (ab Werk aus). Die
  Buchstaben kommen weiter in Textfeldern an; tippt Ihr sie dort, kann sich die Ansicht dahinter bewegen.
- **TownLimit** - der Auftrag "Niederlassung gründen" des Eldermanns wird bis zu 40 Städten angeboten
  (Original 26).
- **TownWareFix** - eine neue Stadt bekommt die Betriebe für die Waren, die der Hanse fehlen (das Original
  liegt um einen Betrieb daneben).
- **TownPicker** - wenn Ihr den Auftrag annehmt, wählt Ihr in einem Fenster im Stil des Spiels die Waren der
  Stadt und ihre Importe (Felle, Salz, Wein, Gewürze). Grenzen: `[towns] Effective`, `Normal`, `Imports`. Das X
  behält die Wahl des Spiels.
- **NoRivalTowns** - die anderen Kaufleute nehmen den Auftrag "Niederlassung gründen" nicht mehr an (sie bauen
  solche Städte nie aus).
- **NoAccusations** - keine Anklagen aus heiterem Himmel mehr (unsittliches Verhalten, Ketzerei). Anklagen, die
  Ihr Euch verdient, bleiben.
- **SameDayAuctions** - ein Schiff oder Gebäude, das Ihr in der Gilde versteigern lasst, kommt noch am selben
  Tag unter den Hammer, `[auctions] StartHours` Spielstunden später (das Spiel wartet 14 bis 20 Tage).
- **AutoBid** (aus) - der Versteigerungssaal der Gilde hat ein Kästchen "Automatisch mitbieten". Angekreuzt bietet
  die Mod in jeder Versteigerung einer Gilde, der Ihr angehört, den nächsten Schritt, sobald ein anderer vorn liegt
  und Euer Bargeld reicht. Es bleibt angekreuzt, bis Ihr es leert, auch nach dem Laden (`[auctions] AutoBidOn`).
- **Messages** - `p3mod\letters.log` listet jeden Brief, den Ihr bekommt, mit seiner Art als Zahl;
  `[messages] Hide=` nimmt die Arten, die Euch nicht mehr zugestellt werden sollen (z. B. 77 = "Kapitän gewinnt
  an Erfahrung"). Im Spiel hat ein Zettel unter einem Brief im Briefbuch das Kästchen "Briefe dieser Art nicht
  mehr zustellen" und die Liste der abgeschalteten Arten, um sie wieder einzuschalten; das Bildfenster eines
  Ereignisses (z. B. "Kogge fertiggestellt") hat ein Kästchen "Diese Meldung nicht mehr zeigen" (`[messages] Box`,
  `HidePopups`). Briefe und Fenster, die eine Antwort verlangen, haben kein Kästchen.
- **JoinRichtfest** - die Richtfest-Briefe eines Spieltags werden zu einem Brief ("12 Fachwerkhäuser und
  3 Kaufmannshäuser wurden heute in Lübeck fertiggestellt.").
- **JoinLaunches** (aus) - ebenso die Stapellauf-Briefe eines Tages ("3 Koggen und 1 Holk sind heute in Lübeck
  vom Stapel gelaufen.").
- **Workers** - Betriebe bekommen ihre Arbeiter schneller: bis zu 24 Arbeiter am Tag statt 12
  (`[workers] HireFactor`).

Bild und Start
- **Display** - Bildschirmgröße und Fenstermodus, siehe oben.
- **NoIntro** - die Videos beim Start werden übersprungen.
- **AutoSaves** - die letzten drei Autospeicherungen bleiben erhalten: die neueste heißt wie immer AUTO, die
  älteren AUTO 2 und AUTO 3 (`[autosave] Slots`, 2 bis 9).

Fehler des Originalspiels
- **FixArtillery** - im Seegefecht können alle Waffenplätze eines Schiffs getroffen werden, und ein Treffer
  beschädigt die Waffen der getroffenen Seite (im Original blieben manche Plätze immer heil, und Treffer trafen
  oft die Waffen der anderen Seite).
- **FixSiegeBeggars** - eine abgewehrte Belagerung hebt die Zufriedenheit der Reichen, Wohlhabenden und Armen,
  aber nicht mehr dauerhaft die der Bettler.
- **FixRouteFiles** - ungepackt gespeicherte Handelsrouten-Dateien lassen sich wieder laden.
- **FixPatrolLetter** - ein Brief des Patrouillen-Auftrags trägt eine unsinnige Stadt; sobald er in der
  Briefliste stand, stürzte das Spiel bei jedem Öffnen der Liste ab, auch nach dem Laden. Jetzt fehlt dort nur
  der Stadtname.
- **FixBathHouse** - im Badehaus zählt eine misslungene Bestechung nicht mehr für einen anderen Kaufmann, ein
  verärgerter Ratsherr schweigt nicht mehr in allen Städten (beim nächsten Besuch ist der Ärger vergessen), und
  höchstens 2 Ratsherren einer Stadt lassen sich bestechen - diese Grenze war gedacht, griff aber nie.
- **FixMarketHall** - die Wochenproduktion der Markthalle zeigt bei der Stadt die Produktion einer Woche (das
  Original zeigte unter "Woche" die eines Tages, also ein Siebtel).

- **FixMoneyOverflow** - ein Firmenwert über 2.147.483.647 Gold wird nicht mehr negativ, und ein Einbruch bei
  einem sehr reichen Kaufmann stiehlt keine negative Summe mehr. Das Bargeld darf bis `[money] MaxCash` wachsen
  (ab Werk 2.000.000.000, das Spiel hielt bei 999.999.999 an; mehr als 2.147.483.647 geht nicht). Die Bilanz
  zeigt ihre Beträge über 2.147.483.647 ohne Minus und rechnet ihre Summen und das Gesamt selbst.

## Forschung

Ein Klick auf eine Schule, die Ihr gestiftet habt, öffnet das Forschungsfenster. Es gibt 24 Forschungen in
vier Gruppen; jede hat Stufen, kostet beim Start Gold und dauert Spieltage. Es läuft immer eine Forschung zur
Zeit. Mehr Schulen machen sie schneller: 1 Schule 100 %, 4 Schulen 200 %, 9 Schulen 300 %. Ist eine Stufe
fertig, kommt ein Brief "Forschung abgeschlossen". Das Schulfenster des Spiels öffnet sich danach nicht; wollt
Ihr es sehen, klickt die Schule binnen einer halben Sekunde nach dem Schließen des Forschungsfensters noch
einmal an. Das Spiel läuft weiter, solange das Fenster offen ist, wie bei den Fenstern des Spiels; Esc oder X
schließt es. In einem skalierten Fenster (`WindowScale`) werden die Fenster der Mod wie das Bild des Spiels
vergrößert.

| Gruppe | Forschungen |
|---|---|
| Seefahrt | Geschützguss (Schaden), Geschützdrill (Ladezeit), Segelkunde (Fahrt auf der Seekarte), Manöver (Wenden und Fahrtwechsel im Seegefecht), Verstärkter Rumpf (weniger Trefferschaden), Ballistik (Reichweite), Enterkampf, Ausguck (Sichtweite) |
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

**2026.12.14**
- Korrektur: mit **WeaponPlaces** erreichte ein Kraier die Feuerkraft für das Führungsschiff eines Konvois (67) nicht
  mehr; die Schwelle ist jetzt 40 (`[battle] ConvoyPower`).
- Korrektur: auf der Seekarte stehen einstellige Zahlen im Stadtbanner gleichmäßig um das Schiff (beide 4 Pixel weiter links).

**2026.12.13**
- Neu: **ThousandsSep** - Tausenderpunkte in der Bilanz und im Wochenbrief der Kosten (2.011.756.416).
- Neu: **WeekSummary** - der Wochenbrief der Kosten endet mit einer Zeile der Ausgaben, der Einnahmen und des Saldos.
- Neu: **WASD** - W, A, S und D bewegen die Ansicht der Stadt und der Seekarte wie die Pfeiltasten (ab Werk aus).
- Neu: die Belagerungswarnung und die Forschungsbriefe der Mod bekommen je ein Kästchen "Briefe dieser Art nicht
  mehr zustellen".
- Fehlerkorrektur (**FixMoneyOverflow**): die Bilanz zeigte Beträge über 2.147.483.647 als negative Zahlen; die
  Summen und das Gesamt werden jetzt richtig gerechnet, auch über 4 Milliarden.
- Fehlerkorrektur: eine Bildmeldung einer abgeschalteten Art (`HidePopups`) konnte ein leeres, unsichtbares Fenster
  hinterlassen, das jeden Klick abfing und das Spiel abstürzen lassen konnte.
- Fehlerkorrektur: die amtlichen Briefe der Mod (Belagerungswarnung) sind eine längere Rolle mit nur einer Rolle
  unten; ihre kurzen Überschriften ("Landesfürst", "Forschung") passen in die Liste des Briefbuchs.
- Fehlerkorrektur: auf der Seekarte steht eine einstellige Zahl im Stadtbanner neben dem Schiff.
- Fehlerkorrektur: das Forschungsfenster verliert den Mauszeiger nicht mehr an das Spiel.

**2026.12.12**
- Neu: **TripTime** - die Routenseite zeigt die Dauer einer Rundreise ("Route: 6,5 Tage").
- Neu: **PirateBands** - die Zahl der Piratenbanden ist einstellbar (`[pirates] Bands`, ab Werk aus).
- Neu: **AutoNames** - neue Schiffe werden ohne Namensfenster getauft (ab Werk aus).
- Neu: **JoinLaunches** - die Stapellauf-Briefe eines Tages werden zu einem Brief (ab Werk aus).
- Neu: **AutoSaves** - die letzten drei Autospeicherungen bleiben erhalten (AUTO, AUTO 2, AUTO 3).
- Neu: `[display] Width=auto` / `Height=auto` (jetzt Standard) - die Auflösung des Monitors wird erkannt.
- Neu: **FeedThePoor** - eine große Armenspeisung wirkt wochenlang, die Kirche zeigt es an (ab Werk aus).
- Neu: **BuyFreeHint** - die Freikauf-Seite einer Belagerung zeigt die Aussicht des Gebots.
- Neu: **SpouseSteward** - der Ehepartner führt das Kontor der Heimatstadt, der Verwalter kostet nichts (ab Werk aus).
- Neu: **AutoBid** - ein Kästchen im Versteigerungssaal bietet für Euch mit (ab Werk aus).
- Neu: **SpouseFeeding** - der Ehepartner wiederholt Eure Armenspeisung alle 30 Tage (ab Werk aus).
- Neu: **DowryCarrack** - die Mitgift einer Hochzeit ist immer eine Karacke (ab Werk aus).
- Neu: **SpouseStanding** - verheiratet mehr Ansehen und Gewicht bei der Bürgermeisterwahl (ab Werk aus).
- Neu: **SiegeWarning** - ein Brief, bevor der Landesfürst eine Stadt mit Eurem Kontor belagert (ab Werk aus).
- Neu: **CreditHint** - der Brief zum Warenkredit nennt die voraussichtliche Rückzahlung.
- Neu: ein Kästchen im Briefbuch schaltet eine Briefart ab ("Briefe dieser Art nicht mehr zustellen"), eine Liste
  auf demselben Zettel schaltet sie wieder ein; die Bildfenster von Ereignissen bekommen ein Kästchen "Diese
  Meldung nicht mehr zeigen" (`[messages] Box`, `HidePopups`).
- Neu: `[money] MaxCash` - das Bargeld darf bis 2.000.000.000 wachsen (Spiel: 999.999.999).
- Neu: in den Optionen zeigt die Zeile "Auflösung im Spiel" die Größe aus `[display]` (z. B. 2560 x 1080), ihre
  Knöpfe sind ausgegraut - die Mod macht aus beiden Spielgrößen ohnehin diese eine.
- Fehlerkorrektur: mit **SameDayAuctions** zeigte der Versteigerungssaal bei Euren eigenen Versteigerungen
  "Die Versteigerung ist beendet", statt die laufende Versteigerung zu zeigen.
- Fehlerkorrektur: im Fenstermodus (`Window=1`) holte ein Klick ins Spielfenster das Spiel nach Alt+Tab nicht
  zurück (das Spiel hält die Maus fest, Windows aktiviert es dann nicht); jetzt kommt es mit dem Klick nach vorn,
  und die Maus ist wieder gefangen.
- Fehler des Originalspiels behoben: Waffenplätze im Seegefecht (**FixArtillery**), Bettler nach einer
  Belagerung (**FixSiegeBeggars**), ungepackte Routendateien (**FixRouteFiles**), Absturz der Briefliste nach
  dem Patrouillen-Auftrag (**FixPatrolLetter**), Bestechungen im Badehaus (**FixBathHouse**),
  Wochenproduktion der Markthalle (**FixMarketHall**), ein negativer Firmenwert und negative Diebstähle bei
  sehr großem Vermögen (**FixMoneyOverflow**).
- Kann das Spiel nicht in seinen Ordner schreiben, schreibt die Mod Protokoll, Forschungsstände und
  Bildschirmdateien nach `%LOCALAPPDATA%\p3mod\`; eine unbekannte Fassung des Spiels wird im Protokoll genannt,
  statt dass die Mod stumm bleibt.
- Fehlerkorrektur: "1 Arten werden Euch nicht zugestellt" heißt jetzt "1 Art wird ...".

**2026.12.11**
- Alles auf Deutsch: auch das Protokoll `p3mod\p3mod.log` ist jetzt deutsch.
- Bild der Karacke im Werftbuch in der README.

**2026.12.10**
- Fehlerkorrektur: ein `Width` über 4636 bringt die Stadtansicht nicht mehr zum Absturz; die Mod nimmt 4636
  (die Grenze der Stadtkarte).
- Fehlerkorrektur: Dateien, die ein Auflösungs-Programm im Spielordner hinterlassen hat (`scripts\accelMap.ini`,
  `screenGame.ini`, `textures.ini`), überstimmen `[display] Width/Height` nicht mehr; die Mod passt sie ebenfalls
  an.
- Dieselbe `version.dll` läuft jetzt auch wieder in der deutschen CD-Version *Patrizier II Gold* (auf Deutsch,
  mit Fenstermodus, Bildschirmgröße und Seekarten-Zoom), in einem eigenen Repository; im Steam-Spiel ändert sich
  sonst nichts.

**2026.12.9** (nur Steam)
- Fehlerkorrektur: mit eingeschaltetem Seekarten-Zoom (`SeaMapZoom=1`) blieb die Stadtansicht bei großen
  Auflösungen (zum Beispiel 3840 breit) schwarz oder zeigte weiter die Seekarte. 2026.12.8 hatte diesen Fehler.

**2026.12.8** (nur Steam)
- Fehlerkorrektur: bei Auflösungen über 2684 Breite oder 1842 Höhe (4K eingeschlossen) wird die Seekarte
  vergrößert, bis sie die Ansicht füllt, statt sich rechts mit unerreichbaren unteren Reihen zu wiederholen
  (`[display] SeaMapZoom`, an); Briefe und Fenster darüber behalten ihre Größe.

**2026.12.7** (nur Steam) - erste Version für das Steam-Patrician III
- Läuft mit dem Steam-Patrician III (Englisch). Keine exe wird mitgeliefert oder verändert.
- Bildschirmgröße (Schalter `Display`): die großen Bildschirmmodi werden zu `[display] Width x Height`; obere
  Leiste, Seitenleiste und Gesamtkarte macht die Mod für diese Größe. Kein Auflösungs-Programm mehr nötig.
- Fenstermodus (`[display] Window=1`), mit oder ohne Rahmen, skaliert um ganze oder krumme Faktoren
  (`WindowScale`, `fit`); skalierte Fenster hinterlassen keine alten Bildreste mehr in der Stadtansicht und
  behalten ihre Größe nach dem Menü des Spiels.
- Keine Start-Videos (Schalter `NoIntro`).
- Alle Texte der Mod auf Englisch.

Frühere Versionen (nur Patrizier II Gold)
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

- [DDrawCompat](https://github.com/narzoul/DDrawCompat) von narzoul (0BSD) - unverändert als `ddraw.dll` dabei.
- Die Ursachen der behobenen Fehler des Originalspiels hat die [P3Modding](https://github.com/P3Modding)-Gemeinschaft
  gefunden und beschrieben.
- Patrizier II / Patrician III ist ein Spiel von Ascaron Entertainment. Dies ist eine inoffizielle Fan-Mod; sie
  enthält keine Dateien des Originalspiels.

## Lizenz

Die Mod steht unter der [MIT-Lizenz](LICENSE). DDrawCompat behält seine eigene 0BSD-Lizenz, und Logo und Grafik
des Spiels auf den Bildern bleiben bei ihren Rechteinhabern - siehe
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
