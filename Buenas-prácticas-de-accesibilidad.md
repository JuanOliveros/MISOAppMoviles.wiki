## Buenas prácticas de accesibilidad aplicadas

De acuerdo a lo explicado en el material del curso, nuestra estrategia de accesibilidad fue realizada en dos etapas:

1. Utilizar LINT que viene incluido con Android Studio, y seguir sus sugerencias hasta donde fuera posible.
2. Revisar algunos puntos que indica Mario en los videos, y seguir las sugerencias del panel de diseño de los recursos XML

### Detalle de las mejoras de accesibilidad

En la primera etapa, ejecutamos LINT y aplicamos la única sugerencia que nos dio dicha herramienta, aunque se aplicó en varios elementos:

* Agregar texto descriptivo a imágenes para que los lectores de pantalla y otras herramientas puedan guiar mejor al usuario.

Las modificaciones realizadas en esta etapa se pueden ver en el siguiente commit:
https://github.com/JuanOliveros/MISOAppMoviles/commit/3dd4fba7ba10f33fe024e53e23f4b08e74bd260e

En la segunda etapa, y siguiendo algunos puntos que nos mostró Mario en el video, nuestra experiencia y las sugerencias del panel de diseño de Android Studio, aplicamos las siguientes modificaciones:

* Contraste en botones: Se incrementó este parámetro con el fin de hacer más legible el texto del botón sobre el fondo aplicado.
* Asignar labels a spinners: Los spinners no tienen un hint como los otros elementos de los formularios, por lo cual, conectamos los labels respectivos por medio del atributo `android:labelFor`.
* Garantizar que los elementos activos tengan dimensiones mínimas de 48 x 48: Revisamos todos los botones y elementos en los que se puede hacer tap, para garantizar que tengan al menos 48dp en cada una de sus dos dimensiones, para que sea más fácil verlos y para que las personas que puedan tener dedos "grandes", no tengan inconvenientes con estos elementos y sus "vecinos".
* Remover cadenas de texto duplicadas: En la misma "pantalla" o fragmento, modificamos algunas cadenas para que no se repitan, esto con el fin de no confundir a quien utilice un lector de pantalla y no tenga claro dónde hacer tap o no, y en general, escribir cadenas más adecuadas con el contexto.

Las modificaciones realizadas en esta etapa se pueden ver en el siguiente commit:
https://github.com/JuanOliveros/MISOAppMoviles/commit/4014b11a59adea55ee6ec50e70e264543a5de325