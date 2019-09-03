Con la clase <code>img.php</code> ahora también puedes generar tus propios códigos Captcha. 
<pre>&lt;img src="<b>img.php?n=captcha</b>"&gt;</pre>

Para que funcione correctamente, tendrás que iniciar una nueva sesión o reanudar la existente (session_start).
Ejemplo:
<pre>
&lt;?php
session_start();     /* Se usa para el Captcha*/
       $_SESSION['id_sesion'] = session_name();
       if(isset($_SESSION["tmptxt"])){ return $_SESSION["tmptxt"]; }
?&gt;
</pre>