# Análisis de factibilidad: chatbot asistente de construcción

*Fecha: julio 2026 — estado del motor: v0.7.0, catálogos `clasico` y `wedo` (set 45300).*

## La idea

Un chatbot integrado en el editor web al que se le pide «hazme una torre de
4 ladrillos rojos» o «monta una barrera con el motor WeDo» y que responde
**escribiendo código del lenguaje BlockCAD**, que el visor 3D muestra al
instante.

## Veredicto

**Es factible, y el proyecto está inusualmente bien preparado para ello.**
La razón no es el LLM: es que el motor ya hace el trabajo duro. Un chatbot
sobre BlockCAD no necesita entender de física de plástico, porque:

- **El LLM no coloca piezas: escribe texto.** El lenguaje textual ya es la
  interfaz completa del motor. Generar un modelo es generar un programa
  corto en un DSL de una instrucción por línea — exactamente lo que mejor
  hacen los LLM.
- **El motor es el validador.** `parse_model` rechaza piezas que chocan,
  posiciones ilegales, piezas que no existen en el catálogo, y siempre dice
  la línea y el motivo. La consola ya usa este patrón: *«una orden que no
  compile se rechaza y no toca el código»*. El chatbot hereda esa red de
  seguridad gratis.
- **Los errores del motor son el bucle de corrección.** El error de
  `DslError` («línea 3: choca con la pieza de la línea 1») se le devuelve
  al LLM y este reintenta. Este bucle generar→validar→corregir es el
  patrón estándar de los agentes de código, y aquí sale casi gratis.

El riesgo real no es la arquitectura sino la **calidad del modelo elegido**:
el lenguaje BlockCAD es inventado, ningún LLM lo vio en su entrenamiento,
así que todo depende de un buen prompt con la especificación y ejemplos, y
del bucle de validación. Con modelos locales pequeños hará falta más
reintentos; con modelos grandes (locales de 7B+ o API) funcionará bien.

## Arquitectura propuesta

```
usuario ──petición──▶ chatbot ──DSL──▶ parse_model() ──ok──▶ editor + visor 3D
                        ▲                   │
                        └───error de línea──┘  (reintenta, máx. N veces)
```

Tres piezas nuevas, respetando la frontera de siempre (el motor no sabe que
existe el chatbot):

| Componente | Dónde vive | Qué hace |
|---|---|---|
| `blockcad_chat/` (nuevo paquete) | junto a `blockcad_web` | Proveedor de LLM (interfaz abstracta), prompt del sistema, bucle de validación |
| Endpoint `/chat` | `blockcad_web/server.py` | Recibe el mensaje + código actual, devuelve código nuevo o explicación |
| Panel de chat | `blockcad_web/index.html` | Caja de conversación junto a la consola; el código generado pasa por el mismo camino que las órdenes de consola |

### El prompt del sistema

Es el corazón del asistente. Debe contener:

1. **La especificación del lenguaje** — una versión condensada de la
   sección «El lenguaje» del README (tipos de pieza, `en`, `encima`,
   `en el agujero N de`, `en el eje de`, `repetir`, `rot`, colores).
2. **El catálogo activo** — la lista de piezas válidas (nombres cortos y
   números de molde), generada desde `catalogos.py`, para que no invente
   piezas. El set 45300 tiene 277; basta el identificador y una línea de
   descripción.
3. **El código actual del editor** — para que las peticiones «añade»,
   «cambia el color», «borra el techo» funcionen sobre lo que hay.
4. **Ejemplos few-shot** — 3 o 5 pares petición→código (la casa, la torre
   con `repetir`, la barrera de la transmisión). Es lo que más mejora la
   tasa de acierto en un DSL desconocido.

### El bucle de validación

```python
def generar(peticion: str, codigo_actual: str, llm) -> str:
    mensajes = construir_prompt(peticion, codigo_actual)
    for intento in range(3):
        propuesta = llm.completar(mensajes)
        try:
            parse_model(propuesta)          # el motor es el juez
            return propuesta
        except DslError as e:
            mensajes.append(f"Tu código falló: {e}. Corrígelo.")
    raise ChatError("No conseguí un modelo válido; el último error fue…")
```

Nada se escribe en el editor hasta que compila — el mismo contrato que la
consola.

## ¿Se puede usar Hugging Face para descargar el LLM? Sí

Hugging Face es la vía natural para la variante **local**. Dos rutas:

### Ruta recomendada: modelos GGUF + `llama-cpp-python`

Los modelos en formato GGUF (cuantizados) corren en CPU corriente sin GPU.
Se descargan del Hub una vez y después todo funciona sin conexión — lo que
encaja con la filosofía del proyecto («ni el motor ni el visor descargan
nada»): la descarga es un paso de instalación, no de uso.

```bash
pip install llama-cpp-python huggingface-hub
python -m blockcad_chat.descargar   # baja el modelo elegido a ~/.cache
```

```python
from llama_cpp import Llama
llm = Llama.from_pretrained(
    repo_id="Qwen/Qwen2.5-Coder-7B-Instruct-GGUF",
    filename="*q4_k_m.gguf",
)
```

Candidatos (todos en el Hub, todos manejan español, licencias compatibles
con uso junto a un proyecto GPL):

| Modelo | Tamaño Q4 | RAM necesaria | Expectativa con el DSL |
|---|---|---|---|
| Qwen2.5-Coder-7B-Instruct | ~4,7 GB | 8 GB | **La mejor opción local**: entrenado para código, sigue specs de DSL |
| Qwen2.5-Coder-3B-Instruct | ~2 GB | 4–6 GB | Aceptable con buenos ejemplos y el bucle de reintento |
| Llama-3.2-3B-Instruct | ~2 GB | 4–6 GB | Similar; algo peor en código |
| Modelos ≤1.5B | ~1 GB | 2 GB | No recomendado: inventará sintaxis; el bucle no lo salvará siempre |

Ventaja extra de `llama.cpp`: soporta **gramáticas GBNF**, y el lenguaje
BlockCAD es lo bastante regular como para escribirle una gramática. Con
eso el modelo *no puede* producir una línea sintácticamente inválida — solo
quedarían los errores semánticos (choques, piezas mal referenciadas), que
el motor ya detecta. Es una mejora de fase 2 muy rentable.

Latencia esperable en CPU de escritorio: 5–30 s por respuesta con el 7B,
2–10 s con el 3B. Aceptable para un asistente, no para autocompletado.

### Ruta alternativa: `transformers` + PyTorch

Misma descarga del Hub, pesos completos. Solo tiene sentido con GPU
(≥8 GB VRAM para un 7B). Añade ~2,5 GB de dependencias (torch). Para este
caso de uso, GGUF es mejor relación esfuerzo/resultado.

### La opción API (nube) como complemento

Detrás de la misma interfaz `ProveedorLLM` cabe un proveedor de API
(p. ej. Claude con el SDK `anthropic`: mejor calidad con el DSL a la
primera, sin requisitos de hardware; a cambio, coste por uso, clave de API
y conexión — rompe el modo sin conexión, así que debería ser opt-in). La
abstracción cuesta ~30 líneas y deja al usuario elegir:

```python
class ProveedorLLM(Protocol):
    def completar(self, mensajes: list[dict]) -> str: ...

# ProveedorLocal (llama-cpp-python)  |  ProveedorClaude (anthropic)
```

## Requisitos

### Funcionales

- **RF1** — Generar un modelo desde una petición en español.
- **RF2** — Modificar el modelo actual («sube la pared una altura más»).
- **RF3** — Rechazar y reintentar internamente el código que no compila;
  nunca tocar el editor con código inválido.
- **RF4** — Responder preguntas sobre el lenguaje y el catálogo («¿qué
  engranajes hay?», «¿cómo meto un pin?») sin generar código.
- **RF5** — Mostrar el código propuesto antes de aplicarlo (o aplicarlo
  con deshacer, como la consola — el patrón Command ya existe).

### Técnicos

- **RT1** — El motor (`blockcad_engine`) sigue sin dependencias. Todo lo
  nuevo vive en `blockcad_chat`, instalable como extra:
  `pip install blockcad-engine[chat]`.
- **RT2** — Interfaz de proveedor abstracta; el proveedor concreto se
  elige por configuración.
- **RT3** — El prompt de catálogo se genera desde `catalogos.py`, no se
  escribe a mano (si mañana entra otro set, el chatbot lo aprende solo).
- **RT4** — La descarga del modelo es un comando explícito de instalación;
  en ejecución no hay red (modo local).
- **RT5** — Licencias: `llama-cpp-python` (MIT) y `huggingface-hub`
  (Apache-2.0) son compatibles con GPL-2.0-or-later. Los pesos del modelo
  no se distribuyen con el proyecto; cada modelo lleva su propia licencia
  (Qwen: Apache-2.0; Llama: licencia comunitaria de Meta) y el usuario los
  descarga por su cuenta.

### Hardware (modo local)

| Perfil | Modelo | Funciona |
|---|---|---|
| 8 GB RAM, sin GPU | Qwen2.5-Coder-7B Q4 | Sí, 5–30 s/respuesta |
| 4 GB RAM | 3B Q4 | Sí, con más reintentos |
| GPU 8 GB+ | 7B en GPU | Cómodo, 1–5 s |

## Riesgos y mitigaciones

| Riesgo | Prob. | Mitigación |
|---|---|---|
| El modelo inventa sintaxis o piezas | Alta con <3B | Few-shot + bucle de validación + (fase 2) gramática GBNF |
| Alucina identificadores de pieza | Media | El catálogo va en el prompt; el motor rechaza los inexistentes |
| Latencia frustrante en CPU | Media | Indicador de progreso; modelo 3B por defecto, 7B configurable |
| Peso de dependencias contamina el motor | — | Extra opcional `[chat]`; el motor no importa nada de eso |
| Razonamiento espacial débil (posiciones que chocan) | Media | Preferir `encima`/`en el agujero` sobre coordenadas crudas en los ejemplos: delegan la geometría al motor |
| Coste/privacidad si se usa API | — | Local por defecto; API opt-in |

El penúltimo punto merece subrayarse: **los ejemplos del prompt deben
favorecer las construcciones relativas** (`encima`, `en el agujero 2 de
chasis`, `repetir`). No solo compilan más a menudo — son exactamente las
construcciones donde el motor resuelve la geometría que a los LLM se les
da mal calcular.

## Plan por fases

1. **Fase 1 — núcleo sin UI** (el grueso del valor): paquete
   `blockcad_chat`, interfaz de proveedor, prompt con spec + catálogo +
   few-shot, bucle de validación. Probable con un script de consola.
2. **Fase 2 — integración web**: endpoint `/chat` y panel en el editor,
   reutilizando el camino de la consola (validar → insertar → deshacer).
3. **Fase 3 — modo local pulido**: comando de descarga de modelo,
   gramática GBNF del lenguaje, elección de modelo por hardware.
4. **Fase 4 (opcional) — afinado**: el motor puede *generar* dataset
   sintético (modelos aleatorios válidos → su código → descripciones),
   con el que afinar un modelo pequeño con LoRA. Solo si la fase 1–3 se
   queda corta con modelos locales.

## Conclusión

- Factible con esfuerzo moderado; la fase 1 es un paquete pequeño porque
  el motor ya aporta validación, errores con línea y deshacer.
- Sí, Hugging Face sirve para descargar el LLM: la ruta GGUF +
  `llama-cpp-python` corre en CPU, mantiene el uso sin conexión y es
  compatible en licencias. Qwen2.5-Coder-7B-Instruct es el candidato.
- La decisión de diseño más importante no es qué modelo usar sino **tratar
  al LLM como un generador de texto no confiable delante de un validador
  confiable** — que es justo lo que este motor ya es.
