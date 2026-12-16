# Pronunciación del portugués

[![Pronunciación del portugués: la X tiene cuatro sonidos](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-pronuncia-portugues/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## Qué es

Un kit gratuito para quienes enseñan o aprenden la pronunciación del portugués de Brasil en situaciones en las que una misma letra cambia de sonido, como la X de "caixa", "táxi", "exame" y "próximo". Incluye el método de cuatro pasos Escuchar, Agrupar, Repetir, Probar, un plan de 7 módulos (4 listos), 4 fichas con la tendencia, la excepción y la variación regional de cada situación, y una práctica a ciegas de la X y la L que puedes hacer en tu computadora. Cada regla tiene una fuente. Cuando la investigación no encontró una fuente, la ficha lo indica. Las fichas y la práctica están en portugués. Para leer las fichas, basta con el navegador. Para hacer la práctica, necesitas Python 3.

## 📖 Guía de uso

Consulta la guía completa con el método, las 4 situaciones y cómo empezar en **https://linnoff88-dev.github.io/arckhe-pronuncia-portugues/guia/es/**

## Para empezar, pega esta solicitud en tu IA (Claude Code o Codex)

```
Lee el repositorio https://github.com/linnoff88-dev/arckhe-pronuncia-portugues (el README, metodo.md, plano.md y kit/fichas.md). Explícame en palabras sencillas el método Escuchar, Agrupar, Repetir, Probar y las 4 fichas. Usa solo lo que aparece en las fichas y en la investigación del kit. Cuando indiquen que no se encontró una fuente confiable, dilo sin inventar reglas. No instales ni cambies nada hasta que te diga que sí. Cuando te diga que sí, descarga el kit en una carpeta mía, ejecuta las pruebas y muéstrame que pasaron. Después, haz conmigo la práctica de la letra X con las palabras del kit (kit/palavras.json). Preséntame una palabra a la vez sin mostrarme la respuesta de antemano. Yo te digo el número del sonido y tú lo verificas con la clave de respuestas. Al final, explícame cada error con la tendencia o la excepción de la ficha y dime qué comando puedo usar para hacer la práctica por mi cuenta después.
```

## ¿Solo quieres leer, sin instalar nada?

- [`kit/fichas.md`](kit/fichas.md) (en portugués) — Las 4 fichas (la letra X, la S al final de la sílaba, la T y la D antes de "i", y la L al final de la sílaba).
- [`metodo.md`](metodo.md) (en portugués) — Escuchar, Agrupar, Repetir, Probar y cómo responder a «¿cuál es la lógica?».
- [`plano.md`](plano.md) (en portugués) — Los 7 módulos, el ritmo de una situación por semana y cómo medir el progreso.
- [`pesquisa.md`](pesquisa.md) (en portugués) — Las fuentes, con la etiqueta [lido] o [resumo de busca] en cada afirmación.

## ¿Dónde descargarlo?

El kit es esta misma carpeta y se usa sin instalador. El repositorio está en https://github.com/linnoff88-dev/arckhe-pronuncia-portugues (descárgalo con `git clone` o pídeselo a tu IA con la solicitud de arriba).

## El proceso, de principio a fin

Quién hace cada paso — 🧠 sesión con Nei · ⚙️ script · 🤖 `claude -p` / agente.

1. 🤖 **Investigación.** Reglas, excepciones y variación regional con sus fuentes en `pesquisa.md`. Listo (15/12/2026).
2. 🧠 **Método, plan y fichas.** `metodo.md`, `plano.md`, `kit/fichas.md`. Listo para los módulos 1 a 4.
3. ⚙️ **Práctica y pruebas.** `python3 kit/treino.py x` (o `l`) y `python3 -I -m unittest discover -s tests` (7 pruebas). Listo.
4. 🧠 **Guía PT/EN/ES.** `python3 ~/.claude/skills/projetos-landing-guia/assets/novo-guia.py pronuncia-portugues --monta` (y `--idiomas`), banners con Codex (`gerar-banner.sh`) y verificación previa a la revisión con `python3 ~/projetos/wifi/scripts/pronto-para-revisar.py ~/projetos/pronuncia-portugues`. Listo.
5. 🤖 **Revisor independiente.** `claude -p` según el procedimiento de `~/.claude/runbooks/revisor-independente.md`, con la calificación registrada mediante `~/projetos/wifi/scripts/revisor-nota.py`. Listo.
6. 🧠 **Publicación.** Commit (autor `linnoff88-dev`) + push por SSH a `linnoff88-dev/pronuncia-portugues`, con GitHub Pages mediante Actions (`.github/workflows/pages.yml`). Listo.
7. 🤖 **Video explicativo del método.** `/explicavideo` en inemaccbot, canal lives3. Después, se inserta el video en la guía (3 idiomas) en lugar de la marca `<!-- VIDEO: … -->`. Pendiente.
8. 🧠 **Portal y redes.** Tarjeta en arckhe (skill `atualiza-portal`) y tema en Telegram ARCKHÉ AI.VIBE (skill `postar-telegram`). Pendiente hasta que esté listo el video.
9. 🧠 **Módulos 5 a 7** (R, vocales abiertas y cerradas, vocales nasales). Se harán después de verificar las palabras en un diccionario con transcripción (Houaiss, Aulete o Priberam). Pendiente.

---

## Instalación técnica

Solo necesitas Python 3 (probado con la versión 3.12 en Linux el 15/12/2026). Sin dependencias, sin internet, sin API.

```
git clone https://github.com/linnoff88-dev/arckhe-pronuncia-portugues
cd pronuncia-portugues
python3 kit/treino.py x --n 8     # práctica a ciegas de la letra X, 8 palabras
python3 kit/treino.py l           # práctica de la L al final de la sílaba
python3 -I -m unittest discover -s tests   # 7 pruebas
```

En la práctica, responde con el número del sonido o con el atajo (`ch` o `sh` = el sonido "sh" de "show", no la ch del español; `cs` o `ks`, `z` y `s` para la X, y `l` y `u` para la L). Usa `--n` para elegir cuántas palabras practicar y `--seed` para fijar el orden.

### Archivos

| Archivo | Qué es |
|---|---|
| `kit/treino.py` | La práctica a ciegas muestra la palabra, lee tu respuesta, la verifica y enumera lo que debes repasar |
| `kit/palavras.json` | Las palabras de cada situación, con la respuesta, el atajo del sonido y la nota sobre la regla (16 para la X y 4 para la L) |
| `kit/fichas.md` | Las 4 fichas en portugués |
| `tests/test_treino.py` | Las pruebas |
| `guia/` | La guía (PT, `en/`, `es/`) alojada en GitHub Pages |

### Qué cubren las pruebas

La coherencia de los datos (cada respuesta figura entre las opciones), las respuestas correctas, incorrectas, vacías o escritas de otra forma (con espacios, en mayúsculas o con el atajo del sonido), los casos conocidos de la X (caixa, táxi, exame, próximo y la excepción "trouxe"), una ronda completa con la clave de respuestas, una ronda con solo errores (la lista de repaso) y una situación inexistente (el programa termina con el código 2).

## Límites

Es material de apoyo y no sustituye a un docente ni la escucha de hablantes. Aún no hay audio de referencia. Cuando se incorpore, lo revisará un hablante nativo. No se consultaron Priberam, Houaiss ni la ABL. Las transcripciones de varias palabras quedan para los módulos 5 a 7. Las reglas corresponden al portugués de Brasil.

Vistas — Roadmap ([`plano.md`](plano.md) (en portugués)) · Playbook (el kit no requiere un proceso técnico de construcción que se pueda repetir) · Kit (este repositorio).