# Browsercraft Soundtrack

Instrumentale Musik für [Browsercraft](https://github.com/frankhildebrandt/browsercraft). Jedes Biom hat sechs Stücke. In der Reihenfolge ihrer Slotnummer begleiten sie Morgendämmerung, Inselankunft, Rückkehr zum Startpunkt, Erfolge, Wetterwechsel und Nacht.

## Musik verwenden

Die Aufnahmen und die begleitenden Track-Metadaten stehen, soweit den Beitragenden daran Rechte zustehen, unter [Creative Commons Namensnennung 4.0 International](LICENSE). Die Lizenz erlaubt Weitergabe, Bearbeitung und kommerzielle Nutzung. Bitte nenne „Browsercraft Soundtrack“, verlinke dieses Repository und die Lizenz und kennzeichne eigene Änderungen.

Beispiel für Spielcredits: **[Browsercraft Soundtrack](https://github.com/frankhildebrandt/browsercraft-soundtrack)** · erzeugt mit YuE2 · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Herkunft

Die Stücke wurden lokal mit Music Generator und YuE2-3B BF16 aus Textvorgaben für Landschaft, Stimmung, Instrumente und Spielsituation erzeugt. Die Aufträge sind instrumental und verzeichnen keine Audio-Vorlage. Die Generierungssoftware nennt den wirksamen Stiltext im Feld `caption`. Auch die originalen Eingabefelder `style` und `prompt` sind dokumentiert. Ein leeres `prompt`-Feld ist daher möglich.

Der Browsercraft-Export verwendet FFmpeg zur Lautheitsnormalisierung (−20 LUFS, True Peak −1,5 dBTP, LRA 11) und kodiert die Spielfassung mit libmp3lame in Stereo bei 44,1 kHz. Die ältere Exportfassung begrenzte außerdem die Spieldauer. Im Track-Datensatz bezeichnet `duration` die Länge der Spiel-MP3. Die gewünschte Dauer und die Einstellungen des ursprünglichen Renderings stehen unter `generation`.

Die Modellgewichte haben eigene Lizenzbedingungen. Die zusätzliche Erlaubnis für Einzelkreative behandelt ausdrücklich die Veröffentlichung und Lizenzierung der erzeugten Aufnahmen. [YuE2-Modelllizenz beim verwendeten Lizenzstand](https://github.com/multimodal-art-projection/YuE/blob/cbb3b060725ddd95ac6e6237cfb709e153da5988/MODEL_LICENSE)

## Dateien und Wiedergabe

| Pfad | Inhalt |
| --- | --- |
| `<biom>/catalog.json` | Spielkatalog mit Slot, Track-ID, Titel und Dauer in Sekunden |
| `<biom>/<track-id>.mp3` | Fertige Spielaufnahme |
| `<biom>/<track-id>.json` | Vollständiger SHA-256 der MP3, Song-ID, Datum, Prompt, Seeds, Modell- und Laufzeitrevisionen, Modellprüfsummen und Lizenz |

Ein erster Einstieg ist der [Katalog für die Alpen](alpen/catalog.json). Aus einer Track-ID lassen sich MP3 und Metadaten im selben Ordner öffnen.

Sobald das Repository öffentlich ist, kann Browsercraft beim Client-Build diese Basisadresse verwenden:

```text
VITE_SOUNDTRACK_BASE_URL=https://raw.githubusercontent.com/frankhildebrandt/browsercraft-soundtrack/<vollständige-commit-id>/
```

Während der privaten Vorbereitung bleibt die Variable für öffentliche Spiel-Builds ungesetzt. Browsercraft verwendet dann seinen Spielserver. Der lokale Export aus ausgewählten Spielkatalogen und der Musikgenerator-Datenbank ist in der [Browsercraft-Dokumentation zur Biommusik](https://github.com/frankhildebrandt/browsercraft/blob/main/docs/inselwelt.md) beschrieben.
