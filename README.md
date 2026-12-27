<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img alt="IA aplicada a empresas, del caso de uso al prototipo" src="assets/hero-light.svg" width="100%">
</picture>

Vengo de la ciencia de datos y trabajo con foco en producto. Ayudo a organizaciones a encontrar dónde la IA aporta valor, construyo agentes y prototipos que lo demuestran y mido si funcionan, con la privacidad de los datos como requisito desde el principio.

**Máster en Ciencia de Datos** · Agentes de IA · Automatización · RAG · Modelos predictivos

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/cases-dark.svg">
  <img alt="Cuatro proyectos: anonimizador de documentos 100 % local, predicción electoral con 6,53 escaños de error, previsión del 911 con MAPE 8,1 % y detección de melanomas con AUC 0,961" src="assets/cases-light.svg" width="100%">
</picture>

## Soluciones de IA para empresas

| Proyecto | Qué resuelve | Tecnología | Código |
|---|---|---|---|
| [**Anonimizador**](https://github.com/oriol1424/anonimizador) | Anonimiza Word y PDF, también escaneados, en local, para que un despacho de abogados pueda usar IA sin exponer datos de clientes. | PySide6, OCR, ONNX | público |
| [**Mapeador de ecosistemas territoriales**](https://github.com/oriol1424/eocosistem_mapper) | Cuatro agentes investigan una zona y clasifican empresas, academia, administración y sociedad civil. Verifican la ubicación con el polígono real y entregan un Excel con una hoja por categoría. | Python, Streamlit, Groq, Gemini, OpenAI o Claude, Shapely | público |
| **Cercador de Jurisprudència** | Buscador de jurisprudencia y legislación andorrana con análisis del caso e IA local opcional. Los documentos no salen del ordenador. | SQLite FTS5, embeddings, llama.cpp | privado |
| **Chronos** | ERP multiempresa para constructoras, nacido de un proyecto real en producción. Incluye fichaje desde el móvil, obras y tareas, maquinaria, presupuestos y facturación, horas extra y prenómina, ausencias, proveedores y gastos, paneles y exportación a Excel. Los datos de cada empresa están aislados, y lo construyó un equipo de agentes con revisiones de seguridad. | TypeScript, Supabase (PostgreSQL), Claude Code | privado |
| **Web para una pyme de reparación de máquinas de coser** | Web bilingüe (castellano y catalán) en WordPress con tema propio. Tiene formulario para pedir reparaciones con fotos y antispam, WhatsApp, mapa y analítica que solo se activan con consentimiento. Cumple LSSI, RGPD y cookies, y la accesibilidad WCAG 2.2 AA. Pasa 194 pruebas automáticas y la construyó un equipo de agentes (contenidos, diseño, maquetación, integraciones y revisión crítica). | WordPress, PHP, Playwright, Claude Code | privado |

## Agentes que construyen producto

| Proyecto | Qué es | Tecnología | Código |
|---|---|---|---|
| **LexiFlow** | App para aprender idiomas de forma dinámica, adaptada al nivel y al ritmo de cada persona. La diseñaron 7 agentes especialistas, y 3 agentes críticos revisan su trabajo. | Claude Code, TypeScript, Supabase | privado |
| **Alt Data Lab** | Investigación cuantitativa con datos alternativos, coordinada por 15 agentes de dirección, rigor, riesgo y cumplimiento. | Python, Claude Code | privado |
| **PisoScore** | Producto creado por un equipo de agentes (orquestador, infraestructura, seguridad) a partir de una especificación. | TypeScript, Supabase | privado |

## Ciencia de datos y machine learning

| Proyecto | Resultado | Tecnología | Código |
|---|---|---|---|
| **Predicción electoral sin encuestas** (TFM) | Reparto de los 350 escaños del Congreso a partir de datos socioeconómicos municipales: 6,53 escaños de error medio frente a 2023. | XGBoost, SHAP, KNN espacial, D'Hondt | privado |
| **SafeGuard AI** | Detección en vídeo de casco y chaleco en obras, con registro de infracciones. YOLOv8n frente a SSD300. | PyTorch, YOLOv8, Optuna | privado |
| **Previsión de llamadas al 911** (en equipo) | Previsión diaria a 30 días para planificar turnos, con un MAPE del 8,1 %. | Prophet, ARIMA | privado |
| **RoBERTa frente a Qwen3 con LoRA** | Clasificación de emociones: un encoder clásico contra un LLM pequeño ajustado con LoRA (F1 0,56). | Transformers, PEFT | privado |
| **Clasificador de melanomas** | CNN desde cero con Grad-CAM y umbral ajustado para no perder positivos: AUC 0,961. | PyTorch, Optuna | privado |
| **Modelo estadístico de churn** | Qué clientes se van y por qué, con regresión logística y ajuste del umbral. | R, caret | privado |

<sub>La mayoría del código es privado porque son trabajos académicos, en equipo o para terceros. Si te interesa alguno, escríbeme y lo comentamos.</sub>

## Cómo llevo la IA a una organización

**Diagnóstico** del proceso y de los datos → **caso de uso** con un KPI claro → **prototipo** en días → **implantación** cuidando seguridad y privacidad → **medición** del impacto en lenguaje de negocio.

## Herramientas

**Lenguajes** Python · R · SQL · TypeScript  
**IA aplicada** agentes y multiagente · RAG · APIs de Claude, Gemini, OpenAI y Groq · IA local (llama.cpp, ONNX)  
**Modelos** scikit-learn · XGBoost · PyTorch · Transformers · YOLOv8 · Prophet  
**Datos y producto** pandas · PostgreSQL · MongoDB · Streamlit · Supabase
