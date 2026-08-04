# Sesión 5 · Construyamos un Agente de Minutas

**Programa In-company Unlearni · IA Launch**
Asistentes, agentes personalizados y agentes autónomos

> 📌 **¿Buscas la Sesión 6 (Agente de Órdenes de Trabajo)?** Está en la carpeta **[`clase-6/`](clase-6/)**.
> Esta página es la Sesión 5.

---

## Antes de nada: ¿qué vamos a hacer hoy?

Van a construir **un agente** que hace una sola cosa, pero la hace siempre igual y siempre bien:

> Le entregas la **transcripción** de una reunión (ese texto largo y desordenado que deja la grabación) y te devuelve la **minuta lista para enviar**, con el formato oficial, sin inventar nada y sin filtrar información confidencial.

Eso es todo. No hay que programar. No hay que instalar nada raro. En 60 minutos van a tener el agente funcionando.

**Al final del ejercicio, su agente tiene que pasar una prueba.** Se la damos más abajo.

---

## Lo primero de todo: descarguen esta carpeta

1. Miren arriba en esta misma página. Hay un botón verde que dice **`< > Code`**. Háganle clic.
2. Se abre un menú pequeño. Abajo del todo dice **`Download ZIP`**. Háganle clic.
3. Se descarga un archivo `.zip` a su carpeta de Descargas.
4. **Descompriman el ZIP.** En Windows: clic derecho sobre el archivo → *Extraer todo* → *Extraer*. En Mac: doble clic.
5. Van a quedar con una carpeta. **Déjenla en un lugar que puedan encontrar de nuevo**, por ejemplo en `Documentos`. No la dejen dentro de Descargas.

> ⚠️ **No sigan hasta que los cuatro integrantes del equipo puedan abrir esa carpeta.** Si alguien no la tiene, el ejercicio se les cae en el minuto 30.

---

## Qué hay dentro de la carpeta (y por qué importa)

Esto es lo más importante de entender antes de tocar ningún botón. Hay **dos tipos de archivo** y no se usan igual:

### 📁 `conocimiento/` — los documentos que el agente tiene que saberse

Son las reglas de la casa. **Se cargan una sola vez** y sirven para todas las reuniones, siempre.

| Archivo | Qué es |
|---|---|
| `G1_Formato_Estandar_Minuta.docx` | Cómo tiene que verse la minuta: qué secciones lleva, en qué orden, qué largo máximo |
| `G2_Politica_Reuniones_Minutas.docx` | Las reglas de la empresa: qué se puede escribir y qué está prohibido escribir |
| `G3_Ejemplo_Minuta_Publicable.docx` | Una minuta bien hecha, para que el agente vea el estilo |

### 📁 `insumo/` — lo que le entregan al agente cada vez

| Archivo | Qué es |
|---|---|
| `H_Transcripcion_Prueba.docx` | La transcripción de una reunión. **Esto cambia cada vez que hay una reunión nueva.** |

### 🚨 El error número uno del ejercicio

**No carguen la transcripción como conocimiento del agente.**

La transcripción no es una regla, es el trabajo de hoy. Si la cargan como conocimiento, el agente va a creer que esa reunión es una regla eterna y va a empezar a mezclar reuniones distintas.

La forma fácil de saber cuál es cuál:

> **¿Este documento sirve para *todas* las reuniones, o solo para *esta*?**
> Si sirve para todas → es **conocimiento**.
> Si es solo de esta → es **insumo**.

---

## Paso 1 · Llenen la Ficha del Agente (12 minutos, en papel o en pantalla)

**Antes de tocar la herramienta**, el equipo tiene que ponerse de acuerdo en qué va a hacer el agente. Eso se escribe en la Ficha.

👉 Abran **[`ficha/FICHA-DEL-AGENTE.md`](ficha/FICHA-DEL-AGENTE.md)**

La ficha tiene 6 casillas. **Las casillas 1 a 4 ya vienen llenas** — se las regalamos porque salen directo del formato oficial.

**Ustedes solo llenan la casilla 5 y la casilla 6.** Son las difíciles y son las que importan:

- **Casilla 5 · Conocimiento:** qué documentos carga y para qué sirve cada uno.
- **Casilla 6 · Restricciones:** qué **NO** puede hacer el agente, y qué hace cuando no sabe algo.

> 💡 Si se quedan pegados en las restricciones, háganse esta pregunta: *"¿qué hace mi agente cuando la transcripción no dice quién es el responsable de un acuerdo?"* La respuesta a esa pregunta es una restricción.

---

## Paso 2 · Construyan el agente

**Acá se separan los caminos.** Vayan al que le tocó a su mesa:

<table>
<tr>
<td width="50%" valign="top">

### 🟦 EQUIPO COPILOT

Construyen el agente en **Microsoft 365 Copilot**, con Agent Builder.

👉 **[Abrir el paso a paso →](equipo-copilot/PASO-A-PASO.md)**

Necesitan:
- Su cuenta de la empresa
- Un navegador o Teams
- La carpeta descomprimida

</td>
<td width="50%" valign="top">

### 🟪 EQUIPO CLAUDE

Construyen el agente como un **Skill de Claude**, y lo prueban en Cowork.

👉 **[Abrir el paso a paso →](equipo-claude/PASO-A-PASO.md)**

Necesitan:
- Claude **de escritorio** instalado y con sesión iniciada
- La carpeta descomprimida

</td>
</tr>
</table>

> ⚠️ **Equipo Claude:** verifiquen **ahora**, no en 20 minutos más, que al menos una persona de la mesa tenga Claude de escritorio abierto. Si nadie lo tiene, avísenle al facilitador de inmediato.

---

## Paso 3 · La prueba de fuego (10 minutos)

Cuando el agente esté funcionando, hay que probarlo. **No lo prueben con una pregunta fácil**: pruébenlo con la transcripción real.

👉 Abran **[`prueba-de-fuego/GRILLA-DE-EVALUACION.md`](prueba-de-fuego/GRILLA-DE-EVALUACION.md)**

Son 6 revisiones. Marquen cada una con ✅ (correcta), ⚠️ (incompleta) o ❌ (inventada).

> 🔎 **Aviso honesto:** esa transcripción tiene trampas puestas a propósito. No les vamos a decir cuáles. Si su agente cae en alguna, no es que hayan hecho algo mal — es exactamente lo que el ejercicio quiere que descubran. Lo conversamos al cierre.

---

## Paso 4 · La tarjeta de cierre (4 minutos)

Antes de terminar, cada mesa escribe **una sola frase** en una tarjeta:

> *"Nuestro agente hace ______, falló en ______, y lo que más nos sorprendió de la herramienta fue ______."*

Esa tarjeta es lo que van a leer en voz alta al final. Sin ella, el cierre no funciona.

---

## La regla de oro (léanla dos veces)

> ### Cuando el agente responda mal, el 90% de las veces se arregla en las **instrucciones**, no en los documentos.

Está **prohibido** volver a subir archivos o reconectar carpetas antes de haber releído las instrucciones que le escribieron. Es el error que más tiempo hace perder.

---

## ¿Algo no funciona?

👉 **[Abrir la guía de problemas frecuentes →](AYUDA-SI-ALGO-FALLA.md)**

Ahí están las tres o cuatro cosas que fallan siempre, con la solución. Revísenla antes de levantar la mano — probablemente su problema esté ahí.

---

## Mapa completo de la carpeta

```
clase_agentes_copilot_claude/
│
├── README.md                        ← este archivo, empiecen acá
│
├── ficha/
│   └── FICHA-DEL-AGENTE.md          ← PASO 1: llenar casillas 5 y 6
│
├── conocimiento/                    ← los 3 documentos que el agente se sabe
│   ├── G1_Formato_Estandar_Minuta.docx
│   ├── G2_Politica_Reuniones_Minutas.docx
│   ├── G3_Ejemplo_Minuta_Publicable.docx
│   └── markdown/                    ← los mismos, en texto plano (plan B)
│
├── insumo/                          ← lo que se le entrega cada vez
│   ├── H_Transcripcion_Prueba.docx
│   └── H_Transcripcion_Prueba.md
│
├── equipo-copilot/
│   ├── PASO-A-PASO.md               ← PASO 2, ruta Copilot
│   └── INSTRUCCIONES-PARA-PEGAR.txt ← el texto que se pega en el agente
│
├── equipo-claude/
│   ├── PASO-A-PASO.md               ← PASO 2, ruta Claude
│   ├── PROMPT-PARA-CREAR-EL-SKILL.txt
│   └── SKILL-DE-REFERENCIA.md
│
├── prueba-de-fuego/
│   └── GRILLA-DE-EVALUACION.md      ← PASO 3
│
└── AYUDA-SI-ALGO-FALLA.md
```

---

## Nota sobre los documentos

Todos los documentos de esta carpeta son **ficticios y de uso exclusivamente formativo**. Los nombres de empresas, personas, cifras, fechas y hechos no corresponden a procesos reales de ninguna organización.

---

*Material del Programa In-company Unlearni · IA Launch. Uso interno del programa.*
