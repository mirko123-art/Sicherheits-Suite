# Sicherheits-Suite – Updates

Dieses Repository verteilt die signierten Updates für **SicherheitsCheck** (Windows, macOS, Linux) und die **Sicherheits-Suite**.

Die Programme laden automatisch `updates/manifest-<plattform>.json` und die zugehörige Signatur `updates/manifest-<plattform>.json.sig.txt` über `https://raw.githubusercontent.com/mirko123-art/Sicherheits-Suite/main/updates/`. Installiert wird ein Update nur, wenn die RSA-Signatur zum im Programm eingebauten öffentlichen Schlüssel passt (Kennung `60ff4d0f1605dbd4`) und die SHA-256-Prüfsumme des Pakets stimmt.

Im Ordner `updates` liegen immer die Dateien **aller** Plattformen. Der geheime Signaturschlüssel liegt nie in diesem Repository.
