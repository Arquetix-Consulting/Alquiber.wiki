# RPA Actualizar ITV Informe

## Dónde ver el resultado

Una vez terminado el proceso de carga de documentos, las ITV actualizadas se pueden consultar en la aplicación **Automatizacion Alquiber Facturas ITV** (Power Apps), en el menú **ITV → ITV-Albaranes**, vista **ITV- Albaranes**.

En las columnas marcadas en la imagen se ve:
- **Estación**: el texto original de la estación, tal como llegó en el documento.
- **Estacion Definitiva**: la estación del maestro que ha asignado el RPA (o `SIN_COINCIDENCIA` si no encontró una con seguridad).

<img width="800" alt="Vista ITV Albaranes" src="https://github.com/user-attachments/assets/84714abe-f71e-46a9-80f1-0b6fa066916d" />

---

## Qué hace

Este RPA (flujo de Power Automate Desktop) rellena automáticamente el campo **Estación definitiva** de los documentos de tipo **Informe ITV** en Dataverse (Alquiber).

En esos documentos, la estación ITV llega escrita a mano o copiada de un justificante, con abreviaturas, direcciones y erratas. El RPA lee ese texto, lo compara con el maestro de **Estaciones ITV** y guarda el nombre exacto de la estación correcta. Si no encuentra una estación con seguridad, escribe `SIN_COINCIDENCIA`.

Al terminar, envía un correo avisando de que el proceso ha finalizado.

## Maestro de estaciones ITV

La **Estación definitiva** sale del cruce entre dos datos:

| Origen | Dónde está | Qué aporta |
|---|---|---|
| Campo **Estación** del documento | **ITV → ITV-Albaranes** | El texto libre de la estación, tal como llegó |
| **Maestro de estaciones ITV** | **Configuración → Estaciones ITVS**, vista **Active Estaciones ITVS** | La lista oficial de estaciones: Referencia, Nombre, Ciudad, Provincia y Grupo al que pertenece |

El RPA compara el texto del campo **Estación** con todas las estaciones del maestro y escribe en **Estacion Definitiva** el **Nombre** exacto de la que mejor coincide.

<img width="800" alt="Maestro Estaciones ITVS" src="https://github.com/user-attachments/assets/d23b9fc2-1c9b-4e91-a74b-0b81cf993381" />

> 💡 Cuanto más completo esté el maestro, mejor funciona la búsqueda. Rellenar la **Ciudad** en las estaciones donde está vacía mejora el acierto.

## Diagrama del flujo

<img width="400" alt="Flujo RPA ITV" src="https://github.com/user-attachments/assets/78f7293b-b204-42e8-ae47-fa912cb6ddc7" />

> ⚠️ **Importante:** el único paso que se puede modificar es el **Script PowerShell** (búsqueda de la estación), marcado en verde en el diagrama. El resto del flujo (lectura de documentos, carga del maestro, guardado y correo) **no se debe alterar**.

## Cómo decide la estación

1. **Limpia el texto**: quita acentos, símbolos y direcciones, y amplía abreviaturas (por ejemplo, `TPTE` → `TRANSPORTE`).
2. **Reglas fijas**: si el texto contiene ciertas palabras clave (por ejemplo, `ventorro`, `olabide`, `mijas`), asigna directamente la estación asociada.
3. **Puntuación**: si no hay regla fija, puntúa todas las estaciones del maestro según las palabras que coinciden. Las palabras poco habituales pesan más y se toleran erratas de una letra.
4. **Validación**: la estación ganadora solo se acepta si el texto identifica claramente la ITV (ciudad o nombre) y el grupo (Applus, TÜV, Itevelesa…), o si ese nombre es único. Si hay dudas o empate, el resultado es `SIN_COINCIDENCIA`.

## Si una estación sale mal o sale SIN_COINCIDENCIA

- Revisar que la estación exista en el maestro (**Configuración → Estaciones ITVS**) con nombre, ciudad, provincia y grupo correctos (es la causa más común).
- Si hay una palabra que identifica siempre a esa estación, añadirla como regla fija en el script (`$reglasExcepcion`). Los cambios se hacen **solo dentro del script PowerShell**, añadiendo líneas sin modificar ni borrar las reglas que ya existen.
- Para volver a procesar un documento, vaciar su campo **Estación definitiva**: el RPA solo procesa los que están vacíos.

[ActualizarITV.ps1](https://github.com/Arquetix-Consulting/Alquiber/blob/0921a57f43672550d824204578c08ce47c2ef786/ActualizarITV.ps1)