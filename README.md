# Justificación Semántica - Sistema Fisioterapéutico

Este proyecto consiste en un formulario de registro médico diseñado con **HTML5 semántico** y **CSS3**, siguiendo el wireframe realizado en draw.io.

## 1. Objetivo de la Actividad
Identificar y aplicar las etiquetas adecuadas para que la interfaz sea accesible, organizada y profesional.

---

## 2. Justificación de Etiquetas y Tipos de Entrada

Para este desarrollo se utilice las siguientes etiquetas según su función:

### Estructura Principal
* **`<main>`**: Contenedor principal del formulario. Ayuda a los navegadores a identificar el contenido central de la página.
* **`<form>`**: Define el área de interacción para capturar los datos médicos.

### Agrupación y Accesibilidad
* **`<fieldset>`**: Se usó para agrupar los datos en tres secciones lógicas: "Información del paciente", "Historial" y "Detalles de la sesión".
* **`<legend>`**: Proporciona un título a cada grupo, mejorando la navegación para personas que usan lectores de pantalla.
* **`<label>`**: Vincula el texto descriptivo con su cuadro de entrada correspondiente.

### Entradas de Datos (Inputs)
* **`type="text"`**: Para el nombre del paciente.
* **`type="password"`**: Para la cédula, ya que en el wireframe los datos aparecen ocultos con asteriscos (seguridad de datos).
* **`type="number"`**: Para la cantidad de citas previas, permitiendo usar las flechas de incremento del navegador.
* **`<textarea>`**: Para el estado de salud, actividades y fórmulas, ya que permiten escribir varias líneas de texto.

---

## 3. Estilos (CSS)
Se aplicaron estilos para que la interfaz sea limpia y fácil de leer, usando un diseño centrado, bordes redondeados y colores que no cansen la vista del profesional de salud.

---

## 4. Archivos del Repositorio
* `index.html`: Estructura semántica.
* `style.css`: Diseño y estilos visuales.
* `wireframe.pdf`: Plano inicial del diseño hecho en draw.io.
* `README.md`: Documentación y justificación.