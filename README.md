# Actividad 6 - Ejecución de Notebook

## Descubriendo la Estructura Semántica del Lenguaje

Este proyecto utiliza el dataset **CFPB Consumer Complaints** con el fin de verificar el funcionamiento y aplicación de los embeddings en combinación métodos de clasificación como KNN y Gaussian Mixture Models para separar diferentes *issues* reportados en sus respectivas categorías.

Observaremos que la relación semántica de las oraciones involucra no solo problemas como la *sinonimia* y *polisemia* sino que también se ve afectada por una mala estructura lingüistica y omisiones por parte de quien escribe.

## Para ejecutar este proyecto

1. Es recomendable crear un ambiente virtual de python (para todos los proyectos, ya que mantiene las instancias globales intactas en caso de requerir diferentes versiones). Si es la primera vez, por favor leer: https://docs.python.org/3/library/venv.html

2. Una vez creado el ambiente virtual, debemos activarlo, si está usando mac vaya al directorio donde creo el ambiente y ejecute ```source my_env/bin/activate```. 

3. Ya que el ambiente virtual está activo, ejecutar ```pip install -r requirements.txt``` (este archivo le permitirá instalar todas las librerías que se utilizaron en el proyecto sin la necesidad de ir de una por una).

4. Ahora, antes de correr **jupyter** en local, vamos a generar un kernel con el ambiente virtual que recién creamos, de esta forma el notebook sabrá a qué librerías nos estamos refiriendo: ```python3 -m ipykernel install --user --name=myenv --display-name "Python (myenv)"```, reemplace **myenv** con un nombre significativo, nosotros usamos *AprendizajeAutomatico2*.

5. Ejecutar desde la terminal el comando ```jupyter notebook```.

6. Se abrirá una ventana es su localhost que se verá algo así: 

![Alt text](home.png)

7. Seleccione el notebook (terminación .ipynb) y asegúrese que el Kernel que configuró en el paso 4 esté seleccionado.

![Alt text](kernel.png)

8. Ya puede empezar a ejecutar el notebook! (Shift + return ejecutan una celda a la vez en Mac)