# Grok-Bot-Skills auf Deutsch

Drei wiederverwendbare Skill-Vorlagen für [Grok Bot](https://grok.com/) (und vergleichbare Assistenten mit Skill-Dateien): Gebrauchtkauf prüfen, ein 3D-Modell auf MakerWorld für den Druck vorbereiten, ein Gerät möglichst lokal in Home Assistant einbinden. Die Texte sind bewusst generisch, ohne privates Setup und ohne fest verdrahtete Gerätenamen.

## English summary

German-language skill templates for Grok Bot. A skill is a short Markdown recipe (`SKILL.md`) with YAML frontmatter: a name, a description of *when* to load it, and the steps the assistant should follow. This repo ships three field-tested skills (used-item due diligence, MakerWorld print prep, local Home Assistant onboarding), a blank template, and one example seller message. Copy a folder into your bot's skill directory; do not put secrets in the files. MIT license.

## Was ist ein Skill?

Ein Skill ist eine kurze Anleitung in Markdown, die der Assistent lädt, sobald die Aufgabe dazu passt. Oben steht ein YAML-Kopf mit:

- `name`: kurzer deutscher Name.
- `description`: Wann der Skill genutzt werden soll (Auslöser, nicht eine Liste aller Fähigkeiten).

Darunter folgen die Schritte, Grenzen und das erwartete Ergebnis. Skills ersetzen kein Urteil: Sie sorgen dafür, dass derselbe Ablauf wiederholbar und vorsichtig bleibt (nichts ungefragt senden, nichts flashen, keine Zugangsdaten im Chat).

## Die drei Skills

| Ordner | Wofür |
|--------|--------|
| [`skills/kleinanzeigen-gebrauchtkauf-pruefen/`](skills/kleinanzeigen-gebrauchtkauf-pruefen/SKILL.md) | Gebrauchte Geräte und Kleinanzeigen prüfen, fairen Preis und Risiken benennen, eine höfliche Nachricht an den Verkäufer entwerfen (ohne private Daten, ohne Zahlungszusage). |
| [`skills/makerworld-druck-vorbereiten/`](skills/makerworld-druck-vorbereiten/SKILL.md) | Passendes Modell auf MakerWorld finden, Maße und Material klären, Druckzeit und Plattenaufteilung für den eigenen Drucker vorbereiten. Nichts am Drucker starten. |
| [`skills/smart-home-geraet-in-home-assistant-einbinden/`](skills/smart-home-geraet-in-home-assistant-einbinden/SKILL.md) | Integrationsweg wählen, dabei lokale Firmware und lokale Integrationen bevorzugen. Vor einem Flash das Gerät offline lassen. Nichts ohne Freigabe ändern. |

Zusätzlich:

- [`template/SKILL.md`](template/SKILL.md) — leere Vorlage für eigene Skills.
- [`beispiele/kleinanzeigen-nachricht.md`](beispiele/kleinanzeigen-nachricht.md) — Muster einer Verkäufer-Nachricht.

## So nutzt du die Skills in Grok Bot

1. Den gewünschten Ordner (mit der Datei `SKILL.md`) in das Skill-Verzeichnis deines Bots kopieren. In Grok Bot erscheinen eigene Skills typischerweise unter den Einstellungen bzw. als aufrufbare Skills im Chat (`/` oder `@` und den Namen wählen, je nach Oberfläche).
2. Die `description` so lassen, dass klar ist, *wann* der Skill geladen werden soll. Zu allgemeine Beschreibungen führen dazu, dass er zu oft oder zu selten greift.
3. Persönliche Details (eigener Drucker, eigene Räume, eigene Konten) gehören **nicht** in den Skill, sondern in die jeweilige Anfrage oder in private Notizen.
4. Nach dem Kopieren einmal eine typische Aufgabe stellen und prüfen, ob der Assistent den Skill tatsächlich verwendet.

> Die genaue Ablage und der Dateiname können sich mit der Oberfläche ändern. Wenn dein Bot einen eigenen Dialog „Skill anlegen“ hat, kannst du den Inhalt von `SKILL.md` dort einfügen, statt Dateien zu kopieren.

## Eigene Skills schreiben

1. [`template/SKILL.md`](template/SKILL.md) kopieren in einen neuen Ordner unter `skills/`.
2. `name` und `description` ausfüllen. Die Beschreibung entscheidet, ob der Skill überhaupt geladen wird.
3. Schritte generisch halten: keine Konten, keine internen Hostnamen, keine Tokens.
4. Immer einen Abschnitt **Grenzen** vorsehen (nichts Ungefragt-Irreversibles).

## Herkunft

Die drei Skills stammen aus dem Alltag mit Grok Bot (Gebrauchtkauf, 3D-Druck, Home Assistant) und wurden für die Veröffentlichung von persönlichen Angaben befreit. Sie sind Vorlagen, kein offizielles Produkt von xAI oder Home Assistant.

## Lizenz

MIT, siehe [LICENSE](LICENSE). Copyright (c) 2026 mtonico88-sys.
