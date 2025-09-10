
# 🕷️ Web Scraping con Scrapy + Selenium

Este proyecto implementa un spider de Scrapy que, apoyado en Selenium, permite extraer información de productos desde sitios web con paginación y contenido dinámico (scroll infinito).

El código está optimizado para:

* Manejar múltiples user-agents aleatorios.
* Extraer detalles de producto mediante XPaths configurables.
* Ejecutarse en paralelo usando multiprocessing.
* Guardar resultados en pandas DataFrames listos para análisis.
## 📘 Conceptos Clave


yield
Entrega a Scrapy una nueva tarea (ej. visitar otra página) sin detener la ejecución. A diferencia de return, permite que el spider continúe procesando múltiples páginas al mismo tiempo.

callback
Función que se ejecuta automáticamente cuando una solicitud finaliza. Permite procesar la respuesta y encadenar nuevas solicitudes sin bloquear al spider.

self
Hace referencia a la instancia actual de la clase. Se usa para acceder a métodos y atributos definidos en el spider.

follow
Método de Scrapy para seguir enlaces relativos o absolutos. Convierte automáticamente URLs relativas en absolutas antes de continuar el rastreo.

meta
Diccionario que permite pasar información entre solicitudes y respuestas (ej. número de página actual, contador de reintentos, etc.).
##  📦Dependencias
El proyecto incluye un archivo requirements.txt con todas las librerías necesarias.

🔹 Instalación rápida:
| Comando |
|---------|
| `python -m venv venv` |
| `source venv/bin/activate   # Linux / Mac` |
| `venv\Scripts\activate      # Windows` |
| `pip install -r requirements.txt` |


## ⚙️ Estructura Principal del Código

* Description_Sku_Spider
    Spider principal encargado de:

    * Generar solicitudes iniciales.
    * Extraer enlaces de productos.
    * Extraer detalles de cada producto.
    * Guardar resultados en memoria.

* Funciones clave:

    * get_html_response_with_selenium() → Carga una página con scroll dinámico usando Selenium.
    * start_requests() → Genera la primera solicitud.
    * analyze_homepage() → Extrae enlaces de productos y maneja la paginación.
    * analyze_product_detail() → Extrae datos detallados de un producto.
    * scrapear_productos() → Ejecuta el spider y devuelve un DataFrame con los resultados.
    * scrapear_base_url_parallel() → Ejecuta múltiples spiders en paralelo para distintas URLs base.
## 📊 Datos necesarios


Se requiere de un dataframe con esta informacion

| Campo                 | Descripción                                        |
| --------------------- | -------------------------------------------------- |
| `country`             | País asociado a la extracción                      |
| `url_base`            | URL base de la tienda                              |
| `name_page`           | Nombre de la tienda/página                         |
| `information`         | Información adicional (ej. categoría del scraping) |
| `sku`                 | Identificador del producto                         |
| `name_product`        | Nombre del producto                                |
| `description_product` | Descripción breve                                  |
| `category_product`    | Categoría del producto                             |
| `esp_tecnic_product`  | Especificaciones técnicas (clave\:valor)           |
| `price_product`       | Precio del producto                                |
| `brand`               | Marca                                              |
| `link`                | URL del producto                                   |
| `image_product`       | URL absoluta de la imagen del producto             |

## 🔔 Notas

Este proyecto **no incluye un entorno virtual portable**.  
Aunque exista una carpeta `venv/` en tu máquina local, **no se debe copiar a otro computador** ya que:

- El entorno depende del sistema operativo (Linux, Windows, Mac).
- Contiene rutas absolutas que cambian según la ubicación del proyecto.
- Puede estar ligado a una versión específica de Python instalada en tu máquina.

✅ **Recomendación**:  
Siempre crea un entorno virtual nuevo al usar el proyecto en un equipo distinto y luego instala las dependencias desde `requirements.txt`:

| Paso | Comando |
|------|---------|
| Crear entorno virtual | `python -m venv venv` |
| Activar entorno (Linux / Mac) | `source venv/bin/activate` |
| Activar entorno (Windows) | `venv\Scripts\activate` |
| Instalar dependencias | `pip install -r requirements.txt` |
