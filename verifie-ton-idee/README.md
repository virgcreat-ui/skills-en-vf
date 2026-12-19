> Agent ? Lis [llms.txt](llms.txt) : tout ce qu'il te faut est là.

# Vérifie ton idée

Avant de coder ton idée pendant 3 semaines, ton agent cherche ce qui peut la tuer. En 2 minutes.

[![démo : regarde la vidéo de 13 s](media/cover.png)](media/demo.mp4)

**Sans le skill :** « Super idée ! Voici 10 fonctionnalités pour commencer... »
**Avec le skill :**
```
FAILLE MORTELLE : un chatbot gratuit fait déjà ça en 1 message
SUPPOSITIONS RISQUÉES : 1) ils paieraient ? test : page + bouton 2 €, 7 jours, oui = 30 clics
NOTE : 15/25 (drapeau rouge : Avantage)
VERDICT : Pivote. Angle plus serré : ...
```

## Installer en 30 secondes
**Le plus simple :** colle le lien de ce dossier à ton agent et dis « installe ce skill ».

**À la main :** copie le dossier `verifie-ton-idee/` dans
- Claude Code : `~/.claude/skills/`
- Codex : `.agents/skills/` dans ton projet
- autre agent compatible Agent Skills : son dossier de skills

## Essaie
> Vérifie mon idée : une appli qui rappelle aux freelances de relancer leurs factures impayées.

## Pourquoi ça marche
- L'agent part du principe que ton idée a une faille. Ça enlève la flatterie.
- Il cherche des preuves que les gens paient, pas des avis.
- Il te donne un test à 0 €, faisable cette semaine, avec un chiffre qui dit oui ou non.

Format : le standard ouvert [Agent Skills](https://agentskills.io/specification) (SKILL.md), donc il marche dans Claude, Codex et les autres agents compatibles.

## Crédits
Adapté en français de `project-idea-validator` et `assumption-mapping`, de [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) (MIT). Licence : MIT.
