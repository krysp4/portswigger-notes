
# Vulnerabilidades en el inicio de sesión basado en contraseña

En muchos sitios web, los usuarios inician sesión con un nombre de usuario y una contraseña.  
Si alguien conoce o adivina esa contraseña, puede hacerse pasar por el usuario.

Por eso, si las credenciales se roban o se adivinan (por ejemplo con ataques de fuerza bruta o fallos de seguridad), la cuenta queda comprometida.

## Ataques de fuerza bruta

Un ataque de fuerza bruta consiste en intentar muchas contraseñas hasta acertar, normalmente usando programas automáticos. Los atacantes pueden mejorar estos intentos usando información previa para adivinar mejor. Si un sitio no tiene protección, este tipo de ataques puede permitir acceder a cuentas fácilmente.

### Nombres de usuario de fuerza bruta

Los nombres de usuario suelen ser fáciles de adivinar cuando siguen patrones conocidos, como direcciones de correo electrónico. Por ejemplo, muchas empresas usan formatos como ``nombre.apellido@empresa.com``. Incluso cuando no hay un patrón claro, a veces se utilizan nombres muy comunes para cuentas importantes, como ``admin`` o ``administrator``.

Durante una auditoría de seguridad, es importante comprobar si el sitio web expone nombres de usuario públicamente. Por ejemplo, si se pueden ver perfiles sin iniciar sesión, el nombre mostrado en esos perfiles puede coincidir con el nombre de usuario real.

También es útil revisar las respuestas del servidor (HTTP), ya que a veces pueden revelar correos electrónicos de usuarios, incluidos los de cuentas con altos privilegios como administradores o personal de soporte.

### Contraseñas de fuerza bruta

Las contraseñas también pueden ser adivinadas mediante fuerza bruta, y su seguridad depende de lo difíciles que sean. Por eso, muchos sitios obligan a usar contraseñas más seguras, con una longitud mínima, letras mayúsculas y minúsculas, y símbolos especiales.

Sin embargo, los usuarios suelen buscar formas de cumplir estas reglas sin complicarse demasiado, creando contraseñas fáciles de recordar. Por ejemplo, en lugar de usar algo aleatorio, pueden modificar una palabra común como ``mypassword`` a ``Mypassword1!`` o ``Myp4$$w0rd.``

Además, si se obliga a cambiar la contraseña con frecuencia, muchos usuarios solo hacen cambios pequeños y predecibles, como pasar de ``Mypassword1!`` a ``Mypassword2!``.

Por eso, los ataques de fuerza bruta no solo prueban combinaciones aleatorias, sino también patrones comunes usados por las personas, lo que los hace mucho más efectivos.

### Enumeración de nombres de usuario

La enumeración de nombres de usuario ocurre cuando un atacante puede descubrir si un nombre de usuario existe observando cómo responde el sitio web.

Esto suele pasar en páginas de inicio de sesión o registro. Por ejemplo, si al intentar iniciar sesión con un usuario válido pero contraseña incorrecta el sitio responde de forma diferente, el atacante puede deducir que ese usuario existe. Así puede crear una lista de usuarios válidos y facilitar ataques posteriores.

Para detectar esto, se pueden observar tres cosas:

- **Códigos de respuesta:** si el sitio devuelve un código diferente para ciertos intentos, puede indicar que el usuario es correcto.
- **Mensajes de error:** si el mensaje cambia cuando el usuario existe o no, también puede revelar información.
- **Tiempo de respuesta:** si el sitio tarda un poco más en responder en algunos casos, puede ser porque el usuario sí existe.

Por eso, los sitios seguros intentan mostrar siempre los mismos mensajes y tiempos similares para no dar pistas a los atacantes.