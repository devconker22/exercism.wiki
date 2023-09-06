## Nano
### Configuración de colores en nano

Nano utiliza plantillas según su lenguaje de programación.

https://github.com/scopatz/nanorc
Puedes usar este repositorio para agregar los lenguajes que necesites a tu entorno de desarrollo nano.

Deben ser agregados en el siguiente directorio en Mac
`/opt/homebrew/share/nano`

```bash
echo 'include "/opt/homebrew/share/nano/*.nanorc"' >> ~/.nanorc
```

Ahora podemos leer nuestro código en nano de mejor manera.
 
<img width="1632" alt="image" src="https://user-images.githubusercontent.com/111160225/184510964-b4d615a7-06f3-47af-bd2e-0808233ae483.png">

## Git
Comandos git para copiar y sincronizar un repo remoto hacia local.
Se requiere instalar gitflow. [gitflow](https://www.theserverside.com/blog/Coffee-Talk-Java-News-Stories-and-Opinions/Gitflow-Windows-Install-Git-Flow-Installation)
```bash
git remote set-url origin add <url>
git checkout <nombre-rama>
git branch -a
git flow init 
git branch
git push --set-upstream origin "branchname"
git flow feature start "name"
git flow feature finish "name"
git flow feature publish "name"
git flow hotfix start "name"
git flow release start "name"
git push -u -f origin "branch"
```
Más comandos de gitflow
```bash
git flow feature [list] [-v]
git flow feature start [-F] <name> [<base>]
git flow feature finish [-rFk] <name|nameprefix>
git flow feature publish <name>
git flow feature track <name>
git flow feature diff [<name|nameprefix>]
git flow feature rebase [-i] [<name|nameprefix>]
git flow feature checkout [<name|nameprefix>]
git flow feature pull <remote> [<name>]
```
