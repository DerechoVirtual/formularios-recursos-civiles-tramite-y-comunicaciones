---
name: indice
description: "Índice de los 44 formularios de Recursos civiles: reposición, apelación, casación y queja — Escritos de trámite y Comunicaciones y cartas. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Recursos civiles: reposición, apelación, casación y queja — Escritos de trámite y Comunicaciones y cartas: índice de formularios

> Plugin `formularios-recursos-civiles-tramite-y-comunicaciones` · 44 formularios · normativa revisada el 25-11-2026.

## Qué es

Para recurrir en el proceso civil: reposición y revisión contra resoluciones del Letrado de la Administración de Justicia, apelación y oposición o impugnación, casación tras el Real Decreto-ley 5/2023, queja, nulidad de actuaciones, aclaración y complemento de sentencia, y revisión de sentencias firmes.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-recursos-civiles-tramite-y-comunicaciones:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-recursos-civiles`: Demandas y solicitudes y Contestaciones y oposiciones
- `formularios-recursos-civiles-recursos-1`: Recursos I
- `formularios-recursos-civiles-recursos-2`: Recursos II

### Comunicaciones, requerimientos y cartas (7)

| Código | Formulario | Skill |
|---|---|---|
| CIV-1279 | Solicitud de que el tribunal resuelva tras desestimar la reposición ante el Letrado de la AJ | `solicitud-tribunal-resuelva-tras-desestimar-reposicion-civ-1279` |
| CIV-1320 | Solicitud de nulidad de actuaciones de la sentencia por falta de citación a juicio | `solicitud-nulidad-actuaciones-sentencia-falta-citacion-civ-1320` |
| CIV-1321 | Solicitud de nulidad de actuaciones de la sentencia por quien debió ser parte en el juicio | `solicitud-nulidad-actuaciones-sentencia-quien-debio-civ-1321` |
| CIV-1360 | Solicitud de aclaración de sentencia civil para rectificar un error material | `solicitud-aclaracion-sentencia-civil-rectificar-error-civ-1360` |
| CIV-1361 | Solicitud de complemento de sentencia por omisión de pronunciamiento | `solicitud-complemento-sentencia-omision-pronunciamiento-civ-1361` |
| CIV-1371 | Solicitud de aclaración de resolución judicial (art. 267.2 LOPJ) | `solicitud-aclaracion-resolucion-judicial-art-267-2-lopj-civ-1371` |
| CIV-1386 | Solicitud de nulidad de actuaciones por falta de diligencia de reparto en la demanda | `solicitud-nulidad-actuaciones-falta-diligencia-reparto-civ-1386` |
### Escritos de trámite y otros (37)

| Código | Formulario | Skill |
|---|---|---|
| CIV-1280 | Incidente de nulidad de actuaciones en un proceso hipotecario por falta de citación | `incidente-nulidad-actuaciones-proceso-hipotecario-civ-1280` |
| CIV-1285 | General (queja) | `general-queja-civ-1285` |
| CIV-1292 | Impugnación de un recurso de reposición por inadmisible al interponerse fuera de plazo | `impugnacion-recurso-reposicion-inadmisible-civ-1292` |
| CIV-1296 | Otrosí que aporta documentos y pide prueba en segunda instancia | `otrosi-aporta-documentos-pide-prueba-segunda-instancia-civ-1296` |
| CIV-1298 | Personación ante el Supremo y oposición a admitir la casación (previo al RDL 5 de 2023) | `personacion-ante-supremo-oposicion-admitir-casacion-civ-1298` |
| CIV-1300 | Escrito general de interposición del recurso de apelación | `escrito-general-interposicion-recurso-apelacion-civ-1300` |
| CIV-1311 | Impugnación genérica del recurso de reposición contra un decreto del LAJ | `impugnacion-generica-recurso-reposicion-contra-decreto-civ-1311` |
| CIV-1312 | Impugnación genérica del recurso de reposición contra una diligencia de ordenación del LAJ | `impugnacion-generica-recurso-reposicion-contra-civ-1312` |
| CIV-1322 | Comparecencia del demandado rebelde durante el proceso con solicitud de nulidad de actuaciones | `comparecencia-demandado-rebelde-durante-proceso-civ-1322` |
| CIV-1325 | Escrito de la parte que plantea la nulidad de actuaciones | `escrito-parte-plantea-nulidad-actuaciones-civ-1325` |
| CIV-1332 | Personación ante el Tribunal Supremo en casación pidiendo testimonio para ejecución provisional | `personacion-ante-tribunal-supremo-casacion-pidiendo-civ-1332` |
| CIV-1335 | Personación ante el Tribunal Supremo en casación civil con oposición a la admisión | `personacion-ante-tribunal-supremo-casacion-civil-civ-1335` |
| CIV-1340 | Escrito del apelante que subsana un defecto en la interposición del recurso | `escrito-apelante-subsana-defecto-interposicion-recurso-civ-1340` |
| CIV-1342 | Escrito de impugnación de un recurso de reposición | `escrito-impugnacion-recurso-reposicion-civ-1342` |
| CIV-1344 | Otrosí del recurso de apelación pidiendo prueba en segunda instancia por rebeldía involuntaria | `otrosi-recurso-apelacion-pidiendo-prueba-segunda-civ-1344` |
| CIV-1345 | Otrosí de apelación pidiendo prueba en segunda instancia por hechos posteriores a la sentencia | `otrosi-apelacion-pidiendo-prueba-segunda-instancia-civ-1345` |
| CIV-1346 | Otrosí de apelación pidiendo prueba en segunda instancia por prueba indebidamente denegada | `otrosi-apelacion-pidiendo-prueba-segunda-instancia-civ-1346` |
| CIV-1347 | Otrosí del recurso de apelación que aporta un documento conforme al artículo 270 LEC | `otrosi-recurso-apelacion-aporta-documento-conforme-civ-1347` |
| CIV-1348 | Otrosí de la oposición con alegaciones sobre la prueba que pide el apelante en segunda instancia | `otrosi-oposicion-alegaciones-sobre-prueba-pide-civ-1348` |
| CIV-1351 | Otrosí del recurso de apelación solicitando la celebración de vista | `otrosi-recurso-apelacion-solicitando-celebracion-vista-civ-1351` |
| CIV-1352 | Desistimiento del recurso de apelación con alegaciones sobre costas | `desistimiento-recurso-apelacion-alegaciones-sobre-civ-1352` |
| CIV-1359 | Reposición oral en el juicio contra la denegación de ilicitud de prueba por vulnerar derechos | `reposicion-oral-juicio-contra-denegacion-ilicitud-civ-1359` |
| CIV-1364 | Reposición contra la admisión de reconvención dirigida a persona no demandante por inadmisible | `reposicion-contra-admision-reconvencion-dirigida-civ-1364` |
| CIV-1365 | Reposición del demandado contra la admisión de la demanda por faltar documentos esenciales | `reposicion-demandado-contra-admision-demanda-faltar-civ-1365` |
| CIV-1373 | Personación ante el tribunal competente para conocer del recurso de casación | `personacion-ante-tribunal-competente-conocer-recurso-civ-1373` |
| CIV-1375 | Nulidad de actuaciones por mal emplazamiento en juicio de impugnación de acuerdos de comunidad | `nulidad-actuaciones-mal-emplazamiento-juicio-civ-1375` |
| CIV-1377 | Personación ante la Sala que, en el trámite de admisión de la casación, se ha declarado competente | `personacion-ante-sala-tramite-admision-casacion-ha-civ-1377` |
| CIV-1379 | Desistimiento del recurrente del recurso de casación | `desistimiento-recurrente-recurso-casacion-civ-1379` |
| CIV-1380 | Escrito de desistimiento de un recurso interpuesto | `escrito-desistimiento-recurso-interpuesto-civ-1380` |
| CIV-1382 | Desistimiento del apelante del recurso de apelación (art. 450 LEC) | `desistimiento-apelante-recurso-apelacion-art-450-lec-civ-1382` |
| CIV-1385 | Nulidad de actuaciones por falta de inmediación judicial en la vista del incidente de intereses | `nulidad-actuaciones-falta-inmediacion-judicial-vista-civ-1385` |
| CIV-1387 | Escrito pidiendo complemento de sentencia por omisión de pretensiones (art. 215.2 LEC) | `escrito-pidiendo-complemento-sentencia-omision-civ-1387` |
| CIV-1392 | Escrito pidiendo testimonio para ejecutar provisionalmente la sentencia apelada por la contraparte | `escrito-pidiendo-testimonio-ejecutar-provisionalmente-civ-1392` |
| CIV-1393 | Reposición del ejecutante contra el sobreseimiento de la ejecución provisional por revocación | `reposicion-ejecutante-contra-sobreseimiento-ejecucion-civ-1393` |
| CIV-2797 | Escrito que impugna el recurso de reposición contrario por inexistencia de apoderamiento | `escrito-impugna-recurso-reposicion-contrario-civ-2797` |
| CIV-2812 | Petición de aclaración de la sentencia de paternidad por error al expresar la acción ejercitada | `peticion-aclaracion-sentencia-paternidad-error-civ-2812` |
| CIV-2819 | Impugnación de la reposición contra el auto que inadmite una petición en un juicio civil de tráfico | `impugnacion-reposicion-contra-auto-inadmite-peticion-civ-2819` |
