# Frutinovelas virales · skill para Claude

Crea microdramas verticales (9:16, de 30 a 90 s) con personajes de frutas, animales u objetos: desde la idea hasta el video montado.

## Qué hace

1. Te pregunta el tema, los personajes, tu nicho y el formato (1 video o serie de 3 episodios).
2. Escribe el guion y los prompts de imágenes, voces y animación.
3. Monta el video con subtítulos.
4. Te deja el texto para publicarlo y el siguiente episodio.

## Qué necesitas

- [Claude Code](https://claude.com/claude-code).
- Gemini para las imágenes.
- Google Flow o CapCut para los clips.
- ElevenLabs o MiniMax para las voces.
- ffmpeg en tu ordenador para el montaje.

Si tu video es para un negocio, revisa que tu plan de voces permita uso comercial. Los límites y precios que menciona la skill cambian: compruébalos antes de usarlos.

## Cómo instalarla

### Opción 1: con Git

En Windows (PowerShell):

```powershell
git clone https://github.com/eriemprende/skill-frutinovelas-claude.git "$env:USERPROFILE\.claude\skills\frutinovelas-virales"
```

En Mac o Linux:

```bash
git clone https://github.com/eriemprende/skill-frutinovelas-claude.git ~/.claude/skills/frutinovelas-virales
```

### Opción 2: sin Git

1. Arriba en esta página, pulsa **Code** y después **Download ZIP**.
2. Descomprime el archivo.
3. Cambia el nombre de la carpeta a `frutinovelas-virales`.
4. Muévela a `.claude/skills/` dentro de tu carpeta de usuario. Si no existe, créala.

El archivo `SKILL.md` debe quedar en `.claude/skills/frutinovelas-virales/SKILL.md`.

## Cómo usarla

Abre una sesión nueva de Claude Code y escribe:

> Quiero crear una frutinovela

## Licencia

MIT. Ver [LICENSE](LICENSE).
