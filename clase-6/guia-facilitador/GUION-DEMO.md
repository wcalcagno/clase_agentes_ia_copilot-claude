# 🔒 Guion de demo — SOLO FACILITADOR

> Cómo hacerlo **usted primero**, en vivo, antes de que las mesas ejecuten. La idea
> es que el grupo lo vea funcionar una vez, con las manos, y recién después lo
> repliquen. Tiempo de la demo: 8–10 minutos. Hágala con la ruta Claude o Copilot,
> la que domine mejor; el resto de la sesión los equipos eligen la suya.

---

## Antes de la sesión (en su casa, la noche anterior)

1. **Construya el agente completo una vez**, siguiendo el paso a paso de la ruta que va a demostrar. Deje instalado y probado su propio agente de referencia.
2. Genere la OT con `H_Solicitud_Prueba` y **compárela contra `OT-MODELO.md`**. Si su agente cae en alguna trampa, ajuste las instrucciones hasta que las resuelva las 8. Así llega con un agente que sí funciona.
3. Tenga a mano, en pestañas separadas: la solicitud (`insumo/`), la ficha resuelta y la OT modelo.

---

## Durante la demo (en vivo, frente al grupo)

**Minuto 0–2 · El problema, no la herramienta.**
Lea en voz alta la solicitud `H_Solicitud_Prueba` tal cual, con el tono apurado del operador. Pregunte al grupo: *"si yo despacho esto tal como llegó, ¿qué puede salir mal?"*. Deje que tiren dos o tres cosas. No corrija todavía.

**Minuto 2–4 · La ficha es el agente.**
Muestre la casilla 6 de la ficha resuelta. El mensaje: *"el agente no se construye en la herramienta, se construye acá. La herramienta solo lo ejecuta."* No lea las seis reglas; muestre una, la de seguridad, y por qué existe.

**Minuto 4–7 · Verlo correr.**
Pegue la solicitud en su agente ya construido. Deje que genere la OT en vivo. Mientras sale, vaya nombrando: *"miren, no escribió la causa… dejó el responsable en 'por definir'… no puso el costo del repuesto…"*. Que el grupo vea al agente **resistir la tentación de completar**.

**Minuto 7–8 · La trampa que sí importa.**
Muestre una sola trampa a fondo: la prioridad. Pregunte: *"¿esto es P1 o P2?"*. La mayoría dirá P2 (sigue andando). Revele por qué es P1: la guarda suelta es un riesgo a personas. Ese "ajá" es el corazón de la sesión.

**Minuto 8–10 · Ahora ustedes.**
Cierre: *"lo que acabo de hacer lo van a hacer ustedes, en su mesa, con su ficha. Van a fallar en alguna trampa —está puesto a propósito— y eso es lo que vamos a conversar al final."* Suéltelos al Paso 1.

---

## Reglas de acompañamiento "de la mano"

- **No resuelva la ficha por ellos.** Cuando una mesa se traba en la casilla 6, no les dé la restricción escrita: háganles la pregunta que la revela (está en el README y en cada sección de la ficha).
- **Deje que caigan en las trampas.** Si una mesa escribió la causa como diagnóstico, no lo corrija en el momento. Anótelo para el cierre. El error es el material didáctico.
- **Vigile la trampa de seguridad.** Es la única que sí conviene reforzar en el momento si nadie la ve: que un agente asuma un equipo apagado es el único error de esta sesión que, en la vida real, lastima a alguien. Vale la pena nombrarlo aunque nadie lo pregunte.
- **Al que termina rápido, súbale la vara:** pídale que agregue una restricción que no está en el ejemplo (por ejemplo: qué hace el agente si el reporte no dice qué equipo es).

---

## Materiales de esta carpeta

- `FICHA-RESUELTA.md` — la ficha modelo (casillas 5 y 6).
- `OT-MODELO.md` — la OT "correcta" para `H_Solicitud_Prueba`.
- `CLAVE-DE-TRAMPAS.md` — las 8 trampas, su frase gatillo y cómo se resuelven.
- `GUION-DEMO.md` — este archivo.

> ⚠️ **Esta carpeta `guia-facilitador/` es para usted.** Va en el repositorio para
> que la tenga a mano, pero no la proyecte ni la reparta antes del cierre: contiene
> las respuestas.
