# Gestión de documentos VO – Alquiber

> **App:** Power Apps – *Gestión de documentos VO*
>
> **Acceso:** [Active Gestion de documentos VO](https://alquiber.crm4.dynamics.com/main.aspx?appid=ce7ef927-2cb7-f111-aaad-000d3ab16390&pagetype=entitylist&etn=arqt_gestiondedocumentosvo&viewid=9e28ea00-78d8-4ce5-9a8b-7c29f9d07b0b)
>
> **Flujo de proceso:** `PROCESAR DOCUMENTOS PENDIENTES- VO-MASIVO`

Funciona igual que [Gestión de documentos (VN)](https://github.com/Arquetix-Consulting/Alquiber/wiki/CARGA-DE-DOCUMENTOS-VN), pero para **vehículos de ocasión (VO)**.

---

## 1. Vista Gestión de documentos VO
<img width="1679" height="954" alt="vo-vista-gestion-documentos" src="https://github.com/user-attachments/assets/8a438bc6-4bd6-4cd9-86d5-3bf09903d2f7" />



En esta app se cargan los documentos de los vehículos **VO** (por ejemplo, el *Permiso de circulación*). Por cada documento se ve, entre otros datos, el código, la matrícula, el tipo de documento, el **Estado de registro** (*Pendiente*, *Completado*, *Con Error*), la columna **Información**, con el resultado del proceso, el VIN, el nombre del archivo y la marca.

---

## 2. Flujo PROCESAR DOCUMENTOS PENDIENTES- VO-MASIVO


<img width="995" height="123" alt="vo-flujo-procesar-pendientes" src="https://github.com/user-attachments/assets/0f8bb028-3a83-4a23-8da9-ecdd6db3e857" />


Es el flujo de nube de Power Automate que procesa los documentos en estado **Pendiente**. Llama a **un RPA** (flujo de escritorio).

```mermaid
flowchart LR
    A["⏰ Programación<br/>L-V · 8 y 16 h"] --> B["🤖 RPA<br/>ALQUIBER-AGREGAR-ARCHIVOS-VO-MASIVO<br/><i>Procesar documentos VO</i>"]
```

### Cuándo se ejecuta

| | |
|---|---|
| **Días** | Lunes a viernes |
| **Horas** | 08:00 · 16:00 |
| **Zona horaria** | Madrid (*Romance Standard Time*) |

### Qué hace

| RPA que ejecuta | Qué hace | Modo |
|---|---|---|
| `ALQUIBER-AGREGAR-ARCHIVOS-VO-MASIVO` | **Procesar documentos VO**: procesa los documentos *Pendientes* de vehículos VO y deja cada uno en *Completado* o *Con Error*. | Desatendido |

> ℹ️ El RPA recibe como parámetro `PassERP` el valor de la variable de entorno **Alquiber_Prod** (`arqt_Alquiber_Prod`).

---

## 3. Documentos con error

Los errores en VO son **menos frecuentes** que en VN. Si queda algún documento **Con Error**:

1. Abrir la vista [Active Gestion de documentos VO](https://alquiber.crm4.dynamics.com/main.aspx?appid=ce7ef927-2cb7-f111-aaad-000d3ab16390&pagetype=entitylist&etn=arqt_gestiondedocumentosvo&viewid=9e28ea00-78d8-4ce5-9a8b-7c29f9d07b0b).
2. Filtrar **Estado de registro = Con Error**.
3. Seleccionar el documento y cambiar el **Estado de registro** a **Pendiente**. Guardar.
4. **Esperar a la siguiente ejecución** del flujo (08:00 o 16:00). El RPA lo volverá a procesar.
5. Comprobar que el documento ha pasado a **Completado**. Si vuelve a quedar **Con Error**, revisar el mensaje de la columna **Información**.