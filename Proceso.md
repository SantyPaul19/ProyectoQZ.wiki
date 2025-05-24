# 4. Descripción de los pasos realizados en el proyecto

Para desarrollar el proyecto comenzamos consultando varios dataset en el internet, en bibliotecas virtuales (Kaggle). Una vez descargado los dos dataset, se procedió a cargar y explorar utilizando la librería Pandas, lo cual nos permite visualizar las características, el número de registros y atributos.

Posteriormente, realizamos un análisis de los datos para poder comprender la estructura del conjunto de datos, ya comprendido la estructura notamos que tiene algunas columnas iguales, que la una tabla tiene más datos que la otra. Esto dificultaría unir las dos tablas o generar una combinada. 

Con el conocimiento en la estructura de los dataset, el dataset llamado diabetes2 la vamos a modificar para que se pueda combinar a diabetes. Lo que se realizara es eliminar varios registros y solo dejar en los 768 registros, así ya tenemos dos tablas del número de registros iguales. 

Para unir las dos tablas vamos a sacar las columnas únicas de cada tabla, y así las que sean de igual no las tomaremos en cuenta, porque si juntamos las mismas columnas, tendríamos una base de datos ambiguos. Por lo cual tendremos una base de datos combinada que usaremos para poder graficar en las diferentes librerías.

Para graficar en todas las librerías necesitaremos cargar el dataset o leerlo el dataset, ya cargado vamos a ver que realizamos en los diferentes gráficos. 
* Matplotlib: Importaremos la librería si no la tenemos, en esta grafica vamos a poner la media de cada detalle (columna) que posee el dataset.

* Bokeh: Importaremos la librería si no la tenemos, también pondremos a correr el visualizador para Jupyter Notebook (output_notebook()), en esta grafica vamos a poner el umbral de cada detalle (columna) que posee el dataset. 

* Pygwalker: Importaremos la librería si no la tenemos, iniciaremos la interfaz y la gráfica en esta librería decidiremos como hacerla, ya que cogemos arrastramos lo que vamos a querer graficar
 

## 4.1 Visualizaciones generadas

Se generaron los siguientes gráficos:
* Matplotlib

![Matplotlib](https://github.com/user-attachments/assets/8e09fd85-dd8a-4e83-bfee-6ee9774c5955)


* Bokeh

![Bokeh](https://github.com/user-attachments/assets/ff6470ab-4cf9-4ea5-8d54-b4adb87f0011)


* Pygwalker

![Pygwalker](https://github.com/user-attachments/assets/c7747b29-1b2e-4d52-97b8-d350d3540357)

