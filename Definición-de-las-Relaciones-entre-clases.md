# **Relaciones entre clases**
Entre las relaciones que existen entre clases tenemos las relaciones de composición, agregación, asociación y herencia, estas se representan de la siguiente forma:
## Composición:
Composición es una forma fuerte de composición donde la vida de la clase contenida debe coincidir con la vida de la clase contenedor. Los componentes constituyen una parte del objeto compuesto. De esta forma, los componentes no pueden ser compartidos por varios objetos compuestos. La supresión del objeto compuesto conlleva la supresión de los componentes.
El símbolo de composición es un diamante de color negro colocado en el extremo en el que está la clase que representa el “todo” (Compuesto).
![composición](https://lamiradelsniper.files.wordpress.com/2013/03/ejemploagregacionvalor.png)

Representación de Composición
***
## Agregación:
La agregación es un tipo de asociación que indica que una clase es parte de otra clase. Los componentes pueden ser compartidos por varios compuestos (de la misma asociación de agregación o de varias asociaciones de agregación distintas). La destrucción del compuesto no conlleva la destrucción de los componentes. Habitualmente se da con mayor frecuencia que la composición.
La agregación se representa en UML mediante un diamante de color blanco colocado en el extremo en el que está la clase que representa el “todo”.
![agregación](http://www.didierperez.com/wp-content/uploads/2012/02/uml-relacion-agregacion-composicion-ejemplo.jpg)

Representación de Agregación, no confundir Agregación con Composición
***
## Asociación:
Las asociaciones representan las relaciones más generales entre clases, es decir, las relaciones con menor contenido semántico. Para UML una asociación va a describir un conjunto de vínculos entre las instancias de las clases.
Las asociaciones pueden ser binarias (conectan dos clases) o n-arias (conectan n clases), aunque lo más normal en un modelo es utilizar sólo relaciones binarias (en general, y sin entrar en detalles, se puede afirmar que una relación n-aria puede modelarse mediante un conjunto finito de relaciones binarias).
![asociación](http://www.didierperez.com/wp-content/uploads/2012/02/uml-relacion-asociacion-ejemplo.jpg)

Representación de asociación y 
***
## Herencia:
Indica que una subclase hereda los métodos y atributos especificados por una Super Clase, por ende la Subclase además de poseer sus propios métodos y atributos, poseerá las características y atributos visibles de la Super Clase (public y protected).
![herencia](https://users.dcc.uchile.cl/~psalinas/uml/img/modelo/herencia2.jpg)

esto es la representación de la herencia.