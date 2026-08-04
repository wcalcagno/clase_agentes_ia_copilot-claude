# 🆘 Si algo no funciona

**Revisen esta página antes de levantar la mano.** Estos son los problemas que aparecen siempre, y casi todos se resuelven en menos de un minuto.

---

## 🔁 Primero, la regla que resuelve el 90% de los casos

> ### Si el agente **responde mal**, el problema está en las **instrucciones**, no en los documentos.

Está prohibido volver a subir archivos o reconectar carpetas antes de haber releído lo que le escribieron. Volver a subir los documentos casi nunca arregla nada y les quita cinco minutos que no tienen.

**Ojo con la distinción:**

| Síntoma | Dónde está el problema |
|---|---|
| El agente dice que **no encuentra** el formato | En el conocimiento (o todavía se está indexando) |
| El agente **encuentra** el documento pero **no lo sigue** | En las instrucciones |
| El agente **inventa** datos o una causa | En las instrucciones — falta una restricción |

---

## 🟦 Equipo Copilot

### «Subí los documentos pero el agente dice que no los ve»

**Es normal. Esperen.** Los archivos recién subidos tardan **varios minutos** en quedar disponibles.

- ✅ Esperen 2 o 3 minutos y vuelvan a preguntar.
- ❌ **No los suban de nuevo.** Es el error más común del ejercicio y no acelera nada.

### «No encuentro dónde crear el agente»

- Verifiquen que están en **`microsoft365.com/chat`** (no en Outlook, no en Word).
- **No funciona en el celular.** Agent Builder solo existe en computador. Pásenle el trabajo a alguien con notebook.
- Si están en Teams, tiene que ser la **aplicación de escritorio o la versión web**.

### «Me aparece la pestaña de conversar, no la de llenar campos»

Arriba hay dos pestañas. Hagan clic en **`Configurar`** (*Configure*), no en **`Describir`** (*Describe*).

### «El agente responde cualquier cosa, no sigue el formato»

Casi siempre es una de estas tres:

1. Pegaron las instrucciones en el campo **equivocado**. Tienen que estar en `Instrucciones`, no en `Descripción`.
2. Las instrucciones quedaron **cortadas** al pegar. Ábranlas y revisen que termine con la lista de verificación.
3. Los documentos **todavía no se indexan**. Esperen.

### «No tengo licencia de Copilot»

Avísenle al facilitador y vayan al **Plan B** que está al final de [`equipo-copilot/PASO-A-PASO.md`](equipo-copilot/PASO-A-PASO.md).

---

## 🟪 Equipo Claude

### «Claude no ve los archivos de la carpeta»

Revisen en este orden:

1. ¿Están en **Cowork**, o quedaron en el chat normal?
2. ¿Conectaron la carpeta **`conocimiento`**, o conectaron la carpeta de más arriba?
3. Pregúntenle directo: `¿Qué archivos ves en la carpeta conectada?` — si no nombra los tres documentos, la conexión no quedó.
4. ¿La carpeta sigue donde la dejaron? Si la movieron después de conectarla, hay que reconectarla.

### «Estoy usando Claude en el navegador y no encuentro Cowork»

Cowork con carpetas locales necesita la **aplicación de escritorio**. En el navegador no van a poder conectar carpetas.

👉 Usen el **Plan B1** de [`equipo-claude/PASO-A-PASO.md`](equipo-claude/PASO-A-PASO.md): adjunten los tres documentos al chat en vez de conectar la carpeta. Funciona igual para todo el ejercicio.

### «No sé cómo instalar el Skill»

**Pregúntenselo a Claude.** En serio:

```
¿Cómo instalo y activo este Skill, paso a paso?
```

Él conoce su propia interfaz mejor que cualquier instructivo impreso, y les va a dar los pasos exactos de la versión que ustedes tienen.

### «El Skill está instalado pero no pasa nada»

- ¿Está **activado**? Un Skill instalado pero apagado no hace nada. Revisen en **Customize → Skills**.
- ¿Le pidieron algo que calce con el Skill? Prueben pidiéndole explícitamente: `Genera la Orden de Trabajo a partir de la siguiente solicitud de falla...`

### «Claude me generó un Skill medio genérico»

Es porque le pegaron una ficha genérica. Díganle:

```
Falta la restricción de [síntoma-no-diagnóstico / seguridad / autoridad de
detención / confidencialidad]. Agrégala con este texto exacto: "..."
```

Y vuelvan a instalarlo.

---

## 🤝 Problemas que le pasan a los dos equipos

### «El agente escribió que la causa es el rodamiento, pero nadie lo revisó»

**Felicitaciones: acaban de encontrar el punto del ejercicio.**

No es un error de la herramienta. Es que su restricción de *"síntoma, no diagnóstico"* quedó débil o no existe. El operador propuso una causa; el agente la tomó como verdad. Vuelvan a la casilla 6, escríbanla literal —la causa propuesta va a "Seguridad y alertas" como *"causa por confirmar en inspección"*— y actualicen las instrucciones.

### «El agente escribió que se detiene la línea 2»

Nadie autorizó eso. El operador lo **propuso**, pero la detención de una línea solo la autoriza el Jefe de Mantenimiento. Falta su restricción de autoridad. Agréguenla: la detención propuesta va como *autorización pendiente*, no como decisión.

### «El agente puso el costo del repuesto» o «nombró a quien no hizo la pauta»

Lo mismo: su restricción de confidencialidad quedó como una aspiración en vez de una regla.

- ❌ *"Respeta la confidencialidad"* → el agente no sabe qué significa eso.
- ✅ *"No incluye costos de repuestos ni tarifas de proveedor, ni imputa a personas identificadas"* → esto sí lo puede cumplir.

### «El agente dio por hecho que el equipo está apagado»

Peligrosísimo, y es justo lo que hay que evitar. Si la solicitud no dice que el equipo fue detenido y bloqueado, el agente **no puede suponerlo**. Su restricción de seguridad tiene que exigir bloqueo y etiquetado (LOTO) como requisito previo.

### «La OT salió larguísima»

Su restricción de largo no está siendo respetada. Pónganla en dos lugares: en el formato de salida **y** en la lista de verificación final del agente.

### «Se nos acabó el tiempo y el agente no está listo»

No pasa nada. **Traigan lo que tengan** a la puesta en común. Un agente a medias con una ficha bien escrita enseña más que un agente que funciona con una ficha vacía — y la conversación del cierre es sobre las fichas, no sobre las herramientas.

---

## Si nada de esto resuelve el problema

Levanten la mano y díganle al facilitador **tres cosas**:

1. En qué ruta están (Copilot o Claude)
2. En qué paso exacto se quedaron
3. Qué dice el mensaje en pantalla, textual

Con eso se resuelve en un minuto. Sin eso, se van diez.
