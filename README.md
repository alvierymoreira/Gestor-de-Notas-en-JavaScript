# Gestor-de-Notas-en-JavaScript
Un gestor de notas interactivo por consola construido en Node.js. Proyecto de transición y migración de lógica desde Python a JavaScript, aplicando asincronía, manipulación de arrays y personalización de la terminal.
📁 Gestor de Notas CLI (JavaScript / Node.js)
¡Bienvenido! Este es un proyecto de aplicación en consola (CLI) diseñado para gestionar notas de forma eficiente, rápida y con una interfaz visualmente organizada mediante colores en la terminal.

El proyecto nació como un reto de migración y adaptación de código desde Python a JavaScript, permitiéndome dominar las bases del entorno de Node.js y el comportamiento del lenguaje.

✨ Características principales
Añadir Notas: Captura de títulos y contenidos controlando de forma lógica que no existan duplicados.

Visualización Dinámica: Recorrido indexado de datos mapeando la lista de notas guardadas.

Buscador Inteligente: Filtro de búsqueda por palabras clave en títulos y descripciones ignorando mayúsculas/minúsculas.

Eliminación Segura: Control de errores al eliminar elementos en posiciones específicas del array, validando entradas no numéricas (NaN).

UX en Consola: Interfaz limpia con menús interactivos y alertas codificadas por colores mediante códigos de escape ANSI.

🛠️ Tecnologías y conceptos clave aplicados
JavaScript Moderno (ES6+)

Node.js (Módulo nativo readline)

Asincronía Avanzada: Control de flujo mediante async / await.

Manipulación de Estructuras: Uso de métodos nativos de arrays como .forEach(), .includes() y .splice().

Gestión y validación de tipos: Control de datos con parseInt() e isNaN().
