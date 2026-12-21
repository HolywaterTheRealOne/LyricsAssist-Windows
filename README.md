# LyricsAssist für Windows

Schreibe Songtexte zu deinem Beat. Navigiere mit Zeitmarken durch den Song, übe mit Autoscroll und hole dir frühere Fassungen zurück.

[**Installationsassistent für Windows**](https://github.com/HolywaterTheRealOne/LyricsAssist-Windows/releases/download/v1.3.2/LyricsAssist-1.3.2-Setup.msi) · [Einzelne EXE](https://github.com/HolywaterTheRealOne/LyricsAssist-Windows/releases/download/v1.3.2/LyricsAssist-1.3.2.exe) · [Aktuelles Release](https://github.com/HolywaterTheRealOne/LyricsAssist-Windows/releases/latest) · [Android-App](https://github.com/HolywaterTheRealOne/LyricsAssist/releases/latest)

## Windows 1.3.2

**LyricsAssist 1.3.2 für Windows** hält den Abgleich im Hintergrund aktiv. Du kannst direkt von der Wellenform in die passende Textstelle springen und die Startbibliothek beim Koppeln festlegen.

- **Infobereich** – Das X blendet das Hauptfenster aus. LyricsAssist speichert den Text, beendet eine laufende Mikrofonaufnahme und pausiert Beat und Autoscroll. Der Abgleich bleibt aktiv. Linksklick auf das Symbol öffnet das Fenster, Rechtsklick → **Vollständig beenden** schließt die App.
- **Updates** – Installiere 1.3.2 einmal über das bisherige Verfahren. Ab dann sucht die App beim Start und alle vier Stunden nach neuen Versionen. Sie lädt Updates herunter, prüft die signierte Versionsdatei und die Prüfsumme, wartet auf eine Pause, speichert und startet nach der Aktualisierung neu. Laufende Aufnahmen, Wiedergabe und offene Dialoge haben Vorrang. Die MSI-Installation nutzt Windows Installer, die einzelne EXE wird am bisherigen Ort ersetzt. Der Ordner muss beschreibbar sein. Unter **Einstellungen → Updates** kannst du die Automatik abschalten.
- **Erster Abgleich** – Mit [Android ab 1.20](https://github.com/HolywaterTheRealOne/LyricsAssist/releases/latest) wählst du auf Android nach dem Scan oder der Codeeingabe beide Bibliotheken, nur PC oder nur Android. Standard ist das Zusammenführen. Bei einer einzelnen Quelle wird die andere Bibliothek nach Bestätigung gesichert und ersetzt. Die Sicherung enthält Alben, Songs, Versionen und Cover. Audio, Notizen und Einstellungen sind nicht enthalten. Danach synchronisieren die Geräte in beide Richtungen. Weitere gekoppelte Geräte können Songs wieder hinzufügen.
- **Sicherung wiederfinden** – Am PC unter **Einstellungen → Vor dem Koppeln** oder in `%LOCALAPPDATA%\LyricsAssist\PairingBackups`, auf Android unter **Sicherungen → Vor dem Koppeln**. Sichere wichtige Dateien zusätzlich separat.
- **Neu verbinden** – Die Kopplungseinstellungen zeigen den letzten Kontakt als Verbindungsstatus. Starte die gespeicherten Verbindungen neu, ohne erneut einen QR-Code zu scannen. Ein kurzer Netzausfall lässt die Kopplung bestehen. **Trennen** meldet das Gerät beim nächsten Kontakt auch auf der Gegenseite ab. Windows hält eine ausstehende Abmeldung bis zu 30 Tage bereit. Die Songs bleiben erhalten.
- **Beat und Text** – Klicke auf Tag-Namen oder Striche in der Wellenform. Der Beat startet am Einsatz und der Text springt mit. Ausgeblendete Tags wie Hook lassen sich unter ihrem Namen wieder aktivieren, mit oder ohne Nummerierung. Eine Lyrics-Zeile zählt als geschätzter Bar. Mit `|` teilst du sie in mehrere Bars.

Wähle die **MSI** für den Installationsassistenten oder die **EXE** für den direkten Start. Beide Varianten verwenden dieselbe lokale Bibliothek. Schließe eine laufende Version vor der manuellen Installation vollständig. EXE und MSI tragen kein Windows-Herausgeberzertifikat. Die Funktionstests stehen noch aus.

### English

X now hides the window, stops recording and pauses playback while sync stays active. Click the tray icon to reopen or right-click to quit. Install 1.3.2 once using the previous method. Future updates are downloaded and verified automatically, then applied during a break. The app restarts after installation. Installed and portable copies keep their respective format. You can turn this off in Settings.

Pair with Android 1.20 or newer to choose both libraries, PC only or Android only on Android. A single source replaces the destination after confirmation and a local JSON backup. Audio, notes and settings are excluded. Sync then runs both ways. Other devices can bring songs back. Reconnect retries saved links. Unpairing takes effect remotely on next contact. Windows keeps a pending notice for up to 30 days.

Click a waveform label or mark to play and show that section. Restore hidden tags by name and choose numbering. A nonempty lyric line counts as one estimated bar. Use `|` to split it. Functional testing is pending.

## Schreiben und üben

LyricsAssist ist ein lokales Songbuch für Windows mit Beatplayer, Textversionen und optionalem Abgleich mit Android.

- **Aufnehmen beim Rappen** – Klicke auf das Mikrofon für Start und Stopp oder halte es für eine kurze Aufnahme. Der Beat läuft weiter. Du findest die eigene WAV-Spur im Songmenü. Die Gerätewahl öffnet die Windows-Soundeinstellungen. Verwende Kopfhörer.
- **Autoscroll 2.0** – Wähle im Songmenü ein festes Tempo oder folge den Zeitmarken. Beim Einlernen startet der Beat von vorn. Drücke die Leertaste bei jeder Textzeile. Nach der letzten Zeile sind die Einsätze gespeichert. Bei Textänderungen neu einlernen.
- **Wellenform und Tags** – Klicke auf eine Zeitmarke oder springe mit den Pfeilen durch die Abschnitte. Aktiviere beim Erstellen die Nummerierung, etwa für Speak, Speak 2 und Speak 3. Halte einen Tag gedrückt und klicke den Papierkorb an, um den Knopf zu entfernen. Dein Song bleibt unverändert.
- **Text und Übersicht** – Markiere ein Wort und wähle per Rechtsklick Notiz +. Klicke auf die Unterstreichung für die Sprechblase. Treffer sind im Text hervorgehoben. Die Fußzeile schätzt die Silbenzahl. Statussymbole zeigen den Fortschritt.
- **Abgleich** – Mit Android ab 1.17 werden auch Songstatus und manuelle Reihenfolge übertragen. Mit Android 1.18 kannst du per Einmalcode oder QR koppeln. Für unterwegs wähle die Tailscale-Adresse am PC und kopple neu. Beide Geräte müssen im selben Tailnet sein. Vergleiche die sechs Prüfzeichen und bestätige am PC. Die App prüft gespeicherte Adressen bei Netzwerkwechseln erneut.
- **Erster Start** – Leer starten, direkt Android verbinden oder Beispielsongs öffnen. Bestehende Bibliotheken werden beim Koppeln zusammengeführt. Bitte zuerst eine Sicherung erstellen. Alle gekoppelten Geräte teilen die Bibliothek. Audiodateien, Notizen und eingelernte Einsätze bleiben lokal.

**Download** – Verwende die MSI für die Installation oder die einzelne EXE. Das Update-Manifest ist signiert. EXE und MSI haben kein Windows-Herausgeberzertifikat. Funktionstests stehen aus.

### English

Write and rehearse lyrics with local version history. Click or hold the mic to record separate WAV takes while the beat plays. Choose devices in Windows sound settings. Auto-scroll follows timed sections or learns line timing from spacebar taps. Jump via waveform markers or the arrows. Add numbered tags, hold to remove toolbar buttons, add notes by right-clicking a word and read them in bubbles. Search highlights matches and the footer estimates syllables.

Sync song status and custom order with Android 1.17 or newer. With Android 1.18, pair via QR or paste a private single-use invitation. To use Tailscale, select the Tailscale address on Windows and pair within the same tailnet. Compare verification codes. Back up before merging. All paired devices share your library. Audio, notes and learned timing stay local. Use the MSI installer or the standalone EXE. The update manifest is signed. Device testing is pending.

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

Die App startet auf Englisch. Wähle **… → Deutsch**. **Mit Windows starten** ist optional und standardmäßig aus. Bei aktivierter Option öffnet sich die App bei der Anmeldung minimiert. Nach einem Wechsel von der Einzeldatei zur installierten App die Option ggf. einmal aus- und wieder einschalten.

Die automatische Suche prüft beim Start und alle vier Stunden die Versionsdatei auf GitHub. Du kannst sie unter **… → Updates** deaktivieren und jederzeit manuell prüfen. GitHub erhält dabei deine IP-Adresse. Songdaten werden nicht hochgeladen. Die App prüft die Signatur der Versionsdatei und die SHA-256-Prüfsumme der MSI. Die Einzeldatei erhält ihre eigene signierte Versionsdatei und wird direkt aktualisiert. EXE und MSI tragen kein Windows-Herausgeberzertifikat. Windows kann beim Download oder Start eine Warnung anzeigen.

## Geräte verbinden

1. Sichere die vorhandenen Bibliotheken. Öffne am PC **… → WLAN-Abgleich**. Wähle die Heimnetzadresse, falls mehrere angezeigt werden. Falls Windows nachfragt, erlaube den Netzwerkzugriff nur in privaten Netzwerken.
2. Öffne auf Android **… → WLAN-Abgleich mit Windows → QR-Code scannen**. Vergleiche die sechs Zeichen und bestätige auf beiden Geräten. Verwende nur Geräte, denen du vertraust.
3. Am PC kannst du unter **… → WLAN-Abgleich → Android-Gerät verbinden** weitere Geräte hinzufügen. Nutze für jedes Gerät einen neuen Code. Bei einer neuen Kopplung wählst du die Startbibliothek auf Android. Gleiche Titel aus unabhängigen Bibliotheken können mehrfach vorkommen.
4. Lass die Windows-App im selben privaten IPv4-Netz oder gemeinsamen Tailnet geöffnet. Sie darf im Infobereich weiterlaufen. Öffne und entsperre LyricsAssist auf Android. Geräte tauschen Änderungen über den PC aus. Ein direkter Abgleich zweier Android-Geräte ohne PC ist nicht vorgesehen.
5. Die Schutzpause beträgt acht Sekunden nach der letzten gespeicherten Texteingabe und 30 Sekunden bei größeren Löschungen. Aktiver Autoscroll oder offene Menüs können den Abgleich verzögern. Bei konkurrierenden Textänderungen prüfe die zusätzliche Fassung mit **(Android)**. Beats bleiben lokal.
6. Trenne ein Gerät vor einem Wechsel und warte, bis die Gegenseite die Nachricht erhalten hat. Bereits übertragene Daten bleiben erhalten. Bei einer geänderten PC-Adresse neu koppeln.

## Daten und Sicherungen

Die Bibliothek liegt unter `%LOCALAPPDATA%\LyricsAssist`. Die Kopplungsinformationen sind über das Windows-Benutzerkonto geschützt. Texte, Bilder und JSON-Sicherungen sind unverschlüsselt. Unter **Automatische Textsicherungen** kannst du lokale Kopien als neuen Song retten. Sie bleiben nach dem Löschen eines Songs erhalten, bis sie einzeln entfernt oder ersetzt werden. Die Deinstallation lässt deine Bibliothek bestehen. Erstelle zusätzlich regelmäßige Sicherungen auf einem getrennten Laufwerk.

## English

[Install LyricsAssist for Windows](https://github.com/HolywaterTheRealOne/LyricsAssist-Windows/releases/download/v1.3.2/LyricsAssist-1.3.2-Setup.msi) or [run the standalone executable](https://github.com/HolywaterTheRealOne/LyricsAssist-Windows/releases/download/v1.3.2/LyricsAssist-1.3.2.exe). Close any running copy before installing. The setup wizard is in German. Select **Installieren** to install and **Fertig** to finish. The editor supports English and German.

Drag songs into albums or drop them at the line to reorder them. Ctrl + click selects multiple songs. Pairing skips internal virtual adapters and opens the QR code directly when there is one suitable network.

Choose a song in the sidebar for a wider editor. Press Ctrl + F for search, Ctrl + wheel to zoom, F10 to scroll and F11 to focus. Add custom headings with **+ Tag**. The Windows PC can sync your library with several Android devices over private Wi-Fi or Tailscale. Each linked device receives the entire library. Pair each with a fresh QR code. Audio files stay local. Keep separate backups.

**Start with Windows** is optional. GitHub update checks are enabled by default and can be disabled in Settings. The app verifies the update manifest signature and installer hash. The MSI and EXE are not Authenticode signed.
