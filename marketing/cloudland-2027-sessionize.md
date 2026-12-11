# Cloudland 2027 – Sessionize submission

## Session

**Session Title**  
Ein Commit. Viele Plugins. Braucht ein Release gRPC? – semrel 1.0 live

**Description**  
Ein Commit landet im Repository. Kurz darauf gibt es eine neue Version, Release Notes und veröffentlichte Artefakte. Klingt einfach – aber welche Architektur steckt dahinter, wenn der Release-Prozess erweiterbar, nachvollziehbar und unabhängig von einer zusätzlichen Runtime sein soll?

Auf der Cloudland 2026 entstand die Idee zu semrel. Ein Jahr später kommen wir zurück: mit einer Go-nativen Open-Source-Release-Engine, einer modularen Plugin-Architektur und einem Plan – semrel v1.0 live auf der Cloudland 2027 zu launchen.

Wir verfolgen den Weg vom Conventional Commit über SemVer und Release Notes bis zur Veröffentlichung. Dabei öffnen wir die Architektur: Wie orchestriert der Core eigenständige Plugin-Prozesse? Wie gelangen Konfiguration und Release-Kontext über Prozessgrenzen? Und welche Rolle spielen Registry und Lockfile für reproduzierbare Plugin-Versionen?

Ein Schwerpunkt sind die Entscheidungen hinter den Schnittstellen: typisierte Verträge mit gRPC und Protobuf oder ein schlankes Prozessprotokoll? Wir zeigen, wie semrel heute kommuniziert, und diskutieren die Trade-offs für Kompatibilität, Debugging und Sicherheit – denn separate Prozesse sind keine automatische Sandbox.

Mit einem konkreten Release-Lauf, ehrlichen Lessons Learned und dem geplanten v1.0-Launch auf der Bühne geht es um Architekturideen, die auch für eure eigenen CI/CD- und Plattform-Tools nützlich sind.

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
