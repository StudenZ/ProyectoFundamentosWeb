# Proyecto Web: DarkKitchen

**Enlace del Repositorio GitHub:** [https://github.com/StudenZ/ProyectoFundamentosWeb.git](https://github.com/StudenZ/ProyectoFundamentosWeb.git)

---

## Carátula

- **Materia/Curso:** Desarrollo Web (o nombre de tu curso)
- **Tema:** Proyecto Práctico Final - HTML Multipágina
- **Estudiante:** [TU_NOMBRE_AQUÍ]
- **Profesor:** [NOMBRE_DEL_PROFESOR]
- **Fecha de Entrega:** [FECHA_AQUÍ]

---

## 1. Descripción general del proyecto

**DarkKitchen** es un sitio web de comercio electrónico simulado para un restaurante de "cocina oculta" que vende hamburguesas artesanales exclusivamente con servicio de entrega o para recoger. El objetivo del proyecto fue desarrollar un sitio web funcional de cinco páginas aplicando conocimientos sólidos de HTML5, atributos semánticos, diseño con estilos en línea (`style`), enrutamiento relativo y elementos interactivos complejos como formularios, garantizando una excelente experiencia de usuario con un diseño estilo *dark mode* (modo oscuro) con acentos vibrantes.

## 2. Explicación de la estructura de carpetas

El proyecto está organizado de manera modular y estructurada para separar recursos y páginas secundarias:

```text
ProyectoWeb/
│
├── index.html           # Página principal (Landing Page).
├── ProyectoWeb.zip      # Archivo empaquetado final para entrega.
├── Informe.pdf          # Este documento (debe exportarse a PDF).
│
├── img/                 # Directorio de recursos gráficos.
│   ├── burger1.jpg      # Imagen: Classic Smash
│   ├── burger2.jpg      # Imagen: Bacon BBQ
│   ├── burger3.jpg      # Imagen: Monster Double
│   └── fries.jpg        # Imagen: Dark Fries
│
├── pages/               # Directorio para las páginas internas.
│   ├── contacto.html    # Formulario completo de pedido.
│   ├── login.html       # Interfaz de inicio de sesión.
│   ├── menu.html        # Catálogo de productos disponibles.
│   └── nosotros.html    # Historia y visión de la marca.
```

## 3. Descripción de cada página

1. **Inicio (`index.html`):** Funciona como la carta de presentación del sitio (landing page). Incluye una cabecera con navegación, un área *hero* para captar la atención del cliente y una sección de productos destacados utilizando etiquetas semánticas como `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, y `<footer>`.
2. **Nosotros (`pages/nosotros.html`):** Una sección narrativa sobre la historia, misión y metodología del restaurante. Aprovecha ampliamente las etiquetas `<section>`, `<h1>`, `<p>` para estructurar bloques de texto accesibles.
3. **Menú (`pages/menu.html`):** Expone la lista completa de productos. Muestra tarjetas (cards) por cada artículo utilizando la etiqueta `<article>`, cada una con imagen, título, descripción y precio, así como botones integrados con hipervínculos relativos al formulario de contacto.
4. **Iniciar Sesión (`pages/login.html`):** Una pantalla que simula el acceso de usuarios, utilizando etiquetas `<form>` y campos `<input type="email">`, `<input type="password">` y `<input type="checkbox">` para la función de recordar sesión.
5. **Pedir Ahora / Contacto (`pages/contacto.html`):** Un complejo formulario de pedidos estructurado lógicamente utilizando `<fieldset>` y `<legend>`. Emplea múltiples tipos de entrada (`text`, `tel`, `select`, `number`, `checkbox` para múltiples opciones extras, `radio` para opciones mutuamente excluyentes, `time` para programación, y `textarea`), demostrando un alto dominio de los elementos de formularios HTML5.

## 4. Imágenes utilizadas

Se ha implementado contenido multimedia local utilizando la etiqueta `<img>` y ubicando las fotos en la carpeta `img/`. Todas las imágenes hacen uso del atributo `alt` para la accesibilidad y estilos en línea de CSS como `object-fit: cover` para mantener proporciones óptimas.
- **burger1.jpg** (Classic Smash Burger)
- **burger2.jpg** (Bacon BBQ Burger)
- **burger3.jpg** (Monster Double Burger)
- **fries.jpg** (Dark Fries)

## 5. Capturas de pantalla

> **Nota para el estudiante:** Inserta aquí las capturas de pantalla de tus páginas terminadas antes de exportar a PDF. 
> Puedes hacerlo en Word, o usando la sintaxis de markdown: `![Página Principal](captura_index.png)`

- [Insertar Captura de Pantalla de la página de Inicio]
- [Insertar Captura de Pantalla de la página Nosotros]
- [Insertar Captura de Pantalla de la página de Menú]
- [Insertar Captura de Pantalla de la página de Login]
- [Insertar Captura de Pantalla del Formulario de Contacto/Pedido]

## 6. Evidencia del versionamiento (Git)

El proyecto se gestionó bajo un sistema de control de versiones con Git, preservando un historial de commits claro. A continuación, el historial de cambios (log):

```text
ed23704 feat: Agregar fieldset, checkbox, time y number inputs a formularios
2e68b2b Refactor: Convertir estilos internos a estilos en línea
fd284a5 Commit inicial: Estructura del proyecto DarkKitchen
```
