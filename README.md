# Herramienta de Desarrollo — Sistema de Matrícula

Aplicación web de una sola página para registrar y consultar matrículas de
estudiantes. No requiere instalación ni servidor: se abre directamente en el
navegador.

## Contenido del repositorio

| Ruta | Descripción |
| --- | --- |
| `sistema_matricula.html` | Aplicación principal. HTML, CSS y JavaScript en un solo archivo. |
| `prueba/` | Ejercicio de la Semana 03 sobre repositorios, ramas y commits. |

## Cómo ejecutarlo

Abre `sistema_matricula.html` con cualquier navegador moderno (doble clic sobre
el archivo es suficiente).

## Funcionalidades

- Registro de matrículas con nombres, apellidos, código de estudiante, DNI,
  carrera, ciclo y curso.
- Listado en tabla con contador de registros.
- Buscador para filtrar las matrículas registradas.
- Eliminación de registros individuales.
- Impresión del listado desde el navegador.

## Flujo de trabajo con ramas

El repositorio sigue un Git Flow simplificado:

- **`main`** — rama estable. Solo recibe cambios ya probados, a través de pull
  requests desde `develop`. Es la rama por defecto.
- **`develop`** — rama de integración. Aquí se juntan las funcionalidades
  terminadas antes de pasar a `main`.
- **`feature/<nombre>`** — una rama por cada cambio o funcionalidad nueva. Nace
  de `develop` y regresa a `develop` mediante pull request.

### Ejemplo de uso

```bash
# 1. Partir siempre de develop actualizado
git checkout develop
git pull

# 2. Crear la rama de trabajo
git checkout -b feature/mi-cambio

# 3. Trabajar y confirmar los cambios
git add .
git commit -m "Descripción del cambio"

# 4. Publicar la rama y abrir el pull request hacia develop
git push -u origin feature/mi-cambio
gh pr create --base develop
```

Una vez aprobado y fusionado el pull request, la rama `feature/...` puede
eliminarse.
