# Requisitos del Sistema

## Requisitos funcionales

| ID | Requisito | Descripción |
|---|---|---|
| RF-01 | Iniciar sesión | El sistema debe permitir a los usuarios autenticarse mediante usuario/correo y contraseña. |
| RF-02 | Gestionar usuarios | El administrador debe poder crear, consultar, editar y desactivar usuarios. |
| RF-03 | Registrar estudiantes | El sistema debe permitir registrar los datos básicos de un estudiante. |
| RF-04 | Consultar estudiantes | El usuario autorizado debe poder buscar y consultar estudiantes. |
| RF-05 | Editar estudiantes | El usuario autorizado debe poder modificar información de un estudiante. |
| RF-06 | Gestionar asignaturas | El sistema debe permitir crear, consultar, editar y desactivar asignaturas. |
| RF-07 | Registrar notas | El docente debe poder registrar calificaciones. |
| RF-08 | Editar notas | El docente autorizado debe poder modificar una calificación. |
| RF-09 | Validar notas | El sistema debe rechazar notas menores a 0.0 o mayores a 5.0. |
| RF-10 | Calcular promedio | El sistema debe calcular el promedio de las calificaciones. |
| RF-11 | Consultar notas | Los usuarios autorizados deben poder consultar las calificaciones. |
| RF-12 | Cerrar sesión | El sistema debe permitir finalizar la sesión. |

## Requisitos no funcionales

| ID | Categoría | Descripción |
|---|---|---|
| RNF-01 | Seguridad | El sistema debe restringir las funciones según el rol. |
| RNF-02 | Usabilidad | La interfaz debe ser clara y sencilla. |
| RNF-03 | Rendimiento | Las consultas deben responder en un tiempo razonable. |
| RNF-04 | Disponibilidad | La aplicación debe estar disponible durante los periodos definidos. |
| RNF-05 | Integridad | El sistema debe validar los datos antes de almacenarlos. |
| RNF-06 | Mantenibilidad | El código debe estar organizado para facilitar modificaciones. |
| RNF-07 | Compatibilidad | La aplicación debe funcionar en navegadores modernos. |
| RNF-08 | Privacidad | La información académica debe estar disponible únicamente para usuarios autorizados. |