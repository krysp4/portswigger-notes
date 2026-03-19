
Este laboratorio es vulnerable a ataques de fuerza bruta de enumeración de nombres de usuario y contraseñas. Tiene una cuenta con un nombre de usuario y contraseña predecibles, que se pueden encontrar en las siguientes listas de palabras:

Nombres de usuario candidatos:
https://portswigger.net/web-security/authentication/auth-lab-usernames

Contraseñas de laboratorio de autenticación:
https://portswigger.net/web-security/authentication/auth-lab-passwords

Para resolver el laboratorio, enumere un nombre de usuario válido, fuerce la contraseña de este usuario y luego acceda a la página de su cuenta.


---

![[Pasted image 20260319175720.png]]
Como podemos ver en la captura dice que el usuario es invalido, esto significa que no existe el usuario `test`, así lo que vamos a hacer es hacer fuerza bruta al usuario para identificar un usuario valido

![[Pasted image 20260319175808.png]]

![[Pasted image 20260319175950.png]]

Lo enviamos al intruder y pegamos los usuarios y seguidamente lanzamos el atanque. 

![[Pasted image 20260319181430.png]]

Vemos que la longitud de la respuesta a cambiado, esto significa que a habido un cambio significativo, vamos a ver el cuerpo

![[Pasted image 20260319181518.png]]

Vemos que ya no pone que el usuario es incorrecto, ahora pone que la contraseña es incorrecto esto significa que el usuario es valido, ahora tenemos que hacer fuerza bruta a la contraseña

![[Pasted image 20260319182017.png]]

Vemos que a cambiado varios parámetros, por ejemplo ahora el código de estado es 302 que indica que hay una redirección, ahora veremos la respuesta de la web

![[Pasted image 20260319182120.png]]

Perfecto, ya tenemos el laboratorio con el usuario ``asterix`` y la contraseña ``zxcvbn``

![[Pasted image 20260319182228.png]]