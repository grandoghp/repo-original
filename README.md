# Práctica de ramas y Pull Requests

Página de bienvenida en español creada en `feature/nueva-caracteristica` para practicar el flujo de colaboración con Git y GitHub.

## Ver la característica

Abre `index.html` en un navegador. La página no requiere dependencias ni instalación.

## Cambios

- Página HTML con título, presentación y objetivos de la práctica.
- Diseño adaptable al ancho de la pantalla y enlace al repositorio.
- Instrucciones para abrir y revisar la página.

## Flujo de trabajo

```sh
git clone https://github.com/grandoghp/repo-original.git
cd repo-original
git switch -c feature/nueva-caracteristica
# Editar index.html y añadir README.md.
git add index.html README.md
git commit -m "feat: agregar pagina de bienvenida para la practica Git"
git push -u origin feature/nueva-caracteristica
```

El Pull Request propone fusionar `feature/nueva-caracteristica` con `main`. Su descripción registra las validaciones y el resultado de la comprobación de conflictos.

## Nota sobre el fork

`https://github.com/ejemplo/repo-original` devolvió 404 al comprobarlo. El usuario corrigió el origen a `grandoghp/repo-original` y proporcionó su segunda cuenta, `rive14-print`, para completar el fork.

Fork creado: [rive14-print/repo-original](https://github.com/rive14-print/repo-original). La página muestra «forked from grandoghp/repo-original» y la API de GitHub confirma `fork: true` y `parent.full_name: grandoghp/repo-original`. Se copió únicamente `main`; el trabajo de la característica y el [Pull Request #1](https://github.com/grandoghp/repo-original/pull/1) permanecen en el repositorio de origen.
