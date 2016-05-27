# Comandos básicos de git
####  Al empezar a trabajar en una rama nueva, por ejemplo `dev/interfaz-grafica`
    git checkout next
    git pull
    git checkout -b dev/interfaz-grafica

#### Para chequear la rama en la que estamos trabajando y los cambios pendientes de committear
    git status

####  Para commitear los cambios en el index local
    git add <nombrearchivo>
    git commit -m "Mensaje del commit"

####  Para subir los cambios al repo
    git push origin dev/interfaz-grafica

####  Para integrar los cambios a la rama next
No se hace desde git: hay que crear un pull request en la página de GitHub y avisarle a un compañero para que lo revise y lo apruebe.

####  Si no se puede hacer el pull request porque otro hizo cambios en el repo
    git pull
    git checkout dev/interfaz-grafica     (si no estábamos ya en esta rama)
    git rebase next

