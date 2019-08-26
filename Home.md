Welcome to the imagen-php wiki!

Para usar la clase <b><i><code>img.php</code></i></b> solo tiene que hacer una llamada desde HTML como si de una imagen normal se tratase, indicando el nombre de la imagen en la variable GET "<code>n</code>", ejemplo:
<pre>&lt;img src="<b>img.php?n=imagen.jpg</b>"&gt;</pre>

o si su sistema no hace uso de la extensión de formato, así:
<pre>&lt;img src="<b>img.php?n=imagen</b>"&gt;</pre>

<h2>También puede definir las siguientes propiedades</h2>
Si quiere definir el ancho (<b>x</b>) y alto (<b>y</b>) de la imagen en <i>Pixeles</i>, se usan las variables GET para este fin, ejemplo:
<pre>&lt;img src="img.php?n=imagen.jpg&<b>x=600&y=400</b>"&gt;</pre>

Edite su propia imagen de marca de agua (estampa.png) y aplíquela a sus imágenes de este modo:
<pre>&lt;img src="img.php?n=imagen.jpg&<b>m=1</b>"&gt;</pre>

Si quiere incrustar un texto en la imagen:
<pre>&lt;img src="img.php?n=imagen.jpg&<b>t=Hello World!</b>"&gt;</pre>

Aplicar filtros de imagen:
<pre>&lt;img src="img.php?n=imagen.jpg&<b>f=1</b>"&gt;</pre>
