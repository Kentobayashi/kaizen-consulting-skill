# kaizen-consulting-skill

> **A Claude Skill for iterative Change Management and transformation strategies based on Kaizen principles.**
>
> **Ein Claude Skill für iterative Change-Management- und Transformationsstrategien nach Kaizen-Prinzipien.**

---

## 🇩🇪 Deutsch

### Was macht dieser Skill?

Dieser Skill hilft Beratern dabei, Change-Projekte **etappenweise statt als Big Bang** zu gestalten. Er entwickelt auf Basis eines Projektbriefings eine vollständige Kaizen-basierte Transformationsstrategie mit:

- **Etappenplan** mit konkreten Übergangskriterien (~70%-Prinzip)
- **Belegschaftssegmentierung** in vier Gruppen (Early Adopters, Pragmatiker, Skeptiker, Verweigerer)
- **Kommunikationsrahmen** mit Pflicht-Botschaften für den Kick-off
- **Risiken & Anti-Patterns** projektspezifisch identifiziert
- **Nächstem konkreten Schritt** mit Verantwortlichem und Deadline

### Warum Kaizen im Change Management?

Klassisches Change Management scheitert häufig nicht an der Analyse — sondern daran, dass Veränderungen **zu viel auf einmal** verlangen und den **Faktor Mensch** unterschätzen.

Beispiel: Eine M365-Einführung bei der alle 20 Prozesse gleichzeitig umgestellt werden sollen, wird scheitern. Kaizen sagt: Fang mit einem Prozess an, bring ihn auf ~70% Akzeptanz, dann geh zum nächsten.

### Die drei Kernprinzipien

1. **Etappenstrategie** — Eine Veränderung zur Zeit, Übergang erst bei ~70% Akzeptanz
2. **Menschliche Segmentierung** — Belegschaft reagiert nicht uniform, Ansätze iterativ anpassen
3. **Transparente Kommunikation** — Mitarbeitende wissen von Anfang an dass es Etappen gibt

### ⚠️ Sprachhinweis

Die Trigger-Phrasen dieses Skills sind auf **Deutsch** geschrieben. Claude aktiviert den Skill bei deutschsprachigen Anfragen. Englischsprachige Anfragen werden den Skill möglicherweise nicht zuverlässig triggern.

### Installation

**In Claude.ai:**
1. Lade die `SKILL.md` als ZIP-Datei herunter (oder klone das Repo)
2. Öffne Claude.ai → Customize → Skills
3. Klicke `+` → Create skill → ZIP hochladen

**In Claude Code:**
```bash
mkdir -p ~/.config/claude-code/skills/kaizen-consulting
cp SKILL.md ~/.config/claude-code/skills/kaizen-consulting/
```

### Verwendung

Beschreibe dein Projekt und Claude erstellt automatisch einen vollständigen Kaizen-Strategieplan:

```
Wir führen M365 bei 200 Mitarbeitenden in 3 Niederlassungen ein.
Bisher nutzen alle Outlook und Fileshares. Wie strukturiere ich
den Rollout iterativ nach Kaizen mit konkreten Übergangskriterien?
```

### Anwendungsbereiche

- Tool-Rollouts (M365, CRM, ERP, Collaboration-Plattformen)
- Prozessdigitalisierung
- Kulturwandel und New Work
- Organisationsveränderungen
- Compliance-Einführungen

### Eval-Score

Getestet mit einem eigens entwickelten Eval-Framework:

| Dimension | Score |
|---|---|
| Trigger-Qualität | 5/5 |
| False-Positive-Schutz | 5/5 |
| Output-Qualität | 4/5 |
| Konsistenz | 5/5 |
| **Gesamt** | **19/20** |

---

## 🇬🇧 English

### What does this skill do?

This skill helps consultants design Change projects **in stages rather than as a Big Bang**. Based on a project briefing, it develops a complete Kaizen-based transformation strategy including:

- **Stage plan** with concrete transition criteria (~70% principle)
- **Workforce segmentation** into four groups (Early Adopters, Pragmatists, Skeptics, Resisters)
- **Communication framework** with mandatory kick-off messages
- **Risks & Anti-Patterns** identified project-specifically
- **Next concrete step** with owner and deadline

### Why Kaizen in Change Management?

Classic Change Management often fails not because of poor analysis — but because changes demand **too much at once** and underestimate the **human factor**.

Example: An M365 rollout where all 20 processes are switched simultaneously will fail. Kaizen says: Start with one process, bring it to ~70% acceptance, then move to the next.

### The three core principles

1. **Stage strategy** — One change at a time, transition only at ~70% acceptance
2. **Human segmentation** — Workforce doesn't react uniformly, iterate approaches
3. **Transparent communication** — Employees know from day one that stages are the strategy

### ⚠️ Language Note

The trigger phrases in this skill are written in **German**. Claude activates the skill for German-language requests. English requests may not reliably trigger the skill.

If you need an English version of this skill, feel free to open an issue or submit a PR with translated trigger phrases.

### Installation

**In Claude.ai:**
1. Download `SKILL.md` as a ZIP file (or clone the repo)
2. Open Claude.ai → Customize → Skills
3. Click `+` → Create skill → Upload ZIP

**In Claude Code:**
```bash
mkdir -p ~/.config/claude-code/skills/kaizen-consulting
cp SKILL.md ~/.config/claude-code/skills/kaizen-consulting/
```

### Usage

Describe your project and Claude automatically creates a complete Kaizen strategy plan:

```
Wir führen M365 bei 200 Mitarbeitenden in 3 Niederlassungen ein.
Bisher nutzen alle Outlook und Fileshares. Wie strukturiere ich
den Rollout iterativ nach Kaizen mit konkreten Übergangskriterien?
```
*(German: "We're introducing M365 for 200 employees in 3 locations. Everyone currently uses Outlook and file shares. How do I structure the rollout iteratively using Kaizen with concrete transition criteria?")*

### Use Cases

- Tool rollouts (M365, CRM, ERP, collaboration platforms)
- Process digitalization
- Cultural change and New Work
- Organizational restructuring
- Compliance introductions

### Eval Score

Tested with the [Claude Skills QA Framework](https://github.com/Kentobayashi/claude-skills-QA-framework) — an automated eval runner that tests trigger accuracy, output quality, false positives, and consistency via the Anthropic API.

| Dimension | Score |
|---|---|
| Trigger Quality | 5/5 |
| False-Positive Protection | 5/5 |
| Output Quality | 4/5 |
| Consistency | 5/5 |
| **Total** | **19/20** |

---

## Related Projects

- [claude-skills-QA-framework](https://github.com/Kentobayashi/claude-skills-QA-framework) — The automated QA framework used to evaluate this skill

---

## License

Apache-2.0 — see [LICENSE](LICENSE) for details.

## Author

[Kentobayashi](https://github.com/Kentobayashi)
