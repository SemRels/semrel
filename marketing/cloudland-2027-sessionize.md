# Cloudland 2027 – Sessionize submission

## Session

**Session Title**  
Releases ohne Node.js: semrels Architektur – v1.0 live auf Cloudland

**Description**  
Warum braucht Release-Automatisierung oft eine eigene Runtime und viele transitive Abhängigkeiten? Auf der Cloudland 2026 entstand aus dieser Frage die Idee zu semrel. Ein Jahr später wollen wir auf derselben Bühne v1.0 launchen – und zeigen, was technisch dahintersteckt.

Wir verfolgen einen Release Schritt für Schritt: Wie werden Git-Commits zu Conventional-Commit-Daten? Wie leitet semrel daraus mit konfigurierbaren Regeln die nächste SemVer-Version ab? Wie entstehen daraus strukturierte Release Notes? Und wie orchestriert der Go-Core eigenständige Plugin-Binärdateien – mit Konfiguration aus YAML, Kontext über Umgebungsvariablen und klaren Fehler- und Exit-Code-Grenzen?

Wir zeigen die Architektur vom CLI über Parser, Versionsberechnung und Plugin-Orchestrierung bis zu Updatern und Publishern. Dazu gehören die Trennung von Core und Plugins, der Plugin-Lifecycle, Registry und SHA-256-geprüftes Lockfile. Wir diskutieren auch die Trade-offs: Was wird unabhängiger und reproduzierbarer – und was bedeutet die Prozessgrenze für Schnittstellen, Fehlerdiagnose und Sicherheit? Separate Prozesse sind dabei keine automatische Sandbox.

Anhand eines konkreten Release-Laufs machen wir die Konzepte greifbar. Der Höhepunkt ist der geplante Live-Launch von semrel v1.0 auf Cloudland 2027. Ihr nehmt Architekturideen für modulare, wartbare und reproduzierbare CI/CD-Werkzeuge mit – unabhängig davon, ob ihr semrel einsetzt.

**Session Format**  
Field Report

**Tags**  
CI/CD, Release Automation, Platform Engineering, Go, Open Source, Software Supply Chain

**Language**  
German

## Speaker: Markus Waldheim

**Speaker Name**  
Markus Waldheim

**Screen Name (optional)**  
@mwaldheim

**Speaker Tagline**  
Open-Source-Maintainer | DevSecOps, CI/CD und Go-native Automatisierung

**Speaker Biography**  
Markus Waldheim ist unabhängiger IT-Berater und Open-Source-Maintainer aus Augsburg. Er beschäftigt sich mit DevSecOps, Cloud und automatisierten Software-Lieferprozessen. Bei semrel arbeitet er unter anderem an Core, Plugin-Architektur und CI. Gemeinsam mit Thomas Boerger entwickelte er die auf der Cloudland 2026 entstandene Idee zu einem Open-Source-Projekt weiter.

**Speaker Photo**  
https://avatars.githubusercontent.com/u/31657644?v=4

**LinkedIn**  
TODO: Profil-URL ergänzen.

## Co-Speaker: Thomas Boerger

**Speaker Name / Co-Speaker**  
Thomas Boerger

**Screen Name (optional)**  
@tboerger

**Speaker Tagline**  
Cloud Engineer | Open Source und Go

**Speaker Biography**  
Thomas Boerger ist Cloud Engineer bei Cloudpunks GmbH, Open-Source-Contributor und Go-Enthusiast. Als Maintainer von semrel arbeitet er an Core und Plugin-Architektur sowie an der Gitea-Integration. Gemeinsam mit Markus Waldheim treibt er die auf der Cloudland 2026 entstandene Idee voran.

**Speaker Photo**  
https://avatars.githubusercontent.com/u/156964?v=4

**LinkedIn**  
TODO: Profil-URL ergänzen.
