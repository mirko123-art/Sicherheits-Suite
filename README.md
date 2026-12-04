# Sicherheits-Suite – Updates

Dieses Repository verteilt die signierten Updates für **SicherheitsCheck** (Windows, macOS, Linux) und die **Sicherheits-Suite**.

Die Programme laden automatisch `releases/latest/download/manifest-<plattform>.json` und die zugehörige Signatur `.sig`. Installiert wird ein Update nur, wenn die RSA-Signatur zum im Programm eingebauten öffentlichen Schlüssel passt (Kennung `60ff4d0f1605dbd4`) und die SHA-256-Prüfsumme des Pakets stimmt.

Jedes Release muss die Dateien **aller** Plattformen enthalten. Der geheime Signaturschlüssel liegt nie in diesem Repository.
