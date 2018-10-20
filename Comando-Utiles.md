Comandos Utiles
==
Existen multitud de comandos super útiles. 
```bash
git log --all --decorate --oneline --graph
```
Cabe la posibilidad de crear aliases de forma que no haya que recordar todo el comando completo.

```bash
[alias]
lg1 = log --graph --abbrev-commit --decorate --format=format:'%C(bold blue)%h%C(reset) - %C(bold green)(%ar)%C(reset) %C(white)%s%C(reset) %C(dim white)- %an%C(reset)%C(bold yellow)%d%C(reset)' --all
lg2 = log --graph --abbrev-commit --decorate --format=format:'%C(bold blue)%h%C(reset) - %C(bold cyan)%aD%C(reset) %C(bold green)(%ar)%C(reset)%C(bold yellow)%d%C(reset)%n''          %C(white)%s%C(reset) %C(dim white)- %an%C(reset)' --all
lg = !"git lg1"
```
Borrar o dejar de trazar una carpeta o fichero.
```bash
git rm -r --cached path_to_your_folder/
```