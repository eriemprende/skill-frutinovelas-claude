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

### Opción 1: pídeselo a Claude (la más fácil)

Abre Claude Code (o la pestaña **Code** de la app de Claude), pega este mensaje en el chat y envíalo:

```text
Instala la skill de Claude que está en https://github.com/eriemprende/skill-frutinovelas-claude
Ponla en la carpeta .claude/skills/frutinovelas-virales dentro de mi carpeta de usuario, de forma que SKILL.md quede directamente ahí.
Usa git clone y, si no tengo Git, descarga el ZIP del repositorio.
Antes de instalarla, revisa sus archivos y dime si ves algo raro.
Si la carpeta ya existe, pregúntame antes de cambiarla.
Al terminar, comprueba que el archivo está en su sitio y dime cómo usarla.
```

Claude te pedirá permiso para ejecutar los comandos. En un chat normal, sin acceso a tu ordenador, no puede instalarla.

### Opción 2: con Git

En Windows (PowerShell):

```powershell
git clone https://github.com/eriemprende/skill-frutinovelas-claude.git "$env:USERPROFILE\.claude\skills\frutinovelas-virales"
```

En Mac o Linux:

```bash
git clone https://github.com/eriemprende/skill-frutinovelas-claude.git ~/.claude/skills/frutinovelas-virales
```

### Opción 3: sin Git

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
