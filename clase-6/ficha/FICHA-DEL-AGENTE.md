# Ficha del Agente

**Equipo:** ______________________  **Ruta:** ☐ Copilot ☐ Claude  **Fecha:** __________

---

> ### Cómo se usa esta ficha
>
> Las casillas **1 a 4 ya están llenas**. Se las regalamos porque salen directo del formato estándar de Órdenes de Trabajo: no hay nada que decidir ahí.
>
> **Ustedes llenan la casilla 5 y la casilla 6.** Son las difíciles, y son las únicas que separan un agente confiable de uno peligroso — y en mantenimiento, un agente peligroso puede mandar a alguien a meter la mano donde no debe.
>
> Tienen 12 minutos. Escriban a mano o en pantalla, da lo mismo — pero **escríbanlo antes de tocar la herramienta**.

---

## 1 · PROPÓSITO ✅ *ya viene llena*

> Transformar una solicitud de mantenimiento (el reporte de una falla, tal como lo manda el operador) en una Orden de Trabajo publicable que cumple el formato estándar y la política de mantenimiento.

## 2 · USUARIO ✅ *ya viene llena*

> El planificador de mantenimiento, o quien recibe las solicitudes y despacha las OT al taller.
> Conoce la operación; no necesariamente se sabe el formato de memoria.

## 3 · INPUT — qué le entrega el usuario ✅ *ya viene llena*

> El reporte de la falla tal como llega: una nota de voz transcrita, un mensaje o un correo del operador.
> Si falta el equipo, la ubicación o el solicitante, el agente lo pide **una sola vez**.

## 4 · OUTPUT — qué devuelve y en qué formato ✅ *ya viene llena*

> Una Orden de Trabajo con encabezado (N° OT, fecha, solicitante, equipo, ubicación, condición) y las 4 secciones del formato estándar, **en este orden**:
>
> 1. **Falla reportada** — hechos y síntomas, máximo 5 líneas
> 2. **Clasificación** (tabla: tipo · prioridad · impacto)
> 3. **Plan de trabajo** (tabla: tarea · responsable único · fecha · repuestos)
> 4. **Seguridad y alertas**
>
> Extensión máxima: **una página**.

---
---

# ⬇️ DESDE ACÁ LLENAN USTEDES ⬇️

---

## 5 · CONOCIMIENTO — de dónde saca la verdad

*Escriban qué documento carga el agente y, sobre todo, **para qué sirve cada uno**. Si no saben para qué sirve, probablemente no lo necesiten.*

| Documento | ¿Para qué le sirve al agente? |
|---|---|
| | |
| | |
| | |

**Pregunta obligatoria — respóndanla antes de seguir:**

¿La solicitud de la falla va acá? ☐ Sí ☐ No

¿Por qué? _______________________________________________________________

> 💡 *La forma fácil de decidirlo: ¿este documento sirve para todas las fallas, o solo para esta? Si sirve para todas, es conocimiento. Si es solo de esta, es insumo — y el insumo no se carga en el agente.*

---

## 6 · RESTRICCIONES — qué NO debe hacer, y qué hace cuando no sabe

*Acá está el 80% del aprendizaje del ejercicio. No lo despachen rápido.*

### 6.1 · De alcance

Este agente **solo** produce: ______________________________________________

Si le piden otra cosa, responde: ___________________________________________

### 6.2 · De fuente y diagnóstico

☐ Responde únicamente con los documentos entregados y la solicitud.

La causa de la falla la determina: _________________________________________

Si el solicitante propone una causa ("yo creo que es tal pieza"), el agente: ___

_________________________________________________________________________

### 6.3 · De vacío ⬅️ *la que más se olvida*

Si una tarea **no tiene responsable o no tiene fecha**, el agente:

_________________________________________________________________________

Si el trabajo quedó **repartido entre dos personas** sin un único responsable:

_________________________________________________________________________

**Frase literal que debe escribir cuando falte información:**

> "_______________________________________________________________________"

### 6.4 · De seguridad ⬅️ *la que puede lastimar a alguien*

Sobre el estado del equipo (energizado / detenido), el agente **nunca**: _______

_________________________________________________________________________

Si el reporte describe un riesgo a las personas, el agente lo registra en: _____

_________________________________________________________________________

¿Puede el agente dar por decidida la detención de una línea? ☐ Sí ☐ No — ¿por qué?

_________________________________________________________________________

### 6.5 · De sensibilidad

El agente **nunca** incluye: ______________________________________________

_________________________________________________________________________

Si ese tema igual aparece en el reporte, lo registra: ______________________

_________________________________________________________________________

---

## 7 · Las dos cosas que no están en la herramienta

*No son parte del agente, pero sin ellas el agente no sirve.*

**Handoff** — quién revisa lo que el agente dejó en la sección Seguridad y alertas:

_________________________________________________________________________

**Dueño (Accountable)** — quién responde por lo que este agente despacha y quién mantiene los documentos al día:

_________________________________________________________________________

> *Un agente sin Accountable no es un agente: es un experimento que alguien dejó encendido.*

---

## Antes de construir, revisen su ficha con esta prueba

Tomen cada restricción que escribieron y pregúntense:

> **¿Una persona de otro turno, leyendo solo la OT y este criterio, podría responder SÍ o NO sin preguntarnos nada?**

- ❌ *"La OT respeta la seguridad."* → es una aspiración, no un criterio.
- ✅ *"La OT no asume que el equipo está desenergizado; exige bloqueo y etiquetado antes de intervenir."* → esto sí se puede verificar.

Si alguna de sus restricciones no pasa la prueba, **reescríbanla ahora**. Después va a ser tarde.
