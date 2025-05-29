# Análisis del mercado de productos electrónicos con apoyo de la Inteligencia Artificial

![image](https://github.com/user-attachments/assets/399a6c41-3275-4820-9a83-4e4d74f4f8aa)


## 1. Introducción 

En el ámbito de la Inteligencia Artificial (IA), el análisis de datos constituye una fase importante para la creación de modelos predictivos, sistemas de recomendación y toma de decisiones inteligentes

En esta práctica, se aplicaron herramientas y técnicas orientadas al procesamiento y análisis de datos con el objetivo de explorar el mercado de productos electrónicos. Inicialmente, se utilizó un conjunto de datos compuesto por 7249 registros, proveniente de la plataforma [Kaggle](https://www.kaggle.com/datasets/arashnic/e-product-pricing/data), el cual incluye información detallada sobre productos, precios, marcas y comerciantes.(Marketing: Electronic Products And Pricing Data, 2020)

Para ampliar el volumen de información y simular un entorno más robusto, se generaron 2751 registros adicionales mediante la librería Faker, los cuales fueron almacenados en una base de datos en Microsoft Azure. Posteriormente, ambos conjuntos fueron unificados en un único dataframe para su análisis conjunto.

Con base en estos datos, se desarrollaron visualizaciones que permiten identificar patrones relevantes en la dinámica comercial:

 📈 Top de 20 marcas con menos productos vendidos.

 📊 Marcas con mayor cantidad de productos en stock.

 📊 Gráfica comparativa de los precios máximos de venta de una selección de productos electrónicos.

Este análisis no solo permite obtener una visión descriptiva del mercado, sino que también sienta las bases para futuras aplicaciones predictivas en el campo de la Inteligencia Artificial, como sistemas de recomendación, análisis de precios y estrategias de mercado.

## 2. Marco teórico de las tecnologías/librerías usadas 
En este proyecto, se aplicaron diversas tecnologías y librerías de Python para llevar a cabo el procesamiento, análisis y visualización de datos comerciales relacionados con productos electrónicos.(GeeksforGeeks, 2024). A continuación, se describen las principales herramientas y tecnologías utilizadas:
**✨ Fuente de Datos**
Kaggle (E-Product Pricing Dataset)
Kaggle es una plataforma reconocida por ofrecer datasets públicos para análisis y modelado.

**Tecnologías y Librerías Utilizadas**

**✨ 1. Pandas**
**Versión:** 2.2.3

**Función:** Manipulación y análisis de datos.

**Importancia:** Fue la herramienta principal para cargar, limpiar, unir y transformar los datos del conjunto original y los datos sintéticos generados con Faker.

**✨2. NumPy**
**Versión**: 2.0.2

**Función:** Operaciones matemáticas y estadísticas de alto rendimiento.

**Uso:** Soporte para operaciones vectorizadas durante el procesamiento de datos y cálculo de métricas.

**✨3. Faker**
**Versión:** 37.3.0

**Función:** Generación de datos sintéticos realistas (nombres, precios, marcas, tiendas, etc.).

**Uso:** Se utilizó para simular 2,600 nuevos registros y ampliar el conjunto de datos de forma controlada, almacenando los resultados en una base de datos en Azure.

**✨4. Matplotlib y Matplotlib-inline**
**Versión:** 3.9.4 / 0.1.7

**Función:** Visualización gráfica estática.

**Uso:** Creación de gráficos de barras para visualizar los productos más vendidos por marca, los productos más caros por categoría y los menos vendidos por comerciante.

**✨5. Bokeh**
**Versión:** 3.4.3

**Función:** Visualización interactiva.

**Uso:** Complemento para representar los datos de forma dinámica, especialmente útil para publicaciones web o notebooks interactivos.

**✨6. Pygwalker**
**Versión:** 0.4.9.15

**Función:** Exploración visual de datos (similar a Tableau pero en Python).

**✨7. SQLAlchemy**
**Versión:** 2.0.41

**Función:** ORM para interactuar con bases de datos SQL en Python.


**Uso:** Exploración rápida de patrones en los datos y apoyo en la toma de decisiones sobre cómo agrupar y visualizar los resultados.

## 3. Descripción del dataset usado 

| Columna              | Descripción |
| -------------        |:-------------:|
| prices.amountMax.    | Precio máximo del producto. En caso de descuento, podría ser el precio original. |
| prices.amountMin     | Precio mínimo actual del producto. En rebajas, es el precio con descuento. |
| prices.availability  | Estado de disponibilidad del producto (ej. "In Stock", "Out of Stock").|
| prices.isSale        | Indica si el producto está en oferta (True/False).|
| prices.merchant      | Nombre del comerciante o tienda que ofrece el producto.|
| prices.shipping      | Costo del envío del producto.|
| Brand                | Marca del producto.|
| categories           | Categoría o subcategorías del producto. |
| name                 | Nombre del producto.|
| weight               | Peso del producto (usualmente en gramos o libras, como texto).|
      
## 4. Descripción de los pasos realizados en el proyecto 
### 1) Aplicar la oferta de estudiantes de Azure para obtener el servicio gratuito
![image](https://github.com/user-attachments/assets/0a26ef53-438b-4bfa-9b5f-306bdfb2f5fc)

### 2) Crear un grupo de recursos y un servidor SQL para alojar la base de datos
![image](https://github.com/user-attachments/assets/3d9e39ff-f43f-4202-bb5b-d7eacaeef549)

### 3) Al tener la base de datos en Azure, se configuraron las reglas de firewall permitiendo acceso desde cualquier IP
![image](https://github.com/user-attachments/assets/26f8de75-4a80-4941-ba85-f26f5f3dff1c)

### 4) Descargar el ODBC para SQL [versión 17](https://learn.microsoft.com/en-us/sql/connect/odbc/download-odbc-driver-for-sql-server?view=sql-server-ver17#version-17)
![image](https://github.com/user-attachments/assets/c3343faa-2d58-4b85-92dc-bc0467df3902)

### 5) Testear la conexión
![image](https://github.com/user-attachments/assets/baf59135-0f4a-4bd9-81c8-6153ac996fa9)


## 6) Importación de librerías
<img width="474" alt="image" src="https://github.com/user-attachments/assets/ede348d3-1186-4615-91b7-3540f4c14720" />


## 7) Proceso de Unión de Datos: CSV y SQL
Para conformar el dataset final, se llevó a cabo un proceso de unión. Inicialmente, se generaron 2751 registros utilizando la librería Faker. Posteriormente, estos datos fueron combinados con los 7249 registros extraídos del archivo CSV. La integración de ambas fuentes resultó en un volumen total de 10000 datos.

## 8) Creación de Gráficas
Finalmente, se llevó a cabo un análisis de las reglas de negocio para la creación de las gráficas.

## Visualizaciones a través de Matplotlib

![image](https://github.com/user-attachments/assets/1a614dcf-86c3-4e86-b009-664bbe4c97fd)
### 📈 Interpretación
El gráfico ofrece una visión clara de las marcas y los tipos de productos que no han logrado un alto volumen de ventas, al menos en la cantidad de productos vendidos dentro de este dataset.


![image](https://github.com/user-attachments/assets/82d73e83-5827-47e0-9ab6-a59149bc68cf)
### 📈 Interpretación
Este gráfico es útil para entender la distribución del inventario entre las principales marcas de productos electrónicos. Las empresas con mayores cantidades de stock (como Apple y Samsung) pueden tener una mayor capacidad de suministro, una demanda constante o estrategias de inventario que implican mantener grandes volúmenes. Para las marcas con menor stock en este "top" (como Sony y LG), podría indicar una gestión de inventario más ajustada, una demanda ligeramente menor o diferentes estrategias de producción y distribución.


![image](https://github.com/user-attachments/assets/f2320c6b-4b0f-47f6-a999-443f393998f5)
### 📈 Interpretación
Este gráfico permite comparar los precios máximos de venta de una selección de productos electrónicos. Revela la amplia gama de precios dentro del dataset y destaca los productos "premium" o de gama alta (como ciertos televisores y el MacBook Pro). Para los analistas de marketing o ventas, esta información es crucial para entender el posicionamiento de precios de diferentes productos y marcas en el mercado.

## 5. Conclusiones 

1) El procedimiento ejecutado representa un ciclo de vida completo del análisis de datos. Es escalable, está centrado en generar valor a través de la visualización y, por ello, es aplicable a diversos desafíos de negocio.

2) A través de esta práctica, se adquirió el conocimiento fundamental para llevar a cabo un análisis de datos integral. La habilidad de fusionar y aprovechar distintos tipos de información resultó clave para interpretar los gráficos generados


## 6. Bibliografía.

Marketing: Electronic Products and Pricing Data. (2020, 19 diciembre). Kaggle. https://www.kaggle.com/datasets/arashnic/e-product-pricing

GeeksforGeeks. (2024, 26 diciembre). Exploratory Data Analysis (EDA) with NumPy, Pandas, Matplotlib and Seaborn. GeeksforGeeks. https://www.geeksforgeeks.org/eda-with-NumPy-Pandas-Matplotlib-Seaborn/
