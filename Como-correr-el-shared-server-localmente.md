Localmente:

Para poder correr el shared-server en linux localmente, primero se necesita:

- Node Package Manager(npm) -> sudo apt-get install npm
- Node Js -> sudo apt-get install nodejs

Luego ir a la carpeta raiz del proyecto y ejecutar:

- npm install -> esto te descargar los modulos necesarios para correr el proyecto

Por ultimo ejecutar en la misma carpeta:

- node index.js -> Esto correra el "main" del proyecto

Heroku:

Para poder correr el proyecto en heroku, necesitamos, previamente, tener el proyecto local y crear dentro del mismo un file con el nombre "Procfile" especificandole a heroku cual es nuestro "main" de la app mediante la linea:

web: node index.js

Luego se necesita tener una cuenta en heroku: https://signup.heroku.com/login

Una vez creada desde la terminal, necesitaremos el Heroku Toolbelt para loguearnos a heroku desde la terminal:

wget -O- https://toolbelt.heroku.com/install-ubuntu.sh | sh

Una vez instalado, nos logueamos a Heroku:

heroku login -> se solicitara User y Pass de la cuenta de heroku

Al registrarnos, necesitaremos crear el proyecto en la nube de heroku:

heroku create

Despues nos posicionamos en la carpeta root del proyecto local, y pusheamos nuestro proyecto a heroku:

git push heroku master

Con esto ya tendriamos nuestro proyecto subido en la nube de heroku, para hacerlo correr solamente ejecutamos:

heroku open -> Esto hace que heroku corra la app que subimos