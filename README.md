# LyricsAssist für Windows

Schreibe Songtexte zu deinem Beat. Navigiere mit Zeitmarken durch den Song, übe mit Autoscroll und hole dir frühere Fassungen zurück.

[**Installationsassistent für Windows**](https://github.com/HolywaterTheRealOne/LyricsAssist-Windows/releases/download/v1.2.1/LyricsAssist-1.2.1-Setup.msi) · [Einzelne EXE](https://github.com/HolywaterTheRealOne/LyricsAssist-Windows/releases/download/v1.2.1/LyricsAssist-1.2.1.exe) · [Aktuelles Release](https://github.com/HolywaterTheRealOne/LyricsAssist-Windows/releases/latest) · [Android-App](https://github.com/HolywaterTheRealOne/LyricsAssist/releases/latest)

## Windows 1.2.1

- **Songs verschieben.** Ziehe einen Song auf ein Album, eine EP oder eine Single. Strg + Klick markiert mehrere Songs. Eine Linie zeigt die neue Position zwischen zwei Songs. Der Albumwechsel wird synchronisiert. Die Reihenfolge bleibt auf diesem PC.
- **Einfacher koppeln.** Bei einer passenden Verbindung öffnet sich gleich der QR-Code. Wenn mehrere Netzwerke verfügbar sind, siehst du deren Namen und Adressen. Interne Hyper-V- und WSL-Adapter ohne Gateway werden bei neuen Kopplungen ausgeblendet.
- **Mehr Platz.** Wähle einen Song direkt im aufgeklappten Album. Die mittlere Liste verschwindet. Die Lupe oder Strg + F öffnet sie wieder.
- **Deine Struktur.** Erstelle über **+ Tag** eigene Überschriften wie Intro, Outro oder Speak. Benutze das Mausrad über der Leiste für weitere Einträge. Tag-Schaltflächen sind lokal. Eingefügte Überschriften und Zeitmarken werden mit dem Song übertragen.
- **Schreiben und üben.** Strg + Mausrad verändert die Schriftgröße. Halte die linke Maustaste im scrollbaren Text gedrückt, um Autoscroll zu starten. Während er läuft, erhöht ein Doppelklick das Tempo dauerhaft um 0,1 Zeilen pro Sekunde. Gedrückthalten verdoppelt es bis zum Loslassen. Ein Klick pausiert.
- **Schnell bearbeiten.** Das Songmenü erstellt eine unabhängige Kopie. Bestätige das Entfernen einer Zeitmarke oder einer Abschnittsüberschrift durch einen zweiten Druck derselben Löschtaste innerhalb von zwei Sekunden. Über **×** neben **Beat ändern** löst du die Verknüpfung. Die Audiodatei bleibt erhalten.
- **Mehrere Geräte.** Ein Windows-PC dient als gemeinsamer WLAN-Server für deine Android-Geräte. Jedes gekoppelte Gerät erhält Zugriff auf die gesamte Bibliothek einschließlich Verlauf und Papierkorb.

## Installation und Updates

Für Windows 11 mit .NET Framework 4.8. Schließe eine laufende Testversion. Öffne die MSI-Datei, folge dem Assistenten und starte LyricsAssist aus dem Startmenü. Die optionale Desktop-Verknüpfung ersetzt eine gleichnamige Verknüpfung. Die einzelne EXE kannst du direkt aus einem festen Ordner starten. Beide Varianten verwenden dieselben lokalen Daten. Für einen Wechsel zur MSI-Version brauchst du keinen Import.

Die App startet auf Englisch. Wähle **… → Deutsch**. **Mit Windows starten** ist optional und standardmäßig aus. Bei aktivierter Option öffnet sich die App bei der Anmeldung minimiert. Nach einem Wechsel von der Einzeldatei zur installierten App die Option ggf. einmal aus- und wieder einschalten.

Die automatische Suche prüft beim Start und alle vier Stunden die Versionsdatei auf GitHub. Du kannst sie unter **… → Updates** deaktivieren und jederzeit manuell prüfen. GitHub erhält dabei deine IP-Adresse. Songdaten werden nicht hochgeladen. Die App prüft die Signatur der Versionsdatei und die SHA-256-Prüfsumme der MSI. Die Installation benötigt deine Bestätigung und verwendet auch bei der Einzeldatei den Installationsassistenten. EXE und MSI tragen kein Windows-Herausgeberzertifikat. Windows kann beim Download oder Start eine Warnung anzeigen.

## Geräte verbinden

1. Sichere die vorhandenen Bibliotheken. Öffne am PC **… → WLAN-Abgleich**. Wähle die Heimnetzadresse, falls mehrere angezeigt werden. Falls Windows nachfragt, erlaube den Netzwerkzugriff nur in privaten Netzwerken.
2. Öffne auf Android **… → WLAN-Abgleich mit Windows → QR-Code scannen**. Vergleiche die sechs Zeichen und bestätige auf beiden Geräten. Verwende nur Geräte, denen du vertraust.
3. Am PC kannst du unter **… → WLAN-Abgleich → Android-Gerät verbinden** weitere Geräte hinzufügen. Nutze für jedes Gerät einen neuen Code. Bereits bestehende Bibliotheken werden zusammengeführt. Gleiche Titel aus unabhängigen Bibliotheken können mehrfach vorkommen.
4. Lass die Windows-App im selben privaten IPv4-Netz geöffnet. Sie darf minimiert sein. Öffne und entsperre LyricsAssist auf Android. Geräte tauschen Änderungen über den PC aus. Ein direkter Abgleich zweier Android-Geräte ohne PC ist nicht vorgesehen.
5. Die Schutzpause beträgt acht Sekunden nach der letzten gespeicherten Texteingabe und 30 Sekunden bei größeren Löschungen. Aktiver Autoscroll oder offene Menüs können den Abgleich verzögern. Bei konkurrierenden Textänderungen prüfe die zusätzliche Fassung mit **(Android)**. Beats bleiben lokal.
6. Trenne Geräte auf beiden Seiten, beispielsweise vor einem Gerätewechsel. Bereits übertragene Daten bleiben erhalten. Bei einer geänderten PC-Adresse neu koppeln.

## Daten und Sicherungen

Die Bibliothek liegt unter `%LOCALAPPDATA%\LyricsAssist`. Die Kopplungsinformationen sind über das Windows-Benutzerkonto geschützt. Texte, Bilder und JSON-Sicherungen sind unverschlüsselt. Unter **Automatische Textsicherungen** kannst du lokale Kopien als neuen Song retten. Sie bleiben nach dem Löschen eines Songs erhalten, bis sie einzeln entfernt oder ersetzt werden. Die Deinstallation lässt deine Bibliothek bestehen. Erstelle zusätzlich regelmäßige Sicherungen auf einem getrennten Laufwerk.

## English

[Install LyricsAssist for Windows](https://github.com/HolywaterTheRealOne/LyricsAssist-Windows/releases/download/v1.2.1/LyricsAssist-1.2.1-Setup.msi) or [run the standalone executable](https://github.com/HolywaterTheRealOne/LyricsAssist-Windows/releases/download/v1.2.1/LyricsAssist-1.2.1.exe). Close any running copy before installing. The setup wizard is in German. Select **Installieren** to install and **Fertig** to finish. The editor supports English and German.

Drag songs into albums or drop them at the line to reorder them locally. Ctrl + click selects multiple songs. Pairing skips internal virtual adapters and opens the QR code directly when there is one suitable network.

Choose a song in the sidebar for a wider editor. Press Ctrl + F for search, Ctrl + wheel to zoom, F10 to scroll and F11 to focus. Add custom headings with **+ Tag**. The Windows PC can sync your library with several Android devices over private Wi-Fi. Each linked device receives the entire library. Pair each with a fresh QR code. Audio files stay local. Keep separate backups.

**Start with Windows** is optional. GitHub update checks are enabled by default and can be disabled in Settings. The app verifies the update manifest signature and installer hash. The MSI and EXE are not Authenticode signed.
