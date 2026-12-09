Bitácora Técnica y Registro de Cambios 

Proyecto: Sistema Automatizado de Auditoría de Texto Web Local para el Cumplimiento de la LOPDP en PyMEs de Ecuador

Grupo: Group 2 — Joel Elizalber Garcia Aguila & Katherine Valeria Serrano Carrera

Programa: Maestría en Inteligencia Artificial Aplicada (UDLA)

Todos los cambios notables, hitos de desarrollo, experimentos y correcciones del prototipo se documentan cronológicamente en este archivo.

1. [v2.0-final-opt] — 2026-12-08: Optimizaciones Mayores y Paridad de Reportes (Entrega S5)

Añadido (Reportes): Unificación del motor de renderizado PDF (src/reporting/) para que la auditoría masiva genere el desglose completo por cada URL (reglas incumplidas, artículos LOPDP infringidos, nivel de severidad, calificación global y recomendaciones), alcanzando paridad total con el reporte individual.

Añadido (Interfaz UI): Implementación de contenedor desplazable independiente y vista detallada por pliegues inferiores (scroll) en la interfaz gráfica (ui/), permitiendo inspeccionar hallazgos por sección en portales extensos sin cortes visuales.

Cambiado (RAG & Embeddings): Optimización de hiperparámetros en ChromaDB: reducción de chunk_size de 500 a 320 tokens con chunk_overlap=50, incremento de recuperación top_k de 3 a 5 y migración al modelo multilingüe BAAI/bge-m3.

Cambiado (Inferencia LLM): Calibración de temperatura a 0.05, incorporación de Few-Shot Prompting anclado a artículos de la LOPDP y validación estricta de salida JSON mediante Pydantic (100 % de validez sintáctica).

Validado: Ejecución de validación cruzada estratificada de 5 pliegues sobre 30 portales ecuatorianos, elevando el F1-Score macro de 0.746 a 0.868 ± 0.025 y reduciendo la latencia media a 19.4 s.

2. [v1.5-batch-ui] — 2026-11-28: Auditoría Masiva e Iniciador Autónomo para Windows

Añadido (Interfaz UI): Nueva ventana/pestaña de auditoría masiva por lotes, permitiendo procesar múltiples URLs en cola y actualizar automáticamente los descargables consolidados en Excel y PDF.

Añadido (Launcher Windows): Creación de ejecutables iniciadores para Windows (launcher/) con ícono personalizado para diferenciar la aplicación y rutina de arranque automático de Ollama en segundo plano antes de desplegar la interfaz.

Corregido (UI): Resolución de errores de renderizado en pantalla y bloqueo de estado durante ejecuciones prolongadas.

3. [v1.2-cookie-fix] — 2026-11-20: Auditoría de Cookies, Rastreadores y Pipeline Analítico

Añadido (Auditoría Técnica): Implementación del módulo de detección de cookies, rastreadores publicitarios e información recopilada/solicitada, realizando el cruce normativo directo con la LOPDP tanto en la recolección como en los reportes.

Añadido (Reportes): Creación de exportadores automáticos en Excel (.xlsx) con métricas exactas de cookies y nivel de control de usuario por sitio, y PDF (.pdf) con el dictamen individual auditado.

Añadido (Analítica): Integración del pipeline de datos con Pandas, ydata-profiling, spaCy (es_core_news_lg), ChromaDB y salidas JSON para consolidar métricas de extracción, limpieza e indicadores clave LOPDP.

Corregido (Scraper): Eliminación del conteo acumulado de cookies entre sesiones secuenciales mediante reinicio explícito del contexto de almacenamiento al pasar de una URL a otra.

4. [v1.0-baseline] — 2026-11-10: Prototipo Mínimo Viable (MVP) y Batería de Pruebas en Ecuador

Añadido (Scraper): Implementación del bot extractor web funcional en entorno local (localhost) y desarrollo del modo híbrido anti-bot para sortear protecciones WAF y renderizar menús dinámicos.

Añadido (Base Normativa): Estructuración e indexación inicial del texto oficial de la Ley Orgánica de Protección de Datos Personales (LOPDP, 2021) en base vectorial local.

Validado (Benchmark Inicial): Ejecución de pruebas de campo sobre 10 portales web ecuatorianos segmentados en 4 categorías más un caso de estrés bancario:

Portales de noticias: elcomercio.com, eltelegrafo.com.ec, elhoy.com (filtrado de alta densidad de banners y footers).

Universidades: udla.edu.ec, usfq.edu.ec (estructuras institucionales).

Tiendas / Retail: computron.com.ec, kfc.com.ec (menús dinámicos y catálogos).

Entidades públicas: sri.gob.ec, registrodelapropiedad.quito.gob.ec (latencia elevada y certificados/portales propios).

Entorno controlado de alta seguridad: bancopichincha.com (validación de resiliencia anti-bot).

5. [v0.2-design] — 2026-10-25 Diseño Metodológico y Corpus Etiquetado (Entrega S4)

Definición del pipeline de datos reproducible, protocolo ético de scraping (robots.txt y rate-limiting de 2 segundos) y partición estratificada del corpus anotado (Gold Standard).

Definición del modelo baseline híbrido determinista-vectorial (spaCy Matcher + búsqueda densa por similitud coseno).

6. [v0.1-research] — 2026-10-12: Revisión Sistemática y Diagnóstico Empírico (Entrega S3)

Revisión sistemática de literatura (10 fuentes clave en IEEE, Scopus, SpringerLink y arXiv) sobre auditoría automatizada de políticas de privacidad, RAG y cuantización de LLMs locales.

Identificación manual de los 5 vacíos normativos más frecuentes en sitios web de PyMEs ecuatorianas (canales ARCO+, base de legitimación, plazos de conservación, identificación de Responsable/DPD y transferencias internacionales).
