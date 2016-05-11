# Trabajando con GIT

## Recomendaciónes

Instalar extensión "Open Terminal Here" explicado en este documento https://goo.gl/O0k6IU para  ahorrar tiempo en escribir la localización donde queremos que trabaje nuestro terminal.

## Configuración

Si quieres evitar que aparezca *usuario* como autor de tus subidas de código al repositorio, configura tu nombre y dirección de correo electrónicos

> git config user.name "profeIAP"

> git config user.email correoProfeIAP@correo.es

Si quieres comprobar tu configuración, lanza el siguiente comando para listar todas las propiedades que Git ha configurado

> git config --list

Puedes comprobar qué valor cree Git que tiene una clave específica

> git config {clave} 

**EJEMPLO**

$ git config user.name

profeIAP

## Obtención de ayuda

Si alguna vez necesitas ayuda usando Git, hay tres formas de ver la página del manual para cualquier comando de Git

> git help {comando}

> git {comando} --help

> man git-{comando}

**EJEMPLO**

$ git help config

GIT-CONFIG(1)                     Git Manual                     GIT-CONFIG(1)

NAME
       git-config - Get and set repository or global options

SYNOPSIS
       git config [<file-option>] [type] [-z|--null] name [value [value_regex]]
       git config [<file-option>] [type] --add name value
       git config [<file-option>] [type] --replace-all name value [value_regex]
       git config [<file-option>] [type] [-z|--null] --get name [value_regex]
       git config [<file-option>] [type] [-z|--null] --get-all name [value_regex]
       git config [<file-option>] [type] [-z|--null] [--name-only] --get-regexp name_regex [value_regex]
       git config [<file-option>] [type] [-z|--null] --get-urlmatch name URL
       git config [<file-option>] --unset name [value_regex]
       git config [<file-option>] --unset-all name [value_regex]
       git config [<file-option>] --rename-section old_name new_name
       git config [<file-option>] --remove-section name
       git config [<file-option>] [-z|--null] [--name-only] -l | --list
       git config [<file-option>] --get-color name [default]
       git config [<file-option>] --get-colorbool name [stdout-is-tty]
       git config [<file-option>] -e | --edit

DESCRIPTION
       You can query/set/replace/unset options with this command. The name is
       actually the section and the key separated by a dot, and the value will
       be escaped.

       Multiple lines can be added to an option by using the --add option. If
       you want to update or unset an option which can occur on multiple
       lines, a POSIX regexp value_regex needs to be given. Only the existing
       values that match the regexp are updated or unset. If you want to
       handle the lines that do not match the regex, just prepend a single
       exclamation mark in front (see also the section called "EXAMPLES").

       The type specifier can be either --int or --bool, to make git config
       ensure that the variable(s) are of the given type and convert the value
       to the canonical form (simple decimal number for int, a "true" or
       "false" string for bool), or --path, which does some path expansion
       (see --path below). If no type specifier is passed, no checks or
       transformations are performed on the value.

       When reading, the values are read from the system, global and
       repository local configuration files by default, and options --system,
       --global, --local and --file <filename> can be used to tell the command
       to read from only that location (see the section called "FILES").

       When writing, the new value is written to the repository local
       configuration file by default, and options --system, --global, --file
       <filename> can be used to tell the command to write to that location
       (you can say --local but that is the default).

       This command will fail with non-zero status upon error. Some exit codes
       are:

        1. The config file is invalid (ret=3),

        2. can not write to the config file (ret=4),

        3. no section or name was provided (ret=2),

        4. the section or key is invalid (ret=1),

        5. you try to unset an option which does not exist (ret=5),

        6. you try to unset/set an option for which multiple lines match
           (ret=5), or

        7. you try to use an invalid regexp (ret=6).

       On success, the command returns the exit code 0.




## Descargar proyecto completo

> git clone "https://github.com/profeIAP/panelDeControl"

**CUIDADO**: cambia la dirección http por la de tu proyecto

## Utilizar versión anterior del proyecto

Si quieres probar cómo funcionaba el proyecto en alguna de las versiones anteriores deberás lanzar un

> git checkout HASH_VERSION

Donde **HASH_VERSION** es el ID del commit (p.e. el 723420 de uno de los commits de nuestro repositorio) al que quieres "viajar" en el tiempo.

### Obteniendo el HASH_VERSION 

Los distintos **HASH_VERSION** puedes consultarlos directamente en [el apdo. commits de nuestro GitHub](https://github.com/profeIAP/proyecto2015-16/commits/master) (o lanzando un `git log` desde la terminal)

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

>git add .

>git commit -m "Un comentario explicatorio de lo que hemos hecho"

>git push origin master

## Resolviendo "colisiones"

Fusionar (*merge*) ficheros de texto no suele se complicado pero, cuando hablamos de ficheros binarios (como la **base de datos** o alguna imagen) da más problemas.

Ante una colisión de este tipo debemos plantearnos **¿qué fichero debemos dejar?**

Si decides que **el tuyo** es el "bueno", lanza un:

> git checkout --ours -- path/to/file.txt

Si el bueno es **el subido por otro compañero**, lanza un

> git checkout --theirs -- path/to/file.txt

Donde *path/to/file.txt* es la ruta al fichero en conflicto.

**Ejemplo:** supongamos (será más habitual de lo que deseas) que

+ **insertas** alumnos y/o partes desde la aplicación web. Dicha información se almacena en la BD (y por tanto, cambia el binario)
+ Otro compañero crea una tabla nueva para guardar nuevos datos (tu base de datos no contendrá dicha tabla hasta que te actualices)

¿Qué *"checkout"* debes lanzar?

Parece claro que es más importante tener la nueva tabla a que se pierdan los datos que has introducido ¿no te parece?

En dicho caso, lanzaremos un `git checkout --theirs -- model/dictados.db` porque:

+ Es más importante su fichero (--theirs)
+ El fichero que ha colisionado es model/dictados.db (donde *model* es la carpeta donde tenemos la base de datos y *dictados.db* es el fichero que la contiene)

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

## Ramas en remoto

Para subir nuestro código a una rama del repositorio compartido usaremos un

> git push origin NOMBRE_DE_TU_RAMA

Para descargar el código de una rama del servidor lanzaremos un

> git checkout -t origin/NOMBRE_DE_TU_RAMA

## Bibliografía

+ [Chuleta GIT](https://training.github.com/kit/downloads/es_ES/github-git-cheat-sheet.pdf)