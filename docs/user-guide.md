# Security Governance – Anleitung

<!-- current-package: 0.7.6 -->

[English](user-guide.EN.md) · [Technische Referenz](../README.md)

**v0.7.6** · [Veröffentlichung](https://github.com/hindermath/spec-kit-preset-security-governance/releases/tag/v0.7.6) · [Versionshinweise v0.7.6](release-0.7.6-validation.md) · [Früherer Nachweis v0.7.3](release-0.7.3-validation.md)

[Start](#start) · [Beispiel](#example) · [Begriffe](#terms) · [Rollen](#routing) · [Fehlerhilfe](#help) · [Quellen](#references)

<a id="start"></a>

## Erste Schritte

Kläre, welche Sicherheitsregeln für dein Projekt gelten.

Ab dem ersten Ausbildungsjahr in allen vier IHK-IT-Berufen. Du brauchst keine Erfahrung mit Spec Kit. Ein Preset ergänzt dein Projekt um Vorlagen oder Regeln.

Für Fachinformatiker*innen (Anwendungsentwicklung, Systemintegration, Daten- und Prozessanalyse, Digitale Vernetzung), IT-System-Elektroniker*innen sowie Kaufleute für IT-System-Management und für Digitalisierungsmanagement.

Öffne den Hauptordner des mit Spec Kit eingerichteten Zielprojekts. Dort liegt `.specify`. Prüfe den Ordner mit `Get-Location` in PowerShell 7 oder `pwd` in Bash.

Prüfe zuerst die Installation mit den folgenden beiden Terminalbefehlen. Falls das Preset fehlt, lies die [Installationshinweise](../README.md#preset-start).

~~~text
specify preset info security-governance
specify preset resolve standard-applicability-template
~~~

`info` soll `security-governance` in Version v0.7.6 zeigen. `resolve` zeigt, aus welcher Quelle die Vorlage stammt. Prüfe diese Quelle vor der Nutzung. Bei Abweichungen kläre zuerst das Projektprofil.

<a id="example"></a>

## Praxisbeispiel

Ein Bestelldienst nimmt Daten über das Netz an. Wer darf Bestellungen lesen? Lege fest, wie du das prüfst. Markiere eine fehlende Prüfung als offen und benenne die zuständige Person.

Beschreibe die Schnittstelle (HTTP-API), die übertragenen Daten und die geplante Veröffentlichung.

Beispiel für den Chat mit deinem KI-Assistenten. Ersetze Beispielpfade und nutze nur freigegebene Daten.

~~~text
Nutze standard-applicability-template und asvs-verification-template für meine HTTP-API. Plane docs/security/asvs-verification.md und konkrete Prüfaufgaben. Noch keine Scanner starten.
~~~

**Ergebnis prüfen**

Nenne die passenden Regeln, offene Prüfungen, zuständige Personen und die Ablageorte der Nachweise. Eine leere Vorlage belegt keine Prüfung.

Besprich offene Fragen. Hole vor Änderungen oder einer Lieferung die nötige Freigabe ein.

Dokumentiere bei externen Werkzeugen den Hauptprozess und seine
Hilfsprogramme im `security-checklist-template`. Vergleiche Profil,
Verbindungen und Nebenwirkungen mit dem freigegebenen Umfang. Verwende
pro Versuch eine eigene `toolRunId`. Ein ungeklärter Hilfsprozess bleibt
auch bei erfolgreicher Wiederholung `Open`. Übertrage keine Ausnahme.

<a id="terms"></a>

## Begriffe und Nachweise

- **ASVS:** OWASP-Prüfkatalog für Anwendungssicherheit; den passenden Umfang ausdrücklich wählen.
- **SBOM / VEX:** Komponentenliste / begründete Aussage, ob eine bekannte Schwachstelle das Produkt betrifft.
- **MSL:** Speichersichere Sprache; sie verhindert nicht automatisch alle Sicherheitsfehler.

Eine Prüfsumme (Hash) hilft dir, Änderungen an einer Datei zu erkennen. Bewahre die ursprünglichen Belege auf. Wo diese Kürzel vorkommen, bedeutet `Applicable` „betrifft uns“, `N/A` „trifft aus diesem Grund nicht zu“ und `Open` „noch zu klären“. Halte bei offenen Fragen Zuständigkeit und nächsten Schritt fest.

<a id="routing"></a>

## Befehle und Rollen

Die Rolle beschreibt die Art der Aufgabe. Die Tabelle zeigt die Zuordnung in [model-routing.json](../model-routing.json).

| Befehl | Rolle |
|---|---|
| `speckit.specify` | `frontier-reasoning` |
| `speckit.plan` | `frontier-reasoning` |
| `speckit.tasks` | `frontier-reasoning` |

Die Installation wechselt kein Modell. Treffen mehrere Vorgaben zusammen, beachtet der autonome Ablauf die stärkste erforderliche Rolle. Die Priorität regelt die Reihenfolge der Vorlagen. Auch ein reiner Zugriffstest kann Kontingent verbrauchen und braucht eine eigene Freigabe.

<a id="help"></a>

## Fehlerhilfe

Kennzeichne einen fehlenden Test als offen. Lass Rechtsfragen von der zuständigen Person klären. Für Ausbildungsprojekte gelten keine pauschalen Ausnahmen.

Fehlt ein Befehl, vergleiche die installierte Version mit der Paketbeschreibung. Frage bei Unklarheiten deine Betreuung. Lass die Prüfungen eingeschaltet.

Ziele sind verständliche Sprache auf CEFR B2 und die anwendbaren Kriterien der WCAG 2.2 AA. Prüfe die Tastaturbedienung und die Ausgabe mit einem Vorleseprogramm. Halte fest, was du noch nicht testen konntest.

<a id="references"></a>

## Quellen und Vorlagen

- [`msl-applicability-template`](../templates/msl-applicability-template.md)
- [`standard-applicability-template`](../templates/standard-applicability-template.md)
- [`security-checklist-template`](../templates/security-checklist-template.md)
- [`secure-coding-language-rules-template`](../templates/secure-coding-language-rules-template.md)
- [`dependency-audit-template`](../templates/dependency-audit-template.md)
- [`asvs-verification-template`](../templates/asvs-verification-template.md)
- [`supply-chain-evidence-template`](../templates/supply-chain-evidence-template.md)
- [`cra-applicability-template`](../templates/cra-applicability-template.md)
- [`regulatory-applicability-template`](../templates/regulatory-applicability-template.md)
- [`gdpr-applicability-template`](../templates/gdpr-applicability-template.md)
- [`ai-act-applicability-template`](../templates/ai-act-applicability-template.md)
- [`nis2-applicability-template`](../templates/nis2-applicability-template.md)
- [`dora-applicability-template`](../templates/dora-applicability-template.md)

Wähle die Vorlage, die du für deine Aufgabe brauchst. Nutze vorhandene Belege, wenn sie passen. JSON-Feldnamen bleiben technische Bezeichner, keine zu übersetzenden Schlüssel.

- [Manifest und Voraussetzungen](../preset.yml)
- [Zuordnung der Befehle zu Rollen](../model-routing.json)
- [Dokumentationsumfang, Sichtung und Prüfgrenzen](documentation-closeout.md)
