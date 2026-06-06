# 🤖 MiTienda.cl – Agente Funcional con LangChain

Proyecto desarrollado para la **Evaluación Parcial N°2** de ISY0101 – Ingeniería de Soluciones con IA (DuocUC, 2026).

Implementa un agente conversacional autónomo basado en **LangChain Agents (ReAct)** para automatizar el soporte al cliente de MiTienda.cl, integrando herramientas de consulta, escritura y razonamiento con memoria de corto y largo plazo.

---

## 📁 Estructura del proyecto

```
mitienda-agent/
├── agent/
│   ├── agent_main.py     # Agente principal y AgentExecutor
│   ├── tools.py          # 5 herramientas del agente
│   ├── memory.py         # Memoria de corto y largo plazo
│   └── prompts.py        # System prompt y templates
├── data/
│   ├── productos.csv     # Catálogo de productos simulado
│   ├── pedidos.json      # Historial de pedidos simulado
│   └── politicas.txt     # Políticas de devolución y garantía
├── tests/
│   └── test_scenarios.py # 3 escenarios de prueba del informe
├── .env.example          # Variables de entorno requeridas
├── requirements.txt      # Dependencias del proyecto
└── README.md
```

---

## ⚙️ Requisitos previos

- Python 3.10 o superior
- Cuenta en [OpenAI](https://platform.openai.com) (para GPT-3.5-turbo) **o** instalar Ollama con Llama 3 para uso local gratuito
- Git instalado

---

## 🚀 Instalación paso a paso

### 1. Clonar el repositorio
```bash
git clone https://github.com/zanginu/mitienda-agent.git
cd mitienda-agent
```

### 2. Crear entorno virtual
```bash
python -m venv venv

# En Windows:
venv\Scripts\activate

# En Mac/Linux:
source venv/bin/activate
```

### 3. Instalar dependencias
```bash
pip install -r requirements.txt
```

### 4. Configurar variables de entorno
```bash
cp .env.example .env
# Abre el archivo .env y agrega tu API key de OpenAI
```

### 5. Indexar documentos en ChromaDB
```bash
python agent/memory.py
```

### 6. Ejecutar el agente
```bash
python agent/agent_main.py
```

---

## 🧪 Ejecutar los escenarios de prueba

```bash
python tests/test_scenarios.py
```

Esto ejecuta los 3 escenarios documentados en el informe técnico:
- **Escenario 1:** Consulta simple de política de devolución
- **Escenario 2:** Consulta de estado de pedido con número de orden
- **Escenario 3:** Pedido en estado crítico con escalamiento a agente humano

---

## 🔧 Uso con Llama 3 (opción gratuita sin API key)

Si no tienes API key de OpenAI, puedes usar Llama 3 localmente:

```bash
# 1. Instalar Ollama desde https://ollama.com
# 2. Descargar el modelo
ollama pull llama3

# 3. En el archivo .env, cambiar:
# USE_LOCAL_LLM=true
```

---

## 🏗️ Arquitectura del agente

```
USUARIO
   │
   ▼
AgentExecutor (ReAct)
   │
   ├── Memoria corto plazo (ConversationBufferWindowMemory)
   ├── Memoria largo plazo  (VectorStoreRetrieverMemory)
   │
   ▼
Selección de herramienta (Thought → Action → Observation)
   │
   ├── consultar_rag         → ChromaDB
   ├── consultar_pedido      → API ERP (simulada)
   ├── verificar_stock       → productos.csv
   ├── escalar_agente_humano → Sistema de tickets
   └── registrar_incidencia  → CRM interno
   │
   ▼
LLM (GPT-3.5-turbo / Llama 3)
   │
   ▼
RESPUESTA AL USUARIO (< 3 segundos)
```

---

## 📚 Referencias

- LangChain Docs: https://python.langchain.com
- ChromaDB Docs: https://docs.trychroma.com
- ReAct Paper: https://arxiv.org/abs/2210.03629

---

**Autor:** Daniel Manzor Peralta | Sección 006V | ISY0101 – DuocUC 2026
