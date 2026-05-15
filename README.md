# Restaurante Sabores de Chile - Prototipo Web v8.0

Este proyecto corresponde a la entrega de la **Semana 8** de la asignatura **Programación Web I**. En esta etapa, se ha implementado el modelo de **Caja Flexible (Flexbox Layout)** como un sistema unidimensional para controlar de forma óptima la alineación, distribución de espacio y el orden lógico de los componentes de la interfaz.

## 📝 Descripción del Proyecto

En esta versión final, se refinó la experiencia de usuario e interfaz visual, combinando el esqueleto estructural bidimensional de Grid con el control dinámico de componentes internos mediante Flexbox:

### 1. Encabezado y Navegación Centrada
Se transformó por completo la sección superior del sitio utilizando propiedades avanzadas de Flexbox y fondos en CSS:
- **Centrado Absoluto:** El contenedor `header` se configuró con `display: flex`, `flex-direction: column`, `align-items: center` y `justify-content: center` para agrupar el título y el menú en el eje central.
- **Imagen de Fondo con Opacidad:** Se incorporó un fondo visual de alta resolución mediante `background-image` y un truco de diseño aplicando un degradado superpuesto semi-transparente (`linear-gradient` con colores `rgba()`). Esto incrementa el contraste y garantiza el 100% de legibilidad del texto blanco.
- **Estructura Estilizada:** Se aumentó el rango vertical del encabezado aplicando un `padding` generoso y una altura mínima para darle mayor presencia e identidad de marca gastronómica.

### 2. Galería de Imágenes de Plato de la Semana Flexible
Se diseñó un componente de galería fluida para el plato estrella mediante propiedades nativas de flexbox:
- **Envoltura Automática (`flex-wrap: wrap`):** Permite que las tarjetas de imágenes se reorganicen solas hacia abajo si el ancho de la pantalla disminuye, evitando desbordamientos de caja.
- **Escala de Medios Proporcional:** Uso de `object-fit: cover` en las imágenes para que mantengan su aspecto visual estético, recortándose de forma proporcional sin deformarse o estirarse en pantallas móviles.

### 3. Adaptabilidad Avanzada y Reordenamiento Técnico (Mobile First)
Se modificó la hoja de estilos responsiva (`responsive.css`) para reestructurar dinámicamente el comportamiento del sitio en pantallas pequeñas (Móviles y Tabletas):
- **Mutación del Flujo:** El menú de navegación y el contenedor general cambian su flujo de fila a columna (`flex-direction: column`), apilándose de forma vertical y limpia para facilitar la interacción táctil.
- **Propiedad de Ordenamiento (`order`):** Se aplicó la propiedad `order: -1` en la sección de promociones especiales dentro del media query para móviles. Esto permite subir y priorizar el contenido comercial estratégico al principio de la pantalla en dispositivos móviles, sin alterar la estructura semántica original en el archivo HTML.

## 🛠️ Tecnologías Utilizadas
- **HTML5:** Estructura semántica, formularios y multimedia.
- **CSS3:** Arquitectura basada en CSS Grid, Flexbox Layout, Media Queries, filtros de impresión y estilos avanzados de fondos.
- **Metodología de Diseño:** Mobile First & Responsive Web Design.

## 👩‍💻 Desarrollado por:
* Tamara Muñoz Zamora