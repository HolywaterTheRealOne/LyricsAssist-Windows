# LyricsAssist für Windows

Schreibe Songtexte zu deinem Beat. Navigiere mit Zeitmarken durch den Song, übe mit Autoscroll und hole dir frühere Fassungen zurück.

[**Installationsassistent für Windows**](https://github.com/HolywaterTheRealOne/LyricsAssist-Windows/releases/download/v1.4.1/LyricsAssist-1.4.1-Setup.msi) · [Einzelne EXE](https://github.com/HolywaterTheRealOne/LyricsAssist-Windows/releases/download/v1.4.1/LyricsAssist-1.4.1.exe) · [Aktuelles Release](https://github.com/HolywaterTheRealOne/LyricsAssist-Windows/releases/latest) · [Android-App](https://github.com/HolywaterTheRealOne/LyricsAssist/releases/latest)

## Windows 1.4.1

**LyricsAssist Windows 1.4.1 · Studio**

- Die Spuren liegen in der geteilten Ansicht links, die Lyrics rechts.
- Wähle deinen Einsatz im Beat und drücke das Mikrofon. Auf dem Knopf läuft ein Countdown von drei Sekunden. Der Beat startet drei Sekunden vor dem Einsatz. Liegt der Einsatz näher am Anfang, bleibt der erste Teil des Countdowns still. Erneut drücken bricht den Vorlauf ab.
- Die neue Aufnahmespur zeigt beim Einrappen die Wellenform deines Mikrofons. Kopfhörer helfen, den Beat aus der Aufnahme herauszuhalten.
- Wische oder ziehe zum Navigieren. Halte eine Stimme kurz fest, um sie zu verschieben. Zum Löschen ziehst du sie auf den eingeblendeten Papierkorb und bestätigst direkt in der Zeitleiste.
- Nach dem Löschen im Aufnahmemenü kehrst du zur Liste zurück.
- Das Rechtsklickmenü im Text ordnet Notiz und Bearbeitungsbefehle untereinander an. Tastenkürzel haben eine eigene Spalte.

Für die Installation verwende **LyricsAssist-1.4.1-Setup.msi**, für die portable Version **LyricsAssist-1.4.1.exe**. Beats und Aufnahmen bleiben lokal. Praktische Gerätetests stehen aus.

### English

Studio puts tracks on the left and lyrics on the right. Choose your cue and press the mic for a three-second count-in with beat pre-roll. Any time before the start of the beat is silent. Press again to cancel. A live waveform shows your microphone signal while recording.

Drag to pan. Hold a vocal take to move it or drag it to the bin and confirm on the timeline. Deleting a recording in the player returns to the list. The Windows right-click menu now uses a vertical list with separate keyboard shortcuts. Beats and recordings stay local. Device testing is pending.

## Schreiben und üben

LyricsAssist ist ein lokales Songbuch für Windows mit Beatplayer, Textversionen und optionalem Abgleich mit Android.

- **Aufnehmen beim Rappen** – Klicke auf das Mikrofon für Start und Stopp oder halte es für eine kurze Aufnahme. Der Beat läuft weiter. Du findest die eigene WAV-Spur im Songmenü. Im Studio kannst du Ein- und Ausgabe getrennt wählen. Verwende Kopfhörer.
- **Autoscroll 2.0** – Wähle im Songmenü ein festes Tempo oder folge den Zeitmarken. Beim Einlernen startet der Beat von vorn. Drücke die Leertaste bei jeder Textzeile. Nach der letzten Zeile sind die Einsätze gespeichert. Bei Textänderungen neu einlernen.
- **Wellenform und Tags** – Klicke auf eine Zeitmarke oder springe mit den Pfeilen durch die Abschnitte. Aktiviere beim Erstellen die Nummerierung, etwa für Speak, Speak 2 und Speak 3. Halte einen Tag gedrückt und klicke den Papierkorb an, um den Knopf zu entfernen. Dein Song bleibt unverändert.
- **Text und Übersicht** – Markiere ein Wort und wähle per Rechtsklick Notiz +. Klicke auf die Unterstreichung für die Sprechblase. Treffer sind im Text hervorgehoben. Die Fußzeile schätzt die Silbenzahl. Statussymbole zeigen den Fortschritt.
- **Abgleich** – Mit Android ab 1.17 werden auch Songstatus und manuelle Reihenfolge übertragen. Mit Android 1.18 kannst du per Einmalcode oder QR koppeln. Für eine neue Kopplung kannst du am PC die Tailscale-Adresse wählen. Bestehende Kopplungen lernen die zweite Adresse beim Abgleich. Beide Geräte müssen im selben Tailnet sein. Vergleiche die sechs Prüfzeichen und bestätige am PC. Die App prüft gespeicherte Adressen bei Netzwerkwechseln erneut.
- **Erster Start** – Leer starten, direkt Android verbinden oder Beispielsongs öffnen. Bestehende Bibliotheken werden beim Koppeln zusammengeführt. Bitte zuerst eine Sicherung erstellen. Alle gekoppelten Geräte teilen die Bibliothek. Audiodateien, Notizen und eingelernte Einsätze bleiben lokal.

**Download** – Verwende die MSI für die Installation oder die einzelne EXE. Das Update-Manifest ist signiert. EXE und MSI haben kein Windows-Herausgeberzertifikat. Funktionstests stehen aus.

### English

Write and rehearse lyrics with local version history. Click or hold the mic to record separate WAV takes while the beat plays. Choose devices inside Studio. Auto-scroll follows timed sections or learns line timing from spacebar taps. Jump via waveform markers or the arrows. Add numbered tags, hold to remove toolbar buttons, add notes by right-clicking a word and read them in bubbles. Search highlights matches and the footer estimates syllables.

Sync song status and custom order with Android 1.17 or newer. With Android 1.18, pair via QR or paste a private single-use invitation. For first-time pairing over Tailscale, select the Tailscale address on Windows. Compare verification codes. Back up before merging. All paired devices share your library. Audio, notes and learned timing stay local. Use the MSI installer or the standalone EXE. The update manifest is signed. Device testing is pending.

## Weitere Funktionen

- **Songs verschieben.** Ziehe einen Song auf ein Album, eine EP oder eine Single. Strg + Klick markiert mehrere Songs. Eine Linie zeigt die neue Position zwischen zwei Songs. Der Albumwechsel wird synchronisiert. Die Reihenfolge wird mit Android ab 1.17 geteilt.
- **Einfacher koppeln.** Bei einer passenden Verbindung öffnet sich gleich der QR-Code. Wenn mehrere Netzwerke verfügbar sind, siehst du deren Namen und Adressen. Interne Hyper-V- und WSL-Adapter ohne Gateway werden bei neuen Kopplungen ausgeblendet.
- **Mehr Platz.** Wähle einen Song direkt im aufgeklappten Album. Die mittlere Liste verschwindet. Die Lupe oder Strg + F öffnet sie wieder.
- **Deine Struktur.** Erstelle über **+ Tag** eigene Überschriften wie Intro, Outro oder Speak. Benutze das Mausrad über der Leiste für weitere Einträge. Tag-Schaltflächen sind lokal. Eingefügte Überschriften und Zeitmarken werden mit dem Song übertragen.
- **Schreiben und üben.** Strg + Mausrad verändert die Schriftgröße. Halte die linke Maustaste im scrollbaren Text gedrückt, um Autoscroll zu starten. Während er läuft, erhöht ein Doppelklick das Tempo dauerhaft um 0,1 Zeilen pro Sekunde. Gedrückthalten verdoppelt es bis zum Loslassen. Ein Klick pausiert.
- **Schnell bearbeiten.** Das Songmenü erstellt eine unabhängige Kopie. Bestätige das Entfernen einer Zeitmarke oder einer Abschnittsüberschrift durch einen zweiten Druck derselben Löschtaste innerhalb von zwei Sekunden. Über **×** neben **Beat ändern** löst du die Verknüpfung. Die Audiodatei bleibt erhalten.
- **Mehrere Geräte.** Ein Windows-PC dient als gemeinsamer WLAN-Server für deine Android-Geräte. Jedes gekoppelte Gerät erhält Zugriff auf die gesamte Bibliothek einschließlich Verlauf und Papierkorb.

## Installation und Updates

Für Windows 11 mit .NET Framework 4.8. Schließe eine laufende Testversion. Öffne die MSI-Datei, folge dem Assistenten und starte LyricsAssist aus dem Startmenü. Die optionale Desktop-Verknüpfung ersetzt eine gleichnamige Verknüpfung. Die einzelne EXE kannst du direkt aus einem festen Ordner starten. Beide Varianten verwenden dieselben lokalen Daten. Für einen Wechsel zur MSI-Version brauchst du keinen Import.

Die App startet auf Englisch. Wähle **… → Language → Deutsch**. **Mit Windows starten** ist optional und standardmäßig aus. Bei aktivierter Option öffnet sich die App bei der Anmeldung minimiert. Nach einem Wechsel von der Einzeldatei zur installierten App die Option ggf. einmal aus- und wieder einschalten.

Die automatische Suche prüft beim Start und alle vier Stunden die Versionsdatei auf GitHub. Du kannst sie unter **… → Updates** deaktivieren und jederzeit manuell prüfen. GitHub erhält dabei deine IP-Adresse. Songdaten werden nicht hochgeladen. Die App prüft die Signatur der Versionsdatei und die SHA-256-Prüfsumme der MSI. Die Einzeldatei erhält ihre eigene signierte Versionsdatei und wird direkt aktualisiert. EXE und MSI tragen kein Windows-Herausgeberzertifikat. Windows kann beim Download oder Start eine Warnung anzeigen.

## Geräte verbinden

1. Sichere die vorhandenen Bibliotheken. Öffne am PC **… → Geräte & Sync**. Wähle die Heimnetzadresse, falls mehrere angezeigt werden. Falls Windows nachfragt, erlaube den Netzwerkzugriff nur in privaten Netzwerken.
2. Öffne auf Android **… → Einstellungen → Geräte & Sync → QR-Code scannen**. Vergleiche die sechs Zeichen und bestätige auf beiden Geräten. Verwende nur Geräte, denen du vertraust.
3. Am PC kannst du unter **… → Geräte & Sync → Android-Gerät verbinden** weitere Geräte hinzufügen. Nutze für jedes Gerät einen neuen Code. Bei einer neuen Kopplung wählst du die Startbibliothek auf Android. Gleiche Titel aus unabhängigen Bibliotheken können mehrfach vorkommen.
4. Lass die Windows-App im selben privaten IPv4-Netz oder gemeinsamen Tailnet geöffnet. Sie darf im Infobereich weiterlaufen. Öffne und entsperre LyricsAssist auf Android. Geräte tauschen Änderungen über den PC aus. Ein direkter Abgleich zweier Android-Geräte ohne PC ist nicht vorgesehen.
5. Die Schutzpause beträgt acht Sekunden nach der letzten gespeicherten Texteingabe und 30 Sekunden bei größeren Löschungen. Aktiver Autoscroll oder offene Menüs können den Abgleich verzögern. Bei konkurrierenden Textänderungen prüfe die zusätzliche Fassung mit **(Android)**. Beats bleiben lokal.
6. Trenne ein Gerät vor einem Wechsel und warte, bis die Gegenseite die Nachricht erhalten hat. Bereits übertragene Daten bleiben erhalten. Bei einer geänderten PC-Adresse neu koppeln.

## Daten und Sicherungen

Die Bibliothek liegt unter `%LOCALAPPDATA%\LyricsAssist`. Die Kopplungsinformationen sind über das Windows-Benutzerkonto geschützt. Texte, Bilder und JSON-Sicherungen sind unverschlüsselt. Unter **Sicherungen → Automatische Textsicherungen** kannst du lokale Kopien als neuen Song retten. Sie bleiben nach dem Löschen eines Songs erhalten, bis sie einzeln entfernt oder ersetzt werden. Die Deinstallation lässt deine Bibliothek bestehen. Erstelle zusätzlich regelmäßige Sicherungen auf einem getrennten Laufwerk.

## English

[Install LyricsAssist for Windows](https://github.com/HolywaterTheRealOne/LyricsAssist-Windows/releases/download/v1.4.1/LyricsAssist-1.4.1-Setup.msi) or [run the standalone executable](https://github.com/HolywaterTheRealOne/LyricsAssist-Windows/releases/download/v1.4.1/LyricsAssist-1.4.1.exe). Close any running copy before installing. The setup wizard is in German. Select **Installieren** to install and **Fertig** to finish. The editor supports English and German.

Drag songs into albums or drop them at the line to reorder them. Ctrl + click selects multiple songs. Pairing skips internal virtual adapters and opens the QR code directly when there is one suitable network.

Choose a song in the sidebar for a wider editor. Press Ctrl + F for search, Ctrl + wheel to zoom, F10 to scroll and F11 to focus. Add custom headings with **+ Tag**. The Windows PC can sync your library with several Android devices over private Wi-Fi or Tailscale. Each linked device receives the entire library. Pair each with a fresh QR code. Audio files stay local. Keep separate backups.

**Start with Windows** is optional. GitHub update checks are enabled by default and can be disabled in Settings. The app verifies the update manifest signature and installer hash. The MSI and EXE are not Authenticode signed.
