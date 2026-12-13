# Apuntes de clase: centrado en modelos multinivel

> Vista previa en VS Code: `Ctrl+Shift+V` (o `Ctrl+K V` para abrirla al lado). Las fórmulas usan LaTeX ($\dots$) y la vista previa integrada de VS Code las renderiza.

**Fuentes del notebook (NotebookLM):**
- Guo, Dhaliwal & Rights (2024). *Disaggregating level-specific effects in cross-classified multilevel models*. Behavior Research Methods, 56, 3023–3057.
- Brincks, Enders, Llabre, Bulotsky-Shearer, Prado & Feaster (2016). *Centering predictor variables in three-level contextual models*. Multivariate Behavioral Research.

---

# Parte I: Modelos de clasificación cruzada (Guo et al., 2024)

Notación: observación $i$ en el cluster $j$ (p. ej., persona) y en el cluster $k$ (p. ej., ítem).
$\bar{x}_{\cdot j \cdot}$ = media del cluster J, $\bar{x}_{\cdot\cdot k}$ = media del cluster K, $\bar{x}_{\cdot\cdot\cdot}$ = gran media.

## 1. El problema de la conflación

- En clasificación cruzada, un predictor de nivel 1 $x_{ijk}$ se descompone en **tres** componentes, no en dos:
  - efecto **within** (dentro de la combinación persona-ítem): $\gamma_w$
  - efecto **between J** (p. ej., entre personas): $\gamma_{b(J)}$
  - efecto **between K** (p. ej., entre ítems): $\gamma_{b(K)}$
- Caso típico de 2 niveles: si $x$ entra sin centrar, su pendiente es un **promedio ponderado** que mezcla (confunde) el efecto within y el between.
- Centrar en la **gran media** no lo resuelve: solo desplaza la variable (cambia el cero), y la pendiente sigue confundida.

> **Complemento del paper**
>
> Modelo totalmente centrado en las medias de cluster (Ec. 4):
>
> $$y_{ijk} = \gamma_{00} + \gamma_{b(J)}\,\bar{x}_{\cdot j\cdot} + \gamma_{b(K)}\,\bar{x}_{\cdot\cdot k} + \gamma_w\,(x_{ijk} - \bar{x}_{\cdot j\cdot} - \bar{x}_{\cdot\cdot k}) + u_{0j} + u_{0k} + e_{ijk}$$
>
> Pendiente confundida (Ec. 7), con $\lambda_J, \lambda_K \in [0,1]$ y $\lambda_J + \lambda_K \le 1$:
>
> $$\gamma_c = \lambda_J\,\gamma_{b(J)} + \lambda_K\,\gamma_{b(K)} + (1 - \lambda_J - \lambda_K)\,\gamma_w$$
>
> Ejemplo: tiempo de reacción → precisión. Within-persona-ítem es positivo; between-persona y between-ítem son negativos; $\gamma_c$ queda "en algún punto intermedio" y casi no se puede interpretar.

## 2. Opción 1: centrado completo en las medias de cluster (*fully cluster-mean-centered*)

- Centrar completamente la variable de nivel 1 = restarle **las dos** medias de cluster: $x_{ijk} - \bar{x}_{\cdot j\cdot} - \bar{x}_{\cdot\cdot k}$ (este es el CWC).
- Además se incluyen **las dos medias de cluster** ($\bar{x}_{\cdot j\cdot}$ y $\bar{x}_{\cdot\cdot k}$) como predictores.
- Resultado: una pendiente para el efecto **within** ($\gamma_w$) y una para cada efecto **between** ($\gamma_{b(J)}$, $\gamma_{b(K)}$), sin confusión.

> **Complemento del paper**
> - Sumar una constante (p. ej., $+\bar{x}_{\cdot\cdot\cdot}$ para que el CWC tenga media 0) no cambia ninguna interpretación.
> - Con datos **balanceados**, las tres partes no están correlacionadas. Con datos **no balanceados** pueden estarlo, y entonces cada efecto se lee "controlando por las otras partes de $x$".

## 3. Opción 2: centrado parcial (*partially cluster-mean-centered*)

- Centrar parcialmente = restar **solo una** media de cluster (p. ej., $x_{ijk} - \bar{x}_{\cdot j\cdot}$).
- Además se incluyen **las dos** medias de cluster.
- Se obtienen tres efectos: un **within**, un **between** y un **contextual**.

> **Complemento del paper** (Tabla 1, centrando por J)
> - Pendiente de $x_{ijk} - \bar{x}_{\cdot j\cdot}$ → $\gamma_w$ (within, sin confusión).
> - Pendiente de $\bar{x}_{\cdot j\cdot}$ → $\gamma_{b(J)}$ (between-J, la media que se restó).
> - Pendiente de $\bar{x}_{\cdot\cdot k}$ → efecto **contextual** de K: $\gamma_{b(K)} - \gamma_w$ (la media que *no* se restó).
> - Error típico: copiar la práctica de los modelos jerárquicos, restar $\bar{x}_{\cdot j\cdot}$ e incluir solo $\bar{x}_{\cdot j\cdot}$ (Ec. 11). En ese caso la pendiente de $x_{ijk} - \bar{x}_{\cdot j\cdot}$ queda **confundida** entre $\gamma_w$ y $\gamma_{b(K)}$.

## 4. Opción 3: modelo de efectos contextuales

- $x$ de nivel 1 **sin centrar** (o con CGM) + **las dos** medias de cluster.
- Se obtienen un efecto **within** y **dos efectos contextuales**.

> **Complemento del paper** (Tabla 1)
> - Pendiente de $x_{ijk}$ → $\gamma_w$ (sin confusión, porque las dos medias están en el modelo).
> - Pendiente de $\bar{x}_{\cdot j\cdot}$ → $\gamma_{b(J)} - \gamma_w$ (contextual J).
> - Pendiente de $\bar{x}_{\cdot\cdot k}$ → $\gamma_{b(K)} - \gamma_w$ (contextual K).
> - Si se incluye **solo una** media, la pendiente de $x$ sigue confundida y el contextual también.

## Resumen de las tres opciones (todas incluyen las dos medias de cluster)

| Opción | Cómo entra $x$ de nivel 1 | Efectos que se obtienen |
|---|---|---|
| 1. Centrado completo | $x_{ijk} - \bar{x}_{\cdot j\cdot} - \bar{x}_{\cdot\cdot k}$ | within + between J + between K |
| 2. Centrado parcial (por J) | $x_{ijk} - \bar{x}_{\cdot j\cdot}$ | within + between J + contextual K |
| 3. Efectos contextuales | $x_{ijk}$ (sin centrar o CGM) | within + contextual J + contextual K |

**Regla:** la media que se resta da un efecto **between**; la media que no se resta da un efecto **contextual** (between − within).

---

# Parte II: Modelos jerárquicos de tres niveles (Brincks et al., 2016)

Notación: niño $i$, en sala $j$, en escuela $k$.

- Las estrategias de centrado son **diferentes** a las de clasificación cruzada.
- El centrado de variables es **esencial**, porque cambia sustancialmente la interpretación de los efectos estimados.
- Igual que en 2 niveles, tenemos **CGM** y **CWC**, pero ahora con 3 niveles **solo se aplican en los niveles 1 y 2**.

| Nivel | CGM | CWC |
|---|---|---|
| 1 (niño) | $X_{ijk} - \bar{X}_{\cdot\cdot\cdot}$ | $X_{ijk} - \bar{X}_{\cdot jk}$ (se resta la media de la sala) |
| 2 (sala) | $\bar{X}_{\cdot jk} - \bar{X}_{\cdot\cdot\cdot}$ | $\bar{X}_{\cdot jk} - \bar{X}_{\cdot\cdot k}$ (se resta la media de la escuela) |
| 3 (escuela) | $\bar{X}_{\cdot\cdot k} - \bar{X}_{\cdot\cdot\cdot}$ | no existe (no hay nivel superior) |

- Sin centrar (puntaje bruto) da resultados equivalentes a CGM.
- Se puede combinar entre niveles, y hay 4 combinaciones: CGM1/CGM2, CWC1/CWC2, CGM1/CWC2 y CWC1/CGM2.
- Fuentes de variación de $X$: $W_1$ (dentro de la sala), $B_2$ (entre salas, dentro de la escuela) y $B_3$ (entre escuelas):

$$X_{ijk} - \bar{X}_{\cdot\cdot\cdot} = \underbrace{(X_{ijk} - \bar{X}_{\cdot jk})}_{W_1} + \underbrace{(\bar{X}_{\cdot jk} - \bar{X}_{\cdot\cdot k})}_{B_2} + \underbrace{(\bar{X}_{\cdot\cdot k} - \bar{X}_{\cdot\cdot\cdot})}_{B_3}$$

## Consideraciones: qué variación conserva cada centrado y con qué correlaciona

- **CGM en nivel 1**: conserva variación de los niveles 1, 2 y 3, así que **correlaciona con predictores de cualquier nivel**.
- **CWC en nivel 1**: conserva solo la variación de nivel 1, así que es **ortogonal a los predictores de otros niveles**.
- **CGM en nivel 2**: conserva variación de los niveles 2 y 3. También **correlaciona con variables de nivel 1**.
- **CWC en nivel 2**: es **ortogonal al nivel 3**, pero **no al nivel 1**.

> **Matiz (según el paper)**
> - Una variable de nivel 2 es constante dentro de cada sala, así que siempre es ortogonal a una $X$ de nivel 1 centrada con CWC ($W_1$).
> - Si la $X$ de nivel 1 está con CGM, que contiene $B_2$, entonces sí correlaciona con la de nivel 2, tanto con CGM como con CWC.
> - Por eso "CWC en N2 no es ortogonal a N1" vale cuando el nivel 1 está con CGM o sin centrar.

| Centrado | Variación que contiene | Correlaciona con |
|---|---|---|
| CGM N1 | $W_1 + B_2 + B_3$ | predictores de todos los niveles |
| CWC N1 | $W_1$ | ninguno (ortogonal a N2 y N3) |
| CGM N2 | $B_2 + B_3$ | N3, y con $X$ de N1 si esta va en CGM |
| CWC N2 | $B_2$ | no con N3; con $X$ de N1 solo si esta va en CGM |

## Combinaciones de centrado

**Estrategia 1: CGM1/CGM2**
- Nivel 1 → efecto **within**.
- Nivel 2 → **efecto contextual** de nivel 2.
- Nivel 3 → **efecto contextual** de nivel 3.

**Estrategia 2: CWC1/CWC2**
- Nivel 1 → efecto **within**.
- Nivel 2 → efecto **específico between** de nivel 2.
- Nivel 3 → efecto **específico between** de nivel 3.

**Estrategia 3: CGM1/CWC2**
- Nivel 1 → efecto **within**.
- Nivel 2 → **efecto contextual** de nivel 2.
- Nivel 3 → efecto **pseudo-contextual**.

**Estrategia 4: CWC1/CGM2**
- Nivel 1 → efecto **within**.
- Nivel 2 → efecto **between** (específico de nivel 2).
- Nivel 3 → efecto **pseudo-contextual** (así lo dijo en clase; ver el matiz abajo).

> **Complemento del paper** (Tabla 1, equivalencias con CWC1/CWC2 como referencia: $\gamma_w = \gamma_{100}$, $\gamma_{b2} = \gamma_{010}$, $\gamma_{b3} = \gamma_{001}$)

| Combinación | Coef. N1 ($X_{ijk}$) | Coef. N2 ($\bar{X}_{\cdot jk}$) | Coef. N3 ($\bar{X}_{\cdot\cdot k}$) |
|---|---|---|---|
| CWC1/CWC2 | $\gamma_w$ | $\gamma_{b2}$ | $\gamma_{b3}$ |
| CGM1/CGM2 | $\gamma_w$ | $\gamma_{b2} - \gamma_w$ | $\gamma_{b3} - \gamma_{b2}$ |
| CGM1/CWC2 | $\gamma_w$ | $\gamma_{b2} - \gamma_w$ | $\gamma_{b3} - \gamma_w$ (se salta N2) |
| CWC1/CGM2 | $\gamma_w$ | $\gamma_{b2}$ | $\gamma_{b3} - \gamma_{b2}$ |

- El efecto within es **igual en las cuatro combinaciones**, porque las medias de sala y escuela ya están en el modelo y absorben su parte.
- CWC produce efectos **específicos de cada nivel**. CGM conserva la estructura de correlación y produce efectos **contextuales**.
- Contextual N2 ($\gamma_{b2} - \gamma_w$): efecto del ambiente de la sala más allá del puntaje del propio niño.
- Contextual N3 en CGM1/CGM2 ($\gamma_{b3} - \gamma_{b2}$): efecto de la escuela más allá del de la sala. **Ojo:** se compara con el nivel 2, no con el within.
- **Por qué "pseudo" en CGM1/CWC2:** con CWC en N2, las medias de sala y de escuela son ortogonales. Pero la $X$ de N1 con CGM sigue correlacionada con la media de escuela. Entonces el coeficiente de N3 compara la escuela con el **within** y se salta el nivel 2.
- **Matiz en CWC1/CGM2:** según la Tabla 1, el coeficiente de N3 es $\gamma_{b3} - \gamma_{b2}$, **idéntico** al contextual de N3 en CGM1/CGM2, y el paper lo llama "contextual effect". *Confirmar si el profe usa "pseudo-contextual" también para este caso o solo para CGM1/CWC2.*

## Esquema: variación de cada predictor y qué se "tacha" por control estadístico

Cada predictor tiene una fuente **propia**: N1 → $W_1$, N2 → $B_2$, N3 → $B_3$.

**Reglas:**
1. Las fuentes que **no son propias** se tachan, porque las controla el predictor dueño de esa fuente.
2. Si la fuente propia aparece también en un predictor de **nivel inferior**, el coeficiente es la diferencia (efecto propio − efecto de ese nivel inferior): **contextual** si los niveles son adyacentes, **pseudo-contextual** si se salta un nivel.
3. Si la fuente propia no aparece en ningún nivel inferior, el coeficiente es un efecto **específico** (within o between).

| Combinación | $X_{ijk}$ (N1) | $\bar{X}_{\cdot jk}$ (N2) | $\bar{X}_{\cdot\cdot k}$ (N3) |
|---|---|---|---|
| CGM1/CGM2 | $W_1\ \cancel{B_2}\ \cancel{B_3} \to \gamma_w$ | $B_2^{*}\ \cancel{B_3} \to \gamma_{b2}-\gamma_w$ | $B_3^{*} \to \gamma_{b3}-\gamma_{b2}$ |
| CWC1/CWC2 | $W_1 \to \gamma_w$ | $B_2 \to \gamma_{b2}$ | $B_3 \to \gamma_{b3}$ |
| CGM1/CWC2 | $W_1\ \cancel{B_2}\ \cancel{B_3} \to \gamma_w$ | $B_2^{*} \to \gamma_{b2}-\gamma_w$ | $B_3^{*} \to \gamma_{b3}-\gamma_w$ (pseudo) |
| CWC1/CGM2 | $W_1 \to \gamma_w$ | $B_2\ \cancel{B_3} \to \gamma_{b2}$ | $B_3^{*} \to \gamma_{b3}-\gamma_{b2}$ |

$^{*}$ = fuente propia que también está en un predictor de nivel inferior (da un efecto contextual).

---

# Resumen final

Los pendientes (pendientes aleatorias, las 4 combinaciones paso a paso y el esquema) están desarrollados en `resumen_centrado_multinivel.pdf` (fuente: `resumen_centrado_multinivel.tex`), en esta misma carpeta.
