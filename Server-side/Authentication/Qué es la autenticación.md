Las vulnerabilidades de autenticación pueden permitir a los atacantes obtener acceso a datos y funcionalidades confidenciales. También exponen una superficie de ataque adicional para futuros hackeos

![[Pasted image 20260319172909.png]]

### ¿Qué es la autenticación?

La autenticación es un proceso para verificad la identidad de un usuario o del mismo cliente. 

Hay 3 tipos principales de autenticación:
- Algo que tu conoces como una contraseña o una respuesta a una pregunta de seguridad -> Factores de conocimiento
- Algo que tu tienes, es un objeto físico como un móvil o un token de seguridad -> Factores de posesión
- Algo que eres o que haces, características propias de tu cuerpo o de tu forma de comportante, como tus datos biométricos (huella, rostro, iris...) o patrones de uso (cómo escribes o usas el dispositivo) -> Factores de inherencia

Los mecanismos de autenticación se basan en una variedad de tecnologías para verificar uno o más de estos factores.

**### Diferencia entre autenticación y autorización**

La **autenticación** es el proceso de verificar que un usuario es quien dice ser.

La **autorización** es el proceso de determinar qué acciones puede realizar ese usuario.

Por ejemplo, la autenticación comprueba si quien intenta acceder a un sitio web con el nombre de usuario “Juan123” es realmente la misma persona que creó la cuenta.

Una vez que “Juan123” está autenticado, sus permisos determinan lo que está autorizado a hacer. Por ejemplo, puede tener permiso para ver su información personal, pero no para acceder a la de otros usuarios o eliminar sus cuentas.

### Cómo surgen las vulnerabilidades de autenticación?

La mayoría de las vulnerabilidades en los mecanismos de autenticación ocurren de una de 2 maneras:

- Los mecanismos de autenticación son débiles porque no protegen adecuadamente contra ataques de fuerza bruta
- Los fallos lógicos o la mala codificación en la implementación permite que un atacante eluda por completo los mecanismos de autenticación. A eso a veces de le llama "autenticación rota."

### Cuál es el impacto de la autenticación vulnerable?

Si un atacante rompe la autenticación, puede entrar en una cuenta y usarla como si fuera el usuario.  

Si es una cuenta importante (como administrador), puede controlar toda la aplicación.  

Incluso con cuentas normales, puede acceder a información privada o a más partes del sistema, aumentando el riesgo de ataques.