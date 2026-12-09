# Generación de albaranes ITV – Alquiber

> **App:** Power Apps – *Gestión de documentos ITV - Albaranes*
>
> **Acceso:** [ITV - Albaranes](https://alquiber.crm4.dynamics.com/main.aspx?appid=c14f90c6-69d8-f111-84ea-002248a422bc&pagetype=entitylist&etn=arqt_gestiondedocumentos&viewid=8e196815-92d0-f111-a05d-7c1e5235da71&viewType=1039)
>
> **Automatización (RPA):** `ALQUIBER-GENERACION ALBARAN`
>
> **Dónde se crea el albarán:** OpenERP
>
> **Páginas relacionadas:** [CARGA DE DOCUMENTOS VN](https://github.com/Arquetix-Consulting/Alquiber/wiki/CARGA-DE-DOCUMENTOS-VN) · [RPA ACTUALIZAR ITV INFORME](https://github.com/Arquetix-Consulting/Alquiber/wiki/RPA-ACTUALIZAR-ITV-INFORME)

---

## 1. ¿Para qué sirve?

Este proceso **crea automáticamente en OpenERP el albarán de cada ITV** realizada a un vehículo. Ese albarán es el que después pasa a **facturación**.

Es la **última parte** de un proceso más grande:

```mermaid
flowchart LR
    A["📄 1. Carga de documentos<br/>Se sube el Informe ITV"] --> B["🤖 2. Automatización de documentos<br/>Lee el informe"]
    B --> C["📍 3. Automatización de estaciones<br/>Asigna la estación ITV"]
    C --> D["👀 4. Revisión<br/>El usuario comprueba la estación"]
    D --> E["🧾 5. Generación de albaranes<br/>(esta página)"]
    E --> F["💶 6. Facturación"]
```

---

## 2. ¿Qué tiene que cumplir un informe para generar albarán?

Un Informe ITV solo genera albarán si cumple **todo** esto:

| ✔ | Condición | ¿Quién lo hace? |
|:---:|---|---|
| 1 | El informe ya está **procesado** en Gestión de documentos | Automatización de documentos |
| 2 | Tiene la **Estación Definitiva** rellena | Automatización de estaciones |
| 3 | **¿Generar Albarán?** = *Sí* | Usuario / sistema |
| 4 | **Estado** = *Pendiente* | Usuario / sistema |

---

## 3. La pantalla: ITV - Albaranes
<img width="1644" height="898" alt="albaranes-vista-itv-albaranes" src="https://github.com/user-attachments/assets/6aa8d2ad-29af-46df-90fb-b03da21f8c3a" />



En esta pantalla se ven todos los Informes ITV que van a generar albarán y cómo ha terminado cada uno.

| Columna | Qué significa |
|---|---|
| **¿Generar Albarán?** | *Yes* = este informe tiene que generar albarán |
| **Estado** | *Pendiente* (por hacer) · *Completado* (hecho) · *Error* (algo ha fallado) |
| **Estado Albarán** | El resultado en texto: albarán creado o el motivo del error |
| **Estación** | La estación tal como viene escrita en el informe |
| **Estación Definitiva** | La estación oficial con la que se va a crear el albarán |
| **Matrícula / Fecha / Tipo de inspección** | Datos de la ITV |

---

## 4. ⚠️ Antes de nada: revisar las estaciones

📷 ARRASTRA AQUÍ: albaranes-estacion-definitiva.png
<img width="892" height="748" alt="albaranes-estacion-definitiva" src="https://github.com/user-attachments/assets/94829b74-32a7-4308-b445-80962a2f4415" />


**Es un proceso delicado:** lo que se genera aquí acaba en **facturación**.

Antes de que se ejecute la automatización, revisa siempre:

1. Compara la columna **Estación** (lo que pone el informe) con la **Estación Definitiva** (la que se va a usar).
2. Comprueba que sean **la misma estación**.
3. Si pone **`SIN_COINCIDENCIA`**, el sistema no ha encontrado la estación: hay que **corregirla a mano** antes de generar el albarán.

---

## 5. ¿Cuándo se ejecuta?

| | |
|---|---|
| **Frecuencia** | Dos veces al día. **Por ahora, solo a las 13:00 h** |
| **Qué procesa** | Todos los informes en **Pendiente** con **¿Generar Albarán? = Sí** |
| **Cómo** | Power Automate lanza la automatización **una vez por cada informe** |

---

## 6. ¿Qué hace la automatización? (paso a paso)

```mermaid
flowchart TD
    S([Inicio]) --> P1["1️⃣ Prepara el ordenador<br/>Cierra navegadores abiertos"]
    P1 --> P2["2️⃣ Carga la configuración<br/>y la contraseña segura"]
    P2 --> P3["3️⃣ Entra en OpenERP"]
    P3 --> P4["4️⃣ Lee el informe ITV"]
    P4 --> V1{"¿Ya existe<br/>el albarán?"}
    V1 -- Sí --> E1["❌ ERROR: Albarán ya existe<br/>(es normal)"]
    V1 -- No --> V2{"¿El vehículo existe<br/>en OpenERP?"}
    V2 -- No --> E2["❌ ERROR: No existen registros<br/>en Gestión ITV Realizada"]
    V2 -- Sí --> P5["5️⃣ Abre la ficha del vehículo<br/>y pulsa «Generar ITV»"]
    P5 --> P6["6️⃣ Rellena los datos de la ITV"]
    P6 --> V3{"¿Están todos<br/>los datos?"}
    V3 -- No --> E3["❌ Error: faltan campos"]
    V3 -- Sí --> P7["7️⃣ Guarda"]
    P7 --> V4{"¿Se ha guardado?"}
    V4 -- No --> E4["❌ Error: No se ha guardado"]
    V4 -- Sí --> OK["✅ PROCESO COMPLETADO:<br/>ALBARAN CREADO<br/>+ correo de aviso"]
```

### 1️⃣ Prepara el ordenador
Cierra cualquier navegador Chrome que haya quedado abierto de otra ejecución, para empezar limpio.

### 2️⃣ Carga la configuración
- Elige el entorno: **Producción** (`erp.alquiber.com.es`) o **Pruebas** (`erp02.alquiber.com.es`). Ahora está en **Producción**.
- Obtiene la **contraseña de OpenERP** de forma segura desde **Azure Key Vault**. Si no la consigue, la automatización se detiene.

### 3️⃣ Entra en OpenERP
1. Abre Chrome sin caché ni cookies.
2. Pasa la **primera ventana de acceso** al servidor (usuario y contraseña).
3. Rellena el **login de OpenERP**: base de datos, usuario y contraseña.

### 4️⃣ Lee el informe ITV y hace comprobaciones
Lee del sistema los datos del informe: matrícula, VIN, fecha de inspección, fecha de próxima inspección, resultado, kilómetros, tasa, tipo de inspección y estación definitiva.

Después comprueba dos cosas:

| Comprobación | Si falla… |
|---|---|
| **¿Ya existe esta ITV?** (misma matrícula, fecha, resultado y estación) | `ERROR: Albarán ya existe…` → **Es normal**: la automatización evita crear albaranes duplicados. |
| **¿Está el vehículo en OpenERP?** (en *Gestión ITV* o en *Gestión ITV Realizadas*) | `ERROR: NO Existen registros en Gestion ITV Realizada` → hay que revisar el vehículo en OpenERP. |

> Si el informe no trae fecha de próxima inspección, la coge de la ficha del vehículo en OpenERP.

### 5️⃣ Abre la ficha del vehículo en OpenERP
Va a **Gestión I.T.V.** (o a **Gestión I.T.V. Realizadas** si no está en la primera), abre la ficha del vehículo y pulsa **«Generar ITV»**.

### 6️⃣ Rellena el formulario «Generar ITV»

| Campo en OpenERP | Qué pone la automatización |
|---|---|
| Tipo de ITV | El tipo de inspección del informe |
| Fecha ITV | La fecha de inspección |
| Estado | El resultado de la inspección |
| Fecha próxima ITV | La fecha de la próxima inspección |
| Kilómetros | **El mayor** entre los km del informe y los km que ya tiene el vehículo |
| Estación ITV | La **Estación Definitiva** |
| Tasa | El importe de la tasa |

Antes de guardar, comprueba que estén todos los datos obligatorios: fechas, estado, estación y kilómetros. Si falta alguno, no guarda y lo indica en el error.

### 7️⃣ Guarda y avisa
- Pulsa **Aceptar** en OpenERP.
- Si todo va bien:
  - Estado → **Completado**
  - Estado Albarán → **`PROCESO COMPLETADO: ALBARAN CREADO`**
  - Se envía un correo *«Albaran Creado»* con la matrícula.
- El albarán ya se puede **revisar en OpenERP**.

---

## 7. Errores: qué significan y qué hacer

| Mensaje en «Estado Albarán» | Qué significa | Qué hacer |
|---|---|---|
| `PROCESO COMPLETADO: ALBARAN CREADO` | ✅ Todo bien | Nada. Revisar en OpenERP si se quiere. |
| `ERROR: Albarán ya existe…` | El albarán ya estaba creado | **Nada. Es normal.** |
| `ERROR: UN CONTROL DE LA PAGINA NO HA SIDO CARGADO- FAVOR REENVIAR` | OpenERP iba lento y la página no cargó | Poner el informe en **Pendiente** para que se reintente. |
| `ERROR: NO Existen registros en Gestion ITV Realizada` | El vehículo no tiene ficha de ITV en OpenERP | Revisar el vehículo en OpenERP y después poner en **Pendiente**. |
| `Error: no se puede generar el albaran faltan: …` | Falta algún dato del informe (fecha, estado, estación o km) | Completar el dato que se indica y poner en **Pendiente**. |
| `Error: No se ha guardado correctamente.` | OpenERP no guardó el albarán | Revisar en OpenERP y poner en **Pendiente**. |

### Cómo volver a lanzar un informe con error
1. Corregir lo que indique el mensaje (si hace falta).
2. Cambiar el **Estado** del informe a **Pendiente** y guardar.
3. Se procesará en la **siguiente ejecución** (13:00 h).

---

## 8. Anexo técnico

> Esta parte es para el equipo técnico que mantiene la automatización.

### Partes de la automatización

| Parte (subflujo) | Qué hace |
|---|---|
| **Main** | Orden general: cierra Chrome → Variables → Logeo → LeerArchivoDataverseMatricula → CrearAlbaran → cierra el navegador |
| **Variables** | URL, entorno, base de datos y usuarios. La contraseña de OpenERP se lee del Key Vault (`C:\keyvaultserailizer`, secreto `open-erp`) |
| **Logeo** | Abre Chrome y entra en OpenERP (acceso al servidor + login) |
| **LeerArchivoDataverseMatricula** | Lee el informe por su GUID, comprueba duplicados y busca la ficha del vehículo |
| **CrearAlbaran** | Rellena y guarda el formulario «Generar ITV» en OpenERP |
| **EsperarControl** | Espera a que cargue cada pantalla de OpenERP (máx. ≈100 s); si no carga, da el error *«UN CONTROL DE LA PAGINA NO HA SIDO CARGADO»* |

### Tablas de Dataverse que usa

| Tabla | Para qué |
|---|---|
| Gestión de documentos (`arqt_gestiondedocumentoses`) | Leer el informe y guardar el resultado |
| ITVS (`arqt_itvs`) | Comprobar si la ITV ya existe (solo en Producción) |
| Gestión ITVS (`arqt_gestionitvs`) | Buscar la ficha de ITV del vehículo |
| Gestión ITV Realizadas (`arqt_gestionitvrealizadases`) | Buscar la ficha si no está en Gestión ITVS |

### Valores del campo Estado (`arqt_estadoprocesoitv`)

| Valor | Estado |
|---|---|
| `478120000` | Pendiente |
| `478120001` | Error |
| `478120002` | Completado |

### Mejoras pendientes

| Punto | Riesgo | Propuesta |
|---|---|---|
| Cuando OpenERP muestra un aviso al guardar, la automatización lo marca como **Completado** aunque no haya guardado | Albarán no creado pero marcado como hecho | Corregir la comprobación de «BLOQUEO» en CrearAlbaran |
| La estación se elige por **«contiene»** en el desplegable | Podría elegir una estación parecida | Buscar la coincidencia exacta |
| El login no comprueba que haya entrado bien | Un fallo de acceso aparece como «control no cargado» | Comprobar un elemento de la pantalla tras entrar |
| Si no encuentra el informe por GUID, sigue adelante | Ejecución con datos vacíos | Marcarlo como error y terminar |
| La contraseña de acceso al servidor (`Pass`) está escrita en la automatización | Seguridad | Moverla al Key Vault |