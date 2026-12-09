# Gestión de documentos – Alquiber

> **App:** Power Apps – *Gestión de documentos*
>
> **Acceso:** [Gestión de documentos activo](https://alquiber.crm4.dynamics.com/main.aspx?appid=da07249e-e370-f111-ab0e-002248997729&pagetype=entitylist&etn=arqt_gestiondedocumentos&viewid=cad9b2f9-77fa-479a-8686-4ca5177e81fa&viewType=1039)
>
> **Flujo de reproceso:** `PROCESAR DOCUMENTOS PENDIENTES VN -MASIVO`

---

## 1. Vista Gestión de documentos

<img width="100%" alt="vista-gestion-documentos" src="https://github.com/user-attachments/assets/a4fcf92d-6db8-46db-9ccb-fffebc95a0de" />

En esta vista se cargan **todos los documentos** de los vehículos. Por cada documento se ve, entre otros datos, la matrícula, el VIN, el tipo de documento, el **Estado de registro** (*Pendiente*, *Completado*, *Con Error*) y la columna **Información**, con el resultado del proceso.

## 2. Tipos de documento

<img width="477" height="565" alt="tipos-documento" src="https://github.com/user-attachments/assets/f5025d79-06da-430b-9fc4-c8c35a93ea8c" />

Se cargan todos los tipos de documento, entre ellos:

- COC
- Informe ITV
- Permiso de circulación
- Ficha técnica
- Certificado de conformidad
- Certificado de aislamiento
- ATP
- Ficha de características
- Revisiones periódicas
- Ficha Técnica y Permiso de circulación

---

## 3. Documentos con error: cómo reprocesarlos

Cuando un documento no se procesa bien, queda con **Estado de registro = Con Error** y el motivo aparece en **Información**. Por ejemplo:

<img width="1433" height="310" alt="error-control-pagina" src="https://github.com/user-attachments/assets/a843fa59-1c68-4627-9110-467574076e1e" />

> `ERROR: UN CONTROL DE LA PAGINA NO HA SIDO CARGADO - FAVOR REENVIAR`

Este error significa que la página no terminó de cargar mientras el robot procesaba el documento. El documento en sí está bien; solo hay que **volver a enviarlo**.

### Pasos

1. Abrir la vista [Gestión de documentos activo](https://alquiber.crm4.dynamics.com/main.aspx?appid=da07249e-e370-f111-ab0e-002248997729&pagetype=entitylist&etn=arqt_gestiondedocumentos&viewid=cad9b2f9-77fa-479a-8686-4ca5177e81fa&viewType=1039).
2. Filtrar **Estado de registro = Con Error** para localizar los documentos con este error.
3. Cambiar el **Estado de registro** de esos documentos a **Pendiente** y guardar.
4. Ir a Power Automate y ejecutar el flujo **PROCESAR DOCUMENTOS PENDIENTES VN -MASIVO** (botón ▷ *Ejecutar*).

   <img width="1295" height="69" alt="flujo-procesar-pendientes" src="https://github.com/user-attachments/assets/5705641b-ec29-4a62-8069-28854f9c8ecb" />

5. Al terminar, comprobar en la vista que los documentos han pasado a **Completado**. Si vuelven a quedar **Con Error**, revisar el mensaje de la columna **Información**.

> ℹ️ El flujo está **programado** (*Scheduled*), así que los documentos en *Pendiente* también se procesarán en su siguiente ejecución automática. Ejecutarlo a mano solo sirve para no tener que esperar. Se puede encontrar COC con error pero es porque los vehículos aun no están matriculados, el usuario los cambia solo a pendiente.


# Gestión de documentos – Alquiber

> **App:** Power Apps – *Gestión de documentos*
>
> **Acceso:** [Gestión de documentos activo](https://alquiber.crm4.dynamics.com/main.aspx?appid=da07249e-e370-f111-ab0e-002248997729&pagetype=entitylist&etn=arqt_gestiondedocumentos&viewid=cad9b2f9-77fa-479a-8686-4ca5177e81fa&viewType=1039)
>
> **Flujo de proceso:** `PROCESAR DOCUMENTOS PENDIENTES VN -MASIVO`

---

## 1. Vista Gestión de documentos

<img width="100%" alt="vista-gestion-documentos" src="https://github.com/user-attachments/assets/a4fcf92d-6db8-46db-9ccb-fffebc95a0de" />

En esta vista se cargan **todos los documentos** de los vehículos. Por cada documento se ve, entre otros datos, la matrícula, el VIN, el tipo de documento, el **Estado de registro** (*Pendiente*, *Completado*, *Con Error*) y la columna **Información**, con el resultado del proceso.

## 2. Tipos de documento

<img width="477" alt="tipos-documento" src="https://github.com/user-attachments/assets/f5025d79-06da-430b-9fc4-c8c35a93ea8c" />

Se cargan todos los tipos de documento, entre ellos:

- COC
- Informe ITV
- Permiso de circulación
- Ficha técnica
- Certificado de conformidad
- Certificado de aislamiento
- ATP
- Ficha de características
- Revisiones periódicas
- Ficha Técnica y Permiso de circulación

---

## 3. Flujo PROCESAR DOCUMENTOS PENDIENTES VN -MASIVO

<img width="100%" alt="flujo-procesar-pendientes" src="https://github.com/user-attachments/assets/5705641b-ec29-4a62-8069-28854f9c8ecb" />

Es el flujo de nube de Power Automate que procesa los documentos en estado **Pendiente**. No hace el trabajo él mismo: **llama a dos RPA** (flujos de escritorio), uno detrás de otro.

```mermaid
flowchart LR
    A["⏰ Programación<br/>L-V · 9, 10, 11, 13 y 15 h"] --> B["🤖 RPA 1<br/>ALQUIBER-AGREGAR-ARCHIVOS-VN-MASIVO<br/><i>Procesar documentos VN</i>"]
    B -- "Termina bien o con error" --> C["🤖 RPA 2<br/>ACTUALIZAR ESTACIONES ITV EN INFORME"]
```

### Cuándo se ejecuta

| | |
|---|---|
| **Días** | Lunes a viernes |
| **Horas** | 09:00 · 10:00 · 11:00 · 13:00 · 15:00 |
| **Zona horaria** | Madrid (*Romance Standard Time*) |

### Qué hace

| Paso | RPA que ejecuta | Qué hace | Modo |
|:---:|---|---|---|
| **1** | `ALQUIBER-AGREGAR-ARCHIVOS-VN-MASIVO` | **Procesar documentos VN**: procesa los documentos *Pendientes* de vehículos nuevos y deja cada uno en *Completado* o *Con Error*. | Desatendido |
| **2** | `ACTUALIZAR ESTACIONES ITV EN INFORME` | Rellena la **Estación definitiva** de los Informes ITV. | Desatendido |

> ℹ️ El paso 2 se ejecuta **siempre**, tanto si el paso 1 termina bien como si falla.

> 📘 El RPA **Actualizar estaciones ITV en informe** está documentado aquí: [RPA ACTUALIZAR ITV INFORME](https://github.com/Arquetix-Consulting/Alquiber/wiki/RPA-ACTUALIZAR-ITV-INFORME)

---

## 4. Documentos con error: cómo reprocesarlos

Cuando un documento no se procesa bien, queda con **Estado de registro = Con Error** y el motivo aparece en **Información**. Por ejemplo:

<img width="100%" alt="error-control-pagina" src="https://github.com/user-attachments/assets/a843fa59-1c68-4627-9110-467574076e1e" />

> `ERROR: UN CONTROL DE LA PAGINA NO HA SIDO CARGADO - FAVOR REENVIAR`

Este error significa que la página no terminó de cargar mientras el robot procesaba el documento. El documento en sí está bien; solo hay que **volver a enviarlo**.

### Pasos

1. Abrir la vista [Gestión de documentos activo](https://alquiber.crm4.dynamics.com/main.aspx?appid=da07249e-e370-f111-ab0e-002248997729&pagetype=entitylist&etn=arqt_gestiondedocumentos&viewid=cad9b2f9-77fa-479a-8686-4ca5177e81fa&viewType=1039).
2. Filtrar **Estado de registro = Con Error** para localizar los documentos con este error.
3. Cambiar el **Estado de registro** de esos documentos a **Pendiente** y guardar.
4. Esperar a la siguiente ejecución programada del flujo **PROCESAR DOCUMENTOS PENDIENTES VN -MASIVO**, o ejecutarlo a mano desde Power Automate (botón ▷ *Ejecutar*) para no esperar.
5. Al terminar, comprobar en la vista que los documentos han pasado a **Completado**. Si vuelven a quedar **Con Error**, revisar el mensaje de la columna **Información**.

## 3. Flujo PROCESAR DOCUMENTOS PENDIENTES VN -MASIVO

<img width="100%" alt="flujo-procesar-pendientes" src="https://github.com/user-attachments/assets/5705641b-ec29-4a62-8069-28854f9c8ecb" />

Es el flujo de nube de Power Automate que procesa los documentos en estado **Pendiente**. No hace el trabajo él mismo: **llama a dos RPA** (flujos de escritorio), uno detrás de otro.

```mermaid
flowchart LR
    A["⏰ Programación<br/>L-V · 9, 10, 11, 13 y 15 h"] --> B["🤖 RPA 1<br/>ALQUIBER-AGREGAR-ARCHIVOS-VN-MASIVO<br/><i>Procesar documentos VN</i>"]
    B -- "Termina bien o con error" --> C["🤖 RPA 2<br/>ACTUALIZAR ESTACIONES ITV EN INFORME"]
```

### Cuándo se ejecuta

| | |
|---|---|
| **Días** | Lunes a viernes |
| **Horas** | 09:00 · 10:00 · 11:00 · 13:00 · 15:00 |
| **Zona horaria** | Madrid (*Romance Standard Time*) |

### Qué hace

| Paso | RPA que ejecuta | Qué hace | Modo |
|:---:|---|---|---|
| **1** | `ALQUIBER-AGREGAR-ARCHIVOS-VN-MASIVO` | **Procesar documentos VN**: procesa los documentos *Pendientes* de vehículos nuevos y deja cada uno en *Completado* o *Con Error*. | Desatendido |
| **2** | `ACTUALIZAR ESTACIONES ITV EN INFORME` | Rellena la **Estación definitiva** de los Informes ITV. | Desatendido |

> ℹ️ El paso 2 se ejecuta **siempre**, tanto si el paso 1 termina bien como si falla.

📘 **Documentación del RPA 2:** [RPA ACTUALIZAR ITV INFORME](https://github.com/Arquetix-Consulting/Alquiber/wiki/RPA-ACTUALIZAR-ITV-INFORME)