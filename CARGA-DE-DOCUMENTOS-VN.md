# Gestión de documentos – Alquiber

> **App:** Power Apps – *Gestión de documentos*
>
> **Acceso:** [Gestión de documentos activo](https://alquiber.crm4.dynamics.com/main.aspx?appid=da07249e-e370-f111-ab0e-002248997729&pagetype=entitylist&etn=arqt_gestiondedocumentos&viewid=cad9b2f9-77fa-479a-8686-4ca5177e81fa&viewType=1039)
>
> **Carga inicial:** SharePoint – [Automatizacion Alquiber › Documents](https://congroupiberiacsp.sharepoint.com/sites/AutomatizacionAlquiber/Documentos%20compartidos/Forms/AllItems.aspx)
>
> **Análisis de documentos:** Azure Document Intelligence – recurso `Alquiber-Automatizaciones`
>
> **Flujo de proceso:** `PROCESAR DOCUMENTOS PENDIENTES VN -MASIVO`

---

## Recorrido de un documento

```mermaid
flowchart LR
    A["✂️ Separación previa<br/>por tipo y páginas"] --> B["📁 SharePoint<br/>carpeta según el tipo"]
    B --> C["🔍 Document Intelligence<br/>Power Automate por tipo"]
    C --> D["📋 Gestión de documentos<br/>Estado: Pendiente"]
    D --> E["🤖 RPA<br/>PROCESAR DOCUMENTOS PENDIENTES VN"]
    E --> F["✅ Completado / ❌ Con Error"]
```

---

## 1. Carga inicial de documentos en SharePoint

### 1.1 Separación previa de archivos

Antes de subirlos, los archivos pasan por una **separación previa**: se dividen según el **tipo de documento** y las **páginas** que le corresponden a cada uno. Así, cada archivo resultante contiene un solo tipo de documento.

### 1.2 Carpetas en SharePoint

<img width="1539" alt="sharepoint-documentos" src="https://github.com/user-attachments/assets/ea581964-2286-4be8-8be3-ec11bae2620a" />

Los documentos **VN** se **cargan en SharePoint**, en el sitio **Automatizacion Alquiber**, biblioteca **Documents** ([abrir](https://congroupiberiacsp.sharepoint.com/sites/AutomatizacionAlquiber/Documentos%20compartidos/Forms/AllItems.aspx)).

Cada documento se guarda en una **carpeta según su tipo de archivo**:

| Carpeta | Tipo de documento |
|---|---|
| `ATP` | |
| `ATP-DEV` | |
| `CERTIFICADO DIELECTRICO` | |
| `COC` | |
| `FACTURAS ITV` | |
| `FICHA` | |
| `FICHA DEV` | |
| `ITV` | |
| `NUEVAS` | |
| `NUEVAS5` | |

> ⚠️ Guarda cada archivo en la carpeta de su tipo. Si se deja en otra carpeta, no se procesará como ese tipo de documento.

---

## 2. Análisis con Document Intelligence
<img width="1653"  alt="image" src="https://github.com/user-attachments/assets/40de5de3-d54b-4a50-8899-ba08737a839b" />



Los documentos se leen con **Azure Document Intelligence** (recurso `Alquiber-Automatizaciones`). Hay un **proyecto (modelo) por cada tipo de documento**, y cada uno tiene su **flujo de Power Automate asociado**, que envía el documento al modelo y guarda los datos extraídos.

| Proyecto Document Intelligence | Tipo de documento | Flujo de Power Automate |
|---|---|---|
| `LectorFacturasITV_Alquiber` | Facturas ITV | |
| `LectorFichaTecnicaVO` | Ficha técnica VO | |
| `LectorPermisoCirculacion` | Permiso de circulación | |
| `LectorManualCE` | | |
| `LectorDielectrico` | Certificado dieléctrico | |

---

## 3. Vista Gestión de documentos

<img width="100%" alt="vista-gestion-documentos" src="https://github.com/user-attachments/assets/a4fcf92d-6db8-46db-9ccb-fffebc95a0de" />

En esta vista se cargan **todos los documentos** de los vehículos. Por cada documento se ve, entre otros datos, la matrícula, el VIN, el tipo de documento, el **Estado de registro** (*Pendiente*, *Completado*, *Con Error*) y la columna **Información**, con el resultado del proceso.

### Tipos de documento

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

## 4. Flujo PROCESAR DOCUMENTOS PENDIENTES VN -MASIVO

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

---

## 5. Documentos con error: cómo reprocesarlos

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

> ⚠️ **COC con error:** es normal encontrar documentos **COC** con error cuando el vehículo **aún no está matriculado**. En ese caso el usuario solo tiene que cambiarlos a **Pendiente**.