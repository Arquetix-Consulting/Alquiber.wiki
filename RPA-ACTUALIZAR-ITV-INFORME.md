<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Asignación automática de estación ITV definitiva</h1>
<blockquote>
<p><strong>Tipo:</strong> Flujo de escritorio de Power Automate Desktop (PAD) con script PowerShell embebido<br>
<strong>Cliente / entorno:</strong> Alquiber – <code>https://alquiber.crm4.dynamics.com</code><br>
<strong>Ámbito:</strong> solo documentos de tipo <strong>Informe ITV</strong> (<code>arqt_tipodedocumento = 478120001</code>). El resto de tipos de documento no se procesan.<br>
<strong>Objetivo:</strong> rellenar el campo <strong>Estación definitiva</strong> de los documentos de tipo <strong>Informe ITV</strong> a partir del texto libre de la estación, buscando la estación correcta en el maestro de <strong>Estaciones ITV</strong>.</p>
</blockquote>
<hr>
<h2>Índice</h2>
<ol>
<li><a href="https://claude.ai/chat/3c40ac2a-c29d-495d-8e19-6e4a716ce077#1-resumen">Resumen</a></li>
<li><a href="https://claude.ai/chat/3c40ac2a-c29d-495d-8e19-6e4a716ce077#2-diagrama-del-flujo">Diagrama del flujo</a></li>
<li><a href="https://claude.ai/chat/3c40ac2a-c29d-495d-8e19-6e4a716ce077#3-entidades-y-campos-de-dataverse">Entidades y campos de Dataverse</a></li>
<li><a href="https://claude.ai/chat/3c40ac2a-c29d-495d-8e19-6e4a716ce077#4-conexiones-utilizadas">Conexiones utilizadas</a></li>
<li><a href="https://claude.ai/chat/3c40ac2a-c29d-495d-8e19-6e4a716ce077#5-paso-a-paso-del-flujo-pad">Paso a paso del flujo PAD</a></li>
<li><a href="https://claude.ai/chat/3c40ac2a-c29d-495d-8e19-6e4a716ce077#6-algoritmo-de-b%C3%BAsqueda-script-powershell">Algoritmo de búsqueda (script PowerShell)</a></li>
<li><a href="https://claude.ai/chat/3c40ac2a-c29d-495d-8e19-6e4a716ce077#7-salida-del-script">Salida del script</a></li>
<li><a href="https://claude.ai/chat/3c40ac2a-c29d-495d-8e19-6e4a716ce077#8-mantenimiento-habitual">Mantenimiento habitual</a></li>
<li><a href="https://claude.ai/chat/3c40ac2a-c29d-495d-8e19-6e4a716ce077#9-pruebas">Pruebas</a></li>
<li><a href="https://claude.ai/chat/3c40ac2a-c29d-495d-8e19-6e4a716ce077#10-puntos-de-atenci%C3%B3n-y-mejoras-propuestas">Puntos de atención y mejoras propuestas</a></li>
</ol>
<hr>
<h2>1. Resumen</h2>
<p>En los documentos de tipo <strong>Informe ITV</strong> la estación llega como <strong>texto libre</strong> (por ejemplo, copiado de un justificante: nombre comercial, dirección, teléfono, abreviaturas…). Este flujo:</p>
<ol>
<li>Recupera de Dataverse los documentos de tipo <strong>Informe ITV</strong> pendientes de asignar estación.</li>
<li>Para cada uno, compara el texto de <code>arqt_estacion</code> con el maestro <code>arqt_estacionesitvs</code> mediante un algoritmo de puntuación tolerante a erratas, acentos y direcciones.</li>
<li>Escribe el nombre exacto de la estación del maestro en <code>arqt_estaciondefinitiva</code>, o <code>SIN_COINCIDENCIA</code> si no hay una coincidencia fiable.</li>
<li>Envía un correo de aviso al terminar.</li>
</ol>
<hr>
<h2>2. Diagrama del flujo</h2>
<pre><code class="language-mermaid">flowchart TD
    A[Inicio] --&gt; B[Listar Informes ITV pendientes&lt;br/&gt;arqt_gestiondedocumentoses]
    B --&gt; C{¿Quedan registros?}
    C -- Sí --&gt; D[Leer GUID y texto de estación]
    D --&gt; E[Listar maestro de estaciones ITV&lt;br/&gt;arqt_estacionesitvs]
    E --&gt; F[Script PowerShell:&lt;br/&gt;buscar mejor coincidencia]
    F --&gt; G[Convertir JSON de salida]
    G --&gt; H[Actualizar arqt_estaciondefinitiva]
    H --&gt; C
    C -- No --&gt; I[Enviar correo de fin de proceso]
    I --&gt; J[Fin]
</code></pre>
<p>Detalle del script:</p>
<pre><code class="language-mermaid">flowchart TD
    S0[Paso 0: Expandir abreviaturas] --&gt; S1{Paso 1: ¿Coincide alguna&lt;br/&gt;regla de excepción?}
    S1 -- Sí --&gt; OUT[Resultado fijo]
    S1 -- No --&gt; S2[Paso 2: Puntuación TF-IDF + bonus&lt;br/&gt;sobre todo el maestro]
    S2 --&gt; S3{Paso 3: ¿La ganadora pasa&lt;br/&gt;la validación ITV + grupo?}
    S3 -- Sí --&gt; OUT2[Estación ganadora]
    S3 -- No --&gt; S4{¿Hay otra candidata válida&lt;br/&gt;sin empate?}
    S4 -- Sí --&gt; OUT3[Siguiente válida]
    S4 -- No --&gt; SIN[SIN_COINCIDENCIA]
    OUT --&gt; FIN[Normalizar al nombre exacto del maestro&lt;br/&gt;y devolver JSON]
    OUT2 --&gt; FIN
    OUT3 --&gt; FIN
    SIN --&gt; FIN
</code></pre>
<hr>
<h2>3. Entidades y campos de Dataverse</h2>
<h3><code>arqt_gestiondedocumentoses</code> (Gestión de documentos)</h3>

Campo | Uso en el flujo
-- | --
arqt_gestiondedocumentosid | GUID del registro a actualizar
arqt_estacion | Entrada: texto libre de la estación
arqt_estaciondefinitiva | Salida: nombre de la estación del maestro o SIN_COINCIDENCIA
arqt_estadoprocesoitv | Filtro: 478120000
arqt_tipodedocumento | Filtro: 478120001 = Informe ITV. Solo se procesa este tipo.
arqt_matricula | Se lee pero no se usa (solo en el filtro de prueba)
arqt_tipoinspeccion | Se lee pero no se usa

</body></html><!--EndFragment-->
</body>
</html># Asignación automática de estación ITV definitiva

> **Tipo:** Flujo de escritorio de Power Automate Desktop (PAD) con script PowerShell embebido  
> **Cliente / entorno:** Alquiber – `https://alquiber.crm4.dynamics.com`  
> **Ámbito:** solo documentos de tipo **Informe ITV** (`arqt_tipodedocumento = 478120001`). El resto de tipos de documento no se procesan.  
> **Objetivo:** rellenar el campo **Estación definitiva** de los documentos de tipo **Informe ITV** a partir del texto libre de la estación, buscando la estación correcta en el maestro de **Estaciones ITV**.

---

## Índice

1. [[Resumen](https://claude.ai/chat/3c40ac2a-c29d-495d-8e19-6e4a716ce077#1-resumen)](#1-resumen)
2. [[Diagrama del flujo](https://claude.ai/chat/3c40ac2a-c29d-495d-8e19-6e4a716ce077#2-diagrama-del-flujo)](#2-diagrama-del-flujo)
3. [[Entidades y campos de Dataverse](https://claude.ai/chat/3c40ac2a-c29d-495d-8e19-6e4a716ce077#3-entidades-y-campos-de-dataverse)](#3-entidades-y-campos-de-dataverse)
4. [[Conexiones utilizadas](https://claude.ai/chat/3c40ac2a-c29d-495d-8e19-6e4a716ce077#4-conexiones-utilizadas)](#4-conexiones-utilizadas)
5. [[Paso a paso del flujo PAD](https://claude.ai/chat/3c40ac2a-c29d-495d-8e19-6e4a716ce077#5-paso-a-paso-del-flujo-pad)](#5-paso-a-paso-del-flujo-pad)
6. [[Algoritmo de búsqueda (script PowerShell)](https://claude.ai/chat/3c40ac2a-c29d-495d-8e19-6e4a716ce077#6-algoritmo-de-b%C3%BAsqueda-script-powershell)](#6-algoritmo-de-búsqueda-script-powershell)
7. [[Salida del script](https://claude.ai/chat/3c40ac2a-c29d-495d-8e19-6e4a716ce077#7-salida-del-script)](#7-salida-del-script)
8. [[Mantenimiento habitual](https://claude.ai/chat/3c40ac2a-c29d-495d-8e19-6e4a716ce077#8-mantenimiento-habitual)](#8-mantenimiento-habitual)
9. [[Pruebas](https://claude.ai/chat/3c40ac2a-c29d-495d-8e19-6e4a716ce077#9-pruebas)](#9-pruebas)
10. [[Puntos de atención y mejoras propuestas](https://claude.ai/chat/3c40ac2a-c29d-495d-8e19-6e4a716ce077#10-puntos-de-atenci%C3%B3n-y-mejoras-propuestas)](#10-puntos-de-atención-y-mejoras-propuestas)

---

## 1. Resumen

En los documentos de tipo **Informe ITV** la estación llega como **texto libre** (por ejemplo, copiado de un justificante: nombre comercial, dirección, teléfono, abreviaturas…). Este flujo:

1. Recupera de Dataverse los documentos de tipo **Informe ITV** pendientes de asignar estación.
2. Para cada uno, compara el texto de `arqt_estacion` con el maestro `arqt_estacionesitvs` mediante un algoritmo de puntuación tolerante a erratas, acentos y direcciones.
3. Escribe el nombre exacto de la estación del maestro en `arqt_estaciondefinitiva`, o `SIN_COINCIDENCIA` si no hay una coincidencia fiable.
4. Envía un correo de aviso al terminar.

---

## 2. Diagrama del flujo

```mermaid
flowchart TD
    A[Inicio] --> B[Listar Informes ITV pendientes<br/>arqt_gestiondedocumentoses]
    B --> C{¿Quedan registros?}
    C -- Sí --> D[Leer GUID y texto de estación]
    D --> E[Listar maestro de estaciones ITV<br/>arqt_estacionesitvs]
    E --> F[Script PowerShell:<br/>buscar mejor coincidencia]
    F --> G[Convertir JSON de salida]
    G --> H[Actualizar arqt_estaciondefinitiva]
    H --> C
    C -- No --> I[Enviar correo de fin de proceso]
    I --> J[Fin]
```

Detalle del script:

```mermaid
flowchart TD
    S0[Paso 0: Expandir abreviaturas] --> S1{Paso 1: ¿Coincide alguna<br/>regla de excepción?}
    S1 -- Sí --> OUT[Resultado fijo]
    S1 -- No --> S2[Paso 2: Puntuación TF-IDF + bonus<br/>sobre todo el maestro]
    S2 --> S3{Paso 3: ¿La ganadora pasa<br/>la validación ITV + grupo?}
    S3 -- Sí --> OUT2[Estación ganadora]
    S3 -- No --> S4{¿Hay otra candidata válida<br/>sin empate?}
    S4 -- Sí --> OUT3[Siguiente válida]
    S4 -- No --> SIN[SIN_COINCIDENCIA]
    OUT --> FIN[Normalizar al nombre exacto del maestro<br/>y devolver JSON]
    OUT2 --> FIN
    OUT3 --> FIN
    SIN --> FIN
```

---

## 3. Entidades y campos de Dataverse

### `arqt_gestiondedocumentoses` (Gestión de documentos)

| Campo | Uso en el flujo |
|---|---|
| `arqt_gestiondedocumentosid` | GUID del registro a actualizar |
| `arqt_estacion` | **Entrada**: texto libre de la estación |
| `arqt_estaciondefinitiva` | **Salida**: nombre de la estación del maestro o `SIN_COINCIDENCIA` |
| `arqt_estadoprocesoitv` | Filtro: `478120000` |
| `arqt_tipodedocumento` | Filtro: `478120001` = **Informe ITV**. Solo se procesa este tipo. |
| `arqt_matricula` | Se lee pero no se usa (solo en el filtro de prueba) |
| `arqt_tipoinspeccion` | Se lee pero no se usa |

**Filtro OData de registros pendientes:**

```odata
arqt_estadoprocesoitv eq 478120000
and arqt_tipodedocumento eq 478120001
and arqt_estaciondefinitiva eq null
```

> ℹ️ Pendiente de documentar la etiqueta del valor `478120000` de `arqt_estadoprocesoitv` tal como aparece en Dataverse.

### `arqt_estacionesitvs` (Estaciones ITV – maestro)

| Campo | Uso |
|---|---|
| `arqt_nombre` | Nombre completo. Formato habitual: `RAZÓN SOCIAL (NOMBRE ITV)` |
| `arqt_ciudad` | Ciudad de la estación |
| `arqt_provincia` | Provincia |
| `arqt_grupoalquepertenece` | Grupo empresarial (Applus, TÜV, Itevelesa…) |
| `arqt_estacionesitvid` | GUID (Dataverse lo devuelve siempre aunque no esté en `$select`) |

El script lee siempre el **valor formateado** (`@OData.Community.Display.V1.FormattedValue`) si existe, para que funcione igual con campos de texto, de opción o de búsqueda.

---

## 4. Conexiones utilizadas

| Paso | Conexión (InternalId) | Nombre visible |
|---|---|---|
| Listar documentos | `86a1e7bd-…-1bb4e953c357` | Alquiber |
| Listar estaciones | `34c0ebe7-…-fcbaeaed5f43` | AlquiberPRod |
| Actualizar documento | `e97e661a-…-305a0d711212` | admin@congroupiberiacsp.onmicrosoft.com |
| Enviar correo (Office 365) | `9af6fb90-…-1d7f021ec6ff` | congroup@arquetix.com |

> ⚠️ Se usan **tres conexiones distintas de Dataverse** contra la misma organización. Al migrar el flujo de entorno o cambiar credenciales hay que revisar las tres.

---

## 5. Paso a paso del flujo PAD

| # | Acción | Detalle |
|---|---|---|
| 1 | `DateTime.GetCurrentDateTime` + `ConvertDateTimeToText` | Genera `fechaarchivo` (`yyyyMMdd_HHmmss`). **Actualmente no se usa.** |
| 2 | Dataverse `ListRecordsWithOrganization` | Informes ITV pendientes → `ActualizarITV` |
| 3 | *(Deshabilitada)* Dataverse `ListRecordsWithOrganization` | Igual pero filtrando una matrícula concreta (`8194MPZ`). Sirve para pruebas. |
| 4 | `LOOP FOREACH registro IN ActualizarITV['value']` | Recorre cada documento |
| 4.1 | `SET` | `GUIDDocumento`, `matricula`, `estacion`, `tipoinspeccion` |
| 4.2 | Dataverse `ListRecordsWithOrganization` | Maestro completo de estaciones → `estaciones` |
| 4.3 | `Scripting.RunPowershellScript` | Recibe `%estaciones%` y `%Estacion%`, devuelve JSON → `EstacionDefinitiva` |
| 4.4 | `Variables.ConvertJsonToCustomObject` | Extrae `estacion` del JSON |
| 4.5 | Dataverse `UpdateRecordWithOrganization` | `arqt_estaciondefinitiva = EstacionDefinitiva` |
| 5 | Office 365 `SendEmailV2` | Correo a `monica.perez@arquetix.com`: *"Proceso de carga de estaciones ITV Finalizado"* |

---

## 6. Algoritmo de búsqueda (script PowerShell)

### 6.0 Preparación del texto de entrada

**Abreviaturas** (se expanden antes de nada):

| Patrón (regex, sin distinguir mayúsculas) | Se sustituye por |
|---|---|
| `tpte` / `tpte.` | `TRANSPORTE` |
| `ponte bora` | `BORA` |
| `tambre` (si no va precedido de *santiago*) | `SANTIAGO TAMBRE` |

**Funciones auxiliares:**

| Función | Qué hace |
|---|---|
| `Normalizar` | Separa palabras pegadas (`CamelCase`, `3KM` → `3 km`), pasa a minúsculas, quita acentos, sustituye símbolos por espacios y compacta espacios. |
| `Tokens` | Palabras de ≥ 3 letras, sin *stopwords* (`itv`, `estacion`, `de`, `sl`, `calle`, `ctra`, `km`, `tel`…) y sin números puros. |
| `TokensA` | Igual que `Tokens` pero aplicando **alias de provincia**: `baleares/balears→mallorca`, `girona→gerona`, `lleida→lerida`, `ourense→orense`, `bizkaia→vizcaya`, `gipuzkoa→guipuzcoa`, `araba→alava`, `castello→castellon`, `alacant→alicante`, `corunya→coruna`. |
| `Colapsa` | Elimina letras repetidas (`RIBARROJA` ≈ `RIBAROJA`). |
| `Parecida` | Dos palabras son iguales tras `Colapsa` o se diferencian en **una sola letra** (distancia de edición ≤ 1). |
| `$patCalle` | Regex que detecta tramos de **dirección** (`C/`, `Avda.`, `Ctra.`, `Pol. Ind.`, `Camí`, `Partida`, `Dirección:`…) para restarles peso. |

### 6.1 Reglas de excepción

Si **todas** las palabras de una clave aparecen en el texto de entrada, se devuelve directamente la estación indicada, sin puntuar:

| Palabra(s) clave | Estación asignada |
|---|---|
| `ventorro` | DEKRA ITV ESPAÑA, SLU (BOADILLA DEL MONTE) |
| `acero` | GRUPO ITEVELESA, S.L.U. (VALLADOLID-SAN CRISTOBAL) |
| `olabide` | APPLUS ITEUVE EUSKADI, S.A. (SOPELA) |
| `viladeca` | TÜV Rheinland Certio, S.L.VILADECAVALLS (B03) |
| `tapiceros` | ITV JARAMA S.L. |
| `cementerio` | TUV RHEINLAND IBERICA, S.A. (NUEVA CARTAGENA) |
| `salzillo` | INSPECCIONES LA HITA, SLU (POLIGONO OESTE) |
| `oms` | SGS CONSELL (PALMA - CAN CASTILLO) |
| `arasur` | ATISAECAL (MIRANDA DEL EBRO) |
| `montehermoso` | ITEVEBASA (MONTEHERMOSO vehículos ligeros) |
| `eivissa` | ITV CONSELL D\`EIVISSA ESTACION 0703 |
| `mijas` | VERIFICACIONES INDUSTRIALES DE ANDALUCIA, S.A. (LAS LAGUNAS - MIJAS) |
| `buelna` | GRUPO ITEVELESA, S.L.U. (LOS CORRALES DEL BUELNA) |
| `montenegro` | VERIFICACIONES INDUSTRIALES DE ANDALUCIA, S.A. (HUELVA) |
| `ceao` | SUPERVISION Y CONTROL S,.A. (LUGO) |
| `alguazas` | ITV LA HITA, SL (MOLINA DEL SEGURA) |
| `cugat certio` | TUV RHEINLAND CERTIO S.L. SANT CUGAT (B22) |

> Las claves se comparan contra los tokens **normalizados** (minúsculas, sin acentos), así que deben escribirse así en el script.

### 6.2 Puntuación

Se aplica solo si ninguna excepción ha coincidido.

1. **Vocabulario del maestro.** Para cada estación se construye el conjunto de tokens de `nombre + ciudad + grupo + provincia` y se calcula en cuántas estaciones aparece cada token (`df`).
2. **Peso de cada palabra de entrada.**
   - Por posición: `2 − i/n` → las primeras palabras pesan más (de 2 hacia 1).
   - ×0,25 si la palabra forma parte de una **dirección** (detectada con `$patCalle`).
3. **Erratas.** Si una palabra de entrada (≥ 6 letras) no existe en el maestro, se buscan palabras del maestro `Parecida` (≥ 6 letras) y se les da el 80 % de su peso.
4. **Puntuación base (tipo TF-IDF):**
   `score = Σ log(total_estaciones / df(token)) × peso(token)` para los tokens de la estación presentes en la entrada. Las palabras raras puntúan más que las comunes. Estaciones con `score ≤ 0` se descartan.
5. **Bonus:**

   | Bonus | Condición |
   |---|---|
   | **+3** | La ciudad o el nombre entre paréntesis aparece como frase completa en el texto y todas sus palabras son poco frecuentes (`df ≤ 3`). |
   | **+10** | El **nombre de la ITV entre paréntesis** aparece en el texto (frase exacta, escrito junto, con letras dobles colapsadas, o todas sus partes separadas por `-` o `/`) y no coincide solo con la provincia. |
   | **+2** | Además del anterior, todas las palabras de la razón social (antes del paréntesis) aparecen en el texto. |

6. **Desempate.** Se ordena por la clave `(score, −nº de tokens de la estación, puntuación antigua)`:
   - A igual score, gana la estación con **menos** tokens (más específica).
   - Si persiste el empate, decide la **puntuación antigua**: grupo ×4, nombre ×4, ciudad ×2, provincia ×1, +10 si coinciden grupo y nombre a la vez.

### 6.3 Validación final

La ganadora solo se acepta si cumple:

**a) ITV identificada.** Alguno de estos aparece en el texto (con las mismas reglas de coincidencia del bonus +10):
- la ciudad,
- el nombre entre paréntesis,
- el nombre entre paréntesis sin la provincia inicial (p. ej. `ZARAGOZA CIUDAD DEL TRANSPORTE` → `CIUDAD DEL TRANSPORTE`),
- si no hay paréntesis, el propio nombre sin palabras genéricas ni provincia.

**y además b) o c):**

**b) Grupo identificado.** Alguna palabra propia (no genérica, no provincia) del grupo o de la razón social aparece en el texto (exacta, contenida en el texto escrito junto, o con una errata si tiene ≥ 6 letras).

Palabras genéricas ignoradas: `tuv, grupo, iberica, espana, inspeccion(es), tecnica(s), vehiculos, servicios, centro(s), sociedad, estaciones`.

**c) Sin grupo en el texto.** Se acepta solo si:
- el texto no menciona explícitamente **otro** grupo distinto, y
- el nombre de ITV usado no es la provincia, y
- ese nombre es **único** en el maestro (solo una estación con esa ciudad / paréntesis).

Si la ganadora no pasa la validación, se recorre el resto de candidatas por orden y se elige la primera válida. Si hay **varias válidas empatadas** con nombres distintos, el resultado es `SIN_COINCIDENCIA` (ambigüedad).

---

## 7. Salida del script

1. El resultado se vuelve a buscar en el maestro para devolver el **nombre exacto** (mayúsculas y tildes originales) y su GUID.
2. Se escribe un JSON con solo caracteres ASCII (los acentos se escapan como `\u00cd`, etc.) para que PAD no los corrompa:

```json
{"estacion":"APPLUS ITEUVE EUSKADI, S.A. (SOPELA)","id":"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"}
```

Sin coincidencia:

```json
{"estacion":"SIN_COINCIDENCIA","id":""}
```

> El campo `id` se calcula pero **el flujo no lo usa**: solo se guarda el nombre.

---

## 8. Mantenimiento habitual

### Una estación concreta se asigna mal o sale `SIN_COINCIDENCIA`

1. Revisar que la estación exista en el maestro con nombre, ciudad, provincia y grupo correctos. **Es la causa más común.**
2. Si el texto lleva una palabra que identifica la estación sin ambigüedad, añadir una **regla de excepción** en `$reglasExcepcion`:

   ```powershell
   'palabraclave' = 'NOMBRE EXACTO DE LA ESTACIÓN EN EL MAESTRO'
   ```

   - Clave en minúsculas y sin acentos.
   - Varias palabras separadas por espacio = deben aparecer todas.
   - El valor debe coincidir con `arqt_nombre` (acentos y mayúsculas aparte).
3. Si el problema es una abreviatura recurrente, añadirla en `$abreviaturas` (regex → texto expandido).
4. Si es una provincia en otro idioma, añadirla en `$alias`.

### Reprocesar documentos

El filtro solo toma documentos con `arqt_estaciondefinitiva` vacío. Los que quedaron como `SIN_COINCIDENCIA` **no se vuelven a procesar** hasta que se vacíe ese campo.

---

## 9. Pruebas

Para probar con un único documento:

1. Deshabilitar la acción 2 (lista de pendientes).
2. Habilitar la acción 3 y cambiar la matrícula en el filtro:

   ```odata
   arqt_tipodedocumento eq 478120001
   and arqt_estaciondefinitiva eq null
   and arqt_matricula eq '8194MPZ'
   ```

3. Ejecutar y comprobar el campo **Estación definitiva**.
4. **Volver a dejar las acciones como estaban** antes de publicar.

---

## 10. Puntos de atención y mejoras propuestas

| Punto | Impacto | Propuesta |
|---|---|---|
| El maestro de estaciones se consulta **dentro del bucle** | Una llamada a Dataverse por documento | Mover la acción 4.2 antes del `LOOP` |
| `$reglasExcepcion` es un `@{}` **no ordenado** | Si un texto cumple dos claves, no está definido cuál gana | Usar `[ordered]@{}` y poner primero las más específicas |
| `SIN_COINCIDENCIA` se escribe en el campo | Esos registros quedan fuera de futuras ejecuciones | Valorar dejar el campo vacío y marcar el error en otro campo |
| Se guarda el nombre, no el GUID | Si se renombra una estación, los registros antiguos no se actualizan | Valorar un campo de búsqueda usando `id` |
| Variables sin uso (`fechaarchivo`, `matricula`, `tipoinspeccion`) | Ruido | Eliminarlas |
| Sin control de errores | Un fallo en un registro detiene el flujo | `On block error` en el bucle y seguir con el siguiente |
| Correo final sin datos | No informa de cuántos se procesaron ni fallaron | Incluir totales y nº de `SIN_COINCIDENCIA` |
| Paginación de Dataverse | `ListRecords` devuelve como máximo 5.000 filas por página | Sin impacto hoy; tenerlo en cuenta si crece el volumen |
| Tres conexiones de Dataverse distintas | Mantenimiento y permisos más complejos | Unificar en una sola conexión de servicio |