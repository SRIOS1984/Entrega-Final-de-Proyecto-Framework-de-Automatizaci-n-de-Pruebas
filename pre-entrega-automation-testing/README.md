1) Entrega Final de Proyecto: Framework de Automatización de Pruebas

Este proyecto presenta un Framework de Testing Automatizado Híbrido desarrollado en Python. La arquitectura combina estratégicamente:

Testing de UI (Interfaz de Usuario), implementado con Selenium WebDriver y estructurado mediante el patrón de diseño Page Object Model (POM).

Testing de API, gestionado eficientemente a través de la librería Requests.

2) Tecnologías Utilizadas

Tecnología / Componente	Descripción de la Función en el Framework
Python:	Lenguaje de programación base, utilizado para desarrollar la lógica del framework y los scripts de prueba.
Pytest:	Framework central de ejecución de pruebas. Se encarga de la detección de tests, la gestión de fixtures y el manejo de assertions para la verificación de resultados.
Selenium WebDriver:	Herramienta esencial para la automatización de la interacción con la Interfaz de Usuario (UI), simulando acciones de usuario en el navegador web.
Requests:	Librería empleada para la ejecución de pruebas de API, permitiendo enviar peticiones HTTP/S (GET, POST, PUT, DELETE, etc.) y validar las respuestas de servicios REST.
Pytest-HTML:	Plugin utilizado para la generación automática de reportes de pruebas en formato HTML, ofreciendo un resumen visual y detallado de la ejecución y el estado de cada test.
Page Object Model (POM):	Patrón de diseño implementado para estructurar el código de automatización de UI. Asegura la mantenibilidad, escalabilidad y la reutilización de los selectores de elementos.

3)Organización del Proyecto

El código está organizado siguiendo buenas prácticas de modularización:

* `pages/`: Clases del Page Object Model (Lógica de las páginas web).
* `tests/`: Scripts de prueba (UI y API).
* `utils/`: Herramientas comunes y cargadores de datos.
* `data/`: Archivos JSON con datos de prueba (Data Driven Testing).
* `reports/`: Resultados de las ejecuciones (HTML y Screenshots).

4) Instalación y Configuración
https://github.com/SRIOS1984/Entrega-Final-de-Proyecto-Framework-de-Automatizaci-n-de-Pruebas/tree/main/pre-entrega-automation-testing

1. **Clonar el Repositorio:**
   ```bash

