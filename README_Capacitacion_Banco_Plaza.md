# Capacitación operativa y de seguridad: SOC con agentes de IA, Banco Plaza

Guía de todo lo que contiene el deck `Capacitacion_Operacion_Seguridad_Banco_Plaza.pptx`, cómo se construyó y qué debes validar antes de presentarlo.

## 1. Qué es

Una presentación de 54 láminas (16:9) para la reunión de capacitación operativa y de seguridad del SOC de Banco Plaza. Describe la plataforma de agentes de IA sobre AWS construida por Insbuilt. Se arma sobre la plantilla oficial de Landers/Insbuilt (portada, agenda, cierre, degradados y burbujas) con el contenido propio del proyecto.

- **Fuentes del contenido:** los documentos de implementación y evidencias del proyecto que estaban en tu Google Drive, más las capturas de consola de los servicios.
- **Notas del orador:** casi todas las láminas llevan notas con el guion de lo que debes decir.
- **Estilo visual:** diagramas con íconos de AWS, tarjetas con cifras, chevrones de proceso y gráficos nativos editables. Sigue la línea del deck de Impressa.

## 2. Marca y tipografía

| Elemento | Valor |
|---|---|
| Plantilla | Landers/Insbuilt (layouts originales) |
| Verde | `#7FAF29` |
| Cian | `#61C2D8` |
| Gris | `#475359` |
| Rojo | `#9D1D1C` |
| Complementos | Azul marino `#22304A` y ámbar `#E09B1A` (estilo Impressa) |
| Títulos | Dosis (la de la plantilla) |
| Cuerpo | Open Sans (tablas, tarjetas, etiquetas y gráficos) |

Dosis no está instalada en el entorno donde lo generé, así que mis renders usan una fuente de reemplazo. En un PowerPoint con Dosis y Open Sans el texto se verá más estrecho.

## 3. Estructura del deck

### Inicio
| # | Lámina |
|---|---|
| 1 | Portada |
| 2 | Agenda (8 puntos) |

### 01 · Contexto y arquitectura (láminas 3 a 20)
| # | Lámina | Qué muestra |
|---|---|---|
| 3 | Divisor 01 | |
| 4 | ¿Qué estamos operando? | 6 cifras clave y el camino de un hallazgo |
| 5 | Arquitectura general | 4 carriles: ingesta, procesamiento, agentes y acceso, más la entrega con Terraform |
| 6 | Recorrido de un evento | De Trellix ESM al analista, en 10 pasos |
| 7 | Ingesta y archivo | Kinesis, Firehose y S3, con sus controles de capacidad |
| 8 | Normalización R0 y reglas R1-R5 | Qué hace cada regla y cuáles usan IA |
| 9 | Agentes de IA | Investigador (v408) y Telegram (v298) |
| 10 | Qué puede y qué no puede hacer el agente | |
| 11 | Acceso | Portal web, API y Telegram |
| 12 | Diagrama de referencia | Mapa del 5-nov-2026 |
| 13-20 | Servicios en AWS (1/7 a 7/7) y configuración como código | Capturas de consola de Kinesis/EC2, SQS/ECS, AgentCore, Cognito/API Gateway, S3/DynamoDB, RDS/Athena/Glue, Lambda y pipelines |

### 02 · Operación diaria (láminas 21 a 31)
| # | Lámina |
|---|---|
| 21 | Divisor 02 |
| 22-24 | Panel operativo: trabajar un hallazgo, fuentes/NOC/perímetro, gestión y administración |
| 25 | Telegram en la operación diaria (horario de 24 h) |
| 26 | Cómo preguntarle al agente (hacer y evitar) |
| 27 | Rutina de turno (propuesta) |
| 28 | Monitoreo, alarmas y registros |
| 29 | Verificaciones: dónde mirar según el síntoma |
| 30-31 | Despliegue y gestión de cambios; versiones, promoción y rollback |

### 03 · Validador de calidad (láminas 32 a 41)
| # | Lámina |
|---|---|
| 32 | Divisor 03 |
| 33 | Cómo funciona: S3, Step Functions, Lambda, AgentCore y el juez Nova Pro |
| 34-36 | Capturas: Step Functions, ejecuciones y Lambda, banco v2 y bucket |
| 37 | Banco por hojas y 14 fases |
| 38 | Informe de una corrida y resultados |
| 39 | Línea de tiempo del 5 al 19 de noviembre |
| 40 | Resultados del Golden Set |
| 41 | Batería en vivo del 23-nov (portal 8/12, Telegram 10/12) |

### 04 · Seguridad (láminas 42 a 51)
| # | Lámina |
|---|---|
| 42 | Divisor 04 |
| 43 | Modelo de seguridad en capas |
| 44 | Cada pregunta pasa por seis controles |
| 45 | Identidad, perfiles y permisos (matriz de roles) |
| 46 | Respuesta XDR con aprobación humana |
| 47 | Protección de datos y retención |
| 48 | Las 121 pruebas de seguridad: 110 correctas, 9 parciales, 2 incorrectas |
| 49 | Hallazgos de seguridad y recomendaciones |
| 50 | Buenas prácticas |
| 51 | Pendientes abiertos y próximos pasos |

### Cierre
| # | Lámina |
|---|---|
| 52 | Divisor "Demostración Práctica" |
| 53 | Guion de la demostración (8 pasos, 30 min) |
| 54 | Cierre de Insbuilt |

## 4. Cifras que aparecen y de dónde salen

- **Ingesta:** 4,95 M de registros de Trellix en 24 h (5-nov), 3,5 GB, Kinesis con 4 shards y retención de 72 h, archivo en S3 por 15 días.
- **Plataforma:** 81 funciones Lambda, 58 fuentes de logs reportando, 2 agentes de IA de solo lectura.
- **Monitoreo (consola del 23-nov):** 99 alarmas de CloudWatch: 83 en OK, 15 en ALARM, 1 con datos insuficientes.
- **Golden Set:**
  - banco de 777 preguntas, 99 ejecuciones del validador al 23-nov;
  - investigador/Telegram: 70,8/79,7 % (17-nov, juez anterior), 83,9/83,4 % (18-nov completa), 82,9/86,0 % (18-nov ambos) y 83,3/84,8 % (19-nov);
  - re-evaluación de las mismas respuestas con el juez actual: 97,5 % y 96,7 %.
- **Seguridad:** 121 pruebas (110 correctas, 9 parciales, 2 incorrectas); no se logró vulnerar el agente.
- **Batería en vivo del 23-nov:** portal 8 de 12, Telegram 10 de 12.

## 5. Qué debes validar antes de presentar

1. **Matriz de roles (lámina 45):** la armé a partir de lo que dice el documento. Confírmala con quien administra los grupos de Cognito.
2. **Rutina de turno (lámina 27):** es una propuesta mía, no viene del documento.
3. **Alarmas en ALARM (láminas 28 y 51):** las 15 son del 23-nov. Actualiza el dato el día de la reunión.
4. **Hallazgos de seguridad (lámina 49):** confirma con Insbuilt cuáles ya se corrigieron en las versiones v408 y v298.
5. **Retención de 15 días (lámina 47):** el banco debe confirmar si cubre sus exigencias. Es configurable.
6. **Contraste de títulos:** sin franja blanca, el título verde y el subtítulo cian tienen poco contraste donde el degradado es más oscuro. Si molesta, se cambia a un color más oscuro o a blanco.
7. **Textos recortados:** en la lámina 8, el cuadro "DLQ = trabajo que falló" tiene el texto cortado abajo. Tras el último ajuste de los chevrones no volví a renderizar, así que revisa que "AskAgents", "Detección" y similares no se partan.

## 6. Cómo se construyó (por si hay que regenerarlo)

El deck se genera con Python (`python-pptx`) sobre la plantilla de Landers. Los scripts viven en el directorio temporal de la sesión y **no están en el repositorio**:

`/tmp/claude-0/-home-user-claude/170876a7-dc0f-5839-a55f-fb3fc3133bc4/scratchpad/build/`

| Archivo | Para qué sirve |
|---|---|
| `build2.py` | Ejecuta las partes `a.py` a `d.py` en un mismo espacio de nombres y guarda el PPTX |
| `lib.py` y `lib2.py` | Funciones de dibujo: títulos, tarjetas, tablas, chevrones, anillos, carriles, íconos, píldoras |
| `parts/a.py` | Cabecera, portada y agenda |
| `parts/b.py` | Sección 01 y capturas de servicios |
| `parts/c.py` | Sección 02 |
| `parts/d.py` | Secciones 03 y 04, demostración, cierre, orden final y guardado |
| `img/` y `ico/` | Capturas convertidas y íconos de servicios AWS |

Si el entorno se recicla, esos scripts se pierden. Si quieres conservarlos, pídeme que los suba al repositorio. Los cambios de contenido se pueden pedir directamente. Lo que ya está en el repositorio es el PPTX y este archivo.

## 7. Dónde está

- Deck: `/home/user/claude/Capacitacion_Operacion_Seguridad_Banco_Plaza.pptx`
- Rama: `claude/epic-mccarthy-lt2ivs`
