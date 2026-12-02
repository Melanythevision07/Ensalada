# ★ Fruit Arcade ★

Aplicación web full-stack con estética arcade retro que conecta un frontend interactivo con una API REST en Python para simular una máquina preparadora de ensaladas de frutas.

## 🛠️ Tecnologías
* **Backend:** Python, FastAPI, Pydantic, Uvicorn.
* **Frontend:** HTML5, CSS3 (Pixel Art / Retro UI), JavaScript (ES6 + Web Audio API).

## ⚙️ Funcionalidades
* **Autenticación (`POST /login`):** Validación de usuarios mediante diccionarios, operador ternario y condicionales `if/elif/else` (incluye modo de respaldo local si el servidor está apagado).
* **Preparación de Ensaladas (`POST /preparar`):** Selección de 3 frutas (`1` a `5`) procesadas con `match/case`, manejo de excepciones `try/except` y cancelación inmediata mediante `break` (`0`).
* **Interfaz Arcade:** Ruleta aleatoria, efectos de sonido chiptune generados en el navegador y gráficos vectoriales SVG.

## 🚀 Instalación y Ejecución

1. **Instalar dependencias:**
   ```bash
   pip install fastapi uvicorn pydantic
