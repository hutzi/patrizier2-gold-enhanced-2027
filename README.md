![Patrizier II Gold Enhanced 2027](docs/banner.png)

# Patrizier II Gold Enhanced 2027

> **Englische Steam-Version *Patrician III*?** Dieselbe Mod auf Englisch:
> [patrician3-enhanced-2027](https://github.com/hutzi/patrician3-enhanced-2027)

Mods & Fixes für **Patrizier II Gold** (deutsche CD-Version): moderne Bildschirmgrößen, ein echter Fenstermodus,
Forschung in der Schule, ein fünfter Schiffstyp, der Stecknitzkanal, Stadtwerke mit Lastadie und Universität, wachsende
Piratenflotten, bessere Handelsrouten und viele Fehlerkorrekturen. **Jede Änderung lässt sich abschalten** in
`p3mod\p3mod.ini`.

Version **2026.12.42**

- Für **Patrizier II Gold** mit Add-On 1.1 (`Patrizier 2.exe` vom 06.01.2003).
- Wirkt nur im Speicher: exe, Archive und Spielstände werden nie verändert, keine Datei des Spiels überschrieben.

<p align="center">
  <img src="docs/screens/1_karacke.jpg" width="49%" alt="Die Karacke im Werftbuch">
  <img src="docs/screens/2_forschung.jpg" width="49%" alt="Das Forschungsfenster">
  <img src="docs/screens/3_neue_stadt.jpg" width="49%" alt="Die Waren einer neuen Stadt wählen">
  <img src="docs/screens/4_breitbild.jpg" width="49%" alt="Die Stadtansicht bei 4636 Pixeln Breite">
  <img src="docs/screens/5_seekarte.jpg" width="49%" alt="Die Seekarte füllt einen breiten Bildschirm">
  <img src="docs/screens/6_wohnhaeuser.jpg" width="49%" alt="Übersicht: die Wohnhäuser Eurer Kontorstädte">
  <img src="docs/screens/7_betriebe.jpg" width="49%" alt="Übersicht: Eure Betriebe, rot wo eine Ware fehlt">
  <img src="docs/screens/8_hanse.jpg" width="49%" alt="Übersicht: die Waren der Hanse, was zuerst ausgeht">
  <img src="docs/screens/9_kanal.jpg" width="49%" alt="Der Stecknitzkanal auf der Seekarte: zwei Schleusen und die Schleusenwärterhäuser">
  <img src="docs/screens/10_baustellen.jpg" width="49%" alt="BuildingSites: die Wohnhäuser der Stadt und was gerade gebaut wird, im Seitenfeld">
  <img src="docs/screens/11_stadtwerke.jpg" width="49%" alt="Stadtwerke: Winterhafen, Wasserkunst, Lastadie und Universität">
  <img src="docs/screens/12_universitaet.jpg" width="49%" alt="Die Studienaufträge der Universität im Forschungsfenster">
</p>

## Installation

1. Ladet die Zip-Datei des [neuesten Release](https://github.com/hutzi/patrizier2-gold-enhanced-2027/releases/latest)
   herunter und entpackt sie.
2. Öffnet den Ordner, in dem `Patrizier 2.exe` liegt.
3. Kopiert alles **aus** dem Ordner `Patrizier II Gold` der Zip-Datei hinein (mit Unterordnern) - nicht den Ordner
   selbst: `version.dll` und `ddraw.dll` müssen im selben Ordner wie `Patrizier 2.exe` liegen.
4. Startet das Spiel mit **`Patrizier starten.cmd`** (verhindert die Meldung "Bitte starten Sie P2Setup.exe").

Nach dem ersten Start listet `p3mod\p3mod.log` jeden aktiven Teil; "NICHT" heißt, dieser Teil wurde ausgelassen
und das Spiel verhält sich dort wie das Original. Im Spiel zeigen fünf kleine Bild-Knöpfe unter den Knöpfen des
Seitenfelds, dass die Mod läuft.

Gar kein Protokoll (auch nicht in `%LOCALAPPDATA%\p3mod\p3mod.log`, siehe unten):
- `Patrizier 2.exe` darf nicht in einem Kompatibilitätsmodus laufen: Rechtsklick > Eigenschaften > Kompatibilität,
  dort alles abwählen (auch unter "Einstellungen für alle Benutzer ändern"). Mit Kompatibilitätsmodus gibt Windows
  dem Spiel seine eigene `version.dll` statt der der Mod.
- `version.dll` und `ddraw.dll` müssen im selben Ordner wie `Patrizier 2.exe` liegen, nicht in einem Unterordner
  wie `Patrizier II Gold\Patrizier II Gold\`.
- Die Mod braucht die originale exe des Spiels. Eine von einem anderen Mod veränderte oder mitgebrachte exe (etwa
  für die Auflösung) geht nicht - das Bild kann sich ändern (das ist DDrawCompat), die Mod bleibt aber draußen.
  Das Protokoll meldet dann "ist keine Spiel-exe, die die Mod kennt".
- Ein Virenscanner kann `version.dll` entfernt haben.

Der Download für Steam Patrician III enthält dieselbe Mod; nur die Erklärungen in seinen Einstellungsdateien sind
englisch. Das Protokoll sagt, welches Spiel es gefunden hat und aus welchem Download die Einstellungen stammen.

| Datei | Was sie ist |
|---|---|
| `version.dll` | die Mod |
| `ddraw.dll` | [DDrawCompat](https://github.com/narzoul/DDrawCompat) 0.7.2 von narzoul, unverändert (0BSD) - lässt das Spiel unter aktuellem Windows laufen und lädt die Mod |
| `DDrawCompat.ini` | Einstellungen von DDrawCompat |
| `Patrizier starten.cmd` | startet das Spiel mit `/norescheck` |
| `p3mod\p3mod.ini` | alle Einstellungen der Mod |
| `p3mod\karacke\...`, `images\...`, `iso\lcr\...`, `Videos\Karacke.sks` | Bilder und Video der Karacke |
| `images\module_stadtkarte\_X_...`, `iso\let\_X_...` | Bilder der Lastadie und der Universität |

Ist der Spielordner nicht beschreibbar, schreibt die Mod ihre Dateien nach `%LOCALAPPDATA%\p3mod\`.

## Einstellungen

`p3mod\p3mod.ini`, Abschnitt `[mods]`: eine Zeile je Teil, `1` = an, `0` = aus; `All=0` schaltet die ganze Mod
ab. Gilt ab dem nächsten Start. Die Abschnitte darunter enthalten die Details; jeder Schlüssel ist in der Datei
erklärt.

### Bildschirm

- `[display] Width` / `Height` (Standard `auto` = Größe des Monitors) ersetzen die beiden großen
  Bildschirmmodi; wählt einen davon in den Optionen. Größte Breite **4636** (Grenze der Stadtkarte).
- 4K-Monitor mit winziger Schrift: eine kleinere Größe eintragen (z. B. 1920x1080), sie wird hochskaliert.
- Über 2684 x 1842 wird die Seekarte vergrößert, bis sie die Ansicht füllt (`SeaMapZoom`).
- `VBlankWait=0`: die Grafik-Engine der Steam-Fassung wartet nicht mehr vor jedem Bild auf den Bildwechsel des
  Monitors. Die Grafik-Engine von Patrizier II Gold wartet dort nicht, der Schalter ändert darin nichts.
- `TextureCache=256`: die Grafik-Engine darf bis zu 256 MB entpackte Bilder behalten (das Spiel erlaubt 48 MB, die
  Steam-Fassung nur 16 MB). Weniger Ruckeln, weil dieselben Bilder nicht immer wieder entpackt werden.
- Vollbild: die Größe muss in `DDrawCompat.ini` unter `SupportedResolutions` stehen
  ([Optionen](https://github.com/narzoul/DDrawCompat/wiki/Configuration)).
- Ersetzt "Auflösung ändern" und ähnliche Programme; deren Dateien werden angepasst. Keine veränderte exe
  (etwa `newPatrizier.exe`) starten.

### Fenstermodus

- `[display] Window=1` (Vorgabe) - ein echtes Fenster (Alt+Tab ohne schwarzes Bild); `0` = das eigene Vollbild des Spiels.
- `WindowFrame` - `0` (Vorgabe) rahmenlos auf dem ganzen Monitor, sieht aus wie Vollbild; `1` mit Titelleiste.
- `WindowScale` - `0` ganzer Faktor (am schärfsten), `fit` größter passender Faktor, oder eine Zahl wie `1.5`.
- `WindowMouseLock` - hält die Maus im aktiven Fenster. `WindowX` / `WindowY` - Position, `-1` = mittig.

Beispiel für 5120x2160: `Width=2560`, `Height=1080`, `Window=1`, `WindowFrame=0`, `WindowScale=0`.

## Was die Mod ändert

Jeder Teil ist ab Werk eingeschaltet; setzt seine Zeile in `[mods]` auf `0`, um ihn abzuschalten.

Bauen
- **NoAutoStreets** - keine automatischen Straßen beim Setzen von Gebäuden.
- **NoReservedPlots** - ein neuer Betrieb hält den Platz neben sich nicht mehr frei.
- **NoOverflow** - sehr große Gruppen eines Betriebs verlieren ihre Produktion nicht mehr.

Schiffe und See
- **Pirates** - Piraten greifen keine stärkeren Ziele mehr an. `[pirates] MaxTargetStrength`.
- **Karacke** - die Karacke, ein fünfter Schiffstyp nach dem Holk (800-1000 Last, eigene Grafik). `[karacke]`.
- **AutoNames** - neue Schiffe werden ohne Namensfenster getauft.
- **PirateBands** - Zahl der Piratenbanden, `[pirates] Bands` (0-5).
- **PirateGrowth** - eine Piratenflotte, die 30 Tage kein Schiff verliert, bekommt eines dazu, bis 8 (das Spiel:
  höchstens 3). `[pirates] GrowDays`, `GrowMax`.
- **PirateRaids** - Piratenflotten ab 4 Schiffen greifen Städte an, jede Stadt, nahe öfter (das Spiel: nur die
  ersten 16). Euer Kontor warnt Euch per Brief, wenn eine Flotte Kurs auf seine Stadt nimmt. `[pirates] RaidShips`.
- **PirateLord** - eine Flotte in voller Größe bekommt einen Anführer mit Namen; die Hanse zahlt Kopfgeld für jedes
  seiner Schiffe, das Ihr schlagt, und die überfallenen Städte danken es Euch. Braucht PirateGrowth.
  `[pirates] Bounty`.
- **PiratePlunder** - Piraten, die in eine Stadt eindringen, nehmen alle Waren ihres Marktes und die Stadtkasse mit;
  die Kontore bleiben verschont. `[pirates] PlunderPct`.
- **Captains** - in jeder Kneipe wartet ein Kapitän auf Euch.
- **SeaMap** - alle fremden Schiffe in Sichtweite werden gezeigt; Rechtsklick greift an.
- **HarbourShips** - Stadtbanner zählen bis 99 Schiffe (vorher 9).
- **Weapons** - Waffenschmiede arbeiten dreimal so schnell: Schiffswaffen, Entermesser und die Handwaffen der
  Stadtwache (Schwerter, Bögen, Armbrüste, Musketen). `[weapons] Speed`.
- **WeaponPlaces** - andere Waffenplätze je Schiffstyp und Ausbaustufe, `[battle]`. Das Führungsschiff eines
  Konvois braucht dann Feuerkraft 40 statt 67 (`ConvoyPower`).
- **WeaponDamage** - Waffen richten 150 % Schaden an. `[battle] DamagePercent`.

Handelsrouten
- **RepairEveryStop** - Routenschiffe unter 90 % werden an jedem Halt mit Werft repariert; eine Route mit Halten,
  die "reparieren" haben, nur dort.
- **RepairDetour** - beschädigte Schiffe laufen einen Halt nur zur Reparatur an.
- **IceKeepRoutes** - Eis bricht keine Handelsrouten mehr ab.
- **FillShip / FillOffice** - "lade N" = bis N an Bord; "entlade N" = bis N im Kontor (Spiel: bei jedem
  Besuch N mehr).
- **RouteManager** - für Schiffe namens `+...` ein täglicher Versorgungsplan in `p3mod\report.txt`; mit
  `[routes] Apply=1` werden Lade- und feste Entlademengen täglich neu gesetzt. Schiffsnamen nehmen nur Buchstaben, Ziffern,
  Leerzeichen, `-` und `+` an.
- **TripTime** - die Routenseite zeigt die Dauer einer Rundreise ("Route: 6,5 Tage").
- **FirePower** - über fünf roten Kugeln zeigt die Schiffsanzeige goldene (eine goldene = fünf rote, fünf goldene
  etwa 11.000) und schreibt die Feuerkraft des Konvois darunter; die Konvoiliste zeigt die Feuerkraft jedes Eurer
  Schiffe neben seiner Flagge (0 = unbewaffnet).

Städte, Familie und Hanse
- **FeedThePoor** - eine großzügige Armenspeisung wirkt 30 Tage. `[church]`.
- **BuyFreeHint** - die Freikauf-Seite einer Belagerung bewertet Euer Gebot.
- **SpouseSteward** - der Ehepartner führt das Heimatkontor, kein Lohn für den Verwalter.
- **SpouseFeeding** - der Ehepartner wiederholt Eure Armenspeisung alle 30 Tage.
- **DowryCarrack** - die Mitgift ist immer eine Karacke.
- **SpouseStanding** - verheiratet: mehr Ansehen und Gewicht bei der Bürgermeisterwahl.
- **SiegeWarning** - ein Brief, bevor der Landesfürst eine Stadt mit Eurem Kontor belagert.
- **CreditHint** - der Brief zum Warenkredit nennt die voraussichtliche Rückzahlung.
- **TownLimit** - Städte lassen sich bis 40 gründen (vorher 26).
- **TownWareFix** - eine neue Stadt bekommt die richtigen Betriebe.
- **TownPicker** - Waren und Importe einer neuen Stadt selbst wählen. `[towns]`.
- **NoRivalTowns** - andere Kaufleute gründen keine Städte mehr.
- **AldermanEnvoy** - als Eldermann der Hanse verhandelt Ihr am Tor jeder Stadt mit dem Abgesandten des Landesfürsten
  (im Spiel: nur in der Heimatstadt oder als Bürgermeister der Stadt); die Belagerungswarnung sagt, wo er mit Euch verhandelt.
  Wo Ihr nicht Bürgermeister seid, zeigt „Geschenke“ die Stimmung des Landesfürsten, und Ihr schenkt aus eigener
  Tasche (der Bürgermeister schenkt aus der Stadtkasse).
- **TownUpgrade** - der Eldermann-Auftrag „Stadt zu neuem Glanz“ wählt eine Hansefaktorei, sonst ein
  Hansekontor. Nach Eurem Erfolg hebt die Hanse sie eine Stufe (Faktorei zum Kontor, Kontor zur Hansestadt) und baut,
  was ihr an Werft, Gildehaus und Badehaus fehlt.
- **Canal** - der Stecknitzkanal zwischen Lübeck und der Elbe als großes Werk der Hanse, siehe
  [Stecknitzkanal](#stecknitzkanal). Solange er offen ist, stehen Name, Banner und Warenbild von Lübeck auf der
  Seekarte rechts unterhalb der Stadt, frei von den Schiffen im Kanal (`MoveLabels`). Piraten werden nicht
  durchgelassen: ihre Schiffe fahren außen herum (`NoPirates`). `[canal]`.
- **BuyRivals** - Betriebe und Häuser eines Konkurrenten bekommen den Hammer über ihrem Fenster: der Konkurrent
  nennt seinen Preis, Ihr kauft oder brecht ab. Preis: `[rivalbuy] Percent` der Baukosten (300). Ihr braucht ein Kontor
  in der Stadt.
- **AdminCopy** - zwei kleine runde Knöpfe am Ende jeder Warenzeile des Verwalters: das Fass gibt die Menge
  dieser Zeile, die Münze ihren Preis an alle anderen Verwalter, die die Ware genauso handeln (verkaufen, einkaufen
  oder, bei der Menge, auch nicht handeln). Richtung und der jeweils andere Wert bleiben, wie sie sind.
- **NoAccusations** - keine Anklagen aus heiterem Himmel.
- **SameDayAuctions** - Eure Versteigerungen finden am selben Tag statt. `[auctions] StartHours`.
- **AutoBid** - ein Kästchen im Versteigerungssaal bietet für Euch mit.
- **Workers** - Betriebe stellen bis doppelt so schnell ein. `[workers] HireFactor`.
- **TownWorks** - große Werke, die Ihr in einer Stadt mit Kontor stiftet: Winterhafen, Wasserkunst, Lastadie und
  die Universität, siehe [Stadtwerke](#stadtwerke). `[works]`.
- **YearlyFair** - einmal im Jahr hält eine Stadt der Hanse den großen Jahrmarkt, jedes Jahr eine andere: 14 Tage
  lang verbraucht sie doppelt so viel von jeder Ware (die Bürger mit ihren Gästen; die Betriebe verbrauchen wie
  immer). Ein Brief kommt 30 Tage vorher. Solange der Jahrmarkt läuft, zählt der „Wochenverbrauch“ der Markthalle
  die Gäste in der Spalte der Bürger mit und sagt das im Titel. Die Seekarte zeigt an der Stadt des Jahrmarkts ein
  Zeichen (blau, ein Zelt): blass ab dem Brief, voll, solange er läuft; der Mauszeiger darüber sagt, wann er beginnt
  oder wie viele Tage er noch läuft (`MapMark`). `[fair]`.
- **TownEvents** - einige Städte zugleich (1 bis 5) durchleben eine Produktionskrise (ihre Betriebe schaffen
  40-60 %) oder eine Blütezeit (140-160 %), 1 bis 12 Monate lang - die Betriebe der Stadt, Eure und die der
  Konkurrenz. Euer Verwalter schreibt, wenn es eine Stadt mit Eurem Kontor trifft; der Informant in der Schänke
  erzählt von den anderen. Auf der Seekarte trägt so eine Stadt ein rundes Zeichen direkt an ihrem Ring (rot mit Pfeil
  nach unten: Krise; grün mit Pfeil nach oben: Blüte), und das Fenster eines Betriebs dort zeigt
  „Produktionskrise (43%)“ statt „Produktion läuft (43%)“. Die Stadt wird gleichmäßig unter den freien Städten
  ausgelost, und nach ihrem Ereignis hat eine Stadt ein Jahr Ruhe (`RestDays`). Eine gut versorgte, glückliche Stadt
  bekommt meist Blütezeiten (20 % Krisen), eine verärgerte meist Krisen (80 %) (`Mood`). Nach der Mod [Real Events](https://github.com/Xapurri/P3---RealEvents) von Xapurri.
  Braucht `Research=1` und `NoOverflow=1`. `[events]`.
- **Language** - Sprachwechsel im Hauptmenü (Dänisch, Deutsch, Estnisch, Finnisch, Italienisch, Lettisch,
  Litauisch, Norwegisch, Russisch, Schwedisch) nach [patrician-mods](https://github.com/bmx666/patrician-mods) von Maksim
  Paimushkin. Bisher nur im Steam-Spiel (Patrician III, siehe das englische Repository); im deutschen Patrizier II
  Gold bleibt der Schalter noch ohne Wirkung, und dieser Download enthält keine Sprachpakete. `[language]`.
- **RivalProgress** - die anderen Kaufleute lernen mit: alle zwei Jahre eine Stufe der See- und Gefechtsforschungen,
  mehr Schiffe (Eure Flotte bremst sie nicht mehr), mehr davon bewaffnet und bemannt, später Karacken, und etwas
  Gold für den, der dauerhaft klamm ist. `[rivals]`.
- **SchoolUpkeep** - jede Schule, die Ihr gestiftet habt, kostet 2.000 Gold je Woche, abgerechnet mit den Löhnen.
  `[school] Upkeep`.
- **PrinceBricks** - der Abgesandte des Landesfürsten kauft am Stadttor immer auch Ziegel, zum üblichen Preis
  seiner Ankäufe (rund 80 bis 100 je Last), zusätzlich zu den Waren, die das Spiel ihm jeden Monat aussucht.

Briefe und Zahlen
- **Messages** - Kästchen, um Briefarten und Ereignisbilder abzuschalten; `p3mod\letters.log`. `[messages] Hide`.
- **JoinRichtfest** - ein Brief für alle Richtfeste eines Tages.
- **JoinLaunches** - ein Brief für alle Stapelläufe eines Tages.
- **WeekSummary** - der Wochenbrief der Kosten endet mit Ausgaben, Einnahmen und Saldo.
- **ThousandsSep** - Tausenderpunkte in der Bilanz und im Wochenbrief der Kosten.
- **Overview** - fünf Knöpfe unter den Knöpfen des Seitenfelds: was jedes Eurer Kontore lagert (Platz, wie voll,
  größte Posten), die Wohnhäuser jeder Kontorstadt (Fachwerk, Giebel, Kaufmann: wie viele, wie voll, im Bau, wie
  zufrieden jede Schicht ist) und Eure Betriebe (Arbeiter, fehlende Ware, Ereignisse wie Belagerung oder Pest).
  Dazu die Waren der ganzen Hanse (erzeugt, verbraucht, Bilanz, wie lange die Märkte reichen) und Eure verwalteten
  Routen (wie voll der Tagesplan jeden Konvoi macht, Ladung jetzt, Rundreise, was nicht stimmt). Filter und Suche.
- **BuildingSites** - in der Stadtansicht füllt ein Pergament das leere Schnitzholz unter dem Infokasten des
  Seitenfelds: die Fachwerk-, Giebel- und Kaufmannshäuser der Stadt (wie viele, wie voll - orange ab 90 %, rot ab
  97 % - und „+N“ im Bau) und jede Art Gebäude, die gerade gebaut wird, Eure eigenen markiert.

Steuerung und Start
- **Display** - Bildschirmgröße und Fenstermodus, siehe oben.
- **WASD** - W, A, S, D bewegen die Ansicht wie die Pfeiltasten.
- **NoIntro** - keine Start-Videos.
- **AutoSaves** - die letzten drei Autospeicherungen bleiben erhalten. `[autosave] Slots`.

Fehler des Originalspiels
- **FixArtillery** - jeder Waffenplatz kann getroffen werden, und auf der richtigen Seite.
- **FixSiegeBeggars** - eine abgewehrte Belagerung hebt die Zufriedenheit der Bettler nicht mehr dauerhaft.
- **FixRouteFiles** - ungepackte Routendateien lassen sich wieder laden.
- **FixBuildTime** - die restliche Bauzeit in einer Stadt stimmt auch, wenn für eine Baustelle nur ein Teil eines Bautrupps übrig ist.
- **FixWallTowers** - während eine Stadt ihre neue Mauer baut, zählen die Tortürme der alten Mauer nicht mehr gegen die sechs Türme,
  so lassen sich alle Türme der neuen Mauer gleich bauen. Bis die neue Mauer fertig ist, schießen nur die Türme der alten.
- **FixPatrolLetter** - kein Absturz der Briefliste mehr nach dem Patrouillen-Auftrag.
- **FixBathHouse** - Bestechungen im Badehaus wirken wie gedacht.
- **FixMarketHall** - die Markthalle zeigt die Produktion einer Woche, nicht eines Tages.
- **FixMoneyOverflow** - keine negativen Werte über 2.147.483.647 Gold; Bargeld bis `[money] MaxCash`.
- **FixFishCost** - die Kosten eines Walfang-Fischers werden nach dem Wert auf Fisch und Tran verteilt (Spiel: 60 / 40).

Immer an (ohne Schalter):
- Zahlen, die nicht passten, werden gekürzt: das Schiffsfeld zeigt Ladung ab 10.000 in Tausend (10.000 als „10k“)
  und den Namen eines Konvois ohne „Konvoi“ davor; das Handelsfenster zeigt Bestände ab 100.000 in Tausend (100.000 als
  „100k“); im Betriebsfenster stehen bei 1.000 Arbeitsplätzen oder mehr die Arbeiter als „1000 (max.)“, wenn alle
  Plätze besetzt sind, sonst als „900/1000“, Mengen ab 1.000 ohne Nachkommastelle („1000“) und ab 10.000 in Tausend
  (10.000 als „10.0k“); die Prozentzahlen der Wohnhäuser einer Stadt laufen nicht mehr in ihre Beschriftung.
- Die Expeditionskarte behält nach einem Klick nicht mehr die alte Markierung und die Spur des Mauszeigers.
- Ein mit dem Kästchen von Messages abgeschaltetes Ereignisbild lässt den Bildschirm nicht mehr verpixelt zurück; im
  Fenstermodus wird nach einem Video der ganze Bildschirm neu gezeichnet.

## Forschung

Klickt eine Schule an, die Ihr gestiftet habt: 30 Forschungen in vier Gruppen (31 mit dem Kanal), eine zur Zeit, mehr Schulen =
schneller. Esc oder X schließt das Fenster. Mit `[mods] Research=1` müssen Karacken, Städte über 26, schnellere
Waffenschmiede und Importe erst erforscht werden. Stufen, Prozent je Stufe, Gold und Tage jeder Forschung lassen sich
in `[research]` einstellen; Texte und Beschreibungen des Fensters zeigen die dort eingestellten Werte.

| Gruppe | Forschungen |
|---|---|
| Seefahrt | Geschützguss, Geschützdrill, Segelkunde, Manöver, Verstärkter Rumpf, Ballistik, Enterkampf, Ausguck |
| Schiffbau | Werftwesen, Zimmerleute, Stauerei, Seemannschaft, Karackenbau, Seeversicherung, Heuerbüro |
| Wirtschaft | Landwirtschaft, Rohstoffe, Handwerk, Buchhaltung, Baukunst, Lagerhaltung, Kaufmannslehre, Bauhütte |
| Hanse | Waffenschmiede, Stadtplanung, Hansetag, Zuwanderung, Festungsbau, Heilkunde, Brandwache, Wasserbaukunst (mit `Canal=1`) |

Was die Forschungen höchstens bringen: Geschütze +25 % Schaden und 25 % kürzere Ladezeit, Segelkunde +15 % Fahrt,
Zimmerleute 30 % weniger Werftzeit, Stauerei +25 % Laderaum, Buchhaltung 5 % weniger Lohn in Euren Betrieben,
Heuerbüro 5 % weniger Heuer auf Euren Schiffen, die drei Ertragsforschungen je +5 %, Bauhütte +50 % Bautrupps,
Zuwanderung +25 % Zuzug, Festungsbau +50 % Turmschaden, Heilkunde halbe Pestdauer, Brandwache 25 % weniger
verbrannte Gebäude, Seeversicherung der halbe Wert eines verlorenen Schiffs. Die Ertragsforschungen brauchen
`NoOverflow=1`.

Der Stand eines Spielstands liegt in `p3mod\research\` - beim Umzug der Spielstände mitnehmen.

## Stadtwerke

`[mods] TownWorks=1`, braucht `Research=1`. Große Werke, die Ihr in einer Stadt mit Kontor stiftet: erst das Gold,
dann Arbeitstage, die sich Baustoffe aus Eurem Kontor dort holen. Ein Tag ohne die Baustoffe ist kein Arbeitstag.
Bestellt wird im Rathaus der Stadt - der Saal hat unten links den Knopf „Stadtwerke“.

<p align="center">
  <img src="docs/screens/13_gebaeude.jpg" width="49%" alt="Die Universität und die Lastadie, wie sie in einer Stadt stehen">
</p>

| Werk | Gold | Tage | Ein Arbeitstag braucht | Was es bringt |
|---|---|---|---|---|
| Winterhafen | 150.000 | 30 | 2 Last Holz, 2 Fass Eisenwaren, 2 Fass Pech | der Hafen friert nie mehr zu (nur dort angeboten, wo er zufrieren kann) |
| Wasserkunst | 250.000 | 60 | 3 Last Ziegel, 2 Last Holz, 2 Fass Eisenwaren | eine Pest dauert halb so lang, ein Feuer erfasst halb so viele Gebäude |
| Lastadie (große Werft) | 500.000 | 60 | 4 Last Holz, 2 Fass Eisenwaren, 2 Fass Pech | zwei Eurer Schiffe sind zugleich im Bau, Reparaturen Eurer Schiffe dauern 50 % kürzer |
| Universität | 1.000.000 | 90 | 3 Last Ziegel, 2 Last Holz, 1 Fass Eisenwaren | Forschung 50 % schneller, dazu das unten Genannte |

Lastadie und Universität brauchen eine Stadt mit 15.000 Einwohnern. Beide stehen auch im Baumenü der Stadt bei den
städtischen Gebäuden: die Lastadie bestellt Ihr dort mit einem Klick, sie wird auf der Werft gebaut, die
weiterarbeitet; für die Universität wählt Ihr dort den Bauplatz, 5 x 5 Felder freies Bauland. Beide haben eigene
Bilder und werden mit Gerüst gebaut. Das Fenster der Werft nennt beide Schiffe im Bau und den Tag, an dem jedes
fertig ist.

Die Universität gibt es einmal im Spiel. Ihr Unterhalt ist der von 3 Schulen (mit `SchoolUpkeep`), und sie bringt:
- **Studentenstadt** - ihre Stadt ist zufriedener (5 Punkte, alle Schichten) und bekommt 60 % mehr Zuwanderer.
- **Lehrerseminar** - Eure eigenen Schulen bringen in jeder Stadt 45 % mehr Zuwanderer statt der 30 % des Spiels.
- **Studienaufträge** - ein Klick auf die Universität öffnet den Reiter „Universität“ des Forschungsfensters. Für
  500.000 Gold arbeiten die Gelehrten ein Jahr für Euch; es läuft nur ein Auftrag zur Zeit, und auf Wunsch wird er
  jedes Jahr neu vergeben. Ein laufender Auftrag lässt sich beenden, um einen anderen zu vergeben - sein Gold ist
  dann verloren.

| Auftrag | Ein Jahr lang |
|---|---|
| Dreifelderwirtschaft | Höfe +10 % Ertrag |
| Hüttenkunde | Rohstoffbetriebe +10 % Ertrag |
| Zunftordnung | Handwerk +10 % Ertrag |
| Pestärzte | keine Pest in Euren Kontorstädten |
| Werber in der Fremde | 50 % mehr Zuwanderer in Euren Kontorstädten |
| Geometrie | Bautrupps in allen Städten 50 % stärker |
| Sternkunde | Eure Schiffe fahren 10 % schneller |

## Stecknitzkanal

`[mods] Canal=1`. Der Kanal, den Lübeck und Hamburg von 1390 bis 1398 gruben, als großes Werk der
Hanse: Schiffe fahren von der Ostsee in die Nordsee, ohne den weiten Weg um Jütland.

<p align="center">
  <img src="docs/screens/kanal_forschung.jpg" width="49%" alt="Die Forschung Wasserbaukunst im Reiter Hanse">
  <img src="docs/screens/kanal_schleusen.jpg" width="49%" alt="Das Fenster des Schleusenwärters: Eure Schiffe durch den Kanal oder um Jütland">
  <img src="docs/screens/kanal_bau.jpg" width="98%" alt="Der Auftrag der Hanse und die Baustelle: Arbeitstage und Baustoffe">
</p>

1. **Forschung** - „Wasserbaukunst“ im Reiter Hanse, 5 Stufen. Mit `Canal=0` wird sie nicht gezeigt.
2. **Auftrag** - ab Stufe 1 bietet Euch die Hanse den Bau an (ein Brief). Der Verlauf ist auf der Seekarte
   abgesteckt; ein Klick auf eine Baustelle öffnet den Auftrag. Die Annahme kostet einmalig 2.500.000 Gold
   (`[canal] StartCost`).
3. **Bau** - 180 Arbeitstage. Jeden Arbeitstag holt sich die Baustelle 15 Last Ziegel, 10 Last Holz, 5 Fass
   Eisenwaren und 5 Fass Pech aus Eurem Kontor in Lübeck (insgesamt 2.700 / 1.800 / 900 / 900). Fehlt eine Ware, ruht
   die Arbeit an diesem Tag, und ein Brief sagt es Euch. Die Hanse zahlt die Löhne. Der Kanal wächst auf der Seekarte
   von der Elbe nach Lübeck; sein Fenster zeigt die Tage, was von jeder Ware geliefert ist und was das Kontor hat.
4. **Offen** - jedes Schiff, auch die der anderen Kaufleute, nimmt den Kanal, wenn er der kürzere Weg ist: Lübeck -
   Hamburg wird etwa 13-mal kürzer. Im Kanal fahren Schiffe mit 25 % ihrer Fahrt (`[canal] SpeedPercent`); jede
   weitere Forschungsstufe gibt ein Viertel davon dazu, bis 50 % auf Stufe 5.
5. **Schleusenwärter** - ein Klick auf eines der beiden Schleusenwärterhäuser entscheidet für Eure Schiffe: „Durch den
   Kanal“ oder „Um Jütland herum“. Das gilt für jeden neuen Kurs; Schiffe auf See behalten ihren Weg.

## Entfernen

Löscht `version.dll`, `ddraw.dll`, `DDrawCompat.ini`, `Patrizier starten.cmd`, den Ordner `p3mod`, die
"karacke"-Dateien unter `images`, `iso\lcr` und `Videos`, `images\frames_listen\p3mod_kugel_gold.tga` sowie die `_X_`-Dateien mit „Lastadie“ oder „Universitaet“
im Namen unter `images\module_stadtkarte` (auch in dessen `FogMaps`) und `iso\let`. Spielstände bleiben ladbar.

## Änderungen

**2026.12.42**
- Die Stadt des Jahrmarkts bekommt auf der Seekarte ein blaues Zeichen mit Zelt (blass, solange er angekündigt ist,
  voll, solange er läuft), mit einem Kästchen, wann er beginnt oder wie viele Tage er noch läuft (`[fair] MapMark`).
- Stadtereignisse losen ihre Stadt gleichmäßig unter den freien Städten aus, und eine Stadt hat nach ihrem Ereignis
  ein Jahr Ruhe (`[events] RestDays`); bisher kam eine Stadt hinter einer Reihe von Städten mit Ereignis viel öfter dran.
- Krise oder Blüte richtet sich nach der Zufriedenheit der Stadt: 20 % Krisen in einer sehr glücklichen Stadt,
  60 % in einer sehr zufriedenen, 80 % in einer verärgerten (`[events] Mood`).
- Die Forschung Waffenschmiede (oder `[weapons] Speed`) beschleunigt auch die Handwaffen (Schwerter, Bögen,
  Armbrüste, Musketen).

**2026.12.41**
- Fehlerbehebung: direkt nach dem Laden eines Spielstands war der Kanal kurz zu, und Schiffe, die da einen Weg
  bekamen, fuhren außen herum; er ist jetzt ab Beginn des Ladens offen, wenn er im Spielstand gebaut ist.
- Fehlerbehebung: die gemessenen Rundreisen der verwalteten Routen bleiben mit jedem Spielstand erhalten, nach dem
  Laden desselben Spielstands steht nicht mehr überall „Rundreise ungemessen“, bis jede Route eine Runde gefahren ist.
- Fehlerbehebung: mit der Forschung Seemannschaft konnte ein Schiff mit der gesenkten Mindestbesatzung auf der
  Seekarte nicht auslaufen („Besatzung zu klein“); auch die erste Besatzung eines neuen Schiffs nutzt den gesenkten Wert.
- Fehlerbehebung: Piraten, die vor Lübeck oder Hamburg warteten, galten als schon im Kanal und fuhren hindurch.

**2026.12.40**
- Fehlerbehebung: seit 2026.12.39 konnte die Seekarte nach dem Scrollen Spuren von Schiffen und Zeichen hinterlassen,
  verschwommene Blöcke zeigen oder einen falschen Streifen nachladen; die Zeichen der Stadtereignisse und ihr Kästchen
  lassen die Karte jetzt nur dort neu zeichnen, wo sie sich geändert haben, wie das Spiel es für seine eigenen tut.
- Fehlerbehebung (FixWallTowers): während eine neue Stadtmauer gebaut wurde, zählten die Tortürme der alten Mauer
  gegen die sechs Türme, der Rest ließ sich erst nach dem Abriss der alten Mauer bauen.

**2026.12.39**
- Neu: der Mauszeiger über dem Zeichen eines Stadtereignisses auf der Seekarte zeigt ein kleines Kästchen: die Stadt,
  Krise oder Blütezeit, etwa wie viel die Betriebe bringen und wie viele Tage noch (`MapTip` in `[events]`).
- Fehlerbehebung: das Zeichen eines Stadtereignisses fehlte nach dem Scrollen der Seekarte manchmal, bis die Maus
  darüberfuhr; Zeichen am Kartenrand werden jetzt teilweise gezeichnet.
- Fehlerbehebung: Forschung startet erst mit einer fertigen Schule; eine Schule im Bau forscht nicht und kostet keinen
  Unterhalt. Ein Klick auf Eure Schule im Bau zeigt ihre verbleibende Bauzeit.
- Fehlerbehebung: in einem neuen Spiel (oder einem Spielstand ganz ohne Handelsroute) blieben Kontore, Betriebe und
  Lager der Übersicht leer, und ihre Routenliste behielt eine Route des zuvor gespielten Spielstands.

**2026.12.38**
- Neu: jede Forschung lässt sich in `p3mod.ini` einstellen (`[research]`): ihre Stufen (bis 10), die Prozent je
  Stufe, Gold und Tage jeder Stufe, dazu die Fass der Lagerhaltung, die Städte des Hansetags und das Tempo der
  Waffenschmiede. Die mitgelieferten Werte sind die bisherigen; das Fenster zeigt die eingestellten Werte.
- Fehlerbehebung (FixBuildTime): zwei zugleich begonnene Gebäude konnten sehr verschiedene Restzeiten zeigen (z.B. 24
  und 9 Tage) - das Originalspiel rechnete die Zeit einer Baustelle nur mit den übrigen Leuten eines Bautrupps. Die
  angezeigten Tage folgen jetzt der wirklichen Tagesarbeit der Bautrupps.
- Fehlerbehebung: auf einer Lastadie, die zwei Schiffe baut, hieß eine Karacke auf dem zweiten Helgen im Werftfenster
  „Holk“.

**2026.12.37**
- Fehlerbehebung: mit offenem Kanal fuhren Schiffe, die von Lübeck oder Hamburg ablegten, die ganze Reise mit etwa
  1 Knoten (dem Kanal-Anteil ihrer Geschwindigkeit): beide Häfen liegen an den Enden des Kanals, und das Spiel
  rechnet die Geschwindigkeit einer Reise im Hafen aus. Schiffe in einer Stadt oder nahe ihrem Hafen bremst der Kanal
  nicht mehr.

**2026.12.36**
- Neu: Feuerkraft ablesbar (FirePower). Über fünf roten Kugeln zeigt die Schiffsanzeige goldene, jede fünf rote wert,
  und die Feuerkraft des Konvois als Zahl; die Konvoiliste zeigt die Feuerkraft jedes Eurer Schiffe (0 = unbewaffnet).
- Fehlerbehebung: die Werft nannte für die Reparatur von Schiffen eines Konvois 0 Tage, und die schnellere Reparatur
  durch die Forschung Zimmerleute und die Lastadie traf die falschen Schiffe (Konvois wurden mit falscher Satzgröße
  gelesen).

**2026.12.35**
- Neu im Steam-Spiel (Patrician III): Italienisch als weitere Sprache. Im deutschen Patrizier II Gold ändert sich
  nichts.

**2026.12.34**
- Neu im Steam-Spiel (Patrician III): Sprachwechsel im Hauptmenü (Language) nach
  [patrician-mods](https://github.com/bmx666/patrician-mods) von Maksim Paimushkin. Im deutschen Patrizier II Gold
  ändert sich nichts; der Schalter `[language]` steht schon in der `p3mod.ini` und bleibt hier ohne Wirkung.

**2026.12.33**
- Neu: solange in einer Stadt der Jahrmarkt läuft (YearlyFair), zählt der „Wochenverbrauch“ der Markthalle die
  Gäste in der Spalte der Bürger mit und sagt das im Titel - bisher zeigte das Fenster die üblichen Zahlen, obwohl
  der Markt doppelt so schnell leer wurde. Die Briefe zum Jahrmarkt sagen jetzt, wessen Verbrauch steigt: der der
  Bürger mit ihren Gästen, nicht der der Betriebe.
- Neu: Piraten werden nicht mehr durch den Stecknitzkanal gelassen - ihre Schiffe fahren außen herum (`NoPirates`
  in `[canal]`).

**2026.12.32**
- Neu: als Eldermann der Hanse (AldermanEnvoy) ist der Knopf „Geschenke“ am Tor einer Stadt, in der Ihr nicht
  Bürgermeister seid, nicht mehr grau: die Seite zeigt die Stimmung des Landesfürsten, und Ihr schenkt aus eigener
  Tasche. Die Stadtkasse bleibt unangetastet; als Bürgermeister ist alles wie im Spiel.
- Neu: solange der Stecknitzkanal offen ist, stehen Name, Schiffsbanner und Warenbild von Lübeck auf der Seekarte
  rechts unterhalb der Stadt - die Reihe der Schiffe, die durch den Kanal kriechen, hat sie verdeckt (`MoveLabels`
  in `[canal]`).

**2026.12.31**
- Neu: eine Stadt in Produktionskrise oder Blütezeit (TownEvents) trägt auf der Seekarte ein rundes Zeichen direkt
  an ihrem Ring - rot mit Pfeil nach unten für die Krise, grün mit Pfeil nach oben für die Blüte (`MapMark` in
  `[events]`).
- Neu: das Fenster eines Betriebs in so einer Stadt nennt den Grund für weniger oder mehr Ertrag:
  „Produktionskrise (43%)“ oder „Blütezeit (152%)“ statt „Produktion läuft“, mit dem Wert des Ereignisses ab dem
  ersten Tag (`PanelHint` in `[events]`).

**2026.12.30**
- Neu: TownEvents - 1 bis 5 Städte zugleich durchleben eine Produktionskrise (ihre Betriebe schaffen 40-60 %) oder
  eine Blütezeit (140-160 %), 1 bis 12 Monate lang. Euer Verwalter schreibt, wenn es eine Stadt mit Eurem Kontor
  trifft, der Informant in der Schänke erzählt von den anderen; `[events]` stellt die Werte ein. Nach der Mod
  [Real Events](https://github.com/Xapurri/P3---RealEvents) von Xapurri - vielen Dank!

**2026.12.29**
- Jeder Teil der Mod ist jetzt ab Werk eingeschaltet (28 Schalter waren bisher aus); jeder lässt sich weiterhin
  abschalten.
- Neu: TownWorks - Winterhafen, Wasserkunst, Lastadie und Universität als große Werke einer Stadt, die beiden
  letzten mit eigenen Gebäuden. Die Universität bringt schnellere Forschung, eine Studentenstadt, das Lehrerseminar
  und sieben Studienaufträge. Siehe [Stadtwerke](#stadtwerke).
- Neu: PirateGrowth, PirateRaids, PirateLord, PiratePlunder - ungeschlagene Piratenflotten wachsen bis 8 Schiffe,
  greifen ab 4 Schiffen jede Stadt an, die größten bekommen einen Anführer mit Kopfgeld auf seine Schiffe, und
  Piraten, die in eine Stadt eindringen, leeren Markt und Stadtkasse.
- Neu: RivalProgress - die anderen Kaufleute bekommen Forschungsstufen, bestellen und bewaffnen mehr Schiffe und
  bauen Karacken.
- Neu: YearlyFair - eine Stadt im Jahr hält den großen Jahrmarkt und verbraucht 14 Tage lang das Doppelte.
- Neu: SchoolUpkeep - 2.000 Gold je Woche für jede gestiftete Schule.
- Neu: PrinceBricks - der Abgesandte des Landesfürsten kauft immer Ziegel.
- Neue Forschungen: Festungsbau (Hafentürme, Belagerungen), Heilkunde (Pest), Brandwache, Seeversicherung und
  Heuerbüro (5 % weniger Heuer auf Euren Schiffen).
- Forschung neu ausbalanciert: Geschützguss und Geschützdrill 5 Stufen (25 %), Segelkunde 1,5 % je Stufe (15 %),
  Zimmerleute 6 % je Stufe (30 %), Stauerei 5 % je Stufe (25 %), Buchhaltung 1 % je Stufe (5 %), Zuwanderung 5 % je
  Stufe (25 %), Bauhütte 10 % je Stufe (50 %). Stufen über einem neuen Höchstwert werden beim Laden gekappt; ein
  Schiff, das mehr geladen hat, als es danach fasst, behält den alten Laderaum, bis es entladen ist.
- Der Bauauftrag des Kanals kostet einmalig 2.500.000 Gold (`[canal] StartCost`).
- Fehlerbehebung: hinter Karacken-Konvois zog auf der Seekarte ein Schleier her.

**2026.12.28**
- Neu: der Stecknitzkanal (`Canal`, aus) - Forschung Wasserbaukunst, der Auftrag der Hanse, 180 Arbeitstage mit
  Baustoffen aus Eurem Kontor in Lübeck, danach ein kurzer Weg von der Ostsee in die Nordsee. Siehe
  [Stecknitzkanal](#stecknitzkanal).
- Neu: TownUpgrade (aus) - der Eldermann-Auftrag hebt eine Hansefaktorei oder ein Hansekontor eine Stufe, mit der
  fehlenden Werft, dem Gildehaus und dem Badehaus.
- Neu: BuildingSites (aus) - ein Pergament im leeren Holz des Seitenfelds zeigt die Wohnhäuser der Stadt (Anzahl, wie
  voll, im Bau) und was gerade gebaut wird.
- Fehlerbehebung (Originalspiel): abgeschnittene Zahlen im Schiffsfeld, im Handelsfenster, im Betriebsfenster und bei
  den Wohnhäusern einer Stadt, dazu „Konvoi“ vor jedem Konvoinamen - große Zahlen lauten jetzt „11k“, „677k“, „37.6k“.
- Fehlerbehebung (Originalspiel): die Expeditionskarte behielt alte Markierungen und die Spur des Mauszeigers.
- Fehlerbehebung: ein mit dem Kästchen von Messages abgeschaltetes Ereignisbild ließ den Bildschirm verpixelt zurück;
  im Fenstermodus wird nach einem Video der ganze Bildschirm neu gezeichnet.

**2026.12.27**
- Fehlerbehebung: auf der Seekarte ließ sich nur ein kleiner Teil einer Karacke anklicken. Das Spiel prüft den
  Bildpunkt unter dem Mauszeiger mit der fest eingebauten Bildgröße seiner eigenen Schiffe (52 x 56); die Bilder der
  Karacke sind 64 x 64, so sah es an der falschen Stelle nach. Jetzt lässt sich das ganze Schiff anklicken wie jedes andere.

**2026.12.26**
- Fehlerbehebung: Forschungsfenster - längere Beschreibungen wurden nach drei Zeilen abgeschnitten. Das Pergament
  ist jetzt höher; jeder Text passt in beiden Sprachen.
- Fehlerbehebung: Übersicht, Routenliste - „Plan hin“ / „Plan zurück“ zählten die vollen Aufträge, auch von Waren,
  die Euer Ladekontor gar nicht hat. Ziegel und Holz zählen in Last (200 Ziegel = 2.000 Fass), und jedes Polster
  wurde mit dem ganzen Restplatz gezählt - fast jede Route stand bei 200-360 % und „Schiffe dazu“. Eine Ware zählt
  jetzt nur so weit, wie das Ladekontor sie hergibt, ein Polster nur so weit, wie es im Zielkontor noch fehlt. In
  Klammern: was der Plan laden würde, wenn Eure Kontore alles hätten („820 (2832)  24 %“) - dann lohnen mehr Schiffe.
- Forschung: Buchhaltung -2 % Löhne je Stufe (-10 % auf Stufe 5, vorher -15 %), Kaufmannslehre 1 % je Stufe (5 % auf
  Stufe 5, vorher 10 %).
- Neue Forschung „Bauhütte“ (Wirtschaft): je Stufe +20 % Bautrupps in jeder Stadt, auf Stufe 5 doppelt so viele -
  es entstehen mehr Gebäude zugleich. Die zusätzlichen Bauleute werden wie Arbeiter aus den Bettlern der Stadt angeworben.
- Fehlerbehebung: ein Extra auf der Routen-Seite der Übersicht und die Sperrmenge des Verwalters im Zielkontor
  wurden zusammengezählt - mit Pech +100 und einer Sperrmenge von 100 hielt die Route 200 mehr als der Bedarf der
  Stadt und brachte viel zu viel (was nicht mehr hineinpasste, blieb an Bord). Beides ist jetzt dasselbe Polster:
  das größere gilt. Im Zielkontor liegt also der Bedarf der Stadt plus Eure Sperrmenge (Pech 100: Bedarf + 100).
- Routenplan: zuerst, was die Städte brauchen, dann Eure Polster (Extra oder Sperrmenge) im Platz, der im Konvoi
  übrig bleibt - die kleinsten zuerst, die größten (Ziegel +200, Holz) nehmen den Rest. Ein großes Extra kommt so
  über mehrere Fahrten zusammen und verdrängt die anderen Waren nicht mehr. Eine Ware belegt dabei nur so viel
  Platz, wie Euer Kontor am Ladeort von ihr hat - was dort fehlt (am Anfang einer Partie: viel), überlässt seinen
  Platz den Polstern. report.txt nennt, wie viel eines Polsters eine Fahrt bringt.
- Übersicht, Routen-Seite: ein Knopf „alle“ neben dem Extra jeder Ware gibt es an jede verwaltete Route weiter, in
  dieselbe Richtung (vom Knoten weg oder zu ihm) - Pech +100 und Ziegel +200 einmal für alle Städte. Eine Ware, die
  auf einer Route in die andere Richtung geht oder dort eigene Aufträge hat, bleibt unberührt.
- Fehlerbehebung: lag weniger im Kontor als die Sperrmenge, wurde die Lücke bis zur Sperrmenge nicht gebracht
  (28 Pech, Sperrmenge 100: nur die 9 für die Stadt wurden geladen, jetzt 81).
- Fehlerbehebung: ein Extra wurde etwa die Hälfte der Zeit übersehen - welche der beiden Städte einer Route vorn
  stand, wechselte während der Fahrt. Die Reihenfolge steht jetzt fest, und eine Ware mit Aufträgen nimmt ihr
  Extra, egal auf welcher Seite es gesetzt wurde.
- Fehlerbehebung: TripTime maß die erste Rundreise nach dem Laden ab dem Moment des Ladens, obwohl das Schiff schon
  unterwegs war - sie kam viel zu kurz heraus (Oslo: 4,5 statt 9,5 Tage), und damit auch der Routenplan direkt nach
  dem Laden (Übersicht: etwa die halbe Ladung). Die erste Rundreise beginnt jetzt beim nächsten Halt des Schiffs.

**2026.12.25**
- Übersicht, Routen: jede Route beginnt mit Eurem Knotenpunkt - von ihren beiden Städten die mit mehr Euren Routen
  („Lübeck → Oslo“) -, und die Liste ist danach gruppiert, der größte Knoten zuerst. Der Plan steht für jede
  Fahrtrichtung einzeln da - „Plan hin“ vom Knoten weg, „Plan zurück“ zu ihm -, denn der Laderaum ist nach dem Entladen wieder frei (vorher wurden beide Richtungen
  zusammengezählt und Eure eigenen Aufträge fehlten: 43 % geplant, während die Schiffe zu 92 % voll zurückkamen).
  Jede Richtung zählt die Mengen des Routen-Verwalters und Eure eigenen Ladungen: eine feste Menge, wie sie ist,
  „max“ aus dem Kontor als das, was Eure Betriebe dort in einer Rundreise mehr erzeugen als verbrauchen (Holz,
  Ziegel ...; geteilt durch die Routen, die sie holen). `+` = ein „max“-Auftrag am Markt, der sich nicht vorhersagen lässt. Ebenso in report.txt, eine
  Zeile je Richtung.
- Neue Lage „an Bord fast voll“: der Konvoi hat gerade 90 % oder mehr geladen.

**2026.12.24**
- Der Fenstermodus ist jetzt Vorgabe: `Window=1`, `WindowFrame=0` - ein Fenster ohne Rahmen, das den ganzen
  Monitor bedeckt und aussieht wie Vollbild, mit Alt+Tab ohne schwarzes Bild. Beim Aktualisieren wird Eure
  p3mod.ini ersetzt, das gilt also auch für Euch.
- Fehlerbehebung: im Vollbild des Spiels (`Window=0`) blitzten die eigenen Fenster der Mod (Übersicht, Forschung,
  Stadtgründung) beim Klick nur kurz auf: das nächste Bild des Spiels übermalte sie. Sie werden jetzt in jedes
  Bild hineingezeichnet.

**2026.12.23**
- Fehlerbehebung: das erforschte Lager (Lagerhaltung) zählte für Diebe wie mehr als zwei Lagerhäuser. Im Spiel
  werden Waren erst ab zwei Lagerhäusern aus einem Kontor gestohlen; mit der Forschung war jedes Kontor mit Waren
  gefährdet, mehrere Diebstähle pro Woche. Dasselbe galt für Einbrüche,
  die ein Konkurrent in Auftrag gibt. Diebe sehen das Lager jetzt ohne die Forschung.
- Fehlerbehebung: mit AutoSaves=1 blieb der Forschungsstand bei „AUTO“, wenn die Autospeicherungen weiterrückten
  (AUTO -> AUTO 2 ...): wer eine ältere Autospeicherung lud, begann die Forschung leer, und das nächste Speichern
  behielt sie leer. Der Stand rückt jetzt mit seiner Autospeicherung mit.
- Fehlerkorrektur (Originalspiel): die Ladung mehrerer Eurer Schiffe zusammengezählt (Schiffsauswahl im
  Handelsrouten- und Schiffsfenster) ließ das Spiel abstürzen, wenn alle zusammen weniger als ein Fass einer Ware
  hatten (ein Rest von 1-199 Einheiten). So ein Rest zählt für den Durchschnittspreis jetzt als ein Fass.
- Fehlerkorrektur (Originalspiel): ein Konvoi behielt Schiffstyp und Laderaum eines Schiffs, das man herausnahm.
  Nach dem Entfernen eines Holks galt ein Konvoi aus Kraiern weiter als zu groß für den Fluss, und seine
  Handelsroute nach Köln fuhr nie los. Eure Konvois werden jetzt vor jeder Routen-Entscheidung aus den Schiffen
  neu gezählt, die wirklich darin sind.
- Versorgungsrouten: ein Überschuss, den eine Stadt selbst an einer Ware erzeugt, wird nicht mehr gegen das
  gerechnet, was Eure Betriebe dort davon verbrauchen. Der Überschuss geht auf den Markt, nicht in Euer Kontor,
  also brachte die Route zu wenig und die Betriebe mussten bei der Stadt kaufen (Stettin: die Stadt erzeugt
  0,9 Last Holz am Tag mehr, als sie braucht, Eure Betriebe brauchen 2,1 - die Route rechnete mit 1,1). Der
  Verbrauch Eurer Betriebe bekommt jetzt die volle Fahrtzeit und ReserveDays.
- Neu: ein fünfter Overview-Knopf (eine Kogge) listet Eure verwalteten Routen: Städte, Schiffe, Laderaum, die
  festen Mengen des Tagesplans in Fass und als Anteil am Laderaum des Konvois, seine Ladung an Bord jetzt, die
  Rundreise und die Lage (auf See / im Hafen, oder was nicht stimmt: zu voll - Schiffe dazu, Rundreise noch nicht
  gemessen, keine feste Menge, kein Kontor am Ziel, ein Schiff mit dem Präfix, das keine Route über zwei Städte
  fährt). Filter: nur ab 80 % oder mit Problem. Man muss die Konvois nicht mehr einzeln anklicken.
- Neu: ein Klick auf eine Route dort zeigt alle 20 Waren (Zielstadt, Bedarf pro Tag, im Kontor, Auftrag jetzt,
  Plan), und jede bekommt mit -10 / -1 / +1 / +10 ein Extra: der Plan hält so viel Last bzw. Fass mehr im
  Zielkontor vor (Holz +50: die Route bringt, was die Stadt braucht, und 50 auf Vorrat, danach nur, was fehlt).
  Eine Ware, die die Route noch nicht fährt, bekommt mit dem ersten Extra ihre Aufträge (aus dem Kontor laden in
  der einen Stadt, ins Kontor entladen in der anderen; der Pfeil-Knopf wählt die Zielstadt) und verliert sie bei 0
  wieder. Waren mit einem eigenen Auftrag (kaufen, verkaufen, „max“) bleiben unberührt; mit Apply=0 wird kein
  Auftrag geändert. Der Plan wird sofort neu gemacht. Gemerkt nach dem Namen der Route in p3mod\routeplus.txt.
- Protokoll: eine exe, die die Mod nicht kennt, wird jetzt immer gemeldet, egal wie sie heißt (vorher nur unter dem
  Namen des Spiels), mit dem Hinweis, was zu tun ist. Beim Start steht außerdem, welches Spiel die Mod gefunden hat
  und ob p3mod.ini und DDrawCompat.ini aus dem passenden Download stammen.
- Fehlerbehebung: report.txt gab jedem Konvoi den doppelten Laderaum, „MORE THAN THE CONVOY CAN CARRY“ kam also erst
  bei doppelter Last.

**2026.12.22**
- Neuer Schalter `[display] VBlankWait` (0 = ab Werk): in der Steam-Fassung wartete die Grafik-Engine vor jedem
  Bild auf den Bildwechsel des Monitors (bis 8 ms bei 120 Hz). Patrizier II Gold wartet dort nicht, hier ändert
  sich nichts; der Schalter ist nur mit dabei, weil beide Fassungen dieselbe Mod benutzen.
- Neuer Schalter `[display] TextureCache` (MB, ab Werk 256, 0 = Grenze des Spiels): die Grafik-Engine behielt nur
  48 MB entpackte Bilder (die Steam-Fassung nur 16 MB, sie liest TextureCacheSize aus gl.cfg nicht) und entpackte
  dieselben Bilder immer wieder - der Hauptgrund für Ruckeln in Städten und beim Öffnen von Fenstern wie der Werft.
- Fehlerbehebung: eine Karacke im Bau hieß in der Seitenleiste der Werft (das Schiff, das gerade gebaut wird) "Holk".
- Änderung: mit RepairEveryStop wird eine Route, die Halte mit "reparieren" hat, nur an diesen Halten repariert
  (bisher an jedem Halt mit Werft - eine langsame Werft konnte ein Schiff wochenlang festhalten). Routen ohne Haken
  reparieren weiter überall.

**2026.12.21**
- Fehlerbehebung: die AdminCopy-Knöpfe und ihre Zeile erschienen auf jeder Seite des Kontors; jetzt nur noch auf "Kontorhandel".

**2026.12.20**
- Änderung: die Forschung **Stadtplanung** hat drei Stufen: 1 Import, 2 Importe, dann bei einer Stadtgründung eine
  vierte Ware mit hoher Leistung (statt der üblichen drei). Waren mit normaler Leistung schaltet sie nicht mehr frei.
  Ein Spiel, das Stufe 4 erreicht hatte, zählt als Stufe 3.
- Neu: **AdminCopy** (ab Werk aus) - eine Ware einmal einstellen und weitergeben: zwei kleine Knöpfe am Ende jeder
  Zeile des Verwalters geben die Menge (Fass) oder den Preis (Münze) an alle anderen Verwalter, die diese Ware auch
  verkaufen, einkaufen oder (Menge) nicht handeln. Eine Zeile unten im Fenster sagt, was ein Knopf tut und wie viele
  Verwalter den Wert bekommen haben.

**2026.12.19**
- Fehlerbehebung: der seltene Absturz in `ddraw_Dll.dll`. Die obere Leiste wird 2276 Pixel breit (Width - 284) aus einem
  Bild von 996 gezeichnet; das Spiel las jede Zeile über das Bildende hinaus und stürzte ab, wenn dort kein Speicher
  war. Die Mod macht das Bild jetzt so breit wie die Leiste (wiederholt, es sieht gleich aus) und gibt `textures.ini`
  die Größen der Bilder, die sie macht.
- Neu: **AldermanEnvoy** (ab Werk aus) - als Eldermann der Hanse verhandelt Ihr am Tor jeder Stadt mit dem Abgesandten
  des Landesfürsten (Warenverkauf, Lieferverträge; Geschenke bleiben Sache des Bürgermeisters). Sein Text dort und die
  Belagerungswarnung sagen es.
- Neu: **BuyRivals** (ab Werk aus) - einen Betrieb oder ein Haus eines Konkurrenten anklicken, dann den Hammer über
  dem Fenster: ein kleines Fenster sagt, dass er zu verkaufen bereit ist, und nennt den Preis (`[rivalbuy] Percent` der
  Baukosten, ab Werk 300), mit Kaufen und Abbrechen. Der Kauf übergibt Gebäude und Geld wie eine Versteigerung; ein
  Haus, das seine Größe ändert, während das Fenster offen ist, wird zum genannten Preis verkauft. Ihr braucht ein
  Kontor in der Stadt; ein Gebäude im Bau oder in einer Versteigerung lässt sich nicht kaufen.
- Fehlerbehebung: **AldermanEnvoy** prüft das echte Amt des Eldermanns (wen die Hanse gewählt hat), nicht ein Merkmal,
  das jeder Kaufmann hatte.

**2026.12.18**
- Neu: **Overview** - vier Knöpfe in der leeren Reihe des Seitenfelds öffnen eine Liste über alle Städte mit
  Eurem Kontor: „Lager“ (gelagerte Last, Platz samt Lagerhäusern im Bau, wie voll, die sechs größten Posten;
  nach Lagermenge sortiert, so seht Ihr, wo sich Waren stauen) und „Wohnhäuser“ (Fachwerk-, Giebel- und
  Kaufmannshäuser je Stadt, wie voll sie sind und wie viele gebaut werden, dazu die Zufriedenheit jeder Schicht
  in den Worten des Spiels; rot = voll, mehr bauen). Ein Klick auf eine Spalte sortiert. Dazu „Betriebe“ (Eure
  Betriebe je Stadt und Art, Arbeiter von der Höchstzahl, im Bau; rot = eine Ware, die die Art braucht, fehlt im
  Kontor, z. B. Viehzucht ohne Salz oder Holz; orange = unter 90 % Arbeiter; „Lage“ nennt rot ein Ereignis der
  Stadt - Belagerung, Pest, Hungersnot, Piraten, Blockade, Boykott, Hafen vereist -, sonst die unzufriedenste
  Schicht). Ein Kästchen je Seite zeigt nur, was Euch braucht (mehr als Platz / ab 80 % voll oder unzufrieden /
  Ereignis, unter 90 % oder Ware fehlt); Tippen wählt Städte nach dem Namen (Rücktaste, Esc löscht).
  „Hanse“ zählt jede Ware über alle Städte und alle Kontore zusammen: was die Betriebe je Woche erzeugen und
  verbrauchen, was die Einwohner essen (die Tagestabelle des Spiels je Schicht), die Bilanz, den Vorrat der Märkte
  und wie viele Tage er reicht; wo sie zuerst ausgeht und wo sie am meisten erzeugt wird. Sortiert nach dem, was
  zuerst ausgeht - so seht Ihr, was der Hanse fehlt und welcher Betrieb sich lohnt.
  Die Knöpfe leuchten unter der Maus auf wie die des Spiels und weichen dessen Knöpfen für ein Schiff oder Gebäude.
- Ein Rechtsklick schließt die Fenster der Mod (Übersicht, Forschung, Stadtsuche) wie die des Spiels: auf dem
  Fenster oder irgendwo über dem Spiel; dieser Klick geht nicht ans Spiel weiter.

**2026.12.17**
- Der RouteManager setzt auch einen festen Entladeauftrag am Zielhalt (mit **FillOffice**: den Bestand, der erreicht
  werden soll, sonst die geladene Menge) - nichts bleibt an Bord, das Kontor wächst nicht endlos. "max" bleibt, wie es ist.
- Der RouteManager misst die Rundreise wie TripTime (seine eigene Messung konnte sie verpassen) und plant sofort,
  sobald die erste Runde bekannt ist. Mit TripTime zeigt die Überschrift der Routenseite: "Misst Rundreise" bis dahin,
  "Nicht verwaltbar", wenn eine `+`-Route nicht passt (zwei Halte in zwei Städten, Kontor-Laden am einen, Kontor-Entladen am anderen).
- RouteManager: was der Verwalter zurückhält (eine Ware, die er erst über einer Menge verkauft), zählt nicht mehr als
  Vorrat für die Stadt; das Kontor wird zusätzlich dazu bis zum Ziel gefüllt.

**2026.12.16**
- Forschungs- und Gründungsfenster zeigen als Mauszeiger die Feder des Spiels statt des Windows-Pfeils.
- RouteManager: das Präfix für Schiffsnamen ist jetzt `+` (`[routes] Prefix`); die Namensfelder des Spiels nehmen kein `#` an.

**2026.12.15**
- Neue Korrektur: **FixFishCost** - im Kontor sieht Fisch eines Walfang-Fischers nicht mehr viel zu teuer und Tran
  nicht mehr viel zu billig aus; die Kosten werden nach dem Wert verteilt (etwa halb und halb).

**2026.12.14**
- Korrektur: mit **WeaponPlaces** konnte ein Kraier keinen Konvoi mehr führen; die Schwelle ist jetzt 40
  (`[battle] ConvoyPower`).
- Korrektur: einstellige Zahlen im Stadtbanner stehen gleichmäßig um das Schiff.

**2026.12.13**
- Neu: **ThousandsSep**, **WeekSummary**, **WASD** (aus); Kästchen für die eigenen Briefe der Mod.
- Korrekturen: Bilanz über 2.147.483.647; ein unsichtbares Fenster, das Klicks abfing; die amtlichen Briefe der
  Mod; die Maus im Forschungsfenster.

**2026.12.12**
- Neu: **TripTime**, **PirateBands**, **AutoNames**, **JoinLaunches**, **AutoSaves**, **FeedThePoor**,
  **BuyFreeHint**, **SpouseSteward**, **AutoBid**, **SpouseFeeding**, **DowryCarrack**, **SpouseStanding**,
  **SiegeWarning**, **CreditHint**, Kästchen in Briefen, `[money] MaxCash`, `Width/Height=auto`.
- Fehler des Originalspiels: **FixArtillery**, **FixSiegeBeggars**, **FixRouteFiles**, **FixPatrolLetter**,
  **FixBathHouse**, **FixMarketHall**, **FixMoneyOverflow**.

**2026.12.1 - 2026.12.11**
- Erste Versionen: Bauen, Karacke, Piraten, Kapitäne, Seekarte, Waffenschmiede, Handelsrouten, Städte,
  Forschung, Fenstermodus, Bildschirmgröße, Seekarten-Zoom; alles auf Deutsch, auch das Protokoll.

## Dank

- [DDrawCompat](https://github.com/narzoul/DDrawCompat) von narzoul (0BSD) - unverändert als `ddraw.dll` dabei.
- Die Ursachen der behobenen Originalfehler hat die [P3Modding](https://github.com/P3Modding)-Gemeinschaft gefunden.
- Die Stadtereignisse (Produktionskrise und Blütezeit, das Gerücht des Informanten) sind die Idee der Mod
  [Real Events](https://github.com/Xapurri/P3---RealEvents) von Xapurri (Apache-2.0), hier für beide Spiele neu gebaut.
- Patrizier II / Patrician III ist ein Spiel von Ascaron Entertainment. Dies ist eine inoffizielle Fan-Mod; sie
  enthält keine Dateien des Originalspiels.

## Lizenz

[MIT-Lizenz](LICENSE). DDrawCompat behält seine 0BSD-Lizenz; Logo und Grafik des Spiels auf den Bildern bleiben
bei ihren Rechteinhabern - siehe [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
