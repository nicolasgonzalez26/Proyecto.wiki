# Documentación del Proyecto

## 1. Descripción

El Gestor de Notas Académicas es un sistema web orientado a facilitar el registro, actualización, consulta y administración de las calificaciones de los estudiantes.

La plataforma busca centralizar la información académica para reducir errores, facilitar las consultas y permitir un seguimiento organizado del rendimiento académico.

## 2. Planteamiento del problema

El manejo de calificaciones mediante hojas de cálculo, documentos independientes o registros manuales puede generar pérdida de información, duplicidad de datos, errores de digitación y dificultad para consultar rápidamente el desempeño de un estudiante.

El proyecto propone una solución centralizada que permita administrar estudiantes, asignaturas y notas desde una misma plataforma.

## 3. Objetivo general

Desarrollar un sistema web que permita gestionar de manera organizada, segura y eficiente las calificaciones académicas de los estudiantes.

## 4. Objetivos específicos

- Registrar y administrar la información básica de los estudiantes.
- Gestionar las asignaturas disponibles en el sistema.
- Registrar, modificar y consultar calificaciones.
- Calcular automáticamente los promedios académicos.
- Permitir búsquedas y consultas rápidas de información.
- Controlar el acceso de los usuarios según su rol.
- Mantener organizada y disponible la información académica.

## 5. Alcance

El sistema contemplará como mínimo:

- Autenticación de usuarios.
- Gestión de estudiantes.
- Gestión de asignaturas.
- Registro de notas.
- Edición de notas.
- Consulta de calificaciones.
- Cálculo de promedios.

Como ampliación futura podrá incluir:

- Reportes.
- Exportación de información.
- Notificaciones.

## 6. Usuarios

### Administrador

- Gestionar usuarios.
- Gestionar estudiantes.
- Gestionar asignaturas.
- Consultar información general.

### Docente

- Consultar estudiantes.
- Registrar calificaciones.
- Modificar calificaciones.
- Consultar promedios.

### Estudiante

- Consultar sus calificaciones.
- Consultar sus promedios académicos.

## 7. Reglas de negocio

- Las notas estarán en un rango de 0.0 a 5.0.
- Cada estudiante tendrá un identificador único.
- Cada asignatura tendrá un identificador único.
- Solo los usuarios autorizados podrán modificar calificaciones.
- El promedio se calculará a partir de las notas registradas.
- El sistema no permitirá guardar una nota fuera del rango establecido.
- La información de un estudiante no deberá duplicarse.