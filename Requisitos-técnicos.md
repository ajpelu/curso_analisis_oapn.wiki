En este tutorial[^1] te indicamos algunos recursos para trabajar con Rcomander. 

En el curso utilizaremos R y R-Commander. 

## Sobre R 
R es un lenguaje y entorno de programación especialmente indicado para el análisis estadístico y gráfico, que se distribuye bajo licencia GNU GPL  (software libre); es multiplataforma, estando disponible para los sistemas operativos Windows, Macintosh, Unix y GNU/Linux.  Probablemente, R sea la herramienta más potente en su campo, siendo su desarrollo responsabilidad del R Development Core Team en el que colaboran miles de personas de todo el mundo y de distintos ámbitos profesionales, entre los que destacan Universidades, Laboratorios y Centros de Investigación (The R Project for Statistical Computing).

## Sobre R-Commander 
Es una interfaz gráfica de R (quizá la mas popular). Utiliza el entorno gráfico Tcl/Tk y funciona perfectamente en las distribuciones GNU/Linux (Debian, Ubuntu, openSUSE, etc) y en Windows. Puede realizar un gran número de análisis estadísticos que satisfacen incluso a los usuarios más especializados, aunque también puede operar con módulos adicionales para estadística avanzada.

R Commander no sólo permiten crear y trabajar sobre datos con el formato nativo de R, sino que también puede importar ficheros de otros muchos formatos provenientes de otros programas, incluido SPSS o Excel; los análisis están disponibles mediante un sistema de menús y cuadros de diálogo intuitivos y similares a las aplicaciones comerciales; existe una extensa documentación, mucha de ella en castellano; e introduce la programación de R, mostrando el código asociado a cada acción en los menús, por lo que se recomienda también como un buen método para aprender y profundizar en el lenguaje R.

## ¿Cómo instalar R? 
- El paquete de instalación de R lo encontramos en https://cran.r-project.org/bin/windows/base/ 
- Una vez descargado, abre el ejecutable. 

## ¿Cómo instalar R-Commander? 
- En primer lugar abrir R. 
- Escribe el siguiente código: 
`install.packages("Rcmdr") 

Nos lanzará el siguiente mensaje: *Please select a CRAN mirror for use in this session*. Del listado seleccionamos el que este próximo a nuestra situación, Spain (Madrid) por ejemplo. 

Comenzará a descargar e instalar paquetes. Cuando termine ejecutamos el siguiente comando para abrir R-Commander:

`library(Rcmdr)`

Se nos solicitará la instalación de diferentes paquetes adicionales y dependencias. Aceptamos 



# Recursos 
- [Estadística Básica con R y R-Commander](http://knuth.uca.es/ebrcmdr). Universidad de Cadiz.
- [Estadística básica con R-Commander](http://sae.saiblogs.inf.um.es/category/software/r/r-commander/). Universidad de Murcia.

[^1]: https://www.diversidadyunpocodetodo.com/r-commader-rcmdr-instalar-windows/