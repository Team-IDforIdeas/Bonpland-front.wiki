Con respecto a la creación de ramas, crearemos una rama development a partir de la rama main que no se tocará hasta que tengamos un avance para producción, a partir de la rama development es que nosotros trabajaremos y crearemos otras ramas a partir de la development para cada feature, bug, etc puedes ver este [video](https://www.youtube.com/watch?v=sH9g77J92ns) donde explica de mejor manera como se trabajará.

Algunos comandos que utilizaremos continuamente:





Para cambiar de rama:
`git checkout <nombre-rama>`

Comando              |  Ejemplo  |  Explicación
:-------------------------:|:-------------------------:|:-------------------------:
`git status` | `git status` | Solamente te muestra el estado de tus commits
`git clone <nombre-repo>` | `git clone https://github.com/Team-IDforIdeas/Bonpland-front.git` | Para clonar un repositorio localmente
`git remote add <nombre> <link-repositorio-remoto>` | `git remote add origin https://github.com/Team-IDforIdeas/Bonpland-front.git` | Para añadir repositorio remoto
`git add <nombre-de-archivo.extension>` | `git add src/index.html` | Para añadir solo un archivo al staging area 
`git add .` | `git add .` | Añade todos los archivos al staging area
`git commit -m "ACCION: mensaje de prueba"` | `git commit -m "ADD: accion que hace`` | Realiza un commit de los cambios, no olvides de poner un mensaje con la acción que se esta haciendo
`git push origin <nombre-de-la-rama-remota>` | `git push origin master` | Realiza un push osea que lleva los cambios de nuestra maquina local al repositorio remoto en github
`git branch <nombre-rama>` | `git branch bug` | Crea una rama local en la que nosotros haremos cambios en desarrollo
`git branch -d <nombre-rama>` | `git branch -d bug` | Elimina la rama local
`git checkout <nombre-rama>` | `git checkout bug` | Para cambiar de la rama local actual a la rama bug, pero antes de cambiar tienes que asegurarte que hayas hecho commit de tus cambios sino no te dejará cambiar de rama.

Referencias para mirar: <br/>
https://www.instagram.com/p/CgrgfJejb6Q/?utm_source=ig_web_copy_link <br/>
https://www.youtube.com/watch?v=sH9g77J92ns


