# 🟦 EQUIPO COPILOT · Paso a paso

**Van a construir un agente en Microsoft 365 Copilot.** No se escribe código. Son 6 pasos y toman unos 22 minutos.

> **Antes de empezar, tengan a mano:**
> - La carpeta que descomprimieron (entren a `clase-6`)
> - La Ficha del Agente con las casillas 5 y 6 llenas
> - Su cuenta de la empresa, con sesión iniciada

---

## Paso 1 · Abrir el lugar donde se crean los agentes

Tienen dos formas de llegar. Cualquiera sirve, elijan la que les acomode:

**Opción A — desde el navegador**
1. Abran su navegador (Edge o Chrome).
2. Vayan a **`microsoft365.com/chat`**
3. Si les pide iniciar sesión, entren con su cuenta de la empresa.

**Opción B — desde Teams**
1. Abran **Microsoft Teams** (la aplicación de escritorio, no el celular).
2. En la barra lateral izquierda busquen **Copilot**.

> ⚠️ **Esto no funciona en el celular.** Agent Builder solo está disponible en computador. Si están en el teléfono, pásenle el trabajo a alguien de la mesa que tenga notebook.

Ya adentro, busquen en el panel lateral la sección de **agentes** y hagan clic en **Crear agente** (en inglés: *Create agent*).

---

## Paso 2 · Elegir la pestaña correcta

Cuando se abre el creador de agentes, van a ver **dos pestañas** arriba:

| Pestaña | Qué hace | ¿La usamos? |
|---|---|---|
| **Describir** (*Describe*) | Le explicas el agente conversando y él lo arma solo | ❌ **NO** |
| **Configurar** (*Configure*) | Llenas los campos tú mismo, uno por uno | ✅ **SÍ** |

👉 **Hagan clic en `Configurar`.**

> **¿Por qué no la conversacional, si parece más fácil?** Porque los campos de *Configurar* son exactamente las casillas de su Ficha. Uno por uno. Lo que escribieron en papel se copia y se pega. Si usan la conversacional, el agente inventa sus propias reglas y ustedes pierden el control de las restricciones — que es justo lo que estamos aprendiendo hoy.

---

## Paso 3 · Nombre y descripción

Van a ver dos campos de texto arriba.

**En `Nombre` escriban:**

```
Órdenes de Trabajo · Mantenimiento
```

**En `Descripción` escriban:**

```
Convierte la solicitud de una falla en la Orden de Trabajo publicable, siguiendo
el formato estándar de OT y la política de mantenimiento de la planta.
```

Eso es todo. No se compliquen: la descripción es para que la gente sepa qué hace el agente cuando lo vea en la lista.

---

## Paso 4 · Instrucciones ⬅️ **este es el paso importante**

Este es el corazón del agente. Acá va todo el criterio.

1. Busquen el campo grande que dice **`Instrucciones`** (*Instructions*).
2. Abran el archivo **[`INSTRUCCIONES-PARA-PEGAR.txt`](INSTRUCCIONES-PARA-PEGAR.txt)** que está en esta misma carpeta.
3. **Seleccionen todo** el contenido de ese archivo (`Ctrl + A` en Windows, `Cmd + A` en Mac) y **cópienlo** (`Ctrl + C` / `Cmd + C`).
4. **Péguenlo** en el campo Instrucciones (`Ctrl + V` / `Cmd + V`).

### Y ahora lo que de verdad les toca hacer

El texto que pegaron tiene una sección que dice **`REGLAS INNEGOCIABLES`**. Ahí están las restricciones base.

👉 **Comparen esa sección con la casilla 6 de su Ficha.** Si su equipo escribió una restricción que no está en el texto, **agréguenla**. Si escribieron una frase de escape distinta, **cámbienla por la suya**.

El agente es de ustedes. El texto que les damos es un piso, no un techo.

---

## Paso 5 · Conocimiento

Acá cargan los tres documentos que el agente tiene que saberse.

1. Busquen la sección **`Conocimiento`** (*Knowledge*).
2. Elijan la opción de **subir archivos desde el equipo** (*Upload files*).
3. Vayan a la carpeta que descomprimieron, entren a **`conocimiento/`** y suban **estos tres archivos**:
   - `G1_Formato_Estandar_OT.docx`
   - `G2_Politica_Mantenimiento.docx`
   - `G3_Ejemplo_OT_Publicable.docx`

### 🚨 NO suban el archivo de la carpeta `insumo/`

La solicitud de la falla **no va acá**. Se la van a entregar al agente cuando lo prueben, en el paso 6.

### ⏳ Y ahora, esperen

Los archivos recién subidos **tardan varios minutos en quedar disponibles**. Es normal.

Si prueban el agente inmediatamente y les dice que no encuentra el formato, **NO es que se hayan equivocado**. Esperen dos o tres minutos y vuelvan a probar.

> ⚠️ **No vuelvan a subir los archivos.** Es el error más común. Subirlos de nuevo no acelera nada y les hace perder cinco minutos.

---

## Paso 6 · Probar, ajustar y publicar

### 6.1 · Probar

A la derecha de la pantalla hay un panel de **vista previa** donde pueden conversar con el agente antes de crearlo.

1. Abran el archivo `insumo/H_Solicitud_Prueba.docx`.
2. Copien **todo** el texto de la solicitud.
3. En la vista previa escriban:

```
Genera la Orden de Trabajo a partir de la siguiente solicitud de falla:
```

4. Peguen la solicitud a continuación y envíen.

### 6.2 · Ajustar

Lean la OT que devolvió. ¿Algo salió mal?

👉 **Vuelvan al campo `Instrucciones`, no al de `Conocimiento`.**

Recuerden la regla de oro: el 90% de los problemas se arreglan escribiendo mejor las instrucciones.

Ejemplos de ajuste:
- ¿Escribió el rodamiento como la causa confirmada? → Su restricción de "síntoma, no diagnóstico" quedó débil. Sean más literales.
- ¿Dio por hecho que la línea se detiene? → Falta la regla de autoridad: la detención la autoriza el Jefe de Mantenimiento.
- ¿Puso el costo del repuesto o nombró a quien no hizo la pauta? → Su restricción de confidencialidad quedó como aspiración. Escríbanla como regla.

### 6.3 · Publicar y compartir ⬅️ **no se salten esto**

1. Hagan clic en **`Crear`** (*Create*).
2. Cuando el agente esté creado, busquen la opción de **compartir** con su equipo y compártanlo.

> **Este paso no es un trámite administrativo.** Es el punto de toda la sesión.
>
> Mientras el agente vive solo en su pantalla, es un prompt personal. Cuando lo publican y lo comparten, el criterio que escribieron deja de depender de ustedes: lo puede usar cualquiera del turno, la próxima falla, sin llamarlos por teléfono.
>
> Eso es lo que estamos aprendiendo hoy. Publíquenlo de verdad.

---

## ✅ Terminaron cuando…

- [ ] El agente existe y tiene nombre
- [ ] Las instrucciones incluyen las restricciones de **su** Ficha, no solo las del archivo
- [ ] Los **tres** documentos de conocimiento están cargados
- [ ] La solicitud **NO** está cargada como conocimiento
- [ ] Probaron con la solicitud y leyeron la OT que salió
- [ ] El agente está **publicado y compartido**

👉 Ahora vayan a la **[grilla de evaluación](../prueba-de-fuego/GRILLA-DE-EVALUACION.md)**.

---

## Plan B: si no tienen licencia de Copilot

Avísenle al facilitador. Hay dos alternativas y las dos enseñan lo mismo:

**Plan B1 — Agente con fuentes web.**
Un agente que use solo instrucciones y páginas web públicas no requiere licencia. En esta misma carpeta, en `conocimiento/markdown/`, están los tres documentos en formato de página web. El facilitador les va a pasar las direcciones para cargarlas como fuente. Ojo: el máximo son **4 direcciones**.

**Plan B2 — Agente simulado en el chat.**
1. Abran Copilot Chat normal.
2. Peguen como **primer mensaje** todo el contenido de `INSTRUCCIONES-PARA-PEGAR.txt`.
3. **Adjunten** los tres documentos de `conocimiento/` a ese mismo chat.
4. En el mensaje siguiente, peguen la solicitud.

Funciona igual para todo el ejercicio. Lo único que se pierde es publicar y compartir — y esa parte se las muestra el facilitador en pantalla.
