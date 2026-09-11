# Documentación del Proyecto

## 1. Descripción del proyecto

El Gestor de Notas Académicas es un sistema web diseñado principalmente para docentes que necesitan administrar las calificaciones de los estudiantes pertenecientes a diferentes grupos académicos.

Actualmente, la gestión de notas puede realizarse mediante hojas de cálculo, archivos independientes u otros medios que dificultan la organización, actualización y consulta de la información.

El sistema busca centralizar esta información mediante una sábana de notas digital que permita al profesor administrar grupos, estudiantes, actividades y calificaciones desde un mismo lugar.

Además, se incluirá la posibilidad de cargar documentos y controlar el acceso de los estudiantes a sus propias calificaciones.

---

# 2. Planteamiento del problema

Los docentes necesitan administrar constantemente las calificaciones de los estudiantes de sus grupos académicos.

Cuando esta información se maneja mediante archivos separados, hojas de cálculo o procesos manuales pueden presentarse dificultades para:

- Organizar la información.
- Actualizar las calificaciones.
- Consultar rápidamente las notas.
- Mantener un registro centralizado.
- Compartir documentos.
- Controlar qué estudiantes pueden consultar sus calificaciones.

Por esta razón, se plantea desarrollar un sistema web que permita al profesor gestionar toda esta información desde una plataforma centralizada.

---

# 3. Objetivo general

Desarrollar un sistema web orientado a docentes que permita gestionar grupos, estudiantes y calificaciones mediante una sábana de notas digital, incorporando la carga de documentos y el control de acceso de los estudiantes a sus propias calificaciones.

---

# 4. Objetivos específicos

- Crear y administrar grupos académicos.
- Registrar y consultar los estudiantes pertenecientes a cada grupo.
- Crear actividades o componentes de evaluación.
- Registrar las calificaciones de los estudiantes.
- Modificar las calificaciones cuando sea necesario.
- Visualizar las calificaciones de todos los estudiantes de un grupo.
- Calcular los promedios académicos.
- Validar las calificaciones registradas.
- Permitir la carga y organización de documentos.
- Permitir al profesor controlar la consulta de notas.
- Permitir al estudiante consultar únicamente sus propias notas.
- Incorporar indicadores básicos de rendimiento como función complementaria.

---

# 5. Alcance

## 5.1 Funcionalidades principales

El sistema incluirá:

- Inicio de sesión.
- Gestión de grupos.
- Gestión de estudiantes.
- Gestión de actividades.
- Sábana de notas.
- Registro de calificaciones.
- Modificación de calificaciones.
- Validación de calificaciones.
- Cálculo de promedios.
- Carga de documentos.
- Control de autorización.
- Consulta de notas del estudiante.

## 5.2 Funcionalidades complementarias

Como complemento del sistema se podrán incluir:

- Indicadores de rendimiento.
- Identificación de estudiantes con calificaciones bajas.
- Estadísticas básicas del grupo.
- Recomendaciones académicas.
- Exportación de información.

Estas funcionalidades son secundarias frente al módulo principal de gestión de notas.

---

# 6. Usuarios del sistema

| Usuario | Descripción | Funciones principales |
|---|---|---|
| Profesor | Usuario principal | Crear grupos, gestionar estudiantes, registrar notas, modificar notas, cargar documentos y autorizar consultas |
| Estudiante | Usuario secundario | Consultar sus propias notas cuando el profesor lo autorice |

---

# 7. Módulos principales

## 7.1 Gestión de grupos

El profesor podrá crear y administrar los grupos académicos que tenga asignados.

## 7.2 Gestión de estudiantes

Permitirá visualizar los estudiantes pertenecientes a cada grupo.

## 7.3 Sábana de notas

Es el módulo principal del sistema.

Permitirá al profesor visualizar a todos los estudiantes del grupo y registrar sus calificaciones.

### Ejemplo

| Estudiante | Parcial 1 | Parcial 2 | Proyecto | Promedio |
|---|---:|---:|---:|---:|
| Juan Pérez | 4.5 | 4.2 | 4.7 | 4.47 |
| María Gómez | 3.8 | 4.1 | 4.5 | 4.13 |
| Carlos Rodríguez | 2.9 | 3.2 | 3.5 | 3.20 |
| Ana Martínez | 4.7 | 4.6 | 4.8 | 4.70 |

## 7.4 Gestión de documentos

El profesor podrá cargar documentos relacionados con los grupos o actividades académicas.

## 7.5 Autorización de consulta

El profesor podrá determinar cuándo los estudiantes están autorizados para consultar sus propias calificaciones.

## 7.6 Análisis académico

El sistema podrá generar indicadores básicos sobre las calificaciones como función complementaria.

---

# 8. Reglas de negocio

1. Un profesor solamente podrá administrar los grupos que tenga asignados.
2. Cada grupo deberá tener una identificación única.
3. Los estudiantes estarán asociados a un grupo.
4. Las actividades estarán asociadas a un grupo.
5. Las calificaciones deberán encontrarse dentro del rango establecido por la institución.
6. El profesor será responsable de registrar y modificar las calificaciones.
7. El estudiante no podrá modificar sus calificaciones.
8. El estudiante no podrá consultar las calificaciones de otros estudiantes.
9. El estudiante solamente podrá consultar su propia nota cuando el profesor lo haya autorizado.
10. El sistema calculará los promedios a partir de las calificaciones registradas.
11. Los documentos deberán estar asociados al contexto académico correspondiente.
12. El acceso al sistema deberá estar protegido mediante autenticación.

---

# 9. Flujo principal del profesor

```text
Inicio de sesión
       ↓
Panel principal
       ↓
Mis grupos
       ↓
Seleccionar grupo
       ↓
Consultar estudiantes
       ↓
Sábana de notas
       ↓
Seleccionar actividad
       ↓
Registrar / modificar calificaciones
       ↓
Validar calificaciones
       ↓
Calcular promedio
       ↓
Cargar documentos
       ↓
Autorizar consulta de notas
```

---

# 10. Análisis académico como función complementaria

El sistema podrá incluir herramientas para analizar de manera básica las calificaciones registradas.

Estas herramientas podrán permitir:

- Identificar estudiantes con calificaciones bajas.
- Consultar promedios.
- Obtener estadísticas básicas.
- Identificar tendencias de rendimiento.
- Generar recomendaciones académicas.

Sin embargo, estas funciones no representan el objetivo principal del proyecto.

El objetivo principal continúa siendo la gestión de la sábana de notas por parte del docente.