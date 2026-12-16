# ResIN: Response Item Networks

**▶ Presentación en línea: [x0czz.github.io/Apuntes/presentaciones/resin](https://x0czz.github.io/Apuntes/presentaciones/resin/)**

Presentación de trabajo sobre el método **ResIN** (*Response Item Networks*): origen de la técnica y su diferencia con el análisis clásico de redes de creencias (BNA), principales autores, software disponible y procedimiento de estimación.

## Ver la presentación

**[https://x0czz.github.io/Apuntes/presentaciones/resin/](https://x0czz.github.io/Apuntes/presentaciones/resin/)**

Navegación: flechas del teclado o barra espaciadora. Tecla `F` para pantalla completa, `S` para notas del presentador, `O` para vista general.

## Contenido

1. **Origen de la técnica**: comparación con el BNA clásico y sus principales limitaciones, la respuesta de ResIN, dos ejemplos y trayectoria 2019–2026.
2. **Principales autores**: Dino Carpentras, Adrian Lüders, Michael Quayle y Philip Warncke; disciplinas e instituciones.
3. **Paquetes y funcionamiento**: paquete `ResIN` para R y pasos internos de `ResIN()`.
4. **Estimación**: datos necesarios, fundamento, parámetros, indicadores y criterios de calidad.

## Dónde está cada cosa

La presentación vive dentro del repositorio `Apuntes`:

```
Apuntes/
├── fuentes/resin-presentacion/   # fuente: index.qmd, _quarto.yml, styles.scss, references.bib, img/
└── presentaciones/resin/         # presentación renderizada (la que publica GitHub Pages)
```

## Actualizar

Requiere [Quarto](https://quarto.org) 1.4 o superior. No ejecuta código R.

1. Editar `fuentes/resin-presentacion/index.qmd`.
2. Desde esa carpeta, ejecutar:

   ```bash
   quarto render
   ```

   La salida se escribe directamente en `presentaciones/resin/` (lo define `output-dir` en `_quarto.yml`).
3. Desde la raíz de `Apuntes`: `git add .`, `git commit` y `git push`.

GitHub Pages ya publica el repositorio `Apuntes` desde la rama `main`, así que no hay que configurar nada más.

## Fuentes principales

- Carpentras, D., Lueders, A., & Quayle, M. (2024). Response Item Network (ResIN): A network-based approach to explore attitude systems. *Humanities and Social Sciences Communications, 11*, 589. https://doi.org/10.1057/s41599-024-03037-x
- Carpentras, D., Lüders, A., & Quayle, M. (2022). Mapping the global opinion space to explain anti-vaccine attraction. *Scientific Reports, 12*, 6188. https://doi.org/10.1038/s41598-022-10069-3
- Lüders, A., Carpentras, D., & Quayle, M. (2024). Attitude networks as intergroup realities. *British Journal of Social Psychology, 63*(1), 37–51. https://doi.org/10.1111/bjso.12665
- Chen, Y., Speer, A., de Bruin, B., Carpentras, D., & Warncke, P. (2025). A "broken egg" of U.S. political beliefs. *Network Science, 13*, e20. https://doi.org/10.1017/nws.2025.10016
- Warncke, P., Carpentras, D., Lüders, A., & Quayle, M. (2026). *Introducing ResIN: An applied tutorial to the Response-Item-Networks package for R* [Preprint]. https://osf.io/preprints/psyarxiv/7jvqc_v1
- Sitio oficial del método: https://www.resinmethod.net/

Las figuras marcadas como "Elaboración propia" son ilustraciones con datos simulados.
