# Brazilian Portuguese Pronunciation

[![Brazilian Portuguese pronunciation — X has four sounds](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-pronuncia-portugues/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

A free kit for anyone teaching or learning Brazilian Portuguese pronunciation, focused on cases where the same letter changes sound, like the X in “caixa,” “táxi,” “exame,” and “próximo.” It includes the four-step method Listen, Group, Repeat, Test, a seven-module plan (four modules complete), four reference sheets covering common patterns, exceptions, and regional variation, and a blind drill for X and L that runs on your computer. The sheets cite sources for the rules and flag cases where the research found no reliable source. The reference sheets and the drill are in Portuguese. You only need a browser to read the sheets and Python 3 to run the drill.

## 📖 User guide

Read the full guide for the method, the four pronunciation topics, and how to get started. **https://linnoff88-dev.github.io/arckhe-pronuncia-portugues/guia/en/**

## To get started, paste this prompt into your AI assistant (Claude Code or Codex)

```
Read the repository at https://github.com/linnoff88-dev/arckhe-pronuncia-portugues (the README, metodo.md, plano.md, and kit/fichas.md). Explain the Listen, Group, Repeat, Test method and the four reference sheets in plain language. Use only what is in the reference sheets and the kit’s research. Wherever they say “no reliable source found,” say so and don’t make up a rule. Wait for my explicit approval before installing or changing anything. Once I approve, download the kit to a folder of mine, run the tests, and show me that they passed. Then give me the drill for the letter X using the words from the kit (kit/palavras.json). Show me one word at a time and keep the answer hidden until I respond. I’ll give you the sound number, and you’ll check it against the answer key. At the end, explain each mistake using the pattern or exception from the reference sheet, and give me the command to run the drill on my own later.
```

## Just want to read without installing anything?

- [`kit/fichas.md`](kit/fichas.md) (in Portuguese) — the four reference sheets (the letter X, S at the end of a syllable, T and D before “i,” and L at the end of a syllable).
- [`metodo.md`](metodo.md) (in Portuguese) — Listen, Group, Repeat, Test, and how to answer “What’s the logic behind it?”
- [`plano.md`](plano.md) (in Portuguese) — the seven modules, a pace of one pronunciation topic per week, and how to measure progress.
- [`pesquisa.md`](pesquisa.md) (in Portuguese) — the sources, with each claim marked [lido] (read) or [resumo de busca] (search summary only).

## Where can I download it?

The kit is this folder and requires no installer. Download the repository at https://github.com/linnoff88-dev/arckhe-pronuncia-portugues using `git clone`, or ask your AI assistant using the prompt above.

## The process, start to finish

Who does the work — 🧠 session with Nei · ⚙️ script · 🤖 `claude -p` / agent.

1. 🤖 **Research** — rules, exceptions, and regional variation with sources in `pesquisa.md`. Completed December 15, 2026.
2. 🧠 **Method, plan, and reference sheets** — `metodo.md`, `plano.md`, `kit/fichas.md`. Complete for modules 1–4.
3. ⚙️ **Drill and tests** — `python3 kit/treino.py x` (or `l`) and `python3 -I -m unittest discover -s tests` (7 tests). Complete.
4. 🧠 **PT/EN/ES guide** — `python3 ~/.claude/skills/projetos-landing-guia/assets/novo-guia.py pronuncia-portugues --monta` (and `--idiomas`), banners generated with Codex (`gerar-banner.sh`), and the pre-review check `python3 ~/projetos/wifi/scripts/pronto-para-revisar.py ~/projetos/pronuncia-portugues`. Complete.
5. 🤖 **Independent review** — `claude -p` following the runbook `~/.claude/runbooks/revisor-independente.md`, with the review score recorded using `~/projetos/wifi/scripts/revisor-nota.py`. Complete.
6. 🧠 **Publishing** — commit (author `linnoff88-dev`) and push via SSH to `linnoff88-dev/pronuncia-portugues`. GitHub Pages publishes via Actions (`.github/workflows/pages.yml`). Complete.
7. 🤖 **Video explaining the method** — use `/explicavideo` in inemaccbot for the lives3 channel, then embed the video in all three language versions of the guide in place of the `<!-- VIDEO: … -->` marker. Pending.
8. 🧠 **Portal and social media** — add a card on arckhe (skill `atualiza-portal`) and a topic in ARCKHÉ AI.VIBE on Telegram (skill `postar-telegram`). Pending until the video is ready.
9. 🧠 **Modules 5–7** (R, open and closed vowels, nasal vowels) — first check the words in a dictionary with pronunciation transcriptions (Houaiss, Aulete, or Priberam). Pending.

---

## Technical setup

The kit only requires Python 3 (tested with 3.12 on Linux on December 15, 2026). It runs offline without dependencies or API access.

```
git clone https://github.com/linnoff88-dev/arckhe-pronuncia-portugues
cd pronuncia-portugues
python3 kit/treino.py x --n 8     # blind drill for the letter X, 8 words
python3 kit/treino.py l           # drill for L at the end of a syllable
python3 -I -m unittest discover -s tests   # 7 tests
```

In the drill, answer with the sound number or its shortcut (`ch` or `sh`, `cs` or `ks`, `z`, `s` for X; `ch` is the "sh" sound and `l`, `u` for L). Use `--n` to set the number of words and `--seed` to get a repeatable order.

### Files

| File | What it is |
|---|---|
| `kit/treino.py` | The blind drill displays a word, reads and checks your answer, and lists what to review |
| `kit/palavras.json` | The words for each pronunciation topic, with the answer, sound shortcut, and a note on the rule (16 words for X and 4 for L) |
| `kit/fichas.md` | The four reference sheets in Portuguese |
| `tests/test_treino.py` | The tests |
| `guia/` | The guide (PT, `en/`, `es/`), served by GitHub Pages |

### What the tests cover

The tests check that every answer appears among the choices and cover correct, incorrect, and blank answers, as well as answers entered with spaces, uppercase letters, or a sound shortcut. They also cover the known X cases (caixa, táxi, exame, próximo, and the exception “trouxe”), a full round using the answer key, a round with only incorrect answers to check the review list, and an unsupported pronunciation topic (exit code 2).

## Limitations

Use this material alongside instruction and practice listening to speakers. Sample audio is pending and will be checked by a native speaker when added. The research did not consult Priberam, Houaiss, or ABL. Transcriptions for several words are pending for modules 5–7. The rules apply to Brazilian Portuguese.

Project views — Roadmap ([`plano.md`](plano.md) (in Portuguese)) · Playbook (none, since the kit has no technical build process to repeat) · Kit (this repository).