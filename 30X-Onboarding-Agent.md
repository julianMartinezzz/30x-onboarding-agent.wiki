## Descripción general
Agente conversacional de onboarding para nuevos miembros del equipo 30X. Responde preguntas sobre la organización basándose exclusivamente en los documentos internos provistos. Elimina la necesidad de llamadas ad hoc de 1-2 horas por persona nueva, garantizando respuestas consistentes y disponibles en cualquier momento.
## Arquitectura
El sistema usa un enfoque de contexto completo: los documentos PDF se cargan en memoria al arrancar el servidor y se inyectan directamente en el prompt del modelo. Esto elimina la necesidad de una base de datos vectorial y reduce el consumo de memoria significativamente.

Usuario → FastAPI → LangChain Chain → Groq LLM → Respuesta

**Por qué este enfoque y no RAG:**
La implementación inicial usaba ChromaDB + sentence-transformers para embeddings vectoriales. Al deployar en Render free tier (512MB RAM), el modelo de embeddings consumía ~500MB solo al cargar, causando out of memory. El enfoque de contexto completo resuelve esto sin sacrificar calidad de respuesta dado el tamaño reducido de los documentos.