# Trabajando con GIT

## Configuración

Si quieres evitar que aparezca *usuario* como autor de tus subidas de código al repositorio, configura tu nombre y dirección de correo electrónicos

> git config --global user.name "John Doe"

> git config --global user.email johndoe@example.com

## Descargar proyecto completo

> git clone "https://github.com/profeIAP/proyecto2015-16.git"

>**CUIDADO**:cambia la dirección http por la de tu proyecto

## Utilizar versión anterior del proyecto

Si quieres probar cómo funcionaba el proyecto en alguna de las versiones anteriores deberás lanzar un

> git checkout HASH_VERSION

Donde **HASH_VERSION** es el ID del commit (p.e. el 723420 de uno de los commits de nuestro repositorio) al que quieres "viajar" en el tiempo.

### Obteniendo el HASH_VERSION 

Los distintos **HASH_VERSION** puedes consultarlos directamente en [el apdo. commits de nuestro GitHub](https://github.com/profeIAP/proyecto2015-16/commits/master) o lanzando un `git log` desde la terminal

### Deshaciendo el salto

Para volver al "presente" (última versión existente del proyecto) deberás lanzar un

> git checkout master

## Actualización

La forma más sencilla es lanzar

> git pull

pues actualiza automáticamente los cambios sin necesidad de lanzar varios comandos. 
No siempre funciona: requiere que tus compañeros no hayan modificado el mismo fichero que tú (conflicto que debe ser resuelto manualmente)

Si no funciona el comando anterior deberás recurrir a:

> git fetch # Pregunta si hay cambios en el servidor

> git status # No necesario (es para ver qué ha cambiado)

> git merge origin # Se trae los cambios (hasta que no lo hagas tienes tu código)

Ahora debes editar los ficheros que te indique *GIT* que tiene algún conflicto (ábrelos con el editor y busca las anotaciones que ha metido GIT)

## Subida

> cd proyecto2015-16

>git add .

>git commit -m "Un comentario explicatorio de lo que hemos hecho"

>git push origin master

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