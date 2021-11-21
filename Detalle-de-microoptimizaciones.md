## Microoptimizaciones realizadas

De acuerdo a lo explicado en el material del curso, nuestra estrategia de microoptimizaciones fue realizada en dos etapas:

1. Utilizar LINT que viene incluido con Android Studio, y seguir sus sugerencias hasta donde fuera posible.
2. Revisar los siete puntos que indica Mario en el video del material del curso.

### Detalle de las microoptimizaciones

En la primera etapa, ejecutamos LINT y aplicamos varias de las sugerencias que nos dio dicha herramienta. En algunos casos se dañaba la aplicación cuando se realizaban las modificaciones, y tras estudiar el efecto de dichas modificaciones, determinamos que no aplicaban a nuestro proyecto.

Las modificaciones realizadas en esta etapa se pueden ver en el siguiente commit: https://github.com/JuanOliveros/MISOAppMoviles/commit/93b3cfa558f33dac4bd7eab6f922807e59234674

En la segunda etapa, y siguiendo los siete puntos que nos mostró Mario en el video, aplicamos principalmente las siguientes modificaciones:
* Eliminar recursos gráficos y de texto, librerías y código no usado.
* Evitar el uso de objetos innecesarios como, por ejemplo, los objetos que se declaran dentro de los ciclos.
* Preferir el uso de ciclos indexados en vez de ciclos con iteradores.
* Evitar el uso de layouts lineales anidados.

En el caso de los otros tres puntos que enumera Mario, consideramos que no se aplicaban para nuestro proyecto en esta ocasión.

Las modificaciones realizadas en esta etapa se pueden ver en el siguiente commit:
https://github.com/JuanOliveros/MISOAppMoviles/commit/b26ee365bce793daeaf818c2395dd6d598cd9b9f
