Primero necesitamos tener instalado el Heroku Toolbelt y estar logueados a Heroku.

Se pueden seguir los pasos de este [link](https://devcenter.heroku.com/articles/getting-started-with-nodejs) hasta el paso Set Up, o leer lo que voy a poner a continuación.

1. Ir a heroku.com y crearse una cuenta.
2. Instalar Heroku Toolbelt con este comando:
`wget -O- https://toolbelt.heroku.com/install-ubuntu.sh | sh`
3. Loguarse con:
    `heroku login`
4. Agregar el remote del repositorio de heroku a GIT:
    `git remote add heroku https://git.heroku.com/shared-server.git`

Éste link se encuentra en https://dashboard.heroku.com/apps/shared-server/settings. El nombre que le pongan puede ser cualquier cosa, pero es el nombre al cual van a pushear (puede ser otra cosa distinto de _heroku_). Pueden ver los remote que tienen agregados con:
    `git remote`

5. Si se quiere pushear un cambio a Heroku (es decir, hacer un deploy) se debe ingresar:
    `git push _heroku_ <branch_name>:master -f`

Con este comando le estamos diciendo que queremos hacer un deploy de lo que esta en la branch _branch_name_ al master de heroku. Si lo que quieren pushear esta en master, no es necesario especificar el branch. El comando _-f_ es para forzar el push y que no tire problemas de conflicto. OJO, hay que estar seguro cuando vamos a deployar algo de que anda bien.

