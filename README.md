# Movie App - React.js & API Integration 🎬

Esta es una aplicación de consulta de películas desarrollada con **React.js**. El proyecto permite a los usuarios explorar los estrenos más recientes, ver detalles de sus filmes favoritos y realizar búsquedas personalizadas mediante la integración de una API de cine profesional.

## 🚀 Funcionalidades y Desafíos Técnicos

* **Consumo de API Externa:** Integración con servicios como [TMDB API] para obtener datos en tiempo real (pósters, sinopsis, puntuaciones).
* **Buscador Inteligente:** Implementación de filtrado dinámico para encontrar películas por título mientras el usuario escribe.
* **Componentes Reutilizables:** Arquitectura basada en componentes como `MovieCard`, `Searchbar` y `MovieDetails`.
* **Navegación Dinámica (Opcional):** Uso de `react-router-dom` para navegar entre la lista principal y la vista de detalle de cada película.
* **UI/UX Atractiva:** Diseño visualmente rico, optimizado para mostrar cuadrículas de imágenes y carga de contenido asíncrono.

## 🛠️ Stack Tecnológico

* **React.js:** Biblioteca base para la construcción de la interfaz.
* **JavaScript (ES6+):** Manejo de peticiones asíncronas, promesas y métodos de filtrado de arreglos.
* **CSS / Frameworks:** Estilos personalizados para lograr un diseño "estilo Netflix/Streaming".
* **Fetch / Axios:** Gestión de comunicación con el servidor de la API de películas.

## 📂 Estructura del Repositorio

* `/src/components`: Componentes visuales de la aplicación.
* `/src/services`: Lógica encargada de las peticiones a la API.
* `/src/pages`: Vistas principales (Home, Search, Details).
* `App.js`: Orquestador de la lógica y rutas globales.

## ⚙️ Instalación y Configuración

1. **Clonar el repositorio:**
   ```bash
   git clone [https://github.com/rjracer007/aplicacion-peliculas-react.git](https://github.com/rjracer007/aplicacion-peliculas-react.git)
