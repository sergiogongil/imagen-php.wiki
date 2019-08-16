Los filtros de imagen se aplican indicándolo en la variable GET "f", ejemplo:
<pre>&lt;img src="img.php?n=imagen.jpg&<b>f=2</b>"&gt;</pre>

<table>
   <tr>
      <th>Variable</th>
      <th>Propiedad</th>
   </tr>

   <tr>
      <td>f=1</td>
      <td>Invierte todos los colores de la imagen.</td>
   </tr>

   <tr>
      <td>f=2</td>
      <td>Convierte la imagen a escala de grises.</td>
   </tr>

   <tr>
      <td>f=3</td>
      <td>Cambia el brillo de la imagen. Use arg1 para establecer el nivel de brillo. El rango para el brillo es de -255 a 255.</td>
   </tr>

   <tr>
      <td>f=4</td>
      <td>Cambia el contraste de la imagen. Use arg1 para establecer el nivel de contraste.</td>
   </tr>

   <tr>
      <td>f=5</td>
      <td>Como IMG_FILTER_GRAYSCALE, excepto que se puede especificar el color. Use arg1, arg2 y arg3 en la forma red, green, blue y arg4 para el canal alpha. El rango de cada color es de 0 a 255.</td>
   </tr>

   <tr>
      <td>f=6</td>
      <td>Utiliza detección de borde para resaltar los bordes de la imagen.</td>
   </tr>

   <tr>
      <td>f=7</td>
      <td>Pone en relieve la imagen.</td>
   </tr>

   <tr>
      <td>f=8</td>
      <td>Pone borrosa la imagen usando el método Gaussiano.</td>
   </tr>

   <tr>
      <td>f=9</td>
      <td>Pone borrosa la imagen.</td>
   </tr>

   <tr>
      <td>f=10</td>
      <td>Utiliza eliminación media para lograr un efecto "superficial".</td>
   </tr>

   <tr>
      <td>f=11</td>
      <td>Suaviza la imagen. Use arg1 para esteblecer el nivel de suavidad.</td>
   </tr>

   <tr>
      <td>f=12</td>
      <td>Aplica el efecto de pixelación a la imagen, use arg1 para establecer el tamaño de bloque y arg2 para establecer el modo de efecto de pixelación.</td>
   </tr>

</table>