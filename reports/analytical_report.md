# Informe analítico: barreras para la actividad física y oportunidades para PulseUp

**Proyecto:** Barreras para la actividad física – PulseUp\
**Aprendiz:** Santiago Varela Peña\
**Programa:** Tecnología en Análisis y Desarrollo de Software (ADSO) – SENA · Ficha 3223873\
**Evidencia:** GA1-220501094-01-AA1-EV09\
**Fecha:** 3 de diciembre de 2026\
**Repositorio:** https://github.com/tihago1998/pulseup-ciencia-datos

Todas las cifras de este informe provienen de las salidas de `notebooks/analytical_report.ipynb`.

## 1. Resumen ejecutivo

El proyecto busca responder qué barreras impiden a los adultos hacer actividad física, qué factores se asocian con la inactividad y cuáles de esas barreras puede abordar PulseUp, una aplicación móvil de hábitos saludables. Con 432 072 registros de la encuesta BRFSS 2023 (EE. UU.), los indicadores de barreras del Eurobarómetro 97.3 y los datos de actividad física de Bogotá, se encontró que el 24,5 % de los adultos de EE. UU. es inactivo y que la inactividad se asocia sobre todo con los ingresos (40,7 % en el grupo de menores ingresos frente a 8,2 % en el de mayores) y con la mala salud (59,0 %). Las barreras más mencionadas son la falta de tiempo (40,4 %) y de motivación (24,6 %), y el 63,8 % de las menciones corresponde a barreras que una aplicación puede abordar. En Bogotá, el 49,7 % de las personas no hizo actividad física en el mes. Se recomienda que PulseUp priorice rutinas cortas, un sistema de motivación, un plan gratuito sin equipo y un piloto en las localidades más inactivas de Bogotá.

## 2. Contexto y pregunta analítica

**Problema.** Una parte importante de los adultos no alcanza la actividad física recomendada. PulseUp necesita entender por qué, para diseñar funcionalidades que ataquen las barreras reales.

**Propósito.** Identificar las barreras más frecuentes y los factores asociados a la inactividad, y convertirlos en decisiones de producto para PulseUp.

**Pregunta analítica.** ¿Qué barreras impiden a los adultos realizar actividad física de forma regular, qué factores sociodemográficos y de salud se asocian con la inactividad, y cuáles de esas barreras puede abordar una aplicación móvil de hábitos saludables?

**Subpreguntas.**

1. ¿Qué proporción de adultos es inactiva y cómo varía por edad y sexo?
2. ¿Cómo cambia la inactividad según los ingresos y la educación?
3. ¿Qué relación tiene la inactividad con la salud general, el IMC y la depresión?
4. ¿Cuáles son las barreras más mencionadas y cuántas puede abordar PulseUp?
5. ¿Cómo varía la inactividad entre territorios (estados de EE. UU. y localidades de Bogotá)?

**Tipo de análisis.** Descriptivo, con un componente de diagnóstico (asociaciones entre variables y una prueba de hipótesis).

## 3. Datos

### 3.1 Fuentes y confiabilidad

| Fuente | Contenido | Registros | Confiabilidad |
|---|---|---|---|
| BRFSS 2023 (Centers for Disease Control and Prevention [CDC], 2024) | Encuesta telefónica de salud a adultos de EE. UU. | 432 072 (tras la limpieza) | Alta: entidad oficial, metodología documentada y peso muestral |
| Eurobarómetro 97.3 (European Commission, 2022) | Módulo de deporte con las barreras declaradas | 26 569 encuestados (se usan indicadores agregados) | Alta: Comisión Europea, archivo GESIS |
| Actividad física en Bogotá (Secretaría Distrital de Salud, 2023) | Porcentaje de personas por frecuencia de actividad física, por localidad | 168 filas (2017 y 2021) | Alta: entidad oficial; datos agregados |

### 3.2 Diccionario de datos (BRFSS procesado)

| Variable | Descripción | Tipo en Pandas | Tipo de variable | Unidad |
|---|---|---|---|---|
| sexo | Sexo del encuestado | category | Cualitativa nominal dicotómica | — |
| edad | Edad (máximo registrado: 80) | int16 | Cuantitativa discreta | años |
| grupo_edad | Grupo de edad | category | Cualitativa ordinal | años |
| educacion | Máximo nivel educativo | category | Cualitativa ordinal | — |
| situacion_laboral | Situación laboral | category | Cualitativa nominal | — |
| ingresos | Rango de ingresos del hogar | category | Cualitativa ordinal | USD por año |
| salud_general | Salud general percibida | category | Cualitativa ordinal | — |
| imc | Índice de masa corporal | float64 | Cuantitativa continua | kg/m² |
| categoria_imc | Categoría de IMC | category | Cualitativa ordinal | — |
| depresion | Diagnóstico de trastorno depresivo | category | Cualitativa nominal dicotómica | — |
| inactivo | No hizo actividad física en 30 días | bool | Cualitativa nominal dicotómica | — |
| peso_muestral | Factor de ponderación de la encuesta | float64 | Cuantitativa continua | personas |
| estado / region | Estado y región censal | str | Cualitativa nominal | — |

El diccionario completo, incluido el de los archivos de Bogotá y del Eurobarómetro, está en la sección 2 del notebook. Allí también se comprueba en código que el tipo en Pandas coincide con los datos.

### 3.3 Preparación y limpieza (EV05 a EV07)

En el diagnóstico de calidad se encontraron códigos de "no sabe / no responde" guardados como números (18,13 % de los registros de ingresos), un IMC multiplicado por 100 y variables categóricas leídas como números. En la preparación se convirtieron esos códigos en faltantes, se escaló el IMC, se tradujeron los códigos a categorías en español, se agruparon los ingresos sin respuesta como "No informa" y se excluyeron 1 251 registros sin respuesta sobre actividad física. En este informe se verificó que las 7 reglas de calidad se cumplen.

## 4. Metodología

- **Herramientas:** Python con Pandas (McKinney, 2010) para el análisis, Matplotlib (Hunter, 2007) y Seaborn (Waskom, 2021) para las figuras y SciPy (Virtanen et al., 2020) para la prueba de hipótesis.
- **Medidas estadísticas:** media, mediana, desviación estándar, rango y cuartiles; frecuencias absolutas y relativas; porcentajes de inactividad ponderados con el peso muestral; correlaciones de Pearson y Spearman; regla de 1,5 veces el rango intercuartil para valores atípicos (Tukey, 1977); y prueba chi-cuadrado de independencia.
- **Gráficas:** se eligieron según el tipo de variable, siguiendo la tabla de la EV08 (Wilke, 2019).
- **Uso de inteligencia artificial:** se usaron Claude (Anthropic, 2026a) y Claude Code (Anthropic, 2026b) para planear el análisis, generar y revisar el código, y apoyar la redacción. Cada prompt, la técnica aplicada y la verificación hecha por el aprendiz están en la bitácora [`prompts.md`](../prompts.md). Todas las cifras se contrastaron con las salidas del notebook.

## 5. Resultados

### 5.1 Análisis univariado

**Figura 1.** *Distribución del índice de masa corporal*

![Figura 1](figures/bmi_distribution.png)

El IMC tiene una media de 28,48 kg/m² y una mediana de 27,4, con una desviación estándar de 6,54 y un rango intercuartil de 7,51. La distribución está sesgada a la derecha (asimetría de 1,43). La mitad de los encuestados tiene un IMC en rango de sobrepeso o más.

**Figura 2.** *Salud general percibida*

![Figura 2](figures/general_health_distribution.png)

La salud se califica sobre todo como buena (33,4 %) o muy buena (32,9 %), pero el 19 % la considera regular (14,3 %) o mala (4,7 %). Sin ponderar, el 24,7 % de los encuestados no hizo actividad física en el último mes.

### 5.2 Análisis bivariado y por segmentos

**Figura 3.** *Adultos inactivos por grupo de edad y sexo*

![Figura 3](figures/inactivity_by_age_sex.png)

En los 50 estados y el Distrito de Columbia, el 24,5 % de los adultos es inactivo (ponderado). La inactividad crece con la edad: en las mujeres pasa del 20,6 % (18-24 años) al 34,5 % (65 o más), y en los hombres del 14,1 % al 28,3 %. Las mujeres son más inactivas en todos los grupos. La prueba chi-cuadrado (1 472,0; gl = 1; p < 0,001) confirma que la inactividad está asociada con el sexo.

**Figura 4.** *Adultos inactivos según los ingresos del hogar*

![Figura 4](figures/inactivity_by_income.png)

La inactividad cae del 40,7 % en los hogares con menos de 25 mil USD al 8,2 % en los de 200 mil USD o más, una brecha de 32,5 puntos porcentuales. Con la educación ocurre lo mismo: 49,9 % con primaria frente a 13,3 % con universidad completa.

**Figura 5.** *IMC según la salud general y la inactividad*

![Figura 5](figures/bmi_by_health_and_activity.png)

La inactividad llega al 59,0 % entre quienes reportan salud mala, frente al 14,1 % con salud excelente. Es mayor con obesidad (30,2 %) o bajo peso (29,0 %) que con peso normal (18,9 %), y con depresión (29,8 % frente a 23,1 %). En todos los niveles de salud, la mediana del IMC de los inactivos es mayor que la de los activos.

**Figura 6.** *Relación entre la edad y el IMC*

![Figura 6](figures/age_vs_bmi.png)

La correlación entre la edad y el IMC es prácticamente nula (Pearson −0,016; Spearman −0,015), pero la mediana del IMC muestra una relación no lineal: sube hasta la mediana edad y baja en las edades más avanzadas. Hay 12 282 valores atípicos de IMC (2,90 %); quitarlos baja la media de 28,47 a 27,80, pero casi no cambia la mediana (de 27,40 a 27,25) ni la inactividad (de 24,5 % a 24,0 %), por lo que se conservan.

**Figura 7.** *Barreras para hacer deporte en Europa*

![Figura 7](figures/barriers_europe.png)

La falta de tiempo (40,4 %) y la falta de motivación o interés (24,6 %) son las barreras más mencionadas, seguidas de la discapacidad o enfermedad (16,7 %). El 63,8 % de las menciones corresponde a barreras que PulseUp puede abordar directamente, el 21,9 % a barreras que puede abordar en parte y el 14,3 % a barreras fuera de su alcance.

**Figura 8.** *Personas sin actividad física por localidad de Bogotá, 2017 y 2021*

![Figura 8](figures/bogota_inactivity_2017_2021.png)

En Bogotá, el 49,7 % de las personas no hizo actividad física en el mes, tanto en 2017 como en 2021. En 2021 los porcentajes más altos están en San Cristóbal (55,4 %), Kennedy y Usme (53,3 %). Cinco de las 20 localidades empeoraron, entre ellas Santa Fe (+4,8 puntos) y Chapinero (+3,6). En EE. UU., la inactividad por estado va del 33,4 % en Misisipi al 15,2 % en el Distrito de Columbia.

## 6. Respuesta a la pregunta analítica y hallazgos clave

**Respuesta.** Las principales barreras para hacer actividad física son la falta de tiempo (40,4 %) y la falta de motivación o interés (24,6 %). La inactividad se asocia sobre todo con el nivel socioeconómico (40,7 % en ingresos bajos frente a 8,2 % en altos) y con la mala salud (59,0 %), y en menor medida con la edad y el sexo (34,5 % en mujeres de 65 o más). Una aplicación como PulseUp puede abordar directamente el 63,8 % de las menciones de barreras, empezando por las dos más frecuentes; otras, como la discapacidad o enfermedad (16,7 %), requieren apoyo profesional.

**Hallazgos clave.**

1. **El tiempo y la motivación son las barreras dominantes** (40,4 % y 24,6 %, Figura 7). Las funciones centrales de PulseUp deben ser rutinas cortas y mecanismos de motivación.
2. **La inactividad tiene un fuerte componente socioeconómico** (brecha de 32,5 puntos por ingresos, Figura 4, y de 36,6 entre primaria y universidad, tabla por educación del notebook). La aplicación no debe depender de gimnasio ni equipo.
3. **La mala salud y la inactividad van juntas** (59,0 % frente a 14,1 % según la tabla por salud general; la Figura 5 muestra que los inactivos tienen mayor IMC en todos los niveles de salud). Una parte de los usuarios necesitará planes de baja intensidad.
4. **Las mujeres y los adultos mayores son los grupos más inactivos** (34,5 % en mujeres de 65 o más, Figura 3; prueba chi-cuadrado con p < 0,001). Conviene segmentar los contenidos.
5. **En Bogotá, la mitad de la población no hace actividad física y no mejoró entre 2017 y 2021** (49,7 %, Figura 8). Hay un mercado local grande, con prioridad en las localidades del sur.

## 7. Recomendaciones

1. **Lanzar primero rutinas cortas (5 a 10 minutos) con recordatorios en horarios libres**, para atacar la falta de tiempo (40,4 %).
2. **Desarrollar el sistema de motivación (rachas, metas progresivas y retos) como segunda prioridad del backlog**, por la falta de motivación (24,6 %).
3. **Ofrecer un plan gratuito con ejercicios en casa sin equipo**, para llegar a los hogares de menores ingresos (40,7 % de inactividad).
4. **Crear un modo de baja intensidad para personas con salud regular o mala y para adultos mayores**, con la recomendación de consultar a un profesional.
5. **Hacer un piloto en Bogotá, empezando por San Cristóbal, Kennedy y Usme**, idealmente con aliados como cajas de compensación.

## 8. Limitaciones y próximos pasos

- **Cobertura:** los datos por persona son de EE. UU. y Europa; para Colombia solo hay porcentajes agregados de Bogotá.
- **Período:** BRFSS 2023, Eurobarómetro 2022 y Bogotá con solo dos mediciones (2017 y 2021).
- **Calidad y sesgos:** las respuestas son autodeclaradas; los indicadores del Eurobarómetro no están ponderados; el 9,3 % de los registros del BRFSS no tiene IMC.
- **Variables faltantes:** no hay datos de sueño (la variable no existe en el BRFSS 2023) ni de uso de aplicaciones.
- **Alcance:** el análisis es descriptivo; las asociaciones no prueban causalidad.
- **Próximos pasos:** construir un modelo predictivo de riesgo de inactividad con el BRFSS, recolectar datos propios en PulseUp con consentimiento de los usuarios y validar las barreras con una encuesta en Bogotá.

## 9. Referencias

Anthropic. (2026a). *Claude* (Claude Opus 5.5) [Modelo de lenguaje de gran tamaño]. https://claude.ai

Anthropic. (2026b). *Claude Code* [Asistente de programación con inteligencia artificial]. https://claude.com/claude-code

Centers for Disease Control and Prevention. (2024). *Behavioral Risk Factor Surveillance System survey data 2023* [Conjunto de datos]. U.S. Department of Health and Human Services. https://www.cdc.gov/brfss/annual_data/annual_2023.html

European Commission. (2022). *Eurobarometer 97.3 (ZA7888; Versión 1.0.0)* [Conjunto de datos]. GESIS. https://doi.org/10.4232/1.14055

Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science & Engineering, 9*(3), 90–95. https://doi.org/10.1109/MCSE.2007.55

McKinney, W. (2010). Data structures for statistical computing in Python. En S. van der Walt y J. Millman (Eds.), *Proceedings of the 9th Python in Science Conference* (pp. 56–61). https://doi.org/10.25080/Majora-92bf1922-00a

Secretaría Distrital de Salud. (2023). *Proporción de personas que realizan actividad física en Bogotá D.C.* [Conjunto de datos]. Datos Abiertos Colombia. https://www.datos.gov.co/dataset/Proporci-n-de-personas-que-realizan-actividad-f-si/gx62-57mq

Tukey, J. W. (1977). *Exploratory data analysis*. Addison-Wesley.

Virtanen, P., Gommers, R., Oliphant, T. E., Haberland, M., Reddy, T., Cournapeau, D., Burovski, E., Peterson, P., Weckesser, W., Bright, J., van der Walt, S. J., Brett, M., Wilson, J., Millman, K. J., Mayorov, N., Nelson, A. R. J., Jones, E., Kern, R., Larson, E., … SciPy 1.0 Contributors. (2020). SciPy 1.0: Fundamental algorithms for scientific computing in Python. *Nature Methods, 17*(3), 261–272. https://doi.org/10.1038/s41592-019-0686-2

Waskom, M. L. (2021). seaborn: Statistical data visualization. *Journal of Open Source Software, 6*(60), 3021. https://doi.org/10.21105/joss.03021

Wilke, C. O. (2019). *Fundamentals of data visualization: A primer on making informative and compelling figures*. O'Reilly Media. https://clauswilke.com/dataviz/
