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

El [Pull Request #1](https://github.com/grandoghp/repo-original/pull/1) propone fusionar `feature/nueva-caracteristica` con `main`.

## Fork

[rive14-print/repo-original](https://github.com/rive14-print/repo-original) es un fork de `grandoghp/repo-original`. Se copió la rama `main`.
