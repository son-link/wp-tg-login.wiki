Para poder usar este puglin es necesario tener una cuenta en **Telegram** para poder crear un nuevo bot que sera el encargado de realizar el proceso de logeo.

Para ello desde cualquier cliente de Telegram iniciamos una conversación con [el BotFather](https://telegram.me/botfather)

Una vez iniciada la conversación vamos a crear el nuevo bot. para ello escribimos `/newbot`

Lo primero que nos pedirá es el nombre del bot. Lo mejor es ponerle uno que indique que esta vinculado a nuestro sitio web.

Lo siguiente que nos pedirá es el nombre de usuario, el cual debe de tener entre 5 y 12 caracteres y estos ademas solo pueden contener caracteres latinos, números y subrayado, ademas de tener que acabar en **bot**, por ejemplo nombre_bot o NombreBot.

Una vez introducidos los datos nos mostrara el token asignado a nuestro bot y que vamos a necesitar.

Ahora vamos a indicar a que dominio estará vinculado. Escribimos `/setdomain`. Ahora nos pedirá el nombre de usuario del bot. Lo seleccionamos de la lista o lo escribimos si esta no nos sale, precedido del **@**. Ahora nos pedirá introducir el dominio. Basta con escribir el nombre y el dominio, por ejemplo, misitio.es

También es recomendable asignar al bot un avatar, por ejemplo, el logotipo de nuestro sitio. Para ello escribimos `/setuserpic` Nos pedirá que indiquemos el bot al que se le aplicara como en el paso anterior. Una vez hecho mandamos la imagen del mismo modo que hacemos cuando lo mandamos a un canal, grupo, etc. La imagen debe de ser de al menos 150x150 pixeles.

Ahora una una vez subido y activado el plugin en el menú del panel de control de WordPress vamos a la opción *Telegram Login*. Una vez dentro escribimos el nombre de usuario del bot y el token que nos proporciono BotFather y pulsamos en Guardar Cambios.

Ahora solo falta comprobar si todo funciona. Para ello cerramos sesión o abrimos otro navegador (o el modo incógnito) y nos vamos al formulario de login de wordpress (por ejemplo, misitio.es/wp-login.php) y deberíamos ver lo siguiente:

![Botón de inicio de sesión de Telegram](https://screenshotscdn.firefoxusercontent.com/images/69562fa0-7caf-4ebb-b1df-237e807e627f.png)

Si no es así mostrara un mensaje de error, por ejemplo, que el bot no esta asignado a este dominio. En estos casos verifica que introdujiste bien el nombre de usuario del bot y que escribiste bien el dominio cuando se te pidió al usar `/setdomain`. Si no es así vuelve a ejecutarlo.

Al pulsar sobre el botón se nos abrirá una ventana emergente que nos pedirá nuestro número de teléfono de nuestra cuenta de Telegram:

![Ventana emergente de Telegram Login](https://screenshotscdn.firefoxusercontent.com/images/1dab7187-7097-4da5-8b3f-9e5dc80a27e1.png)