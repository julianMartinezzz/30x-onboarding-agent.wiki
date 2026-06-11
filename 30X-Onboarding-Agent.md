## Descripción general
Agente conversacional de onboarding para nuevos miembros del equipo 30X. Responde preguntas sobre la organización basándose exclusivamente en los documentos internos provistos. Elimina la necesidad de llamadas ad hoc de 1-2 horas por persona nueva, garantizando respuestas consistentes y disponibles en cualquier momento.

## Deploy

https://three0x-onboarding-agent.onrender.com/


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

## Requisitos funcionales cubiertos

| RF| Descripción| Implementación|
|------|-----|----|
| RF-01| Respuesta basada en documentos| Documentos inyectados en el system prompt. El modelo no tiene acceso a información externa |
| RF-02| Memoria de conversación | RunnableWithMessageHistory mantiene historial por session_id |
| RF-03| Escalado inteligente| Prompt instruye al modelo a derivar al Chief of Staff cuando no tiene información |
| RF-04| Interfaz usable | UI web embebida en FastAPI, accesible desde cualquier navegador sin instalación|
| RF-05| Handoff documentado | README con instrucciones de setup, actualización de documentos y credenciales |

## Variables de entorno

| Variable | Descripción| Dónde obtenerla |
|------|-----|----|
| GROQ_API_KEY | API key de Groq | console.groq.com |

## Cómo correr localmente

**1. Clonar el repositorio:**

git clone https://github.com/julianMartinezzz/30x-onboarding-agent.git

cd 30x-onboarding-agent

**2. Instalar dependencias:**

pip install -r requirements.txt

**3. Crear archivo .env:**

GROQ_API_KEY=tu_key_aqui

**4. Agregar los documentos PDF en la carpeta docs/**

**5. Correr el servidor:**

uvicorn main:app --reload

**6. Abrir en el navegador:**

http://localhost:8000

## Cómo actualizar la base de conocimiento

Cuando cambie un documento de onboarding:

1. Reemplaza el PDF correspondiente en la carpeta docs/

2. Haz commit del cambio:

git add docs/
git commit -m "docs: update [nombre del documento]"
git push

3. Render redeploya automáticamente

4. El agente carga los documentos frescos en el siguiente arranque



## Deploy en Render

El proyecto incluye render.yaml con la configuración completa. Para un nuevo deploy:


1. Conecta el repositorio en render.com → New → Web Service

2. Agrega la variable de entorno GROQ_API_KEY

3. Start command: uvicorn main:app --host 0.0.0.0 --port $PORT

4. Click Deploy


El deploy se actualiza automáticamente con cada push a main.

## Decisiones técnicas y lecciones aprendidas

**RAG vs contexto completo**
Se implementó inicialmente un pipeline RAG completo con ChromaDB y sentence-transformers. El sistema funcionaba correctamente en local pero fallaba en Render por limitaciones de memoria. Se migró a un enfoque de contexto completo que es más simple, más fácil de mantener y suficiente para el volumen de documentos actual. Si los documentos crecen significativamente en el futuro, se recomienda volver a evaluar RAG con un servicio de embeddings en la nube.

**Elección de Groq sobre OpenAI o Gemini**
Groq no requiere tarjeta de crédito para el free tier y tiene latencia muy baja. Gemini presentó problemas de compatibilidad con la versión de API usada por langchain-google-genai. Para producción con mayor volumen se recomienda evaluar OpenAI GPT-4o-mini.

## Autor

Julián David Martínez — github.com/julianMartinezzz














