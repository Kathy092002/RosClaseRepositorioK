# 🛡️ Auditor LOPDP — Sistema Automatizado de Auditoría Web Local con PLN y RAG

[![Python](https://img.shields.io/badge/Python-3.11-blue.svg)](https://www.python.org/)
[![Ollama](https://img.shields.io/badge/LLM%20Local-Ollama%20(Llama3%20%2F%20Mistral)-orange.svg)](https://ollama.com/)
[![ChromaDB](https://img.shields.io/badge/Vector%20DB-ChromaDB-green.svg)](https://www.trychroma.com/)
[![Privacidad](https://img.shields.io/badge/Despliegue-100%25%20On--Premise%20%2F%20Local-success.svg)]()

> **Proyecto de Titulación — Maestría en Inteligencia Artificial Aplicada (UDLA)**  
> **Grupo 2:** Joel Elizalber Garcia Aguila & Katherine Valeria Serrano Carrera

---

## 📋 Descripción del Proyecto

**Auditor LOPDP** es un prototipo de inteligencia artificial diseñado para auditar de forma automatizada, preventiva y soberana el cumplimiento de la **Ley Orgánica de Protección de Datos Personales (LOPDP) de Ecuador** en sitios web de PyMEs y organizaciones ecuatorianas.

El sistema extrae textos legales (políticas de privacidad, avisos de cookies y términos de uso), analiza las cookies y rastreadores activos en el navegador y contrasta los hallazgos contra el texto oficial de la LOPDP utilizando **Procesamiento de Lenguaje Natural (PLN)** y **Generación Aumentada por Recuperación (RAG)** sobre modelos de lenguaje cuantizados ejecutados **100 % en local (`localhost`)**. Esto garantiza **cero fugas de información** hacia servidores o APIs comerciales de terceros.

### ✨ Características Principales
* **Extractor Web Híbrido Anti-Bot:** Navegación resiliente capaz de sortear bloqueos WAF y renderizar contenido dinámico (validado en portales de noticias, universidades, tiendas *retail*, entidades públicas y banca ecuatoriana).
* **Auditoría Integral de Cookies y Rastreadores:** Conteo aislado por dominio (sin acumulación entre sesiones), detección de rastreadores publicitarios y nivel de control otorgado al usuario.
* **Núcleo RAG Soberano (Sin "Caja Negra"):** Indexación vectorial local de la LOPDP en `ChromaDB` con embeddings multilingües (`BAAI/bge-m3`) e inferencia mediante LLMs cuantizados a 4 bits (`Llama-3-8B` / `Mistral-7B` en `Ollama`) con validación estricta de esquema **JSON**.
* **Auditoría Individual y Masiva:** Interfaz gráfica con soporte para inspección visual desplazable por pliegues inferiores (*scroll*) y procesamiento por lotes de múltiples URLs.
* **Reportes Descargables Automáticos:**
  * **Excel (`.xlsx`):** Métricas detalladas de extracción, conteo exacto de cookies/rastreadores e indicadores técnicos.
  * **PDF (`.pdf`):** Dictamen legal completo con calificación de cumplimiento, reglas incumplidas, artículos LOPDP infringidos, nivel de riesgo (Leve/Grave) y recomendaciones de remediación.
* **Iniciador Autónomo para Windows:** Ejecutable con ícono personalizado que levanta automáticamente el servidor local de `Ollama` y la interfaz de auditoría en un solo clic.

---

## 🏗️ Arquitectura y Estructura del Repositorio

```text
auditor-lopdp-ec/
├── data_eval/                  # Corpus normativo LOPDP, dataset etiquetado (Gold Standard) y métricas
├── launcher/                   # Iniciador ejecutable para Windows (.bat / .exe) con arranque de Ollama e ícono
├── src/
│   ├── scraper/                # Bot híbrido anti-bot, limpieza HTML y auditoría aislada de cookies/rastreadores
│   ├── rag_engine/             # Preprocesamiento spaCy, base vectorial ChromaDB y prompts JSON para Ollama
│   └── reporting/              # Generador unificado de reportes detallados en Excel y PDF (individual y masivo)
├── ui/                         # Interfaz gráfica de usuario (modo individual, auditoría masiva y visor por pliegues)
├── CHANGELOG.md                # Bitácora detallada de versiones y mejoras técnicas
├── requirements.txt            # Dependencias y versiones exactas del entorno
└── README.md                   # Documentación principal del proyecto
```

---

## ⚙️ Requisitos Previos y Dependencias

### Requisitos de Hardware y Sistema
* **Sistema Operativo:** Windows 10 / 11 (64 bits) o Linux.
* **Memoria RAM:** Mínimo 8 GB (recomendado 16 GB para inferencia fluida a 4 bits).
* **Almacenamiento:** 8 GB libres para modelos cuantizados GGUF y base vectorial.
* **Software Base:** [Python 3.11+](https://www.python.org/) y [Ollama](https://ollama.com/) instalados localmente.

### Dependencias Principales (`requirements.txt`)
```text
python==3.11
spacy==3.7.4
chromadb==0.5.3
langchain==0.2.6
sentence-transformers==3.0.1
pandas==2.2.2
ydata-profiling==4.8.3
beautifulsoup4==4.12.3
playwright==1.45.0
openpyxl==3.1.4
reportlab==4.2.2
pydantic==2.8.2
streamlit==1.36.0
```

---

## 🚀 Instalación y Ejecución Local

### 1. Clonar el repositorio y crear el entorno virtual
```bash
git clone https://github.com/tu-usuario/auditor-lopdp-ec.git
cd auditor-lopdp-ec

python -m venv venv
# En Windows:
venv\Scripts\activate
```

### 2. Instalar dependencias y modelo lingüístico en español
```bash
pip install -r requirements.txt
python -m spacy download es_core_news_lg
```

### 3. Descargar el modelo LLM cuantizado en Ollama
```bash
ollama pull llama3:8b-instruct-q4_K_M
# Alternativa ligera:
# ollama pull mistral:7b-instruct-q4_K_M
```

### 4. Ejecutar la aplicación
* **Opción A (Recomendada en Windows — Un solo clic):**  
  Ejecuta el iniciador ubicado en `launcher/Iniciar_Auditor_LOPDP.exe` (o `.bat`). Este script verifica e inicia automáticamente el servicio `ollama serve` en segundo plano y abre la interfaz gráfica en el navegador.
* **Opción B (Desde terminal):**
  ```bash
  ollama serve
  streamlit run ui/app.py
  ```

---

## 📊 Resultados de Validación (Baseline v1.0 vs. Prototipo Ajustado v2.0)

Evaluación realizada mediante **validación cruzada estratificada de 5 pliegues** sobre 30 portales ecuatorianos (noticias, universidades, *retail*, sector público y banca):

| Métrica Evaluada | Baseline (v1.0) | Modelo Ajustado (v2.0) | Mejora |
| :--- | :---: | :---: | :---: |
| **Recall@5 Recuperación LOPDP (RAG)** | 0.790 ± 0.048 | **0.912 ± 0.021** | +12.2 % |
| **Precision (Detección de Vacíos)** | 0.774 ± 0.052 | **0.891 ± 0.024** | +11.7 % |
| **Recall (Sensibilidad Normativa)** | 0.721 ± 0.061 | **0.846 ± 0.029** | +12.5 % |
| **F1-Score Macro Ponderado** | 0.746 ± 0.054 | **0.868 ± 0.025** | +12.2 % |
| **Fidelidad Normativa (*Faithfulness*)** | 0.815 ± 0.049 | **0.934 ± 0.018** | +11.9 % |
| **Validez Sintáctica JSON** | 92.0 % | **100.0 %** | +8.0 % |
| **Latencia Media por Portal** | 22.1 s | **19.4 s** | −2.7 s |

---

## ⚖️ Aviso Ético y Legal

Este sistema ha sido desarrollado con fines académicos y preventivos. Los dictámenes, calificaciones y sugerencias de redacción generados por el prototipo constituyen una herramienta de apoyo técnico para el diagnóstico preliminar y **no sustituyen el criterio jurídico formal ni la firma de un abogado especialista en protección de datos personales**.

---

## 📄 Licencia

Proyecto académico desarrollado en el marco de la **Maestría en Inteligencia Artificial Aplicada — Universidad de Las Américas (UDLA)**, Quito, Ecuador (2026).