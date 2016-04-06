# Trabajando con GIT

## Descargar proyecto completo

> git clone "https://github.com/profeIAP/proyecto2015-16.git"

>**CUIDADO**:cambia la dirección http por la de tu proyecto

## Actualización

> cd proyecto2015-16

> git fetch # Pregunta si hay cambios en el servidor

> git status # No necesario (es para ver qué ha cambiado)

> git merge origin # Se trae los cambios... hasta que no lo hagas tienes tu código

## Subida

> cd proyecto2015-16

>git add .

>git commit -m "Un comentario explicatorio de lo que hemos hecho"

>git push origin master

## Configuración

> git config --global user.name "John Doe"

> git config --global user.email johndoe@example.com
## Añadir un repositorio remoto

De utilidad (entre otros) cuando
* tengas código en tu equipo que no has clonado del repositorio "oficial" de tu grupo o
* quieras comparar vuestro trabajo con los ejemplos del profesor.

> git remote add repoProfe https://github.com/USUARIO_GIT/NOMBRE_REPOSITORIO.git

Donde:

* **repoProfe** puede ser cualquier nombre que te ayude a identificar el repositorio u **origin** si se trata del repositorio de tu grupo de trabajo
* debes cambiar **https://github.com/USUARIO_GIT/NOMBRE_REPOSITORIO.git** por la url del repositorio que quieras referenciar

## Comparar código local contra un repositorio

Imagina que quieres saber qué diferencias hay entre lo que está en tu equipo y algún repositorio (el de tu grupo de trabajo y/o el del profesor)

> git diff master origin/master

Compara tu rama master (local) contra la rama master del repositorio de tu grupo de trabajo.