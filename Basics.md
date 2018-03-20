# Explicación breve de Git
Este video es muy bueno y creo les puede ayudar mucho: [GIT en 30 min](https://www.youtube.com/watch?v=QGKTdL7GG24)

De todos modos les dejo aquí una breve explicación que les podría ayudar. 

![Operaciones locales](https://i.stack.imgur.com/W7tgI.png)Localmente Git tiene un directorio de trabajo, una staging area y un repositorio, para movernos entre estos tres hay que usar ciertos comandos, tal como se ve en la imagen. Ahora, nosotros trabajaremos con un repositorio remoto el cual se localiza en esta dirección de GitHub, ustedes deben hacer un _git clone [dirección](https://github.com/Evelynhg9/OPAMPS.git)_, de esta manera se creara un directorio de trabajo en sus computadoras.

Una vez hecho el clone, ustedes podrán ver las branch (mediante el comando _git branch --all_), en estas encontraran _remotes/origin/Practica1_, _remotes/origin/Practica2_, _remotes/origin/master_ estas son las branches que se encuentran en el repositorio remoto y a las cuales deberán de hacer el push. 

Ustedes pueden crear las branches que deseen en sus directorios locales, pero es necesario que sus aportaciones finales sean subidas a la branch en la que estemos trabajando, en este caso será la branch **Practica2**. 

Para moverse entre branches usarán _git checkout nombre_branch_. Una vez estén en la branch en la que trabajaran y hayan hecho los cambios necesarios al archivo es necesario hacer un _git add nombre_archivo_, este comando hará que su cambio sea pasado al staging index o staging area,  de aquí sólo necesitan un _git commit -m "mensaje"_ (el mensaje deberá responder las siguientes preguntas **¿Qué hiciste? y ¿porqué lo hiciste?**), una vez hecho el commit se pasará el cambio a tu repositorio local.

Con un _git status_ asegúrate de que ya no hace falta hacer un commit de nada y que tu working tree esta limpio, ahora sólo falta subirlo al repositorio remoto **origin**, se hace un _git push origin Practica2_ y listo. \o/ 

**No olvides hacer un _git pull origin Practica2_ de vez en cuando para ver que todos los archivos con los que trabajas están up-to-date**