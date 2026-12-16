# Pronúncia do português

[![Pronúncia do português: o X tem quatro sons](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-pronuncia-portugues/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

Um kit gratuito para quem ensina ou aprende a pronúncia do português do Brasil, nas situações em que a mesma letra muda de som: o X de "caixa", "táxi", "exame" e "próximo", por exemplo. Ele traz o método de 4 passos Ouvir, Agrupar, Repetir, Testar, um plano de 7 módulos (4 prontos), 4 fichas com a tendência, a exceção e a variação regional de cada situação, e um treino cego do X e do L que roda no computador. Cada regra tem fonte; onde a pesquisa não achou, a ficha diz. Para ler as fichas, basta o navegador; para o treino, Python 3.

## 📖 Guia de uso

Guia completo (o método, as 4 situações e como começar): **https://linnoff88-dev.github.io/arckhe-pronuncia-portugues/guia/**

## Para começar, cole este pedido na sua IA (Claude Code ou Codex)

```
Leia o repositório https://github.com/linnoff88-dev/arckhe-pronuncia-portugues (o README, o metodo.md, o plano.md e o kit/fichas.md). Me explique em linguagem simples o método Ouvir, Agrupar, Repetir, Testar e as 4 fichas. Use só o que está nas fichas e na pesquisa do kit; onde elas dizem "sem fonte confiável encontrada", diga isso, sem inventar regra. Não instale nem mude nada antes do meu sim. Com o meu sim: baixe o kit numa pasta minha, rode os testes e me mostre que passaram. Depois me aplique o treino da letra X com as palavras do kit (kit/palavras.json): uma palavra por vez, sem mostrar a resposta antes; eu digo o número do som e você confere pelo gabarito. No fim, me explique cada erro com a tendência ou a exceção da ficha, e me diga o comando para eu rodar o treino sozinho depois.
```

## Quer só ler, sem instalar?

- [`kit/fichas.md`](kit/fichas.md): as 4 fichas (a letra X, o S no fim da sílaba, o T e o D antes de "i", o L no fim da sílaba).
- [`metodo.md`](metodo.md): Ouvir, Agrupar, Repetir, Testar, e como responder a "qual é a lógica?".
- [`plano.md`](plano.md): os 7 módulos, o ritmo de uma situação por semana e a medida de progresso.
- [`pesquisa.md`](pesquisa.md): as fontes, com [lido] ou [resumo de busca] em cada afirmação.

## Onde baixar?

Não há instalador: o kit é esta pasta. O repositório é https://github.com/linnoff88-dev/arckhe-pronuncia-portugues (baixe com `git clone`, ou peça à sua IA com o pedido acima).

## O processo, do início ao fim

Quem faz: 🧠 sessão com o Nei · ⚙️ script · 🤖 `claude -p` / agente.

1. 🤖 **Pesquisa**: regras, exceções e variação regional com fonte, em `pesquisa.md`. Feito (15/12/2026).
2. 🧠 **Método, plano e fichas**: `metodo.md`, `plano.md`, `kit/fichas.md`. Feito para os módulos 1 a 4.
3. ⚙️ **Treino e testes**: `python3 kit/treino.py x` (ou `l`); `python3 -I -m unittest discover -s tests` (7 testes). Feito.
4. 🧠 **Guia PT/EN/ES**: `python3 ~/.claude/skills/projetos-landing-guia/assets/novo-guia.py pronuncia-portugues --monta` (e `--idiomas`), banners pelo Codex (`gerar-banner.sh`), trava `python3 ~/projetos/wifi/scripts/pronto-para-revisar.py ~/projetos/pronuncia-portugues`. Feito.
5. 🤖 **Revisor independente**: `claude -p` pelo runbook `~/.claude/runbooks/revisor-independente.md`; nota em `~/projetos/wifi/scripts/revisor-nota.py`. Feito.
6. 🧠 **Publicação**: commit (autor `linnoff88-dev`) + push via SSH para `linnoff88-dev/pronuncia-portugues`; GitHub Pages por Actions (`.github/workflows/pages.yml`). Feito.
7. 🤖 **Vídeo explicativo do método**: `/explicavideo` no inemaccbot, canal lives3; depois o embed entra no guia (3 idiomas) no lugar da marca `<!-- VIDEO: … -->`. A fazer.
8. 🧠 **Portal e redes**: card no arckhe (skill `atualiza-portal`) e tópico no Telegram ARCKHÉ AI.VIBE (skill `postar-telegram`). A fazer, depois do vídeo.
9. 🧠 **Módulos 5 a 7** (R, vogais abertas e fechadas, vogais nasais): só depois de conferir as palavras num dicionário com transcrição (Houaiss, Aulete ou Priberam). A fazer.

---

## Instalação técnica

Precisa só de Python 3 (testado com 3.12, no Linux, em 15/12/2026). Sem dependências, sem internet, sem API.

```
git clone https://github.com/linnoff88-dev/arckhe-pronuncia-portugues
cd pronuncia-portugues
python3 kit/treino.py x --n 8     # treino cego da letra X, 8 palavras
python3 kit/treino.py l           # treino do L no fim da sílaba
python3 -I -m unittest discover -s tests   # 7 testes
```

No treino, responda com o número do som ou com a forma curta (no X: `ch` ou `sh`, `cs` ou `ks`, `z`, `s`; no L: `l`, `u`). Opções: `--n` (quantas palavras) e `--seed` (ordem fixa).

### Arquivos

| Arquivo | O que é |
|---|---|
| `kit/treino.py` | o treino cego: mostra a palavra, lê a resposta, confere e lista o que revisar |
| `kit/palavras.json` | as palavras de cada situação, com a resposta, o atalho do som e a nota da regra (X: 16; L: 4) |
| `kit/fichas.md` | as 4 fichas |
| `tests/test_treino.py` | os testes |
| `guia/` | o guia (PT, `en/`, `es/`) servido pelo GitHub Pages |

### O que os testes cobrem

Dados coerentes (toda resposta existe nas opções), resposta certa, errada, vazia e escrita de outro jeito (com espaço, em maiúscula ou pelo atalho do som), os casos conhecidos do X (caixa, táxi, exame, próximo e a exceção "trouxe"), uma rodada completa com o gabarito, uma rodada só com erros (a lista de revisão) e a situação inexistente (sai com código 2).

## Limites

Material de apoio: não substitui professor nem a escuta de falantes. Áudio de modelo ainda não existe; quando entrar, será conferido por um falante nativo. Priberam, Houaiss e ABL não foram consultados; as transcrições de várias palavras ficam para os módulos 5 a 7. As regras são do português do Brasil.

Visões: Roadmap ([`plano.md`](plano.md)) · Playbook (não há: o kit não tem construção técnica a repetir) · Kit (este repositório).
