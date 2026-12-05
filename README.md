# شرح المقدمة الجزرية – Dr. Yahya al-Ghouthani – Transkripte

Automatische Transkripte der YouTube-Playlist
[شرح المقدمة الجزرية](https://www.youtube.com/playlist?list=PLJN0i5WJcTaxqJY-uTcGDJIEkI_NVJ_Ev)
von د. يحيى الغوثاني (Dr. Yahya al-Ghouthani): Erläuterung des Tajwid-Lehrgedichts
*al-Muqaddima al-Jazariyya* von Ibn al-Jazari, auf Arabisch.

- **25 Vorträge, rund 6.3 Stunden Audio (vollständig)**
- Transkribiert mit faster-whisper **large-v3** (Arabisch), Dezember 2026
- Nur für den privaten Gebrauch. Die Rechte an den Vorträgen liegen beim Sprecher bzw. Kanal.

## Aufbau

| Pfad | Inhalt |
|---|---|
| [INHALT.md](INHALT.md) | Alle Folgen in Playlist-Reihenfolge (Thema laut Videotitel), mit Links zu Text und Video |
| [vortraege/](vortraege/) | **Eine Datei pro Folge**, `vortraege/<nr>-….md` (Nummer = Playlist-Position). Durchsuchbar mit der GitHub-Suche. |
| [lesen/](lesen/) | Dieselben Texte in Sammeldateien zu je 10 Folgen zum Durchlesen |
| [rohdaten/](rohdaten/) | Unveränderte Whisper-Ausgabe pro Folge (JSON) mit Segment- und Wortzeiten |
| [werkzeuge/](werkzeuge/) | `whisper_modal.py` (Transkriptionsskript für Modal) und `repo-reihe.py` (erzeugt das Repo aus den Rohdaten) |
| [vortraege.json](vortraege.json) | Maschinenlesbare Liste: Playlist-Nr., Titel, Video-ID, Dauer, Datei, Rohdaten |
| [CLAUDE.md](CLAUDE.md) | Hinweise für Claude, wie Fragen zur Reihe beantwortet werden sollen |

Jeder Absatz beginnt mit einem Zeitstempel, der direkt zur Stelle im YouTube-Video springt.

**Nummerierung:** Die Dateinummer ist die Playlist-Position (1–25). Nr. 1 ist eine kurze Ankündigung,
Nr. 7 ein Live-Treffen mit Fragen zum Tajwid; die Folgennummer im Videotitel („شرح الجزرية 5“ usw.)
liegt daher meist 1–2 unter der Playlist-Position. Einige Videotitel sind englisch, gesprochen wird Arabisch.

## Entstehung

- Audio: yt-dlp, `-x --audio-format mp3 --audio-quality 5`
- Transkription: faster-whisper, Modell large-v3, `compute_type="float16"`, auf Modal (modal.com) mit NVIDIA L4, bis zu 10 GPUs parallel
- Parameter: `language="ar"`, `beam_size=5`, `word_timestamps=True`, `condition_on_previous_text=False`,
  `vad_filter=False`, kein `initial_prompt`, `temperature` Standard
- Whisper setzt im Arabischen kaum Satzzeichen; die Absätze werden daher meist nach 120 s umbrochen.
- Entfernt (nur in `vortraege/` und `lesen/`, nicht in `rohdaten/`): typische Whisper-Erfindungen in Stille
  wie „ترجمة نانسي قنقر“ und „اشتركوا في القناة“.

## Hinweise zur Qualität

- Automatisch erzeugt, nicht korrekturgelesen, ohne Vokalzeichen (Tashkil). Vorgetragene Verse und
  einzeln vorgesprochene Laute gibt Whisper nur ungenau wieder. Namen und Begriffe sind gelegentlich
  fehlerhaft geschrieben.
- Automatisch geprüft: Wörter pro Minute, Lücken, `avg_logprob`, erfundene Schlusszeilen, Wiederholungen.
  Es wurde nichts angehört.
