# Blueprint: Concesionaria de Vehículos "AutoMundo"

## Visión General

Este proyecto es una página web estática para "AutoMundo", una concesionaria de vehículos ficticia. El objetivo es crear una experiencia de usuario elegante, moderna y fácil de navegar, utilizando únicamente HTML semántico y CSS moderno, sin frameworks. La página mostrará vehículos en venta, permitirá a los usuarios contactar a la concesionaria a través de un formulario y tendrá un diseño visualmente atractivo y totalmente responsivo.

## Esquema del Proyecto

### **Estructura (HTML - `index.html`)**
- **`<header>`:** Contiene el título principal de la página y la navegación.
  - **`<h1>`**: Nombre de la concesionaria: "AutoMundo".
  - **`<nav>`**: Barra de navegación con enlaces ancla a las secciones internas.
    - `<a>` a `#nuestros-vehiculos`
    - `<a>` a `#contacto`
- **`<main>`:** Contenido principal de la página.
  - **`<section id="hero">`**: Una sección inicial con una imagen de bienvenida impactante.
  - **`<section id="nuestros-vehiculos">`**: Galería de vehículos.
    - **`<h2>`**: Título de la sección.
    - **`<ul>`**: Lista que contiene las tarjetas de los vehículos.
    - **`<li>` (tarjeta de vehículo)**:
      - **`<img>`**: Imagen del vehículo (usando placeholders).
      - **`<h3>`**: Nombre del modelo del vehículo.
      - **`<p>`**: Breve descripción.
      - **`<ul>`**: Lista de características (Año, Precio, Kilometraje).
      - **`<a>`**: Enlace/botón para "Ver más detalles" que redirige a un sitio externo como ejemplo.
  - **`<section id="contacto">`**: Formulario de contacto.
    - **`<h2>`**: Título de la sección.
    - **`<form>`**:
      - **`<label>` y `<input type="text">`**: Para el nombre del cliente.
      - **`<label>` y `<input type="email">`**: Para el correo electrónico.
      - **`<label>` y `<textarea>`**: Para el mensaje.
      - **`<button type="submit">`**: Botón para enviar el formulario.
- **`<footer>`:** Pie de página.
  - **`<p>`**: Información de Copyright.
  - **`<a>`**: Enlace a redes sociales o a la empresa matriz (ejemplo).

### **Diseño y Estilo (CSS - `style.css`)**
- **Paleta de Colores**: Se definirá una paleta moderna y energética con variables CSS (`--primary-color`, `--background-color`, etc.).
- **Tipografía**: Fuentes claras y legibles (`font-family: 'Arial', sans-serif;`) con tamaños jerarquizados para títulos y párrafos.
- **Fondo**: Se aplicará una textura de ruido sutil al fondo principal para una sensación táctil y premium.
- **Tarjetas de Vehículos**: Tendrán bordes redondeados, un `box-shadow` suave y profundo para un efecto "elevado", y un `hover` sutil.
- **Botones y Controles Interactivos**: Los botones tendrán un color de fondo sólido, `border-radius` y un `box-shadow` que simula un "brillo" (`glow`) al pasar el cursor sobre ellos.
- **Diseño Responsivo**: Se usarán Media Queries para asegurar que el layout se adapte correctamente a diferentes tamaños de pantalla, desde móviles hasta escritorios.
- **Iconografía**: Aunque no se añadirán inicialmente, el diseño está preparado para incorporar íconos SVG para mejorar la navegación y la comprensión.

### **Interactividad (JavaScript - `main.js`)**
- Inicialmente, el archivo `main.js` estará vacío. La interactividad se limitará a los enlaces (`<a>`) y el envío de formularios (`<form>`), que son comportamientos nativos del navegador.

## Plan de Ejecución Actual

1.  **Limpiar y Estructurar `index.html`**: Reemplazar el contenido "Hello World" con la estructura semántica completa de la página de la concesionaria.
2.  **Crear `style.css`**: Escribir todo el CSS necesario para dar estilo a la página, siguiendo las directrices de diseño moderno.
3.  **Limpiar `main.js`**: Eliminar el contenido existente para evitar interacciones no deseadas.
4.  **Verificación**: Revisar la vista previa para asegurar que todos los elementos se rendericen correctamente y que el diseño sea coherente.

