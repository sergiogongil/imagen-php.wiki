Usted puede hacer uso de la clase <b>img.php</b> sin la necesidad de modificaciones, pero si desea personalizar su clase, aquí le indico algunas partes más destacadas.

<h2>__construct</h2>
Dentro de <b><code>__construct</code></b>, están las variables <code>x</code> e <code>y</code> que definen respectivamente el ancho y alto máximos por defecto establecidos, puede modificar los para permitir imágenes de gran tamaño.

Aquí también encontrara la variable <code>$this->nombre</code> que contiene <code>"data/default.jpg"</code> para mostrar una imagen por defecto en caso de que la original no este disponible o algo falle. Puede modificar la ruta <code>"data/"</code> o el nombre <code>"default.jpg"</code> por las que mejor se adapten a sus necesidades.

<h2>Texto en imagen</h2>
Puede modificar la posición donde se mostrara el texto en la imagen, modificando los valores <pre>imagestring($thumb, 3, <b>20</b>, <b>20</b>, $t, 0xFFBA00);</pre>
y el color en el ultimo valor como se puede observar.

<h2>Marca de agua</h2>
También puede modificar la ruta y su nombre.
<pre>imagecreatefrompng('<b>data/estampa.png</b>');</pre>
y la posicion donde se mostrara en la imagen
<pre>imagecopy($thumb, $estampa, imagesx($thumb) - imagesx($estampa) - <b>25</b>, imagesy($thumb) - imagesy($estampa) - <b>25</b>, 0, 0, imagesx($estampa), imagesy($estampa));</pre>

GRACIAS ;)