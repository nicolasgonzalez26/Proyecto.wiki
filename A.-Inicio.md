# Gestor de Notas Académicas

## Nuevo enfoque: Gestión de la sábana de notas para docentes

**Nicolás Gonzalez, Nicolás Vera, Juan Sosa**

---

## Descripción

El **Gestor de Notas Académicas** es un sistema web orientado principalmente a docentes, cuyo objetivo es facilitar la gestión de las calificaciones de los estudiantes pertenecientes a diferentes grupos académicos.

El sistema permitirá al profesor crear y administrar grupos, consultar los estudiantes, registrar y modificar calificaciones, visualizar una sábana de notas, calcular promedios, cargar documentos y controlar cuándo los estudiantes pueden consultar sus propias calificaciones.

El estudiante tendrá un acceso limitado y únicamente podrá consultar su propia nota cuando el profesor haya autorizado dicha consulta.

---

## Enfoque principal

El funcionamiento principal del sistema se centra en:

**Profesor → Grupo → Estudiantes → Sábana de notas → Calificaciones**

A partir de este flujo se podrán realizar acciones complementarias como:

- Cálculo de promedios.
- Carga de documentos.
- Autorización de consulta de notas.
- Consulta individual de notas por parte del estudiante.
- Indicadores básicos de rendimiento académico.

---

## Usuario principal

El **profesor** es el usuario principal del sistema.

Podrá:

- Crear grupos.
- Administrar estudiantes.
- Crear actividades de evaluación.
- Registrar calificaciones.
- Modificar calificaciones.
- Consultar la sábana completa de notas.
- Calcular promedios.
- Cargar documentos.
- Autorizar la consulta de notas de los estudiantes.

---

## Usuario secundario

El estudiante tendrá acceso limitado al sistema.

Podrá:

- Iniciar sesión.
- Consultar su propia calificación.
- Consultar sus notas únicamente cuando el profesor lo haya autorizado.

El estudiante **no podrá modificar calificaciones ni consultar las notas de otros estudiantes**.

---

## Documentación

- [Documentación del Proyecto](Documentacion-del-Proyecto)
- [Requisitos](Requisitos)
- [Historias de Usuario](Historias-de-Usuario)
- [Mock-Ups](Mock-Ups)
- [Actas de Reuniones](Actas-de-Reuniones)
- [Estructura del Sistema](Estructura-del-Sistema)

---

## Módulo principal

### Sábana de notas

La sábana de notas permitirá al profesor visualizar en una sola pantalla a todos los estudiantes de un grupo y registrar sus respectivas calificaciones.

Ejemplo:

| Estudiante | Actividad 1 | Actividad 2 | Actividad 3 | Promedio |
|---|---:|---:|---:|---:|
| Juan Pérez | 4.5 | 4.2 | 4.7 | 4.47 |
| María Gómez | 3.8 | 4.1 | 4.5 | 4.13 |
| Carlos Rodríguez | 2.9 | 3.2 | 3.5 | 3.20 |
| Ana Martínez | 4.7 | 4.6 | 4.8 | 4.70 |

---

## Prioridades del proyecto

1. Gestión de grupos.
2. Gestión de estudiantes.
3. Sábana de notas.
4. Registro y modificación de calificaciones.
5. Cálculo de promedios.
6. Carga de documentos.
7. Control de acceso a las notas.
8. Consulta de notas por parte del estudiante.
9. Análisis académico como función complementaria.
- [Estructura del Sistema](Estructura-del-Sistema)