## Descripción general
Agente conversacional de onboarding para nuevos miembros del equipo 30X. Responde preguntas sobre la organización basándose exclusivamente en los documentos internos provistos. Elimina la necesidad de llamadas ad hoc de 1-2 horas por persona nueva, garantizando respuestas consistentes y disponibles en cualquier momento.
## Arquitectura
El sistema usa un enfoque de contexto completo: los documentos PDF se cargan en memoria al arrancar el servidor y se inyectan directamente en el prompt del modelo. Esto elimina la necesidad de una base de datos vectorial y reduce el consumo de memoria significativamente.

Usuario → FastAPI → LangChain Chain → Groq LLM → Respuesta

**Por qué este enfoque y no RAG:**
La implementación inicial usaba ChromaDB + sentence-transformers para embeddings vectoriales. Al deployar en Render free tier (512MB RAM), el modelo de embeddings consumía ~500MB solo al cargar, causando out of memory. El enfoque de contexto completo resuelve esto sin sacrificar calidad de respuesta dado el tamaño reducido de los documentos.

## Stack tecnológico

| Componente| Tecnología| Razón|
|------|-----|----|
| Backend | FastAPI | Liviano, rápido, ideal para APIs |
| LLM|Groq — llama-3.3-70b-versatile | Gratuito, baja latencia, contexto largo|
| Carga de documentos | LangChain + PyPDF | Extracción limpia de PDFs |
| Memoria de conversación | LangChain RunnableWithMessageHistory | Mantiene contexto por sesión |
| Deploy | Render | Deploy automático desde GitHub |

## Estructura del proyecto

30x-onboarding-agent/
├── docs/                          # Documentos de onboarding (fuente de verdad)
│   ├── 30X_Doc1_Organizacion.pdf
│   ├── 30X_Doc2_Programas_Operacion.pdf
│   └── 30X_Doc3_Equipo_Herramientas.pdf
├── main.py                        # FastAPI app + interfaz web
├── agent.py                       # Lógica del agente y carga de documentos
├── requirements.txt               # Dependencias Python
├── render.yaml                    # Configuración de deploy en Render
├── .env                           # Variables de entorno (no commitear)
└── .gitignore
