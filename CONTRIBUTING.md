# Contribuir a la Guía Blood en Español

¡Gracias por querer mejorar esta guía! Es un proyecto de comunidad, independiente de *anomalyco*, y cualquier ayuda es bienvenida: erratas, explicaciones más claras, ejemplos nuevos, recetas o correcciones de estilo.

## Cómo proponer un cambio

1. **Abre un issue** en <https://github.com/kayfagamersv-source/blood-guia-es/issues> describiendo qué mejorarías (página, párrafo y motivo).
2. **O envía un pull request** a la rama `main` con el cambio ya hecho. Si toca código Blood, incluye la salida de las comprobaciones.

## Antes de enviar

- **Si cambias código Blood** en `ejemplos/guia`, `ejemplos/tareas` o `ejemplos/cli`, ejecuta en la carpeta del paquete:

  ```powershell
  blood check
  blood test
  blood lint
  ```

  Los tres deben terminar en verde (`ok: check`, todos los tests pasados, `ok: 0 lint findings`). El CI de GitHub Actions repite estas comprobaciones en Ubuntu con la última versión de Blood.

- **Si cambias un fragmento de `docs/`**, intenta que el código coincida con el ejemplo probado correspondiente. Si añades una API, pruébala antes en un paquete de `ejemplos/`.
- **Si cambias el número de tests** o la estructura del repositorio, actualiza también `README.md`, `RUTA.md`, `ANEXO.md` y los capítulos que mencionen esas cifras.
- **Si añades, renombras o quitas un capítulo**, actualiza `_sidebar.md` (menú del sitio web), la tabla de la portada (`README.md`) y, si procede, `_404.md`.
- **Versión de referencia:** los ejemplos están probados con Blood `0.0.26`. Si actualizas por una versión nueva, revisa el [changelog](https://blood-lang.org/changelog) y actualiza la versión citada en la portada, la ruta y el anexo.

## Sitio web

La guía se publica en **GitHub Pages** como sitio estático de [Docsify](https://docsify.js.org/): <https://kayfagamersv-source.github.io/blood-guia-es/>.

- `index.html`: configuración del sitio (tema, buscador, botón de copiar código y enlaces a los archivos del repositorio).
- `_sidebar.md`: menú lateral; usa rutas absolutas (`/docs/...`) para que funcionen desde cualquier página.
- `_404.md`: página para rutas inexistentes.
- `.nojekyll`: evita el procesamiento de Jekyll en GitHub Pages.

No hace falta compilar nada: GitHub Pages sirve los Markdown tal cual y Docsify los renderiza en el navegador. Para previsualizarlo en local, ejecuta `python -m http.server 8080` en la raíz del repositorio y abre <http://localhost:8080/>.

## Estilo

- Español claro y neutro, sin jerga innecesaria; la primera vez que uses un término técnico, explícalo o enlaza al glosario.
- Frases directas y ejemplos pequeños que se puedan copiar y ejecutar.
- Enlaces relativos entre páginas del repositorio (`docs/03-lenguaje.md`) y enlaces absolutos a la documentación oficial.
- Deja claro cuando algo es experimental, no auditado o propio de una versión concreta.

## Licencia

Al contribuir aceptas que tu aportación se publique bajo la licencia **MIT** del repositorio (ver [`LICENSE`](LICENSE)).
