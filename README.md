## Descripción del proyecto

Esta aplicación corresponde a una App de Clima desarrollada como una Single Page Application (SPA) utilizando Vue.js. La temática del proyecto está basada en distintas ciudades de Chile, mostrando información climática relevante como temperatura actual, pronóstico de varios días y estadísticas básicas.

El objetivo principal es presentar los datos de forma interactiva y dinámica, permitiendo al usuario navegar entre distintas vistas sin recargar la página.

## Vistas principales

Home:
Muestra un listado de ciudades con su clima actual. Incluye funcionalidades como búsqueda de lugares y selección de unidad de temperatura (°C / °F).

Detalle de lugar:
Presenta información más completa de una ciudad seleccionada, incluyendo temperatura actual, pronóstico de varios días y estadísticas como temperatura mínima, máxima y promedio.

## Rutas configuradas (Vue Router)
/
Ruta principal que corresponde a la vista Home.
/lugar/:id
Ruta dinámica que muestra el detalle de un lugar específico según su identificador.

La navegación entre estas rutas se realiza sin recargar la página, utilizando Vue Router.

## Instrucciones para ejecutar el proyecto

Descargar o clonar el proyecto.
Abrir el archivo index.html en un navegador web (Google Chrome, Edge, etc.).
No se requiere instalación de dependencias ni uso de comandos adicionales, ya que el proyecto utiliza Vue mediante CDN.