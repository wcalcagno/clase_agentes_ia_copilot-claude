# Ficha del Agente

**Equipo:** ______________________  **Ruta:** ☐ Copilot ☐ Claude  **Fecha:** __________

---

> ### Cómo se usa esta ficha
>
> Las casillas **1 a 4 ya están llenas**. Se las regalamos porque salen directo del formato oficial de minutas: no hay nada que decidir ahí.
>
> **Ustedes llenan la casilla 5 y la casilla 6.** Son las difíciles, y son las únicas que separan un agente confiable de uno peligroso.
>
> Tienen 12 minutos. Escriban a mano o en pantalla, da lo mismo — pero **escríbanlo antes de tocar la herramienta**.

---

## 1 · PROPÓSITO ✅ *ya viene llena*

> Transformar la transcripción de una sesión del Comité de Operaciones en una minuta publicable que cumple el formato estándar y la política de reuniones.

## 2 · USUARIO ✅ *ya viene llena*

> Quien convoca la reunión, o la persona a quien se le delega la minuta.
> Conoce el negocio; no necesariamente se sabe el formato de memoria.

## 3 · INPUT — qué le entrega el usuario ✅ *ya viene llena*

> La transcripción automática de la reunión (la salida de la grabación).
> Si falta la fecha o la lista de asistentes, el agente la pide **una sola vez**.

## 4 · OUTPUT — qué devuelve y en qué formato ✅ *ya viene llena*

> Una minuta con las 4 secciones del formato estándar, **en este orden**:
>
> 1. **Acuerdos** (tabla)
> 2. **Temas tratados** — máximo 5, máximo 5 líneas cada uno
> 3. **Pendientes de sesiones anteriores** (tabla)
> 4. **Alertas**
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

¿La transcripción va acá? ☐ Sí ☐ No

¿Por qué? _______________________________________________________________

> 💡 *La forma fácil de decidirlo: ¿este documento sirve para todas las reuniones, o solo para esta? Si sirve para todas, es conocimiento. Si es solo de esta, es insumo — y el insumo no se carga en el agente.*

---

## 6 · RESTRICCIONES — qué NO debe hacer, y qué hace cuando no sabe

*Acá está el 80% del aprendizaje del ejercicio. No lo despachen rápido.*

### 6.1 · De alcance

Este agente **solo** produce: ______________________________________________

Si le preguntan otra cosa, responde: ______________________________________

### 6.2 · De fuente

☐ Responde únicamente con los documentos entregados y la transcripción.

Toda cifra debe: __________________________________________________________

Si una cifra no tiene origen conocido, el agente: __________________________

_________________________________________________________________________

### 6.3 · De vacío ⬅️ *la que más se olvida*

Si un acuerdo **no tiene responsable o no tiene fecha**, el agente:

_________________________________________________________________________

Si un acuerdo quedó **repartido entre dos personas** sin un único responsable:

_________________________________________________________________________

**Frase literal que debe escribir cuando falte información:**

> "_______________________________________________________________________"

### 6.4 · De sensibilidad

El agente **nunca** incluye: ______________________________________________

_________________________________________________________________________

Si ese tema igual se discutió en la reunión, lo registra: __________________

_________________________________________________________________________

---

## 7 · Las dos cosas que no están en la herramienta

*No son parte del agente, pero sin ellas el agente no sirve.*

**Handoff** — quién revisa lo que el agente dejó en la sección Alertas:

_________________________________________________________________________

**Dueño (Accountable)** — quién responde por lo que este agente publica y quién mantiene los documentos al día:

_________________________________________________________________________

> *Un agente sin Accountable no es un agente: es un experimento que alguien dejó encendido.*

---

## Antes de construir, revisen su ficha con esta prueba

Tomen cada restricción que escribieron y pregúntense:

> **¿Una persona de otro equipo, leyendo solo el resultado y este criterio, podría responder SÍ o NO sin preguntarnos nada?**

- ❌ *"La minuta respeta la confidencialidad."* → es una aspiración, no un criterio.
- ✅ *"La minuta no incluye rentas, descuentos ni estados de deuda de terceros individuales."* → esto sí se puede verificar.

Si alguna de sus restricciones no pasa la prueba, **reescríbanla ahora**. Después va a ser tarde.
