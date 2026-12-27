# Werkzeugprüfung / External tool review v0.7.6

<!-- current-package: 0.7.6 -->

## Deutsch

Dokumentiere pro Versuch den Hauptprozess und seine Hilfsprogramme, das
Profil, Verbindungen und Nebenwirkungen. Ein offener Befund bleibt auch
nach erfolgreicher Wiederholung offen. Prüfe Ausnahmen für jeden Versuch
erneut. Die vier Beispiele in der [Checkliste](../templates/security-checklist-template.md)
zeigen, wann ein Werkzeuglauf ausreichend belegt ist. Die Kommandos und
Vorlagen ändern sich. Es gibt keine neue ausführbare Skriptlogik.

Der Patch von v0.7.5 auf v0.7.6 erhält bestehende Befehle und
Schemas. Die [Vorbereitung](release-0.7.6-preparation.json) bindet die
fachlichen Änderungen an den Quellcommit vor der Versionsanpassung. Die
Freigabe umfasst nur den Pull Request. Veröffentlichung, Prüfung von
Tag und Archiv mit SHA-256 sowie eine Verteilung stehen aus.

## English

Record the main process and helpers, profile, connections and side effects
for each attempt. A successful retry leaves unresolved observations open.
Reassess exceptions every time. Four examples in the
[checklist](../templates/security-checklist-template.md) show when tool
evidence is complete. Commands and templates change. No executable script
logic is added.

The patch from v0.7.5 to v0.7.6 preserves existing commands and
schemas. The [preparation record](release-0.7.6-preparation.json) binds
the functional changes to the source commit before version alignment.
Only the source pull request is in scope. Publication, tag and archive
verification with SHA-256, and distribution remain pending.

Documentation Impact: **UpdateRequired**. Owner: preset maintainer.
Audience: users and reviewers. Reader path: README → guides → preparation.
Canonical source: `preset.yml` and the linked source files. Recheck after
package or installation changes.
