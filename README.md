**Proposito del analisis**
En el presente notebook se desarrolla el desafío Alura Store, "Análisis de ventas y rendimiento de las tiendas". En donde el objetivo de este desafío es ayudar al señor Juan a decidir qué tienda debe vender para invertir en un nuevo negocio. Para ello, evaluaremos cuál de estas cuatro tiendas tiene un desempeño menor, permitiendo al señor Juan tomar la decisión de cuál de estas cuatro tiendas debe vender para invertir en un nuevo negocio. Se Solicitó la evaluación basándose en estos cinco aspectos:

facturación total de cada tienda, es decir, ¿cuál tienda vende más?
¿cuáles son las categorías más populares de cada tienda?, es decir, cuáles productos se venden más en cada tienda
¿cuál es el promedio de evaluación de cada uno de los clientes?
¿cuáles son los productos más y menos vendidos en cada tienda?
¿cuál es el costo promedio del envío desde la tienda hasta el lugar de cada uno de los clientes?

**Estructura del Proyecto y Organización de Archivos**
Este proyecto se organiza de manera simple, utilizando un único notebook de Google Colab que contiene todas las fases del análisis, desde la carga de datos hasta la visualización.
Notebook principal de Colab. Contiene todo el código Python (usando Pandas y Matplotlib) para la carga, limpieza, cálculo de promedios y generación de gráficos.

archivos de origen: tienda 1: "https://raw.githubusercontent.com/alura-es-cursos/challenge1-data-science-latam/refs/heads/main/base-de-datos-challenge1-latam/tienda_1%20.csv"
tienda 2: "https://raw.githubusercontent.com/alura-es-cursos/challenge1-data-science-latam/refs/heads/main/base-de-datos-challenge1-latam/tienda_2.csv"
tienda 3: "https://raw.githubusercontent.com/alura-es-cursos/challenge1-data-science-latam/refs/heads/main/base-de-datos-challenge1-latam/tienda_3.csv"
tienda 4:  "https://raw.githubusercontent.com/alura-es-cursos/challenge1-data-science-latam/refs/heads/main/base-de-datos-challenge1-latam/tienda_4.csv"

**Ejemplos de Gráficos e Insights Obtenidos**
El análisis genera gráficos claros que permiten extraer insights clave sobre la eficiencia de cada Tienda para la toma de decisiones del SR Juan.

Gráfico de Costos Promedio
El gráfico principal es una comparación de barras que muestra el costo de envío promedio de cada tienda (asumido por el cliente), facilitando la identificación visual de los costos más altos y más bajos.

Insights Clave

ingresos totales de las tiendas: la tienda 4 es la que tiene menores ingresos
las categorias mas vendidas son: muebles y electrodomesticos, de las cuales la tienda con menos ventas en la categoria muebles es la tienda 2 y en la categoria electrodomesticos es la tienda 4
las calificaciones de los clientes en promedio por tienda, en la cual la peor calificación la tiene la Tienda 1, sin embargo, esta tiene un mayor volumen de ventas y es de esperar que tengan mas reclamos, por otro lado, la tienda 4 es la segunda con la menor calificacion "4.0" a pesar de tener un volumen de ventas bajo, tiene varios y reclamos y la valoracion de esta tienda es baja.
el costo de envio promedio mas bajo lo tiene la tienda 4, en primera instancia, notamos que es el mejor, ya que minimiza el costo de envio, sin embargo, segun se nos indica. El costo de envio lo paga el cliente, que de alguna manera puede considerarse un ingreso para la tienda, entonces la tienda 4 tiene un ingreso menor por envio en promedio

**Instrucciones para Ejecutar el Notebook**
Para ejecutar este análisis, solo necesitas acceder al notebook y seguir estos sencillos pasos:

Abrir el Enlace: Haz clic en el siguiente enlace para abrir el notebook en Google Colab:

https://colab.research.google.com/drive/1WZzwhzJmSth-geUOPi37i3D05ROfuFgP?pli=1&authuser=1#scrollTo=ISYmWdhEZyTy

Conectarse: Asegúrate de estar conectado a una cuenta de Google y de que la sesión de Colab esté activa (deberías ver el estado de la RAM y el Disco en la esquina superior derecha).

Ejecutar Todas las Celdas: Ve al menú superior, selecciona Entorno de ejecución (Runtime) y haz clic en Ejecutar todas (Run all).

El notebook ejecutará en orden los cálculos de promedios, creará el DataFrame de resumen y generará automáticamente el gráfico de barras.
