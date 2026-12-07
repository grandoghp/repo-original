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

`https://github.com/ejemplo/repo-original` devolvió 404 al comprobarlo. El origen corregido es `grandoghp/repo-original`, cuyo propietario es la misma cuenta de destino, `grandoghp`. GitHub no permite crear un fork de un repositorio hacia su propia cuenta propietaria. Un clon local no constituye un fork. Para completar esa parte se requiere un repositorio de otra cuenta o una cuenta u organización de destino diferente.
