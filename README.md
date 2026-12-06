# hrrr-data

Pipeline, die 10-m-Wind (Open-Meteo `.om`-Dateien) in vor-komprimierte
Web-Mercator-Kacheln umrechnet und nach Bunny Storage hochlaedt.

Das Modell ist per `MODEL` waehlbar. **HRRR und RRFS laufen parallel** als
getrennte Deployments (eigene Storage-/Pull Zone pro Modell):

| `MODEL` | Rolle | Horizont |
|---|---|---|
| `ncep_hrrr_conus_15min` | Produktion 1 (`sync.yml`, Zone `gdsfgfsdgsfd`) | +18 h (inkl. +0:00) |
| `ncep_rrfs_conus_15min` | Produktion 2 (`sync-rrfs.yml`, Zone `rrfs`) | +18 h (erste Datei +0:15, **kein** +0:00) |
| `knmi_harmonie_arome_europe` | KNMI HARMONIE Europe, 5,5 km, stuendlich | bis +60 h verfuegbar; `sync-knmi.yml` liest +0...+28 h |
| `ncep_nbm_conus` | NBM CONUS, 2,54 km, stuendlich | stuendlich bis +36 h, dann 3-stuendlich bis ~+260 h; `sync-nbm.yml` liest +0...+30 h |

Welches Windfeld in der `.om` steckt (u/v oder Betrag/Richtung), erkennt
`process.py` selbst - es gibt keinen weiteren Modellschalter. RRFS/NBM/KNMI
liefern `wind_speed_10m`/`wind_direction_10m` (bereits True North); HRRR
liefert **grid-relative u/v** (`uvRelativeToGrid=1`). Diese Drehung
(`a = sin(38.5°) * (lon + 97.5)`, bis ca. +-23° am Gitterrand) macht
`rotate_to_true_north()` in `process.py`, gesteuert ueber das Klassenattribut
`north_rotation` (nur `HrrrWindProcessor` gesetzt).

KNMI-Besonderheiten (in `process.py` als `KnmiWindProcessor` gekapselt):

- rotiertes Lat/Lon (`o_lat_p=35`, `lon_0=-8`), 676 x 564, `dx = dy = -0,05°`
  (= 5,56 km), Daten zeilenweise Sued->Nord
- Zielgitter 0,05° regulaeres Lat/Lon; `max_zoom = 6`, `finest_stride = 1`
  (eine z6-Kachel = 4x Flaeche einer z7-Kachel bei voller Aufloesung)
- geografische Huelle **37,74...69,55 °N / -42,08...38,76 °O**; die `BBOX` im
  `crs_wkt` der .om ist nur die SW-/NE-Ecke und deckt Island/Nordatlantik nicht ab
- Quelle ist `wind_speed_10m`/`wind_direction_10m` (True North, "woher");
  `read_wind_uv()` rechnet das in geografische u/v um
- Erwartung: ~194 Kacheln/Zeitstempel, Ø 7,7 KiB, ~1,5 MiB/ts,
  29 ts (+0...+28) = ~42 MiB und ~5.600 Dateien

NBM-Besonderheiten (in `process.py` als `NbmWindProcessor` gekapselt):

- eigenes LCC-Gitter (Kugel 6371200, SP 25, `lon_0 = -95`, `lat_0 = 0`),
  2345 x 1597, `dx = dy = 2539,7 m` - **nicht** das HRRR-Gitter; die
  Projektion ist deshalb eine parametrisierte `_LambertConformal`-Klasse
- geografische Huelle: 19,23...54,37 °N / -126,28...-59,04 °O (Gitterecken);
  der abgetastete Rand reicht etwas weiter, wie bei HRRR
- Zielgitter **0,0225°** regulaeres Lat/Lon = 2505 m meridional und damit
  ohne Unterabtastung gegenueber den 2539,7 m der Quelle
- `max_zoom = 7`, `finest_stride = 1`: eine z7-Kachel hat hier 125 Knoten pro
  Kante (HRRR: 112,5) - gleiche Groessenordnung, keine Frontend-Aenderung
- Quelle ist `wind_speed_10m`/`wind_direction_10m` (m/s, True North, "woher")
- Erwartung: ~600 Kacheln/Zeitstempel (Domain ist groesser als HRRR),
  31 ts (+0...+30) = ~19.000 Dateien, ~400 MiB

Alle Modelle schreiben dieselbe Format-ID `hrrr-wind-int16-delta` - das
Payload-Layout (24 B Geo-Header, int16-Delta, Sentinel, Skala) ist identisch,
damit braucht der Client nur eine einzige ID in `SUPPORTED_FORMAT_IDS`.
Die Modellunterscheidung passiert ausschliesslich ueber die Pull Zone.

Die Frische unterscheidet sich: HRRR ist ~1,5 h nach Run-Start vollstaendig,
RRFS erst nach ~2,5 h. Der Trigger (Cloudflare Worker) sucht deshalb ein
6-h-Fenster ab.

## Ablauf

```
pipeline/src/pipeline.py       .om herunterladen -> resampeln -> Tiles schreiben -> index.json
pipeline/src/upload_bunny.py   Run nach runs/<run>/ hochladen -> index.json umschalten -> alte Runs loeschen
.github/workflows/pipeline.yml Reusable Workflow mit allen Steps (Checkout, Python, run, Upload)
.github/workflows/sync*.yml    Duenne Aufrufer: Modell, Zone, Secret, Timeout, Horizont
```

Starten (manuell):

```
TARGET_RUN=2026-10-27T12:00 OUTPUT_DIR=./t python pipeline/src/pipeline.py
```

`TARGET_RUN` ist der Run im Format `YYYY-MM-DDTHH:MM` (UTC). Fehlt er,
wird `jetzt - 3h` auf die volle Stunde verwendet (der neueste RRFS-Run ist
~2,5 h nach Run-Start verfuegbar). Weitere Env-Variablen:
`MODEL`, `OUTPUT_DIR`, `TEMP_OM_DIR`, `HORIZON_15MIN_HOURS` (Default 6),
`HORIZON_END_HOURS` (Default 18), `PRED_GZIP_LEVEL`.

RRFS-Beispiel:

```
MODEL=ncep_rrfs_conus_15min TARGET_RUN=2026-11-15T09:00 OUTPUT_DIR=./t \
    python pipeline/src/pipeline.py
```

KNMI-Beispiel (29 stuendliche Schritte, `z6`):

```
MODEL=knmi_harmonie_arome_europe TARGET_RUN=2026-11-21T06:00 \
    HORIZON_END_HOURS=28 OUTPUT_DIR=./t python pipeline/src/pipeline.py
```

NBM-Beispiel (31 stuendliche Schritte, `z7`, 0,0225 Grad):

```
MODEL=ncep_nbm_conus TARGET_RUN=2026-11-21T11:00 OUTPUT_DIR=./t \
    python pipeline/src/pipeline.py
```

`HORIZON_END_HOURS` faellt hier auf `NbmWindProcessor.default_horizon_hours`
(30 h) zurueck; explizit setzen ueberschreibt das.

Schneller Smoke-Test (nur zwei Schritte): `HORIZON_END_HOURS=1` setzen.

## Einzelnen Zeitschritt pruefen (ohne Volumen)

`pipeline/tools/check_wind.py` prueft die ganze Kette an **einem**
Zeitschritt und braucht dafuer nur eine lokale `.om`-Datei (13 MB):

```
python pipeline/tools/check_wind.py --om /pfad/rrfs_1200.om \
    --api-model ncep_rrfs_conus_15min
```

Es laesst die echte Pipeline auf der Datei laufen, dekodiert die erzeugten
Kacheln an sieben Testpunkten und vergleicht sie mit dem Quellwert an der
entsprechenden LCC-Gitterzelle. Geprueft werden damit Format-Erkennung,
Umrechnung, Gitterabbildung, Nordausrichtung, Delta-Kodierung und Skala -
also alles ausser der Zeitreihen-Logik (index.json, Horizont, Pruning).

Die Richtungs*konvention* (True North, "woher") kann der Rueckvergleich
nicht beweisen, weil sie auf dem Rueckweg wieder herausfaellt; dafuer dient
`--api-model` (winziger JSON-Request). Referenzwerte aus dem Betrieb:
max. Abweichung Quelle<->Kachel ca. 0,9 m/s und 3 Grad (bilineares
Resampling von 3 km auf 0,025 Grad).

Ein voller Lauf umfasst ~37 Zeitstempel (25 x 15 min bis +6 h, danach 12
stuendliche bis +18 h) mit ~613 Kacheln je Zeitstempel.

## Layout in der Storage-Zone

```
runs/<run>/tiles/<ts>/<z>/<x>/<y>.bin    vor-komprimiert (gzip)
index.json                               Root: Timestamps, Format, Bounds, Coverage, tiles_url
```

`index.json` ist der einzige Einstiegspunkt und wird erst umgeschaltet, wenn der
komplette Run oben ist (atomarer Switch). Danach werden aeltere Runs geloescht
(`--keep-runs`, Default 1).

## Zone und Workflows (Parallelbetrieb)

Jedes live angebotene Modell hat eine **eigene** Storage- und Pull Zone. Das
ist zwingend, weil Run-IDs modellunabhaengig sind (`YYYYMMDD_HHMM`) und
`index.json` pro Zone eindeutig ist. `trigger.js` fragt die Modelle unabhaengig
ab (Konfigurationsarray `MODELS`) und dispatcht je Modell seinen Workflow.

| Workflow | Modell | Zone | Pull Zone | Secret | Status |
|---|---|---|---|---|---|
| `sync.yml` | `ncep_hrrr_conus_15min` | `gdsfgfsdgsfd` | `hrrr.b-cdn.net` | `BUNNY_STORAGE_PASSWORD` | **Produktion**, per Trigger |
| `sync-rrfs.yml` | `ncep_rrfs_conus_15min` | `rrfs` | `rrfs.b-cdn.net` | `BUNNY_STORAGE_PASSWORD_RRFS` | **Produktion**, per Trigger |
| `sync-knmi.yml` | `knmi_harmonie_arome_europe` | `test` | - | `BUNNY_STORAGE_PASSWORD_TEST` | manuell, Testbetrieb |
| `sync-nbm.yml` | `ncep_nbm_conus` | `test` | - | `BUNNY_STORAGE_PASSWORD_TEST` | manuell, Testbetrieb |

Die Zonen sind getrennt, damit `--prune` nie die Runs des anderen Modells
loescht und ein Modellausfall das andere nicht blockiert. `index.json` enthaelt
jetzt auch den Modellnamen (`model`), damit Betrieb und Client die Quelle
zuordnen koennen.

Die eigentliche Logik (Checkout, Python-Setup, Pipeline-Lauf, Index-Check,
Upload + Prune) steht **einmal** in `pipeline.yml` (`on: workflow_call`). Die
vier `sync*.yml` sind nur noch Aufrufer mit `model`, `zone`, Timeout, Horizont,
`keep_runs` und der Zuordnung des Bunny-Secrets - der Secret-Name ist im
Aufrufer immer `BUNNY_STORAGE_PASSWORD`, dahinter liegt per Workflow das
richtige Secret. Aenderungen an den Steps gibt es damit nur an einer Stelle.

**Frontend:** pro Modell die passende Pull Zone verwenden (`hrrr.b-cdn.net`
bzw. `rrfs.b-cdn.net`); die Format-ID `hrrr-wind-int16-delta` ist bei allen
Modellen identisch, es reicht also eine ID plus Host-/Modell-Auswahl.

`sync-knmi.yml` und `sync-nbm.yml` werden **manuell** per `workflow_dispatch`
gestartet und schreiben in die gemeinsame Test-Zone `test` (nicht in eine
Produktionszone). Achtung: KNMI und NBM teilen sich dort `index.json` und
raeumen sich mit `--prune` gegenseitig die `runs/` weg - es ist also immer nur
ein Modell live. Die Run-IDs sind dort 11-stellig (`YYYYMMDD_HH`).

Neues Modell parallel anbieten: eigenen Workflow + eigene Zone/Secret/Pull Zone
anlegen und einen Eintrag in `MODELS` (`trigger.js`) ergaenzen.

## Rollback / Modellausfall

Beide Modelle laufen parallel in eigenen Zonen - ein Ausfall von HRRR betrifft
RRFS nicht. Faellt ein Modell weg, stellt der Trigger fuer dieses Modell ein und
loggt das; das andere laeuft weiter. Ein manueller Rollback ist nur noetig, wenn
ein Modell dauerhaft ersetzt werden soll: dann `MODEL` im jeweiligen Workflow
umstellen (gleiches Gitter, gleiche Kacheln). Innerhalb einer Zone gilt
`--keep-runs` (Default 1), d. h. das Rollback-Fenster ueber die Zone selbst ist
kurz; fuer den ersten Lauf nach einer Umschaltung empfiehlt sich `--keep-runs 3`.

## Kachel-Format

```
[Geo-Header 24 B][u_len 4 B][v_len 4 B][u_int16][v_int16]   als EIN gzip-Strom
```

- Geo-Header: 6 x float32 LE (`origin_lng`, `origin_lat`, `delta_lng`,
  `delta_lat`, `rows`, `cols`)
- beide Streams row-major, North-Up (Zeile 0 = Nordrand), pro Zeile
  delta-kodiert, Spalte 0 ist der absolute Anker
- Skala 0.05 m/s pro int16-Schritt, Sentinel `-20000` = NaN

## Einmalige Bunny-Konfiguration

Die Storage-HTTP-API kann keine Response-Header speichern - alle Header
existieren ausschliesslich als Edge Rule im Pull Zone:

| Regel | Einstellung |
|---|---|
| Override Cache Time | `0`, Condition *File Extension = json* |
| Set Response Header (`*.bin`) | `Content-Encoding: gzip` |
| Set Response Header (`*.bin`) | `Cache-Control: no-store, no-transform` |
| Set Response Header (`*.json`) | `Cache-Control: no-store` (Browser-Cache, nicht Edge) |
| CORS | `Access-Control-Allow-Origin: *` |

- `Content-Encoding: gzip` ist Pflicht, weil die Kacheln bereits komprimiert
  sind: der Browser entpackt sie dann transparent, `response.arrayBuffer()`
  liefert die rohen Tile-Bytes.
- `no-transform` bleibt Pflicht, solange vor-komprimiert wird - sonst packt der
  CDN die bereits gzip-komprimierten Kacheln ein zweites Mal ein.
- Die Cache-Override-Regel greift nur, wenn das Objekt noch nicht im Cache
  liegt - nach dem Anlegen einmal "Purge Cache" klicken.

Pruefen nach dem ersten Deploy:

```
curl -sI https://<pullzone-host>/runs/<run>/tiles/<ts>/7/20/51.bin
   -> content-encoding: gzip
```
