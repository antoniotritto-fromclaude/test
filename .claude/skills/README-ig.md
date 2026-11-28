# Skill ig-* · adattamento italiano

Tredici skill Instagram (ig-reel, ig-caption, ig-carousel, ig-plan, ig-human,
ig-viral, ig-audit, ig-profile, ig-story, ig-comment, ig-reply, ig-dm,
ig-repurpose) adattate in italiano e collegate alla skill `instagram-agent`.

- Originale: https://github.com/Jakeschincariol/instagram-agent-skill (licenza MIT,
  vedi `LICENSE-ig-skills`).
- Adattamento: dati italiani in `ig-reel/hooks.json` (blocco `it`, `match_it`,
  formule 27-29) e `ig-human/slop.json` (campo `lang`); script resi bilingui,
  con riconoscimento automatico della lingua e controllo di compliance.
- Profilo di voce: `.claude/instagram/voice.md`. Le skill lo cercano prima in
  `~/.claude/instagram/voice.md`, poi qui.
- In caso di conflitto con `instagram-agent`, vince `instagram-agent`.
