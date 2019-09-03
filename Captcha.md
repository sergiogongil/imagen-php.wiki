Con la clase <code>img.php</code> ahora también puedes generar tus propios códigos Captcha. 
<pre>&lt;img src="<b>img.php?n=captcha</b>"&gt;</pre>

Para que funcione correctamente, tendrás que iniciar una nueva sesión o reanudar la existente con (session_start).
<br>Ejemplo (esto se colocaría al inicio de todo tu código):
<pre>
&lt;?php
session_start();     /* Se usa para el Captcha*/
       $_SESSION['id_sesion'] = session_name();
       if(isset($_SESSION["tmptxt"])){ return $_SESSION["tmptxt"]; }
?&gt;
</pre>
<br>
Y para verificar el código Captcha en tus formularios, tendrás que comprobar que coincida el código de sesión generado, con el introducido por el usuario.
<br>Ejemplo:
<pre>
if($_POST["codigo"] == $_SESSION['tmptxt']){ /* Coinciden! procesa formulario */ }else{ echo 'Los códigos no coinciden.'; }
</pre>