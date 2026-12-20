# fdw-u4-html-crowdfunding

Web de micromecenazgo de **Purple Sector Racing**, un equipo universitario ficticio que
construye un monoplaza para Formula Student. Es un proyecto académico hecho solo con
**HTML5**, sin CSS ni JavaScript.

## Páginas
| Página | Contenido |
|---|---|
| `index.html` | Presentación del proyecto, progreso de la recaudación y desglose del presupuesto |
| `equipo.html` | Vídeo de inspiración y miembros del equipo |
| `colaborar.html` | Niveles de aportación con sus recompensas y formulario para aportar |
| `proponer.html` | Formulario para proponer mejoras, retos o colaboraciones |

Los formularios no tienen destino (`action`): validan los campos en el navegador, pero no
envían datos ni hacen ningún cobro.

## Cómo verla
No necesita instalación ni servidor:
```bash
git clone https://github.com/diegolinesp/fdw-u4-html-crowdfunding.git
```
Abre `index.html` en el navegador.

## Estructura
```
├── index.html
├── equipo.html
├── colaborar.html
├── proponer.html
└── imagenes/        # Logos, favicon y foto del monoplaza
```

## Aspectos de HTML trabajados
- **Estructura semántica**: `header`, `nav`, `main`, `section`, `article`, `aside`,
  `footer` y `address`.
- **Accesibilidad**: `lang="es"`, textos `alt`, `aria-current` en el menú, `label`
  asociado a cada campo y `aria-describedby` para el texto de ayuda.
- **Tablas**: `caption`, `thead`/`tbody`/`tfoot` y `th` con `scope`.
- **Formularios**: `fieldset`/`legend`, tipos `email`, `tel`, `number` y `radio`,
  `select`, `textarea` y validación nativa (`required`, `min`/`max`,
  `minlength`/`maxlength`).
- **Otros elementos**: `figure`/`figcaption`, `progress`, lista de definiciones (`dl`) e
  `iframe` de YouTube.
- **Metadatos**: `meta description`, `viewport` y favicon en cada página.

## Créditos
- Foto del monoplaza: davidpenalvo12 / Formula Student Spain (FS Team Tallinn).
- Vídeo: *This is Formula One* (YouTube).
