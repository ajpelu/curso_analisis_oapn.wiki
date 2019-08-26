En el curso utilizaremos R y R-Commander. En el presente tutorial te indicamos algunos recursos para poder instalar R y R-Commander.

## Sobre R 
R es un lenguaje y entorno de programación especialmente indicado para el análisis estadístico y gráfico, que se distribuye bajo licencia GNU GPL (software libre); es multiplataforma, estando disponible para los sistemas operativos Windows, Macintosh, Unix y GNU/Linux.  Probablemente, R sea la herramienta más potente en su campo, ya que colaboran miles de personas de todo el mundo y de distintos ámbitos profesionales (Universidades, Laboratorios y Centros de Investigación, etc).

## Sobre R-Commander 
Es una interfaz gráfica de R (quizá la más popular). Funciona perfectamente en las distribuciones GNU/Linux (Debian, Ubuntu, openSUSE, etc) y en Windows. Puede realizar un gran número de análisis estadísticos que satisfacen incluso a los usuarios más especializados, aunque también puede operar con módulos adicionales para estadística avanzada. Existe una extensa documentación, mucha de ella en castellano; e introduce la programación de R, mostrando el código asociado a cada acción en los menús, por lo que se recomienda también como un buen método para aprender y profundizar en el lenguaje R.

## ¿Cómo instalar R? 
- El paquete de instalación de R lo encontramos en https://cran.r-project.org/bin/windows/base/ 
- Una vez descargado, abre el ejecutable y continúa los pasos para su instalación.

## ¿Cómo instalar R-Commander? 
- En primer lugar abrir R. 
- Escribe el siguiente código: 

`install.packages("Rcmdr")` 

Nos lanzará el siguiente mensaje: *Please select a CRAN mirror for use in this session*. Del listado seleccionamos el que este próximo a nuestra situación, Spain (Madrid) por ejemplo. 

Comenzará a descargar e instalar paquetes. Cuando termine ejecutamos el siguiente comando para abrir R-Commander:

`library(Rcmdr)`

Se nos solicitará la instalación de diferentes paquetes adicionales y dependencias. Aceptamos 

# Tutorial sobre R-Commander
- https://conceptosclaros.com/tutorial-r-commander/ 

# Recursos 
- [Estadística Básica con R y R-Commander](http://knuth.uca.es/ebrcmdr). Universidad de Cadiz.
- [Estadística básica con R-Commander](http://sae.saiblogs.inf.um.es/category/software/r/r-commander/). Universidad de Murcia.
- [Tutorial instalación R-Commander](https://www.diversidadyunpocodetodo.com/r-commader-rcmdr-instalar-windows/)