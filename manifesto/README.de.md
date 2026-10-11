[English](README.en.md) · [Italiano](README.it.md) · [Français](README.fr.md) · [Español](README.es.md) · **Deutsch** · [Română](README.ro.md) · [Polski](README.pl.md)

> **Übersetzungsstatus:** vollständige Übersetzung von v0.2; technische Prüfung durch Muttersprachler erwünscht. Bis dahin ist der [italienische Text](README.it.md) maßgeblich.

# R.AI.O.D.
**Research AI Open Source Developers**  
*Verteilte Intelligenz · Geteiltes Wissen · Open Source*

## Vorläufiges Manifest und Roadmap — v0.2

### Die Vision
R.AI.O.D. ist der Vorschlag für eine offene, gemeinnützige Gemeinschaftsinitiative. Sie untersucht, ob sich mit vorhandenen Rechnerressourcen eine verteilte KI-Infrastruktur aufbauen lässt. Ungenutzte Computer, Workstations, kleine Server und unterschiedliche Geräte könnten freiwillig beitragen und dabei die lokale Kontrolle über Ressourcen und Daten behalten.

Ziel ist weder die Nachahmung eines kommerziellen Rechenzentrums noch das Versprechen einer „globalen KI“. Durch reproduzierbare Experimente soll eine Architektur aus verteiltem Rechnen, geteiltem Wissen und—nur bei nachgewiesener Tragfähigkeit—kooperativem Lernen geprüft werden. Hypothesen, Prototypen und verifizierte Ergebnisse bleiben getrennt. Sicherheit, Datenschutz, Energieverbrauch, Governance und Nutzen müssen gemessen werden.

### Strategie C — minimale parallele Entwicklung
Version 0.2 entwickelt zwei untrennbare Komponenten gemeinsam:

1. Einen **minimalen Worker**, der nur begrenzte, deklarierte und reproduzierbare Aufgaben ausführt—mit widerruflicher Zustimmung, lokaler Kontrolle und ausdrücklichen Grenzen für CPU, Speicher, Plattenplatz, Netzwerk und Zeit.
2. Ein **verifizierbares Auftragsregister**, das Kennung, Spezifikation, Eingaben, Softwareversion, Zuweisung, Status, Ausgaben, Prüfnachweise und Zeiten ohne unnötige personenbezogene Daten festhält.

Ohne Register wären Worker-Ergebnisse schwer prüfbar; ohne Worker bliebe das Register theoretisch. Gemeinsame Entwicklung macht Zuverlässigkeit, Herkunft und Reproduzierbarkeit früh prüfbar. Ein leichter Koordinator darf Aufträge zuweisen, aber weder lokale Daten besitzen noch ein undokumentierter Vertrauenspunkt werden.

### Erstes verifizierbares Experiment
Das erste Ziel ist nicht, große Modelle auszuführen oder zu trainieren. Wenige heterogene Knoten sollen eine harmlose, unabhängige Aufgabe erledigen, anhalten und fortsetzen, identifizierbare Ergebnisse liefern und unabhängige Prüfung ermöglichen. Spezifikation, Artefakt-Hashes, Versionen und Prüfergebnis werden registriert. Protokolle werden minimiert und enthalten keine Geheimnisse oder personenbezogenen Daten.

## Roadmap

### Phase 0 — Freiwilliges Interesse und Bestandsaufnahme
- Manifest veröffentlichen und unverbindliches Interesse sammeln.
- Hardware, Fähigkeiten, Verbindung, Verfügbarkeit und Energie anonym oder pseudonym erfassen.
- Metriken, Bedrohungsmodell, erste Governance-Regeln und Abbruchkriterien definieren.

**Erwartetes Ergebnis:** realistisches Ressourcenbild und überprüfbares Versuchsprotokoll.

### Phase 1 — Minimaler Worker und verifizierbares Register
- Protokoll, Auftragsformat und Registerzustände spezifizieren.
- Experimentellen Worker und Koordinator mit Isolation und Ressourcengrenzen bauen.
- Unterbrechungen, kontrollierte Duplizierung, Offline-Knoten und ungültige Ergebnisse behandeln.
- Ausgaben unabhängig prüfen und Leistung, Netzwerk und Energie messen.

**Erwartetes Ergebnis:** reproduzierbarer Nachweis kontrollierbarer Zusammenarbeit weniger Computer.

### Phase 2 — Freiwilliges verteiltes Netz
- Entfernte Knoten kontrolliert mit authentifizierter, verschlüsselter Kommunikation aufnehmen.
- Aufgaben nach Kapazität, Verfügbarkeit und lokalen Präferenzen planen.
- Sandbox, überprüfbare Updates, Widerruf und Störfallreaktion anwenden.
- Widerstand gegen unzuverlässige Knoten, falsche Ergebnisse und Ausfälle untersuchen.

**Erwartetes Ergebnis:** Versuchsnetz mit zeitweise verfügbaren Teilnehmern bei lokaler Kontrolle und Prüfbarkeit.

### Phase 3 — Kooperatives Gedächtnis und Wissen
- Gedächtnis lokal halten und Wissen nur ausdrücklich und freiwillig teilen.
- Herkunft, Zustimmung, Versionen, Nachweise und Wiederverwendungsbedingungen erfassen.
- Beiträge validieren und deduplizieren; Korrektur oder Widerruf ermöglichen, wo anwendbar.
- Integration mit offenen KI-Modellen und Werkzeugen bewerten.

**Erwartetes Ergebnis:** kooperative Wissensbasis ohne automatische Zentralisierung privater Daten.

### Phase 4 — Forschung zu verteiltem Lernen
- Föderiertes Lernen und mit vorhandener Hardware kompatible Verfahren bewerten.
- Aggregation, Synchronisierung, Angriffe, Datenschutz und Beitragsschutz untersuchen.
- Gemessenen Nutzen mit Energie-, Rechen- und Netzwerkkosten vergleichen.

**Erwartetes Ergebnis:** experimentelle Nachweise nützlicher und tragfähiger Formen kooperativen Lernens.

Der Abschluss einer Phase garantiert nicht die Machbarkeit der nächsten. Jede Phase darf mit einem dokumentierten negativen Ergebnis enden.

## Richtwerte für den ersten Worker

| Ressource | Experimentelles Minimum | Empfohlen |
|---|---|---|
| CPU | x86-64 oder ARM64, 2 Kerne | 4+ Kerne |
| RAM | 2 GB | 8 GB oder mehr |
| Freier Speicher | 5 GB | 20 GB oder mehr |
| System | 64-Bit-Linux | aktuelles Linux |
| Netzwerk | ausgehende Verbindung | stabile Verbindung |
| GPU | nicht erforderlich | optional |
| Verfügbarkeit | gelegentlich | einige Stunden täglich |

Diese Werte gelten für leichte, unabhängige Anfangsaufgaben, nicht für große Sprachmodelle. Tests können sie ändern; schwächere Hardware kann für spätere Unterstützungsrollen gemeldet werden.

## Grundprinzipien
1. Freie, informierte und widerrufliche Teilnahme.
2. Offen dokumentierter Code, Protokolle und Entscheidungen; ausdrückliche Lizenzen sind noch zu wählen.
3. Lokales Eigentum und lokale Kontrolle der Ressourcen.
4. Datenminimierung und keine automatische Erhebung personenbezogener Daten.
5. Sicherheit durch Gestaltung, Isolation, Herkunftsnachweis und unabhängige Prüfung.
6. Hardware-Wiederverwendung nur bei technischem und energetischem Sinn.
7. Öffentliche Dokumentation, verständliche Metriken und reproduzierbare Verfahren.
8. Keine zwingende Abhängigkeit von einem einzelnen kommerziellen KI-Anbieter.
9. Transparente, anfechtbare Governance gegen Machtkonzentration.
10. Keine behaupteten Ergebnisse oder Vorteile ohne angemessene Nachweise.

## Einladung
Willkommen sind Menschen aus Forschung, Entwicklung, Sicherheit, Übersetzung, Governance, Experiment und kritischer Bewertung. Derzeit werden weder Investitionen noch Hardware-Spenden oder Installationen verlangt.

**Wie viele Ressourcen und Fähigkeiten könnten wir freiwillig zusammenbringen, um diese Idee zu prüfen?**

*R.AI.O.D. — Von ungenutzter Rechenleistung zu geteilter Intelligenz.*
