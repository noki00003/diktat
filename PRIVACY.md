# Datenschutzerklärung – Diktat (iOS-App)

*Stand: 5. Juli 2026*

## Verantwortlicher

Noah Kiefer
E-Mail: noah.kiefer.13@gmail.com

## Kurzfassung

Diktat erhebt **keine** personenbezogenen Daten. Die App hat kein eigenes Backend, keine Nutzerkonten, kein Tracking, keine Analyse-Dienste und keine Werbung. Alle Aufnahmen und Transkripte bleiben lokal auf deinem Gerät. Einzige Datenübertragung: Zur Transkription wird die Audioaufnahme direkt an ElevenLabs geschickt – über den API-Key, den du selbst hinterlegt hast.

## Welche Daten verarbeitet die App?

### 1. Audioaufnahmen und Transkripte (lokal)

Aufnahmen (`.m4a`) und Transkripte (`.txt`) werden ausschließlich im lokalen Speicher der App auf deinem Gerät abgelegt. Es werden maximal die letzten 3 Aufnahmen behalten; ältere löscht die App automatisch. Löschst du die App, sind auch diese Daten gelöscht. Der Entwickler hat zu keinem Zeitpunkt Zugriff darauf.

### 2. ElevenLabs-API-Key (lokal, Schlüsselbund)

Dein selbst erstellter ElevenLabs-API-Key wird im Schlüsselbund (Keychain) deines Geräts gespeichert. Er wird ausschließlich verwendet, um deine Aufnahmen bei ElevenLabs zu transkribieren, und niemals an den Entwickler oder sonstige Dritte übermittelt.

### 3. Übertragung an ElevenLabs (Transkription)

Zum Transkribieren sendet die App die jeweilige Audioaufnahme per verschlüsselter Verbindung (HTTPS) direkt an die Speech-to-Text-API von **ElevenLabs** (ElevenLabs Inc., USA). Diese Verarbeitung erfolgt in deinem Auftrag über dein eigenes ElevenLabs-Konto; es gelten die Bedingungen und die Datenschutzerklärung von ElevenLabs: <https://elevenlabs.io/privacy>. Ohne von dir hinterlegten API-Key findet keinerlei Datenübertragung statt.

### 4. Zwischenablage

Nach erfolgreicher Transkription kopiert die App den Text in die Zwischenablage deines Geräts, damit du ihn direkt einfügen kannst.

## Was die App NICHT tut

- Keine Erhebung oder Speicherung von Daten auf Servern des Entwicklers (es gibt keine).
- Kein Tracking, keine Analytics, keine Crash-Reports an Dritte, keine Werbe-SDKs.
- Keine Weitergabe oder Verknüpfung von Daten zu Werbe- oder sonstigen Zwecken.

## Berechtigungen

- **Mikrofon:** erforderlich, um Diktate aufzunehmen. Die Aufnahme startet ausschließlich durch deine Eingabe.

## Deine Rechte

Da der Entwickler keine personenbezogenen Daten von dir verarbeitet oder speichert, laufen Auskunfts-, Berichtigungs- oder Löschansprüche gegenüber dem Entwickler ins Leere – es ist schlicht nichts vorhanden. Für die Verarbeitung durch ElevenLabs übst du deine Rechte direkt gegenüber ElevenLabs aus. Bei Fragen erreichst du mich jederzeit unter der oben genannten E-Mail-Adresse.

## Änderungen

Bei Funktionsänderungen der App wird diese Erklärung entsprechend aktualisiert; die jeweils aktuelle Fassung findest du unter dieser Adresse.
