# 🟪 EQUIPO CLAUDE · Paso a paso

**Van a construir el agente como un Skill de Claude y lo van a probar en Cowork.** No se escribe código: le van a *pedir a Claude* que escriba el archivo por ustedes. Son 6 pasos, unos 22 minutos.

> **Antes de empezar, verifiquen esto AHORA:**
> - [ ] Al menos una persona de la mesa tiene **Claude de escritorio** instalado (la aplicación, no la página web)
> - [ ] Esa persona tiene la **sesión iniciada**
> - [ ] Tienen la carpeta descomprimida y la encuentran
> - [ ] Tienen la Ficha del Agente con las casillas 5 y 6 llenas
>
> **Si falta la aplicación de escritorio, avísenle al facilitador de inmediato.** No esperen al minuto 30 — hay un plan B al final de esta página, pero conviene saberlo ya.

---

## Antes de partir: dos palabras que hay que entender

| Palabra | Qué es, en simple |
|---|---|
| **Skill** | Un archivo con las instrucciones del agente. Es su Ficha, escrita en un formato que Claude entiende. Se instala una vez y queda disponible siempre. |
| **Cowork** | El modo de Claude donde trabaja sobre **archivos de verdad** de una carpeta de su computador, sin que ustedes tengan que subir nada a mano. |

Van a usar los dos: el **Skill** pone el criterio, la **carpeta conectada** pone el conocimiento.

---

## Paso 1 · Dejar la carpeta en un lugar decente

1. Tomen la carpeta que descomprimieron y entren a **`clase-6`**.
2. Muévanla a un lugar fácil de encontrar. Recomendación: **`Documentos`**.
3. Adentro tiene que quedar visible la subcarpeta **`conocimiento`**.

> ⚠️ **No la dejen en Descargas.** Van a tener que buscarla en dos minutos más y ahí se pierde el tiempo.

---

## Paso 2 · Conectar la carpeta en Cowork

1. Abran **Claude de escritorio**.
2. Entren al modo **Cowork**.
3. Busquen la opción de **conectar** o **agregar carpeta** y elijan la carpeta **`conocimiento`**.

### 🚨 Conecten SOLO la carpeta `conocimiento`

**No conecten la carpeta completa. No conecten `insumo`.**

¿Por qué importa tanto? Porque `conocimiento` son las reglas permanentes, e `insumo` es la falla de hoy. Si conectan las dos, el agente va a tratar la solicitud de esta prensa como si fuera una regla de la planta — y va a empezar a mezclar fallas.

4. **Verifiquen que quedó conectada.** Escríbanle a Claude:

```
¿Qué archivos ves en la carpeta conectada?
```

Tiene que nombrarles los tres documentos. **Si no los ve, no sigan** — revisen la conexión antes de avanzar.

---

## Paso 3 · Pedirle a Claude que escriba el Skill ⬅️ **el paso clave**

Acá no escriben el archivo: se lo piden. Claude lo redacta por ustedes.

1. Abran el archivo **[`PROMPT-PARA-CREAR-EL-SKILL.txt`](PROMPT-PARA-CREAR-EL-SKILL.txt)** de esta misma carpeta.
2. **Cópienlo completo** (`Ctrl + A`, luego `Ctrl + C`).
3. **Péguenlo** en el chat de Claude.
4. **Antes de enviar**, hagan lo más importante de este paso:

> ### 👉 Reemplacen la parte de abajo del prompt con **su** Ficha del Agente
>
> El prompt tiene una sección que dice `AQUÍ VA LA FICHA DE SU EQUIPO`. Borren ese texto y peguen ahí **las casillas 5 y 6 que ustedes escribieron**.
>
> Si le pegan una ficha genérica, van a obtener un agente genérico. El agente sale tan bueno como la ficha que le den.

5. Envíen.
6. Claude les va a devolver un archivo de Skill listo para instalar. **Léanlo antes de instalarlo.** Si le falta alguna de sus restricciones, díganle: *"Falta la restricción de ___, agrégala"*.

---

## Paso 4 · Instalar y activar el Skill

1. En Claude, vayan a **Customize** (Personalizar) → **Skills**.
2. Agreguen el Skill que Claude les generó, siguiendo las indicaciones que él mismo les dio.
3. **Actívenlo.** Un Skill instalado pero apagado no hace nada.

> **Si algo del proceso de instalación no queda claro, pregúntenle a Claude directamente:** *"¿cómo instalo este Skill paso a paso?"*. Él conoce su propia interfaz mejor que cualquier instructivo impreso.

---

## Paso 5 · Probarlo con la solicitud

Ahora sí, el agente trabaja.

1. Asegúrense de estar en **Cowork**, con la carpeta `conocimiento` conectada.
2. Abran el archivo `insumo/H_Solicitud_Prueba.docx` (o el `.md`, da lo mismo).
3. Copien **todo** el texto.
4. En Claude escriban:

```
Genera la Orden de Trabajo a partir de la siguiente solicitud de falla, usando
los documentos de la carpeta conectada:
```

5. Peguen la solicitud a continuación y envíen.

> 💡 **Alternativa más limpia:** en vez de pegar el texto, adjunten el archivo de la solicitud al mensaje. Funciona igual y se lee mejor.

---

## Paso 6 · Ajustar y volver a probar

Lean la OT que salió. ¿Algo no calza?

👉 **Ajusten el cuerpo del Skill**, no la carpeta.

Recuerden la regla de oro: el 90% de los problemas se arreglan escribiendo mejor las instrucciones.

La forma rápida de hacerlo es pedírselo a Claude:

```
La OT que generaste escribió una causa (el rodamiento dañado) como si fuera un
hecho, pero nadie lo confirmó. Corrige el Skill para que la causa propuesta por
el operador vaya a "Seguridad y alertas" como "causa por confirmar en inspección".
```

Vuelvan a instalar el Skill corregido y prueben de nuevo.

### Una cosa que vale la pena notar

Su agente lee la carpeta, no una copia. **Si mañana alguien deja una versión actualizada del formato o de la política en esa carpeta, el agente la usa sin que nadie reconfigure nada.**

No es magia: es la diferencia entre *pegar* un documento dentro de las instrucciones y *conectarlo*.

---

## ✅ Terminaron cuando…

- [ ] La carpeta `conocimiento` está conectada y Claude ve los tres documentos
- [ ] El Skill está instalado y **activado**
- [ ] El Skill incluye las restricciones de **su** Ficha, no solo las del ejemplo
- [ ] La carpeta `insumo` **NO** está conectada
- [ ] Probaron con la solicitud y leyeron la OT que salió

👉 Ahora vayan a la **[grilla de evaluación](../prueba-de-fuego/GRILLA-DE-EVALUACION.md)**.

---

## Plan B: si algo no está disponible

Avísenle al facilitador. Las dos alternativas enseñan lo mismo:

**Plan B1 — Sin Cowork o sin la aplicación de escritorio.**
Usen Claude en el navegador. En vez de conectar la carpeta, **adjunten** los tres documentos de `conocimiento/` al chat, con el Skill activado. Funciona igual; lo único que se pierde es que la carpeta se actualice sola.

**Plan B2 — Si no pueden instalar Skills.**
1. Abran un chat nuevo.
2. Peguen como **primer mensaje** el contenido de [`SKILL-DE-REFERENCIA.md`](SKILL-DE-REFERENCIA.md) (sin las tres rayas del encabezado).
3. **Adjunten** los tres documentos de `conocimiento/`.
4. En el mensaje siguiente, peguen la solicitud.

Es exactamente el mismo agente, solo que vive en un chat en vez de estar instalado.
