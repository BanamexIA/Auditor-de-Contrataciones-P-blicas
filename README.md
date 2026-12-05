# Agente Auditor de Contrataciones Públicas

Sistema de agentes de IA que convierte una pregunta en lenguaje natural sobre contrataciones
públicas de México en un **caso auditable**: consulta los datos con SQL de solo lectura, revisa
su calidad, detecta señales de riesgo con reglas explicables, recupera la norma vigente a la
fecha del contrato y genera un reporte PDF con sus citas verificadas. Un auditor humano decide
cada señal y todo queda en una bitácora que solo crece.

Reto Banamex × Tecnológico de Monterrey, TC3009C (Opción 2: Data Steward agéntico).

> **Las señales son indicios para revisión humana, no determinaciones de fraude, corrupción o
> responsabilidad legal.**

## Propósito

Revisar contrataciones públicas es lento y manual: los datos están repartidos entre ComprasMX,
CompraNet histórico y el listado 69-B del SAT, y tienen problemas de calidad. Un analista tiene
que cruzar las fuentes, detectar patrones de riesgo, encontrar la norma aplicable y documentar
todo. Un LLM de chat no sirve para esto en un banco porque inventa datos y citas y no deja rastro.

El sistema automatiza ese trabajo con tres principios:

- **Lo crítico es determinista.** El LLM solo redacta el SQL y el texto del reporte; la detección
  son reglas con umbral y las citas se verifican contra el texto recuperado.
- **Bloquear antes que adivinar.** Si falta información, el caso se detiene con un motivo claro.
- **Todo es trazable.** Cada SQL, llamada al modelo, norma citada y decisión queda en la bitácora.

## Integrantes del equipo

| Nombre | Matrícula | Usuario de GitHub | Frente |
|---|---|---|---|
| Alean Reynoso| A01800849 | AleanReynoso | Agente Consulta |
| Mario Alberto Pérez | A01799928| Marioooba | Agente Detección / Normativo y corpus (RAG) |
|Aarón Ramírez Pulido | A01749666|apachai-aaron | Agente Detección / Normativo y corpus (RAG) |
|Michelle Rergis |A01798576 | MichelleRergisN | Agente Reportes |
| Ana Paula Moreno |A01751886 | anapauuu31 | Orquestador (LangGraph) |
| Violeta Daniela Ávila | A01753312 | A01753312 | Front end y cognito |
| Emilio Torres Paul | A01753010 | a01753010-ui| Frontend |
| Emiliano Caballero | A01749050| wolvg2 | Backend, despliegue e integración |

## Arquitectura

![Arquitectura](Arquitectura.png)

```
Navegador (auditor) ──► Flask: API + front React compilado (mismo origen)
                          ├─ Autenticación: Cognito (OIDC) o login local + rol en la base
                          ├─ Orquestador LangGraph: consulta → calidad → detección →
                          │                         normativo → reporte → en revisión
                          ├─ Agente Consulta   (LLM → SQL validado; rol agent_ro)
                          ├─ Agente Detección  (4 reglas con umbrales en la base)
                          ├─ Agente Normativo  (RAG híbrido: pgvector + texto completo)
                          ├─ Agente Reportes   (PDF + verificador de citas + SHA-256)
                          └─ Servidor MCP      (herramientas gobernadas con bitácora)
                        PostgreSQL + pgvector: clean.* (datos), audit.* (casos, bitácora,
                          señales, decisiones), rag.* (normas), config.*, telemetry.*
Laptops del equipo (Ollama: qwen2.5:7b + nomic-embed-text) por red privada Tailscale
S3 (o disco local): reportes PDF
```

Detalle y decisiones de diseño: [ARQUITECTURA.md](ARQUITECTURA.md),
[docs/arquitectura-data-steward.md](docs/arquitectura-data-steward.md) y
[docs/resumen-proyecto-pitch.md](docs/resumen-proyecto-pitch.md).

## Tecnologías

| Capa | Tecnología |
|---|---|
| Backend y API | Python 3.12, Flask 3.1, SQLAlchemy 2.0, psycopg 3 |
| Orquestación de agentes | LangGraph 1.2, servidor MCP (`mcp` 2.3) |
| Modelos | Ollama local: `qwen2.5:7b` (generación) y `nomic-embed-text` (embeddings) |
| Validación de SQL | sqlglot |
| Base de datos | PostgreSQL 17 con pgvector (imagen `pgvector/pgvector:pg17`) |
| Reportes | ReportLab, pydantic |
| Front-end | React 18, TypeScript 5.6, Vite 5, pdf.js, `react-oidc-context` |
| Autenticación | Amazon Cognito (OIDC, PyJWT) con login local de respaldo |
| Infraestructura | Docker Compose, AWS EC2 y S3 (AWS Academy), Tailscale |

Las versiones exactas están en [requirements.txt](requirements.txt),
[backend/requirements.txt](backend/requirements.txt) y
[frontend/package.json](frontend/package.json).

## Estructura del repositorio

| Carpeta | Contenido |
|---|---|
| [backend/](backend/) | API Flask: casos, bitácora, decisiones, usuarios y autenticación, registro de laptops (`agentes`), orquestador LangGraph, servidor MCP (`herramientas`), reportes y almacén, prueba de carga |
| [agents/consulta/](agents/consulta/) | Agente Consulta: prompt, validador de SQL, cobertura de las fuentes y conceptos fuera de alcance |
| [agente_deteccion/](agente_deteccion/) | Agente Detección: reglas de riesgo, umbrales, ranking y ficha de señal, con sus pruebas |
| [agente_reporte/](agente_reporte/) | Agente Reportes: redactor, plantilla PDF y verificador de citas, con sus pruebas |
| [rag/](rag/) | Corpus normativo oficial (PDF y fragmentos JSONL con vigencia), fragmentador y búsqueda híbrida |
| [llm/](llm/) | Clientes de LLM (Ollama y proveedor cloud solo para benchmark) |
| [telemetry/](telemetry/) | Telemetría de llamadas al modelo (tokens, latencia, GPU) |
| [etl/](etl/) | Carga raw → staging → clean y migraciones SQL numeradas (`etl/sql/`) |
| [init/](init/) | SQL de inicialización de PostgreSQL (esquemas, roles y extensiones) |
| [eval/](eval/) | Casos de evaluación (golden set, consulta, detección, escenario completo), runners y resultados versionados en `eval/results/` |
| [tests/](tests/) | Pruebas automatizadas del backend, agentes, RAG, ETL y evaluación |
| [frontend/](frontend/) | Aplicación web del auditor (chat, visor de reporte, señales, casos, bitácora) |
| [agent_host/](agent_host/) | Verificación de una laptop como motor de inferencia |
| [deploy/](deploy/) | Scripts de arranque, respaldo y restauración en EC2 |
| [scripts/](scripts/) | Utilidades: aplicar migraciones, verificar datos, probar la API |
| [data/](data/) | Instrucciones para descargar las fuentes públicas (los CSV no se versionan) |
| [docs/](docs/) | Documentación técnica (ver abajo) |
| `muestra.json` | 500 contratos reales de datos abiertos usados como fixture de pruebas |

### Prompts y agentes

- **Todos los prompts del sistema y de desarrollo, con su texto:** [docs/prompts.md](docs/prompts.md).
- Prompt del Agente Consulta: [agents/consulta/prompt.py](agents/consulta/prompt.py), con
  ejemplos de [eval/examples.yaml](eval/examples.yaml) y el golden set
  [eval/golden_set.yaml](eval/golden_set.yaml).
- Redacción del reporte: [agente_reporte/agente_reporte/redactor.py](agente_reporte/agente_reporte/redactor.py).
- Flujo del orquestador: [backend/orquestador/grafo.py](backend/orquestador/grafo.py) y
  [docs/orquestador.md](docs/orquestador.md).
- Herramientas MCP: [backend/herramientas/](backend/herramientas/) y [docs/mcp.md](docs/mcp.md).

### Documentación técnica

| Documento | Tema |
|---|---|
| [docs/prompts.md](docs/prompts.md) | Prompts que el sistema envía al modelo y prompts usados durante el desarrollo |
| [docs/guia-entorno-local.md](docs/guia-entorno-local.md) | Guía detallada del entorno local: base, ETL, RAG, clientes LLM, telemetría y benchmark |
| [docs/api.md](docs/api.md) y [docs/contratos/](docs/contratos/README.md) | Endpoints y reglas de negocio (estados del caso, bitácora, decisiones, reportes, autenticación) |
| [docs/diccionario_datos.md](docs/diccionario_datos.md) | Diccionario de la capa `clean`, linaje y calidad |
| [docs/umbrales.md](docs/umbrales.md) | Umbrales de las reglas de detección |
| [docs/despliegue.md](docs/despliegue.md), [docs/guia-front-ec2.md](docs/guia-front-ec2.md) | Despliegue en AWS |
| [docs/guia-agente-laptop.md](docs/guia-agente-laptop.md) | Prestar una laptop como motor de inferencia |
| [docs/guia-cognito.md](docs/guia-cognito.md) | Inicio de sesión con Cognito |
| [docs/comparativa_modelos.md](docs/comparativa_modelos.md) | Comparativa de modelos |
| [docs/planeacion/](docs/planeacion/) | Planes de avance y de tareas usados durante el desarrollo |

## Requisitos

- Docker Desktop con Docker Compose v2 y Git.
- Python 3.12 (para ETL, carga del corpus, evaluación y pruebas fuera de Docker).
- Node.js 18+ solo si se desarrolla el front con recarga en caliente (la imagen de Docker ya lo compila).
- [Ollama](https://ollama.com/) en una laptop, idealmente con GPU NVIDIA de 6 GB de VRAM o más
  (con CPU funciona, unas 7 veces más lento).
- Las fuentes de datos públicas (ver [data/README.md](data/README.md)).

## Instalación y ejecución

Resumen del camino local. Cada paso está detallado en
[docs/guia-entorno-local.md](docs/guia-entorno-local.md).

1. **Configurar variables.** Copia la plantilla y cambia todas las contraseñas y `AUTH_SECRET`:

   ```powershell
   Copy-Item .env.example .env
   python -c "import secrets; print(secrets.token_urlsafe(48))"   # valor para AUTH_SECRET
   ```

   `.env` está en `.gitignore`; no lo subas. Las variables de Cognito son opcionales: sin ellas
   solo hay login local.

2. **Levantar la base y el backend** (el backend sirve también el front compilado):

   ```powershell
   docker compose up -d --build
   .\scripts\init_db.ps1                 # aplica las migraciones de etl/sql/ en orden
   Invoke-RestMethod http://localhost:5000/health
   ```

3. **Cargar los datos.** Descarga los CSV a `data/raw/` y corre el ETL con la fecha real de descarga:

   ```powershell
   python -m pip install -r requirements.txt -r backend/requirements.txt
   python etl\run_etl.py --fecha-descarga AAAA-MM-DD --load-raw
   ```

4. **Preparar Ollama y el corpus normativo:**

   ```powershell
   ollama pull qwen2.5:7b
   ollama pull nomic-embed-text
   python -m rag.cli setup
   Get-ChildItem rag\corpus\*.jsonl | ForEach-Object { python -m rag.cli ingest --jsonl $_.FullName }
   ```

5. **Crear un usuario y registrar una laptop de inferencia:**

   ```powershell
   docker compose exec backend python -m backend.usuarios alta --usuario admin --rol admin
   docker compose exec backend python -m backend.agentes alta --usuario admin --nombre <equipo-tailscale>
   ```

   El nombre es el de la laptop en Tailscale; la laptop debe exponer Ollama a esa red
   ([docs/guia-agente-laptop.md](docs/guia-agente-laptop.md)).

6. **Usar el sistema** en `http://localhost:5000/`: inicia sesión, escribe una pregunta (por
   ejemplo, *"Contratos de 2026 con proveedores en el listado 69-B"*), revisa la tabla y el SQL,
   genera el reporte, decide las señales y consulta la bitácora.

### Pruebas y evaluación

```powershell
python -m pip install pytest
python -m pytest -q
```

La suite (618 pruebas al 2 de diciembre de 2026) usa dobles de prueba y `muestra.json`; no
necesita base de datos ni Ollama. Las evaluaciones con modelo y base reales están en
[eval/](eval/):

```powershell
python -m eval.run_benchmark --validate-only        # valida el golden set sin conectarse
python -m eval.run_consulta                          # casos del Agente Consulta
python -m eval.run_deteccion                         # casos de detección
python -m eval.run_escenario                         # escenario completo de punta a punta
```

Los resultados de las corridas usadas en el análisis están en [eval/results/](eval/results/).

## Seguridad y datos

- No se versionan secretos: `.env` está ignorado y [.env.example](.env.example) solo trae
  valores de ejemplo que deben cambiarse. En AWS, las credenciales salen del rol de la instancia.
- El SQL generado por el modelo se ejecuta con el rol `agent_ro` (solo lectura), en una
  transacción `READ ONLY`, sobre vistas permitidas y con `LIMIT`.
- Los modelos corren en laptops del equipo: ningún dato se envía a un proveedor de IA externo.
- Los datos de contratos son **datos abiertos** publicados por el gobierno federal (ComprasMX,
  CompraNet y SAT). Algunos proveedores son personas físicas, por lo que incluyen nombre y RFC;
  se usan solo para el análisis y las pruebas. Los CSV completos no se incluyen en el repositorio.
- El corpus normativo son leyes y reglamentos oficiales publicados por la Cámara de Diputados.

## Limitaciones conocidas

- **Umbrales provisionales:** los de las reglas de detección los propuso el equipo y falta
  validarlos con expertos del socio formador ([docs/umbrales.md](docs/umbrales.md)).
- **Alcance de las fuentes:** no registran pagos, sanciones ni modificaciones de contratos; el
  sistema lo declara en lugar de responder.
- **Corpus:** falta el reglamento de la LAASSP de 2010; el texto de la LOPSRM es el consolidado vigente.
- **Listas grandes:** cada caso analiza hasta 200 contratos y avisa el total; para universos
  grandes hay que acotar la pregunta por institución, proveedor o periodo.
- **Interpretación de campos:** algunos campos de las fuentes siguen *por confirmar*
  ([docs/preguntas_socio_formador.md](docs/preguntas_socio_formador.md)) y la clasificación de
  tipos de procedimiento es preliminar.
- **Inferencia:** el flujo completo necesita al menos una laptop con Ollama registrada por su
  nombre en Tailscale; con CPU un caso tarda unos 5 minutos contra ~45 s con GPU.
- **Infraestructura académica:** el despliegue usa AWS Academy (credenciales y recursos
  temporales). En producción, TI operaría los motores de inferencia y la URL.

## Historial

El historial completo de cambios está en los commits y pull requests del repositorio. La rama
`integracion-demo` reúne la versión integrada de todos los frentes.

## Notas adicionales

El historial de commits no refleja por completo la participación de todo el equipo. Algunos integrantes tuvieron problemas técnicos con GitHub: en ciertos casos abrieron pull requests que no se pudieron integrar, y en otros compartieron su trabajo directamente para que otro integrante lo subiera al repositorio. Por eso esas aportaciones aparecen bajo el nombre de quien hizo el commit y no de quien las desarrolló.

Esto no significa que esos integrantes no hayan participado; todos contribuyeron al proyecto.
