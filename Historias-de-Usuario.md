# Historias de Usuario

## HU-01 — Iniciar sesión

**Como:** Usuario del sistema.

**Quiero:** Iniciar sesión.

**Para:** Acceder de forma segura a las funciones correspondientes a mi rol.

### Criterios de aceptación

- Debe solicitar usuario/correo y contraseña.
- Debe rechazar credenciales incorrectas.
- Debe dirigir al usuario al panel correspondiente.

**Prioridad:** Alta

---

## HU-02 — Registrar estudiante

**Como:** Administrador.

**Quiero:** Registrar estudiantes.

**Para:** Mantener actualizada la información académica.

### Criterios de aceptación

- Debe solicitar los datos obligatorios.
- El identificador debe ser único.
- Debe mostrar confirmación al guardar.

**Prioridad:** Alta

---

## HU-03 — Gestionar asignaturas

**Como:** Administrador.

**Quiero:** Crear y editar asignaturas.

**Para:** Mantener actualizado el catálogo académico.

### Criterios de aceptación

- El código debe ser único.
- No debe permitir campos obligatorios vacíos.
- Debe permitir editar información.

**Prioridad:** Media

---

## HU-04 — Registrar notas

**Como:** Docente.

**Quiero:** Registrar notas.

**Para:** Actualizar el rendimiento académico de mis estudiantes.

### Criterios de aceptación

- Debe seleccionar estudiante.
- Debe seleccionar asignatura.
- La nota debe estar entre 0.0 y 5.0.
- Debe permitir guardar la calificación.

**Prioridad:** Alta

---

## HU-05 — Modificar notas

**Como:** Docente.

**Quiero:** Modificar una nota.

**Para:** Corregir errores de registro.

### Criterios de aceptación

- Solo usuarios autorizados pueden modificarla.
- La nueva nota debe validarse.
- Debe guardarse el valor actualizado.

**Prioridad:** Alta

---

## HU-06 — Consultar notas

**Como:** Estudiante.

**Quiero:** Consultar mis notas.

**Para:** Conocer mi rendimiento académico.

### Criterios de aceptación

- Debe mostrar las asignaturas.
- Debe mostrar las calificaciones.
- Debe mostrar el promedio.

**Prioridad:** Alta

---

## HU-07 — Calcular promedio

**Como:** Usuario del sistema.

**Quiero:** Conocer el promedio.

**Para:** Identificar el rendimiento académico.

### Criterios de aceptación

- Debe calcularse con las notas registradas.
- Debe tener en cuenta los pesos cuando existan.
- Debe mostrar el resultado claramente.

**Prioridad:** Alta

---

## HU-08 — Buscar estudiante

**Como:** Docente o Administrador.

**Quiero:** Buscar estudiantes.

**Para:** Encontrar rápidamente su información.

### Criterios de aceptación

- Debe permitir buscar por nombre.
- Debe permitir buscar por identificador.
- Debe mostrar las coincidencias.

**Prioridad:** Media