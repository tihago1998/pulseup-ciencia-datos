Bitácora de prompts – Proyecto final de ciencia de datos

**Evidencia:** GA1-220501094-01-AA1-EV09 – Proyecto final: informe analítico de la idea de proyecto de ciencia de datos

> **Instrucciones para el aprendiz**
>
> En este proyecto final debes usar asistentes de inteligencia artificial (ChatGPT, Claude, Gemini, Copilot u otros) para apoyar **cada apartado** del desarrollo. Esta bitácora es la evidencia de ese uso. Guárdala como `prompts.md` en la raíz de tu repositorio y actualízala mientras avanzas, no al final.
>
> 1. Registra **mínimo 1 y máximo 3 prompts por apartado**. Elige los más relevantes: los que generaron la versión inicial y los que corrigieron o mejoraron el resultado.
> 2. Copia cada prompt **completo y literal**, tal como lo escribiste. No lo resumas ni lo reescribas después.
> 3. Indica la o las **técnicas de prompting** que aplicaste. Usa los nombres del catálogo de la sección 0.
> 4. Enlaza la **evidencia del resultado**: el commit, la celda del notebook, la figura o la sección del informe donde quedó lo que generó la IA.
> 5. Explica cómo **verificaste y ajustaste** la respuesta. La IA se equivoca: inventa columnas, funciones, cifras y referencias. Tú eres responsable de todo lo que entregas, y en la sustentación tendrás que explicar cualquier línea de código o cifra del informe.
> 6. Si quieres, adjunta la conversación completa como enlace compartido o archivo en la carpeta `docs/ai_conversations/`.
>
> **Uso responsable:** no pegues datos personales, sensibles o con restricciones de distribución en un asistente de IA. Si tu dataset los tiene, comparte con la IA solo la estructura (nombres de columnas, tipos y unas filas de ejemplo anonimizadas o inventadas).

---

## Ficha del proyecto

| Campo | Registro |
|---|---|
| Aprendiz | Santiago Varela Peña |
| Ficha | 3223873 |
| Nombre del proyecto | Barreras para la actividad física – PulseUp |
| Pregunta analítica | ¿Qué barreras impiden a los adultos realizar actividad física de forma regular, qué factores sociodemográficos y de salud se asocian con la inactividad, y cuáles de esas barreras puede abordar una aplicación móvil de hábitos saludables? |
| URL del repositorio | https://github.com/tihago1998/pulseup-ciencia-datos |
| Asistentes de IA usados (nombre y versión o modelo) | Claude (claude.ai, configurado con Claude Opus 5.5) y Claude Code (en VS Code) |

---

## Índice

0. [Catálogo de técnicas de prompting](#0-catálogo-de-técnicas-de-prompting)
1. [Planteamiento: pregunta analítica y subpreguntas](#1-planteamiento-pregunta-analítica-y-subpreguntas)
2. [Diccionario de datos y verificación del dataset](#2-diccionario-de-datos-y-verificación-del-dataset)
3. [Carga y validación de los datos](#3-carga-y-validación-de-los-datos)
4. [Análisis univariado](#4-análisis-univariado)
5. [Análisis bivariado y por segmentos](#5-análisis-bivariado-y-por-segmentos)
6. [Visualización de datos](#6-visualización-de-datos)
7. [Hallazgos, respuesta a la pregunta y recomendaciones](#7-hallazgos-respuesta-a-la-pregunta-y-recomendaciones)
8. [Informe analítico](#8-informe-analítico)
9. [Versionamiento y documentación del repositorio](#9-versionamiento-y-documentación-del-repositorio)
10. [Sustentación](#10-sustentación)
11. [Depuración y corrección de errores](#11-depuración-y-corrección-de-errores)
12. [Resumen y reflexión sobre el uso de la IA](#12-resumen-y-reflexión-sobre-el-uso-de-la-ia)

---

## 0. Catálogo de técnicas de prompting

Usa estos nombres en el campo «Técnica(s) de prompting». Un mismo prompt puede combinar varias.

| Técnica | En qué consiste | Ejemplo breve |
|---|---|---|
| **Zero-shot** | Pedir la tarea directamente, sin ejemplos. | «Explica qué mide la desviación estándar.» |
| **Few-shot** | Dar uno o varios ejemplos del resultado esperado para que la IA siga el patrón. | «Así redacté un hallazgo: […]. Redacta los demás con el mismo formato.» |
| **Rol o persona** | Asignar a la IA un rol experto. | «Actúa como analista de datos senior…» |
| **Contexto estructurado** | Dar la información necesaria: proyecto, pregunta, columnas, tipos de datos, objetivo. | «Mi dataset tiene estas columnas y tipos: […].» |
| **Formato de salida** | Indicar cómo debe ser la respuesta: tabla, lista, código comentado, Markdown, extensión. | «Responde con una tabla de 4 columnas.» |
| **Delimitadores** | Separar con marcas claras las instrucciones de los datos o el código. | «Revisa el código entre ```: […]» |
| **Restricciones** | Poner límites explícitos: librerías permitidas, longitud, lo que no debe hacer. | «Usa solo Pandas y Matplotlib; no uses bucles for.» |
| **Cadena de pensamiento (paso a paso)** | Pedir que razone o explique por etapas antes de concluir. | «Explica paso a paso por qué elegirías ese gráfico.» |
| **Descomposición o encadenamiento de prompts** | Dividir una tarea grande en varios prompts sucesivos, cada uno sobre la salida del anterior. | Prompt 1: subpreguntas → Prompt 2: análisis de cada una. |
| **Refinamiento iterativo** | Corregir o mejorar la respuesta anterior con instrucciones nuevas. | «Bien, pero agrega etiquetas a los ejes y la unidad.» |
| **Autoverificación o crítica** | Pedir que la IA revise su propia respuesta o la tuya y señale errores. | «Revisa si esta interpretación se sostiene con estos resultados.» |
| **Generación de alternativas** | Pedir varias opciones para comparar y elegir. | «Propón 3 formas de visualizar esta relación y sus ventajas.» |

---

## Cómo registrar cada prompt

Copia este bloque para cada prompt. En los apartados de abajo ya está preparado.

| Campo | Registro |
|---|---|
| Herramienta y versión | Nombre del asistente y modelo |
| Técnica(s) de prompting | Nombres del catálogo |
| Objetivo del prompt | Qué querías obtener |
| Evidencia del resultado | Enlace al commit, celda, archivo o sección |

```text
Pega aquí el prompt completo, tal como lo escribiste.
```

**Verificación y ajustes:** qué revisaste (ejecutaste el código, comparaste con la documentación, contrastaste cifras con el notebook), qué corregiste y qué descartaste de la respuesta.

---

## 1. Planteamiento: pregunta analítica y subpreguntas

*Usa la IA para revisar la pregunta analítica de la EV02 y dividirla en 3 a 5 subpreguntas que se puedan responder con tu dataset.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (claude.ai, Claude Opus 5.5) |
| Técnica(s) de prompting | Zero-shot, Contexto estructurado, Delimitadores |
| Objetivo del prompt | Entender la evidencia EV09 y obtener un plan de trabajo con subpreguntas que se puedan responder con mis datos procesados |
| Evidencia del resultado | Tabla de subpreguntas al inicio de `notebooks/analytical_report.ipynb` y sección 2 de `reports/analytical_report.md` |

```text
hola clau debo de rrealizar la siguiente sustentacion esta es la evo 9 :
[adjunto: texto completo de la guía GA1-220501094-01-AA1-EV09, pegado entre delimitadores]
```

**Verificación y ajustes:** Revisé que cada subpregunta usara columnas que existen en data/processed/. La subpregunta 5 se puede responder aunque los datos de Bogotá sean agregados, comparando porcentajes por localidad. Decidí enfocar todas las subpreguntas en decisiones para PulseUp.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 2. Diccionario de datos y verificación del dataset

*Usa la IA para construir el diccionario de datos (variable, descripción, tipo en Pandas, tipo de variable estadística y unidad) y para revisar si quedaron problemas de calidad pendientes de la EV05.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code (extensión de VS Code), modelo Claude Opus 5.5 |
| Técnica(s) de prompting | Autoverificación o crítica, Contexto estructurado, Formato de salida |
| Objetivo del prompt | Comprobar que el tipo de variable estadística asignado a cada columna del diccionario de datos (nominal, ordinal, discreta o continua) es correcto y obtener la lista de errores |
| Evidencia del resultado | Sección 2 de `notebooks/analytical_report.ipynb` (celdas «Diccionario de datos») |

```text
[Apartado 2 · Autoverificación o crítica] Revisa el diccionario de datos de la sección 2 de notebooks/analytical_report.ipynb: ¿el tipo de variable estadística de cada columna es correcto según la clasificación nominal/ordinal/discreta/continua? Señala cualquier error en una lista. Luego registra este prompt literal como Prompt 1 del apartado 2 de prompts.md (Herramienta: Claude Code y tu modelo; técnicas con los nombres del catálogo; evidencia: sección 2 del notebook; Verificación: [PENDIENTE: lo completa el aprendiz]).
```

**Verificación y ajustes:** Revisé la lista de la IA contra mi clasificación de la EV08. Acepté corregir id_registro (un identificador no mide nada, es nominal) y abordable_app ("No aplica" queda fuera de la escala). Los demás puntos no afectan los resultados (ningún cálculo ordena el sexo ni promedia estado_fips) y los dejé documentados.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 3. Carga y validación de los datos

*Usa la IA para generar o revisar el código que carga el dataset procesado con rutas relativas y valida `shape`, `dtypes` e `info()` frente al diccionario de datos.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 4. Análisis univariado

*Usa la IA para generar el código de medidas de tendencia central, dispersión y frecuencias, y para apoyar la interpretación de cada resultado.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 5. Análisis bivariado y por segmentos

*Usa la IA para responder las subpreguntas con `groupby()`, `agg()`, `pivot_table()` y correlaciones, y para analizar valores atípicos o, si aplica, una prueba de hipótesis.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code (extensión de VS Code), modelo Claude Opus 5.5 |
| Técnica(s) de prompting | Cadena de pensamiento (paso a paso), Contexto estructurado |
| Objetivo del prompt | Entender, para la sustentación, cómo calcula `pct_inactivos()` el porcentaje ponderado de inactivos y por qué difiere del porcentaje sin ponderar |
| Evidencia del resultado | `notebooks/analytical_report.ipynb`: celda de `pct_inactivos()` y del total ponderado (subpregunta 1) y celda de frecuencias del análisis univariado |

```text
[Apartado 5 · Cadena de pensamiento (paso a paso)] Explícame paso a paso, como si fuera a sustentarlo, cómo funciona la función pct_inactivos() del notebook y por qué el porcentaje ponderado (24,5 %) difiere del porcentaje sin ponderar (24,7 %). Registra este prompt literal como Prompt 1 del apartado 5 de prompts.md.
```

**Verificación y ajustes:** Comprobé con la tabla de la IA que el 24,7 % incluye los territorios y el 24,5 % no. La premisa de mi prompt estaba mal: dentro de la misma población la ponderación solo sube el resultado 0,07 puntos, porque el exceso de adultos mayores y de universitarios en la muestra se compensa. Agregué una nota en el notebook.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 6. Visualización de datos

*Usa la IA para elegir el gráfico adecuado a cada tipo de variable, generar el código con Matplotlib o Seaborn (título, ejes, unidades, leyenda) y exportar las figuras a `reports/figures/`.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 7. Hallazgos, respuesta a la pregunta y recomendaciones

*Usa la IA para redactar hallazgos (qué se encontró, con qué evidencia y qué implica), responder la pregunta analítica, proponer recomendaciones y reconocer limitaciones. Dale tus resultados reales: no le pidas que invente cifras.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code (extensión de VS Code), modelo Claude Opus 5.5 |
| Técnica(s) de prompting | Autoverificación o crítica, Formato de salida |
| Objetivo del prompt | Comprobar que cada cifra de los hallazgos y las recomendaciones del informe aparece en una salida ejecutada del notebook |
| Evidencia del resultado | Secciones 6 y 7 de `reports/analytical_report.md`, contrastadas con las salidas de `notebooks/analytical_report.ipynb` |

```text
[Apartado 7 · Autoverificación o crítica] Revisa la sección 6 de reports/analytical_report.md: comprueba que cada cifra de los hallazgos y las recomendaciones aparezca en una salida del notebook. Responde con una tabla | cifra | dónde aparece en el notebook | ✅/❌ |. Registra este prompt literal como Prompt 1 del apartado 7 de prompts.md.
```

**Verificación y ajustes:** Revisé la tabla de cifras de la IA: 12 de 14 aparecían en el notebook. Las brechas de 32,5 y 36,6 puntos eran correctas pero no se imprimían, así que agregué los print. También corregí 3 hallazgos que citaban la figura equivocada.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 8. Informe analítico

*Usa la IA para estructurar el informe, redactar o mejorar el resumen ejecutivo, la metodología y las limitaciones, y revisar el formato APA 7.ª. Comprueba que cada referencia existe: la IA suele inventar fuentes.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 9. Versionamiento y documentación del repositorio

*Usa la IA para redactar el README (descripción, resultados, estructura e instrucciones de ejecución), revisar `requirements.txt` y `.gitignore`, o resolver dudas de Git (ramas, fusiones, etiqueta `v1.0.0`).*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code (extensión de VS Code), modelo Claude Opus 5.5 |
| Técnica(s) de prompting | Contexto estructurado, Descomposición o encadenamiento de prompts |
| Objetivo del prompt | Completar la bitácora de prompts, actualizar el README con los resultados y las instrucciones de ejecución, e integrar y publicar la versión final (ramas `develop` y `main`, etiqueta `v1.0.0`) |
| Evidencia del resultado | `README.md` y `prompts.md` (commits «docs: complete prompt log and AI reflection» y «docs: update README with results and run instructions»), merges en `develop` y `main` y etiqueta `v1.0.0` |

```text
Completa prompts.md (la versión actual del repositorio, no una copia vieja) con EXACTAMENTE estos textos míos y haz commit "docs: complete prompt log and AI reflection":

1. Reemplaza los [PENDIENTE] de "Verificación y ajustes":
- Apartado 1: Revisé que cada subpregunta usara columnas que existen en data/processed/. La subpregunta 5 se puede responder aunque los datos de Bogotá sean agregados, comparando porcentajes por localidad. Decidí enfocar todas las subpreguntas en decisiones para PulseUp.
- Apartado 2: Revisé la lista de la IA contra mi clasificación de la EV08. Acepté corregir id_registro (un identificador no mide nada, es nominal) y abordable_app ("No aplica" queda fuera de la escala). Los demás puntos no afectan los resultados (ningún cálculo ordena el sexo ni promedia estado_fips) y los dejé documentados.
- Apartado 5: Comprobé con la tabla de la IA que el 24,7 % incluye los territorios y el 24,5 % no. La premisa de mi prompt estaba mal: dentro de la misma población la ponderación solo sube el resultado 0,07 puntos, porque el exceso de adultos mayores y de universitarios en la muestra se compensa. Agregué una nota en el notebook.
- Apartado 7: Revisé la tabla de cifras de la IA: 12 de 14 aparecían en el notebook. Las brechas de 32,5 y 36,6 puntos eran correctas pero no se imprimían, así que agregué los print. También corregí 3 hallazgos que citaban la figura equivocada.
- Apartado 10: Revisé cada respuesta contra las salidas del notebook (χ² = 1 472,0; límites del IMC 12,74–42,95; 12 282 atípicos). Acepté que la prueba chi-cuadrado no está ponderada y que el total de Bogotá suma 102,6 en 2021; lo explicaré como limitación.

2. Registra como Prompt 1 del apartado 11, literal, el prompt con el que te pedí imprimir las brechas y corregir las referencias de figuras (técnicas: Restricciones, Refinamiento iterativo; evidencia: commit b79654c). Verificación: Ejecuté el notebook y comprobé que imprime 32.5 y 36.6; comparé el informe corregido con el anterior y solo cambiaron los hallazgos 2, 3 y 4.

3. Tabla 12.1: marca con X, en cada apartado registrado, exactamente las técnicas que figuran en su campo "Técnica(s) de prompting".

4. Reflexión 12.3:
1. En el análisis y en la revisión. Me ayudó a escribir el código del notebook, pero sobre todo a revisar mi propio trabajo: encontró cifras del informe que no aparecían en el notebook y una premisa equivocada en uno de mis prompts.
2. La autoverificación. Cuando le pedí comprobar que cada cifra del informe estuviera en el notebook, encontró dos brechas que no se imprimían y tres referencias a figuras equivocadas. Sin esa técnica, el informe habría tenido errores que no vi.
3. La pregunta analítica y el enfoque en PulseUp, las fuentes de datos, conservar los valores atípicos del IMC porque son reales, qué correcciones de la IA aceptar y cuáles dejar como limitación, y las recomendaciones para la app.
4. Que un prompt con rol, contexto y restricciones da respuestas mucho más útiles que uno vago, pero que la IA también se equivoca: inventó etiquetas que no existían y aceptó premisas falsas. Por eso siempre hay que ejecutar el código y contrastar las cifras.

5. 12.5: Nombre del aprendiz: Santiago Varela Peña · Fecha: 3 de diciembre de 2026.

Después sigue directamente con el cierre: copia ~/Downloads/pulseup-ev09/repo/README.md sobre README.md → commit "docs: update README with results and run instructions". Registra ESTE prompt, literal, como Prompt 1 del apartado 9 (técnicas: Contexto estructurado, Descomposición o encadenamiento de prompts) en el mismo commit del README. Luego, pidiéndome permiso antes de cada push: push de feature/analytical-report; merge --no-ff en develop y push; merge de develop en main y push; git tag -a v1.0.0 -m "Versión final del proyecto" y git push origin v1.0.0. Muéstrame git log --oneline --graph -12.
```

**Verificación y ajustes:** [PENDIENTE: lo completa el aprendiz]

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 10. Sustentación

*Usa la IA para estructurar la presentación de 8 a 10 minutos, escoger las visualizaciones clave o practicar con preguntas que podría hacerte el instructor.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code (extensión de VS Code), modelo Claude Opus 5.5 |
| Técnica(s) de prompting | Rol o persona, Restricciones |
| Objetivo del prompt | Practicar la sustentación con 5 preguntas difíciles sobre el código, las cifras y las decisiones del notebook, con respuestas basadas en los resultados reales |
| Evidencia del resultado | `notebooks/analytical_report.ipynb`: celdas de `pct_inactivos()`, correlación edad–IMC, valores atípicos, prueba chi-cuadrado y subpregunta 5 (territorios) |

```text
[Apartado 10 · Rol o persona] Actúa como el instructor de la sustentación. Hazme 5 preguntas difíciles sobre el código, las cifras y las decisiones de mi notebook, con la respuesta correcta de cada una basada en los resultados reales. Registra este prompt literal como Prompt 1 del apartado 10 de prompts.md.
```

**Verificación y ajustes:** Revisé cada respuesta contra las salidas del notebook (χ² = 1 472,0; límites del IMC 12,74–42,95; 12 282 atípicos). Acepté que la prueba chi-cuadrado no está ponderada y que el total de Bogotá suma 102,6 en 2021; lo explicaré como limitación.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 11. Depuración y corrección de errores

*Registra aquí los prompts con los que resolviste errores de ejecución o resultados incorrectos. Incluye el mensaje de error y el código afectado dentro del prompt.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code (extensión de VS Code), modelo Claude Opus 5.5 |
| Técnica(s) de prompting | Restricciones, Refinamiento iterativo |
| Objetivo del prompt | Imprimir en el notebook las brechas por ingresos y por educación y corregir en el informe las referencias de figuras de los hallazgos 2, 3 y 4 |
| Evidencia del resultado | Commit `b79654c` («fix: print gaps and correct figure references in report») |

```text
Haz estos cambios y un solo commit:
1. En la celda 29 del notebook, agrega dos print que muestren las brechas: ingresos (Menos de 25 mil USD − 200 mil USD o más) y educación (Primaria − Universidad completa), en puntos porcentuales con 1 decimal. Vuelve a ejecutar el notebook, confirma que imprime 32.5 y 36.6, y restaura las figuras con git restore reports/figures/.
2. Copia ~/Downloads/analytical_report.md y ~/Downloads/analytical_report.pdf sobre los de reports/ (ya traen corregidas las referencias de los hallazgos 2, 3 y 4).
3. Agrega a la tabla 12.2 de prompts.md: "Apartado 7 (EV09): dos brechas no se imprimían en el notebook y 3 hallazgos citaban figuras que no contenían esa cifra; se detectó con la revisión de cifras de la IA; se imprimieron las brechas y se corrigieron las referencias."
Commit: "fix: print gaps and correct figure references in report"
Luego sigo con el apartado 10.
```

**Verificación y ajustes:** Ejecuté el notebook y comprobé que imprime 32.5 y 36.6; comparé el informe corregido con el anterior y solo cambiaron los hallazgos 2, 3 y 4.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 12. Resumen y reflexión sobre el uso de la IA

### 12.1 Técnicas usadas por apartado

Marca con una X las técnicas que aplicaste en cada apartado.

| Apartado | Zero-shot | Few-shot | Rol | Contexto | Formato | Delimitadores | Restricciones | Paso a paso | Encadenamiento | Iterativo | Autoverificación | Alternativas |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1. Planteamiento | X |  |  | X |  | X |  |  |  |  |  |  |
| 2. Diccionario de datos |  |  |  | X | X |  |  |  |  |  | X |  |
| 3. Carga y validación | | | | | | | | | | | | |
| 4. Análisis univariado | | | | | | | | | | | | |
| 5. Análisis bivariado |  |  |  | X |  |  |  | X |  |  |  |  |
| 6. Visualización | | | | | | | | | | | | |
| 7. Hallazgos |  |  |  |  | X |  |  |  |  |  | X |  |
| 8. Informe | | | | | | | | | | | | |
| 9. Repositorio |  |  |  | X |  |  |  |  | X |  |  |  |
| 10. Sustentación |  |  | X |  |  |  | X |  |  |  |  |  |
| 11. Depuración |  |  |  |  |  |  | X |  |  | X |  |  |

### 12.2 Errores de la IA que detectaste

| Apartado | Qué respondió mal la IA | Cómo lo detectaste | Cómo lo corregiste |
|---|---|---|---|
| 11. Depuración (EV05) | El código buscaba el texto "DK" para contar respuestas "no sabe" y marcó 1 004 registros de `isocntry`, pero "DK" es el código de Dinamarca | Al revisar la salida, la única variable marcada era el país | Se identificaron los códigos especiales con las etiquetas de valor del archivo: 167 variables |
| 11. Depuración (EV07) | La IA clasificó la frecuencia `qb1` del Eurobarómetro con palabras ("regular", "seldom") que no existen en el archivo; casi toda la columna quedó vacía | Los nulos del Eurobarómetro eran 15 450 y ninguna validación lo detectó | Se usaron las etiquetas reales del archivo; los nulos bajaron a 69 |
| 11. Depuración (EV07) | La validación de Bogotá exigía que las 4 frecuencias sumaran entre 98 y 102, pero el total de la ciudad en 2021 suma 102,6 en el archivo fuente | El `assert` falló al ejecutar con los datos reales | Se amplió la tolerancia a 98–103 y se documentó el motivo |
| 5. Bivariado (EV07) | La interpretación decía que el 24,8 % de inactividad era "de los 50 estados y el Distrito de Columbia", pero el cálculo incluía los territorios | Al revisar el código: el filtro de territorios se aplicaba después de ese cálculo | Se corrigió el texto; en la EV09 el valor sin territorios es 24,5 % |
| 2. Diccionario de datos (EV09) | `id_registro` se clasificó como "Cuantitativa discreta (identificador)", pero un identificador no mide una cantidad: sumarlo o promediarlo no tiene sentido | Revisión del diccionario con autoverificación (Prompt 1 del apartado 2) | Se cambió a "Cualitativa nominal (identificador)" |
| 2. Diccionario de datos (EV09) | `abordable_app` se clasificó como "Cualitativa ordinal", pero 3 de las 13 barreras tienen el valor "No aplica", que no forma parte de la escala Sí/Parcial/No | Revisión del diccionario con autoverificación y conteo de los valores de la columna | Se cambió a "Cualitativa ordinal (Sí/Parcial/No); 'No aplica' queda fuera de la escala" |
| 5. Bivariado (EV09) | La premisa del Prompt 1 del apartado 5 (escrita por el aprendiz) atribuía a la ponderación la diferencia entre el 24,5 % ponderado y el 24,7 % sin ponderar, pero las dos cifras no usan la misma población: el 24,7 % incluye los territorios | La IA revisó qué filas usa cada cálculo y comparó ambos métodos sobre la misma población: en los 50 estados y DC, 24,40 % sin ponderar frente a 24,47 % ponderado; en los territorios, 41,88 % frente a 50,70 % | Se agregó una nota en la interpretación univariada del notebook aclarando que el 24,7 % incluye los territorios y no es comparable con el 24,5 % |
| 7. Hallazgos (EV09) | Dos brechas no se imprimían en el notebook y 3 hallazgos citaban figuras que no contenían esa cifra | Se detectó con la revisión de cifras de la IA | Se imprimieron las brechas y se corrigieron las referencias |

### 12.3 Reflexión final

Responde en un párrafo cada pregunta:

1. ¿En qué apartados te ayudó más la IA y por qué?

   En el análisis y en la revisión. Me ayudó a escribir el código del notebook, pero sobre todo a revisar mi propio trabajo: encontró cifras del informe que no aparecían en el notebook y una premisa equivocada en uno de mis prompts.

2. ¿Qué técnica de prompting te dio mejores resultados? Da un ejemplo de cómo cambió la respuesta al aplicarla.

   La autoverificación. Cuando le pedí comprobar que cada cifra del informe estuviera en el notebook, encontró dos brechas que no se imprimían y tres referencias a figuras equivocadas. Sin esa técnica, el informe habría tenido errores que no vi.

3. ¿Qué decisiones del proyecto tomaste tú y no la IA?

   La pregunta analítica y el enfoque en PulseUp, las fuentes de datos, conservar los valores atípicos del IMC porque son reales, qué correcciones de la IA aceptar y cuáles dejar como limitación, y las recomendaciones para la app.

4. ¿Qué aprendiste sobre la forma de pedirle cosas a un asistente de IA?

   Que un prompt con rol, contexto y restricciones da respuestas mucho más útiles que uno vago, pero que la IA también se equivoca: inventó etiquetas que no existían y aceptó premisas falsas. Por eso siempre hay que ejecutar el código y contrastar las cifras.


### 12.4 Conversaciones completas (opcional)

| Apartado | Enlace o archivo |
|---|---|
| | |

### 12.5 Declaración de uso responsable

Declaro que los prompts registrados en esta bitácora son los que usé realmente. Verifiqué el código, las cifras y las referencias generadas con IA, y puedo explicar cada parte del proyecto durante la sustentación.

**Nombre del aprendiz:** Santiago Varela Peña · **Fecha:** 3 de diciembre de 2026

> En la lista de referencias del informe, cita el asistente de IA en formato APA 7.ª. Por ejemplo:
> OpenAI. (2025). *ChatGPT* (versión del 15 de octubre) [Modelo de lenguaje de gran tamaño]. https://chat.openai.com
