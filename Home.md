Welcome to the imagen-php wiki!

Para usar la clase img.php solo tiene que hacer una llamada desde HTML como si de una imagen normal se tratase, indicando el nombre de la imagen en la variable GET "n", ejemplo:
<pre>&lt;img src="**img.php?n=imagen.jpg**"&gt;</pre>

o si su sistema no hace uso de la extensión de formato, así:
<pre>&lt;img src="**img.php?n=imagen**"&gt;</pre>

Si quiere definir el ancho y alto de la imagen, se usan las variables GET para este fin, ejemplo:
<pre>&lt;img src="img.php?n=imagen.jpg&x=600&y=400"&gt;</pre>

Edite su propia imagen de marca de agua (estampa.png) y aplíquela a sus imágenes de este modo:
<pre>&lt;img src="img.php?n=imagen.jpg&m=1"&gt;</pre>

Si quiere incrustar un texto en la imagen:
<pre>&lt;img src="img.php?n=imagen.jpg&t=Hello World!"&gt;</pre>

Para transformar sus imágenes a blanco y negro:
<pre>&lt;img src="img.php?n=imagen.jpg&b=1"&gt;</pre>
