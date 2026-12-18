# CV ATS en LaTeX

Versiones LaTeX de la hoja de vida ATS, listas para Overleaf.

| Archivo | Versión | Páginas |
| --- | --- | --- |
| `ATS-EN.tex` | ATS compacta, inglés | 2 |
| `ATS-ES.tex` | ATS compacta, español | 2 |
| `ATS-Long-EN.tex` | ATS extendida, inglés | 3 |
| `ATS-Long-ES.tex` | ATS extendida, español | 3 |
| `ats-resume.sty` | Estilo compartido | — |

Los PDFs compilados quedan junto a cada `.tex`.

## Cómo abrirlo en Overleaf

1. **New Project → Blank Project**.
2. Sube el `.tex` que quieras usar y `ats-resume.sty` a la misma carpeta del proyecto.
3. En **Menu → Compiler**, elige **pdfLaTeX** (recomendado). XeLaTeX y LuaLaTeX también compilan.
4. Compila.

El `.tex` es la fuente de verdad. Los archivos `../OhMyCV/*.md` quedan solo como referencia histórica; ya no se usan para generar estas versiones.

## Notas de ATS

- Una sola columna, sin tablas, cajas de texto, iconos ni gráficos.
- Fuente Helvetica de 10 pt, encabezados estándar y enlaces seleccionables.
- `\needspace` evita que un título quede huérfano al final de una página.
- Las secuencias `f{}i` y `f{}l` son intencionales: el grupo vacío impide la ligadura `fi`/`fl` y el ATS extrae las dos letras por separado. No las borres.
- El estilo no usa iconos ni columnas; los enlaces llevan `\href` y el texto visible sigue siendo la URL completa.
