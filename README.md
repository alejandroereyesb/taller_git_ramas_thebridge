![logotipo de The Bridge](https://user-images.githubusercontent.com/27650532/77754601-e8365180-702b-11ea-8bed-5bc14a43f869.png  "logotipo de The Bridge")


# [Bootcamp Web Developer Full Stack](https://www.thebridge.tech/bootcamps/bootcamp-fullstack-developer/)
### JS, ES6, Node.js, Frontend, Backend, Express, React, MERN, testing, DevOps

### GitHub: Trabajar en equipo

![TALLER DE GIT](./assets/areasdegit.png "taller de git")
## Configuración:

**Configurar usuario y email:** 
```git
git config --global user.name "nombre"
git config --global user.email "nombre@correo.com"
```
**Comprobar la configuración:**
```git
git config user.name
git config user.email
```


```git
git config --global -e
```
![Ver Ramas](./assets/archivoconfig.png)

 **Configurar los saltos de línea**. 
Cuando se presiona *enter* se inserta un caracter invisible que se denomina salto de línea. Esto se maneja de forma diferente en función de los sistemas operativos. En windows son **cr** y **lf** y en mac/linux **lf**. 
Cuando se colabora en proyectos con git y github, podríamos tener problemas con esto. Por eso tenemos que configurar el "**autocrlf -**" hará que git maneje los saltos de línea automáticamente.
```git
**WINDOWS** git config --global js_avanzado.autocrlf true
**MAC/LINUX** git config --global js_avanzado.autocrlf input
```
## Primeros pasos:
#### Inicializar el proyecto
Se puede usar para convertir un proyecto no versionado existente en un repositorio de git o inicializar un nuevo repositorio vacío. Solo se hace una vez y crea un archivo *.git*
```git
 git init 
```
Para subir los archivos a nuestro repositorio tenemos que hacer los comandos de subida de una manera diferente, ya que al estar en local todavía no está sincronizado en remoto el repositorio. 
### Git add  

Pasamos del Working Directory al Staging Area

En este paso indicamos a GIT que tiene que hacer seguimiento a x archivos o que en x archivo se ha hecho algún cambio, pero los cambios aún no quedan registrados 

```git
 git add .
```
### Git commit
Pasamos del Staging Area al repository (local). En este punto los cambios ya quedan registrados.

```git
 git commit -m "comentario_en_cuestión"
 *ejemplo* git commit -m "first commit"
```
## Navegar entre commits:
### Historial de commits
Muestra los **commits** que hemos hecho (los registros de confirmación)
```git
 git log
```
![Ver info](./assets/gitlog.png)
Y el siguiente comando nos facilita la visualización de los commits en pantalla. Podemos ver más en menos espacio y más compactos.
```
git log --oneline
```
### Para ver el estado
Ver **cambios/estado** de repositorio local. Se mostrará si se han modificado o no los archivos del repositorio local 
```git
 git status
```
![Ver los archivos que se preparan para el commit](./assets/gitstatus.png)

Muestra los cambios y los estados más compacto.
```git
 git status -s
```
### Historial de cambios completo
Sirve para ver el historial de modificaciones del repositorio (los commits, los resets, los merges etc) De forma predeterminada,generará el registro de referencias de la referencia HEAD. HEAD es una referencia simbólica a la rama que está activa actualmente.
```git
 git reflog
```	  
### Ver cambios no añadidos al stage 
Sirve para ver los cambios con los que todavía no hemos hecho el add para llevarlos a la zona de stage.
```git
git diff
```
## Moverte por los commits:
### Reset
Permite restablecer el estado actual a un estado específico. Puedes restablecer el estado de archivos específicos, así como el de todo una rama. Esto es útil si aún no has subido tu commit a GitHub o a otro repositorio remoto. Si omites el MODE, el valor predeterminado es *--mixed*:
Los diferentes modos son:
**--soft**  No restablece el fichero índice o el árbol de trabajo, pero restablece HEAD para commit. Cambia todos los archivos a "Cambios a ser commited". 
```git
 git reset --soft HEAD^
```
Se puede utilizar específicamente para llegar a dos commits anteriores.
```git
 git reset --soft HEAD^2
```
O para llegar al commit por su hash.
```git
 git reset --soft <hash>
 *ejemplo* git reset --soft 576e16
```
**--mixed** Restablece el índice, pero no el árbol de trabajo e informa de lo que no se ha actualizado. Saca del stage pero mantiene las modificaciones.
```git
 git reset --mixed <hash>
 *ejemplo* git reset --mixed 576e16
```
**--hard** Restablece el índice y el árbol de trabajo. Cualquier cambio en los archivos rastreados en el árbol de trabajo desde el commit son descartados.
**Ten mucho cuidado usando la opción --hard con git reset, ya que restablece tu commit, zona de "staging" y tu directorio de trabajo. Si esta opción no se utiliza correctamente, se puedes acabar perdiendo el código escrito.**
```git
 git reset --hard <hash>
 *ejemplo* 
 git reset --hard 576e16
```
### Cambiar el nombre del commit
Cambia el mensaje del último commit hecho.
```git
git commit --amend -m “nuevo mensaje”
```
## Ramas:
![Crear Ramas](./assets/ramas.png)

Es conveniente que la rama **main/master** se toque lo menos posible. Será la rama subida a producción, o la versión final del proyecto, o cambios que han sido revisados y estamos seguros de ellos. 
Es recomendable trabajar siempre en ramas.
### Ver rama
```git
 git branch 
```
### Crear rama
Para **crear** rama desde la rama en la que te encuentras:
```git
 git branch nombre_de_rama
```
![Crear Ramas](./assets/crearramasyver.png)
 ### Moverse de rama
Para **cambiar/moverse** a otra rama

```git
 git checkout nombre_de_rama
```
![Ver Ramas](./assets/cambiarrama.png)
 ### Crear y cambiar rama
**Crear y cambiar** de rama 

```git
 git checkout -b nombre_de_rama
```
![Ver Ramas](./assets/crearycambiar.png)
### Borrar rama
 **Borrar** Rama. Para poder hacerlo sin errores hay que comprobar previamente que nos encontramos en una rama diferente a la que queremos borrar.
 ```git
 git branch -D nombre_de_rama
 ```
 ![Ver Ramas](./assets/borrarrama.png)

## Merge:
  Sirve para **unir los cambios** de una rama a otra rama. Para ello primero vamos a la rama que va a recibir los nuevos cambios y después decimos de qué rama queremos traernos dichos cambios.
```git
 git merge rama_secundaria
```
Durante este proceso pueden suceder varios errores/conflictos que tenemos que saber manejar.
Hay tres posibles escenarios que pueden suceder cuando hacemos un merch:

1. **Fast-forward** se dispara cuando git detecta que no hay ningún cambio en la rama principal y los cambios pueden ser integrados sin problema, como si los commits formaran parte de la rama principal.

2. **Uniones automáticas** cuando git detecta que en la rama principal hay algún cambio que la rama secundaria desconoce. Git detecta que no hay conflicto porque no se ha tocado ninguna línea que afecte a la rama secundaria, asi que hace el merge sin problema, marcando que en este momento ambas ramas se unieron.

3. **Unión manual** Esto se hace cuando git no lo puede resolver de forma automática. Supongamos que tenemos la rama 1 y la rama 2. Si en la rama 2 hacemos algunas modificaciones en las mismas lineas que también afectan a la rama 1, git intentará mergear automáticamente y entrará en modo conflicto. Git nos pedirá que lo resolvamos de forma manual. Una vez que hayamos resuelto ese conflicto, git va a crear un commit nuevo que se conoce como *merge commit* y ya podemos seguir trabajando sin ningún problema.

## Subir y bajar los cambios local/remoto:
### Subir 
 **Subir cambios** los cambios que tenemos en local a GitHub:
```git
 git push 
```
### Descargar
**Descarga los archivos** con sus modificaciones originales que se encuentran en el repositorio remoto a local:
```git
 git pull
```
Si nos encontramos con algún problema (es decir, si existen múltiples remotos) puede que git pull no sea suficiente y tendremos que especificar con este comando:
```git
 git pull origin nombre_rama
 *ejemplo* git pull origin lydia
 ```
## Flujo de GitHub:
El flujo de GitHub es un flujo de trabajo ligero basado en ramas. Es útil para todos, no solo para los desarrolladores.
1. Crear una rama.
2. Realización de cambios.
3. Creación de una solicitud de incorporación de cambios.
4. Abordar comentarios de revisión.
5. Fusiona tu solicitud de cambios.
6. Borra tu rama.
* * * 
*Ayuda para hacer el ejercicio:*

 ***1. Añadir colaborador a tu repositorio:***
  ![AÑADIR COLABORADOR A TU COMPAÑERO - ESQUEMA](https://i.imgur.com/giRX9zn.jpg  "taller de git")

***2. Visualizar las ramas que contiene nuestro repositorio:***
![ESTRUCTURA RAMAS GIT](https://i.imgur.com/H1IWy1Q.png  "taller de git")
***3. Crear PULLREQUEST:***
 ![TALLER DE GIT](https://i.imgur.com/6FK2yO0.png "taller de git")

 ***Fusionar las dos ramas:***
  ![TALLER DE GIT](https://i.imgur.com/cJZhOxD.png "taller de git")
***  

 ![TALLER DE GIT](https://i.imgur.com/hhEMyUF.jpg  "taller de git")


## 2º Parte: Trabajo en remoto con git
Para **poder colaborar en cualquier proyecto Git**, necesitas saber cómo gestionar repositorios remotos. Los repositorios remotos son versiones de tu proyecto que están hospedadas en Internet o en cualquier otra red.
Colaborar con otras personas implica gestionar estos repositorios remotos enviando y trayendo datos de ellos cada vez que necesites compartir tu trabajo. Gestionar repositorios remotos incluye saber cómo añadir un repositorio remoto, eliminar los remotos que ya no son válidos, gestionar varias ramas remotas, definir si deben rastrearse o no, etc.
### Ver remotos
Para ver los remotos que tienes configurados, debes ejecutar el comando:
```git
git remote
```
Mostrará los nombres de cada uno de los remotos que tienes especificados. Si has clonado tu repositorio, deberías ver al menos **origin**.
### URLs de los remotos
Muestra las URLs que Git ha asociado al nombre y que serán usadas al leer y escribir en ese remoto:
```git
git remote -v
sergio  https://github.com/sergio/hola (fetch)
sergio  https://github.com/sergio/hola (push)
lydia   https://github.com/lydia/hola (fetch)
lydia   https://github.com/lydia/hola (push)
hector  https://github.com/hector/hola (fetch)
hector  https://github.com/hector/hola (push)
```
### Renombrar remotos
Si quieres cambiar el nombre de la referencia de un remoto:
```git
git remote rename nombre_antiguo nombre-nuevo
```
Por ejemplo, si quieres cambiar el nombre de sergio a tasegundo:
```git
git remote rename sergio tasegundo
git remote origin tasegundo
```
Es importante destacar que al hacer esto también cambias el nombre de las ramas remotas. Por lo tanto, lo que antes estaba referenciado como **sergio/main** ahora lo está como **tasegundo/main.**
### Eliminar remotos
Si por alguna razón quieres eliminar un remoto:
```git
git remote rm nombre_remoto
```
Ejemplo práctico:
```
git remote rm sergio
git remote origin
```
### Clonar un repositorio
Para traernos a local un repositorio ya existente, deberemos copiar la URL y escribir el comando:
```git
git clone URL
ejemplo: git clone https://github.com/sergio/hola
```
![TALLER DE GIT](./assets/clone.jpg  "taller de git")
Esto inicializa un directorio *.git* en su interior, descarga toda la información de ese repositorio y saca una copia de trabajo de la última versión. 
### Traer y combinar remotos
Estos comandos nos sirven para traernos datos que tenemos en nuestro repositorio remoto.
Como se mencionó en el taller de Git 1, vimos que teníamos varias áreas de trabajo.
- Repositorio remoto: sería el que se almacena en el servidor remoto, en nuestro caso GitHub.
- Repositorio local: es una copia del repositorio remoto que se almacena en tu ordenador.
- Espacio de trabajo: los archivos con los que trabajas directamente en Visual Studio Code u otro editor de código.
![TALLER DE GIT](./assets/fetchpull.png "taller de git")

**Pull**, añade los cambios del repositorio remoto al entorno de desarrollo pasando por el repositorio local:
```git 
 git pull
```
Si queremos una **rama más específica** incluiremos el nombre de la rama en remoto de la que queramos combinar e inspeccionar:
```git 
 git pull origin nombre_rama_remoto
 ejemplo: git pull origin dev
```
**Fetch**, añade los cambios del repositorio remoto al repositorio local sin enviarlos al entorno de desarrollo. 
```git 
 git fetch 
```
Este comando localiza en qué servidor está el origen, recupera cualquier dato presente allí que tú no tengas, y actualiza tu base de datos local, moviendo tu rama *origin/main* para que apunte a la posición más reciente.
Si queremos una **rama más específica** incluiremos el nombre de la rama en remoto de la que queramos combinar e inspeccionar: 
```git
git fetch nombre_remoto
```
De igual modo podemos traernos todos los cambios que tengan main con el siguiente comando: 
```git
git fetch origin main
```
*Si clonas un repositorio, el comando de **git clone** automáticamente añade ese repositorio remoto con el nombre **“origin”**. Por lo tanto, **git fetch origin** se trae todo el trabajo nuevo que ha sido enviado a ese servidor desde que lo clonaste (o desde la última vez que trajiste datos). Es importante destacar que el comando **git fetch** solo trae datos a tu repositorio local (ni lo combina automáticamente con tu trabajo, ni modifica el trabajo que llevas hecho). 
La combinación con tu trabajo debes hacerla manualmente cuando estés listo.*
### Fork
Cuando hacemos un fork de un repositorio, obtenemos una **instancia de todo el repositorio con todo su historial**. Luego, podemos hacer lo que queramos sin afectar la versión original.
Lo podemos hacer cuando nos gusta el repositorio de alguien y nos gustaría tenerlo en nuestra cuenta de GitHub. Hacemos un fork o bifurcación para poder trabajar con él de forma separada.

![TALLER DE GIT](./assets/fork.jpg "taller de git")

Después solo tendremos que clonar el repositorio ***git clone***, (como hemos visto arriba) crearnos una rama con ***git checkout -b nombre_rama*** (como vimos en el anterior taller) y ya estará preparado para realizar cambios y subirlos con ***git add .**, **git commit -m "primer commit"** y **git push**.*
### Enviar a remoto
**Push**, sirve para subir los cambios realizados en local a remoto. Cuando tienes un proyecto que quieres compartir, debes enviarlo a un servidor, en nuestro caso como estamos viendo es GitHub. El comando es:
```git
git push 
```
*Por defecto, Git elige **origin** como remoto y **tu rama actual** como la rama a la que subir.
Si tu rama actual es **main**, el comando **git push** suministrará los dos parámetros por defecto ejecutándo:*
```git
git push origin main
```
Este comando solo funciona si clonaste de un servidor sobre el que tienes permisos de escritura.
Si lo que queremos es **enviar a una rama en específico** sería con el siguiente comando:
```git
git push <remote> <branch>
```
Y si queremos **enviar todas nuestras ramas en local**, aunque normalmente no se suele querer hacer eso, usaremos:
```git
git push --all
```
No es recomendable **forzar cambios** (es una acción destructiva), pero hay ocasiones en las que es necesario (es mucho mejor usar *git revert* o cualquier otro comando que nos sirva par revertir los cambios) Pero si necesitamos un forzado para para corregir un error u otras razones, deberemos añadir la marca **--force** o su versión abreviada **-f**
```git
git push --force origin dev
git pull --force origin dev
```
### Pull Request
Es una solicitud de incorporación y revisión de cambios para proponer esos cambios en un repositorio y colaborar con ellos. Se proponen en una rama, lo cual garantiza que la rama predeterminada contenga únicamente trabajo finalizado y aprobado. Una buena práctica es que los pull requests lo hagan siempre la misma persona: la responsable del equipo o el senior.

![TALLER DE GIT](./assets/compare.png "taller de git")

Una vez se abre un pull request, es posible debatir y ver qué cambios se han hecho en un proyecto. Se pueden añadir comentarios, sugerencias y en definitiva, que esté todo el mundo de acuerdo en que ese código debe ser aprobado o no.
En nuestro GitHub nos saldrá una notificación como la que vemos en la imagen de arriba. Debemos pulsar en *Compare & pull request* que nos llevará a la siguiente pestaña. También podremos crear nosotros un pull request que tengamos en espera de otro colaborador en la opción de *Pull request* en *New pull request*.

![TALLER DE GIT](./assets/pullRequest-1.png "taller de git")

Seleccionaremos de qué rama queremos comparar su contenido a la rama base y si los hubiese, resolver los conflictos.

![TALLER DE GIT](./assets/github-merge-pull-request.gif "taller de git")

### Resumen y práctica:
![TALLER DE GIT](./assets/pullfetch.png "taller de git")


### Git environments: local vs remote
![img](./assets/git_environments.png)

### Git branches - Workflow para trabajar con ramas
![img](./assets/workflow_git.png)
![img](./assets/branches.png)
![img](./assets/branches.webp)
![img](./assets/branches_commands.png)

Más info:
- [a-successful-git-branching-model](https://nvie.com/posts/a-successful-git-branching-model/)

### Fork + Pull Request
Los usuarios hacen una copia de un repositorio sobre el que van a trabajar (**`Fork`**) y realizan modificaciones sobre el mismo. Cuando han terminado, envían un **`pull request`** (petición de cambios) al repositorio original. Sus cambios deben ser aprobados por el administrador.

![img](./assets/pullrequest.png)

- [how-to-make-your-first-pull-request](https://www.freecodecamp.org/news/how-to-make-your-first-pull-request-on-github-3/)
- [tutorial-simple-primer-pr-pull-request](https://blog.desdelinux.net/tutorial-simple-primer-pr-pull-request/)


### Actualizar un Fork

![img](./assets/update_fork.png)

- [how-to-update-a-fork-in-git](https://medium.com/@sahoosunilkumar/how-to-update-a-fork-in-git-95a7daadc14e)
- [collaborating-with-issues-and-pull-requests](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/syncing-a-fork/)


## TALLER: `Git y GitHub` - Trabajar en equipo en un proyecto - Dinámica con Owner + Forks

En equipos de 3 personas vamos a aprender a trabajar en equipo con GitHub para:
- Subir cambios a un proyecto
- Hacer Pull Requests
- Actualizar Fork
- Rechazar PR y comentar cambios

![img](./assets/prmeme.jpg)

Para ejercitar el uso de **`Git y GitHub`** en equipo el grupo deberá realizar un proyecto simple que consistirá en:

- Construir en `HTML` un formulario simple con los campos *usuario* y *contraseña* y un botón de envío. 

- Dar estilos con `CSS` a dicho formulario para que la interacción con él sea agradable y sencilla (tener en cuenta accesibilidad y usabilidad).

- Validar con `JavaScript` el nombre de *usuario* y *contraseña*. Para ello se almacenará en el fichero un array de al menos 3 objetos con las propiedades *usuario* y *contraseña*. 

- Añadir una pequeña descripción del proyecto en el fichero `README.md`

### Flujo de trabajo con Git y GitHub. Fork y branches

1. Un integrante del grupo (Owner) deberá crear un repositorio en Github. Creará en la rama `main` la estructura base del proyecto. Esta estructura estará compuesta de al menos: un fichero HTML, un fichero CSS, un fichero JS, las carpetas que consideren necesarias para que el proyecto esté correctamente organizado. 

2. El Owner creará en su repo la rama `develop`, sobre la que se recibirán los cambios. **No volveremos a tocar la rama `main`**. 

3. Sus compañero/s se harán Fork del repositorio.

4. Cada integrante se clonará su Fork en local. Una vez definidas las tareas que realizará cada integrante del equipo, deberán moverse a la rama `develop` y sacar una `nueva rama`. Las ramas deben tener **el nombre de la funcionalidad** en la que se está trabajando. 

5. Cada integrante trabajará en su rama y cuando termine una parte pusheará a su correspondiente fork los `commits`. (*recordar que los commits pueden hacerse en local las veces que sean necesarias y luego subir todos los cambios de una sola vez al repositorio remoto. También tener en cuenta que puede que algún integrante del equipo necesite al menos una parte del trabajo de otro. En ese caso puede que sea necesario hacer push antes de tener la tarea 100% terminada*).


6. Tras hacer los cambios, se hará push al repositorio Fork de GitHub con la rama nueva. Después "Pull Request" al repo original de la rama nueva a Develop del repo original. `rama_nueva(fork) -> develop(owner)`. (recordad no tocar `main`)

7. El resto de integrantes tienen que actualizar sus forks, dado que el repo original ha cambiado, tanto en `local` como en `remoto`. 

8. El Owner del repo *revisará el código de los compañeros y dejará comentarios* si los considera necesarios. Si en alguna **`PR`** surgen **conflictos**, deberán resolverlos juntos para estar seguros de que el código siga funcionando. Cuando esté todo listo y revisado, se mergearán las actualizaciones en `develop`.

9. Cuando se termine el trabajo en una rama individual y se haya mergeado correctamente en `develop` se deberá borrar la rama individual tanto del repositorio local como del repositorio Fork en GitHub.

10. **El último paso**. Cuando el equipo haya repetido varias veces el proceso y terminado la dinámica por completo, debe hacer desde `develop` un merge a `main`. `git merge develop`


📌 [**Buscador de comandos de Git**](https://gitexplorer.com/) 📌

## Chuleta comandos GIT para el taller
CHULETA GIT :
- `git clone <uri>` clona un repositorio remoto en tu ordenador.
- `git add <dir>` añade los archivos al staging área.
- `git commit -m "mensaje"` para añadir un commit con un mensaje a los archivos ya agregados al staging area
- `git push` para subir los cambios de tu repositorio local al repositorio remoto
- `git pull` para descargar los cambios de tu repositorio remoto a tu repositorio local
- `git branch` para ver las ramas que tiene actualmente tu respoitorio local
- `git branch -a` para ver las ramas que tiene el repositorio en remoto
- `git checkout <nombre-de-rama>` para movernos a una rama existente
- `git checkout -b <nombre-de-rama>` para crear una rama nueva y movernos a ella en un solo comando
- `git merge <nombre-de-rama>` fusiona la rama que indiquemos en el comando con la rama en la que estamos actualmente.

## ✅ **Formato recomendado para commits**

Ejemplos:

```bash
add/carrusel
fix/carrusel_js_effect
update/carrusel_images
delete/carrusel_img_fake
```

## 📌 **Acciones recomendadas**

| Acción | Descripción |
| --- | --- |
| `add` | ➕ Agregar un nuevo archivo, funcionalidad o componente |
| `fix` | 🐛 Corregir errores o bugs |
| `update` | 🔄 Mejorar o modificar algo sin cambiar su esencia |
| `delete` | 🗑️ Eliminar código, archivos o funcionalidades |
| `refactor` | 🔧 Reestructurar código sin cambiar su comportamiento |
| `docs` | 📖 Cambios en la documentación |
| `style` | 🎨 Cambios en formato o estilo de código (indentación, espacios) |
| `test` | 🧪 Agregar o modificar pruebas unitarias |

### 🔹 **Realizar commits con nombres correctos**

```bash
git commit -m "add/carrusel"
git commit -m "fix/carrusel_js_effect"
git commit -m "update/carrusel_images"
git commit -m "delete/carrusel_img_fake"
git commit -m "refactor/auth_service"
git commit -m "docs/readme_api"
git commit -m "test/login_endpoint"

git commit -m "feat: Implementa paginación en listado de productos"
git commit -m "fix: Corrige error en validación de email"
git commit -m "refactor: Optimiza función de cálculo de impuestos"
git commit -m "docs: Agrega guía de uso para la API"
```

## ⚠️ **Errores a evitar**

- **No usar nombres genéricos o sin sentido**
    
    ❌ `"fix/bug"` → 🚫 ¿Qué bug?
    
    ❌ `"add/nueva_funcionalidad"` → 🚫 ¿Cuál funcionalidad?
    
    ❌ `"update"` → 🚫 ¿Actualizar qué?
    
- **Evitar commits sin acción específica**
    
    ❌ `"carrusel"`
    
    ❌ `"botón"`
    
    ❌ `"código nuevo"`
    
- **No repetir palabras innecesariamente**
    
    ❌ `"fix/fix_bug"` → ✅ `"fix/bug"`
    
    ❌ `"update/update_css"` → ✅ `"update/css_styles"`

**Y recuerda...**

![In case of fire](./assets/fire.png)







