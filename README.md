# Apuntes PortSwigger Web Security Academy

Esta carpeta contiene mis notas teóricas y las resoluciones de los laboratorios de la academia de PortSwigger. Todo está organizado siguiendo los módulos del temario oficial.

De momento el contenido principal está enfocado en vulnerabilidades **Server-side**, en concreto el módulo de **Autenticación**.

## 📂 Organización del contenido

### Teoría sobre Autenticación (Server-side)
Cosas que tener en cuenta sobre cómo fallan los inicios de sesión y qué buscar a la hora de auditar:

- **[Conceptos básicos](Server-side/Authentication/Qué%20es%20la%20autenticación.md)**: Diferencias claras entre autenticación y autorización, factores de autenticación y el impacto real si alguien compromete estos mecanismos.
- **[Vulnerabilidades en contraseñas](Server-side/Authentication/Basado%20en%20contraseña/Basado%20en%20contraseña.md)**: Notas sobre fuerza bruta y enumeración de usuarios aprovechando las respuestas HTTP del servidor (cambios en mensajes, códigos de estado o tiempos de carga).

### Laboratorios
Aquí voy subiendo las prácticas y cómo explotar cada entorno.

- **[Enumeración de nombres de usuario mediante diferentes respuestas](Server-side/Authentication/Basado%20en%20contraseña/Laboratorio/Laboratorio%20Enumeración%20de%20nombres%20de%20usuario%20mediante%20diferentes%20respuestas.md)**: Práctica usando Burp Suite (Intruder) para adivinar usuarios válidos fijándose en los cambios de respuesta del servidor web, y posterior ataque de fuerza bruta para adivinar la contraseña y acceder a la cuenta.

---
*Nota: Iré ampliando este índice y añadiendo los hipervínculos conforme vaya completando más teoría y laboratorios.*
