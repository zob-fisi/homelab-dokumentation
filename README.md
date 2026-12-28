# Homelab-Dokumentation

Hier dokumentiere ich meine praktischen Übungen zu **Netzwerk, IT-Support und Systemintegration**. Ich mache eine Umschulung zum **Fachinformatiker für Systemintegration (IHK)** (Abschluss August 2028).

**Schwerpunkt:** Netzwerk + Support, mit Windows- und Linux-Server-Grundlagen als zweiter Ebene. Dieses Repository ist mein Lerntagebuch und mein Nachweis, dass ich das Gelernte praktisch anwenden, Fehler systematisch eingrenzen und sauber dokumentieren kann.

> Stand: Dezember 2026 · Das Repository wächst mit meinem Lernfortschritt.

## Lernpfad

| Nr. | Übung | Thema | Status |
|---|---|---|---|
| 01 | Heimnetzwerk planen | Router, Switch, IP-Adressen, Netzwerkplan mit draw.io | geplant |
| 02 | Linux-Laptop-Server | Debian ohne Desktop, SSH, Updates, feste IP | geplant |
| 03 | Docker-Grundlagen | Erster Dienst mit Docker, zum Beispiel Uptime Kuma | geplant |
| 04 | DNS im Heimnetz | Pi-hole oder AdGuard Home, erst an einem Gerät testen | geplant |
| 05 | Monitoring | Erreichbarkeit von Diensten prüfen und dokumentieren | geplant |
| 06 | Windows- und Linux-Grundlagen | Benutzer, Rechte, Dienste, Ereignisanzeige und Logs | geplant |
| 07 | Support-Fälle dokumentieren | Fehlerbild, Ursache, Lösung und Maßnahmen festhalten | laufend |
| 08 | Backup und Wiederherstellung | Sicherung planen, testen und dokumentieren | geplant |

## Aufbau des Repositories

```text
homelab-dokumentation/
├── README.md
├── 01-heimnetzwerk/
│   └── README.md
├── 02-linux-server/
│   └── README.md
├── 03-docker/
│   └── README.md
└── ...
```

Jede Übung hat einen eigenen Ordner mit einer `README.md` nach der folgenden Vorlage.

## Vorlage pro Übung

```markdown
# Übung XX: Titel

## Ziel
Was wollte ich lernen oder bauen?

## Umgebung
Verwendete Geräte und Werkzeuge (zum Beispiel Switch, Laptop, Debian, Docker).

## Schritte
1. ...
2. ...

## Ergebnis
Was funktioniert jetzt? (Screenshot, IDs und Namen unkenntlich gemacht)

## Probleme und Lösungen
Siehe Incident-Vorlage unten.

## Gelernt
Zwei bis drei Sätze, was ich mitnehme.
```

## Vorlage für Probleme (Incident)

| Feld | Inhalt |
|---|---|
| Beschreibung | Was ist passiert? |
| Auswirkung | Was ging dadurch nicht? |
| Ursache | Warum ist es passiert? |
| Lösung | Wie habe ich es behoben? |
| Maßnahmen | Was mache ich künftig anders? |

## Sicherheit und Datenschutz

Keine Passwörter, privaten Schlüssel oder persönlichen Daten im Repository. Screenshots werden vor dem Hochladen geprüft und sensible Angaben unkenntlich gemacht. Das Heimnetz wird nicht ohne Absicherung ins Internet geöffnet.

Umschüler zum Fachinformatiker für Systemintegration in der Region Trier, Schwerpunkt Netzwerk + Support.
