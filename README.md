# 🤖 ARIA v2 — Telegram AI Assistant (n8n)

Bot de Telegram con IA conversacional construido sobre n8n. Este asistente está diseñado para ser 100% autogestionado, utilizando modelos locales y memoria persistente para ofrecer una experiencia conversacional fluida.

## 🚀 Arquitectura y Stack Tecnológico
* **Orquestador:** n8n
* **LLM Local:** LM Studio (Llama 3 8B / Qwen)
* **Base de Datos:** PostgreSQL (para memoria conversacional y perfiles de usuario)
* **Visión Artificial:** Moondream 2B
* **Transcripción de Voz:** Whisper
* **Búsqueda e Información:** SerpAPI y Wikipedia API

## ✨ Características Principales
* 🧠 **Memoria conversacional:** Historial independiente por usuario y chat.
* 🔀 **Router inteligente:** Capaz de procesar notas de voz, imágenes, comandos (/resumen, /reset) y texto plano.
* 🌅 **Briefing Matutino Proactivo:** Envío automático de noticias tecnológicas todos los días a las 8:00 AM.
* 🛡️ **Guardia de Seguridad:** Lista blanca de usuarios autorizados (Chat IDs) para evitar accesos no deseados.
* 🔴 **Gestión de Errores:** Alertas automáticas enviadas por Telegram y correo (Gmail) en caso de fallo en algún nodo.
* 🧼 **Compatibilidad con modelos de razonamiento (Thinking):** Filtra y limpia automáticamente las etiquetas `<think>` antes de enviar la respuesta a Telegram para mantener el chat limpio.

## 🛠️ Instalación y Despliegue

1. **Clonar el repositorio**
   ```bash
   git clone [https://github.com/davidParedesO/aria-v2-telegram-bot.git](https://github.com/davidParedesO/aria-v2-telegram-bot.git)
   cd aria-v2-telegram-bot

## 🗄️ Configuración de la Base de Datos (PostgreSQL)

El flujo gestiona perfiles de usuario y recopila estadísticas mediante consultas nativas de PostgreSQL. Antes de activar el workflow, debes crear las siguientes tablas en tu base de datos:

```sql
-- Tabla para el control de perfiles de usuario y preferencias
CREATE TABLE aria_user_profiles (
    chat_id VARCHAR(255) PRIMARY KEY,
    nombre VARCHAR(255),
    notas TEXT,
    primera_visita TIMESTAMP,
    ultima_visita TIMESTAMP
);

-- Tabla para el registro de métricas y estadísticas de uso
CREATE TABLE aria_stats (
    id SERIAL PRIMARY KEY,
    chat_id VARCHAR(255),
    user_id VARCHAR(255),
    msg_type VARCHAR(50),
    input_length INT,
    output_length INT,
    created_at TIMESTAMP
);

> 🎓 Proyecto desarrollado en el marco del Curso de Especialización de Inteligencia Artificial y Big Data en el CIFP Carlos III de Cartagena.