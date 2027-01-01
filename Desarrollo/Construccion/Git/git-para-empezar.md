---
resumen: >-
  Git para empezar es lo mínimo para guardar versiones de un trabajo propio, sean consultas, scripts
  o textos, subirlas a un repositorio compartido y volver atrás: cinco comandos para todos los días
  y tres cuidados.
estado: borrador
estabilidad: estable
fuentes:
  - "Chacon y Straub, Pro Git, 2.2 Recording Changes to the Repository: https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository"
  - "Chacon y Straub, Pro Git, 2.4 Undoing Things: https://git-scm.com/book/en/v2/Git-Basics-Undoing-Things"
  - "Chacon y Straub, Pro Git, 1.6 First-Time Git Setup: https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup"
  - "GitHub Docs, About large files on GitHub: https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github"
  - "GitHub Docs, Removing sensitive data from a repository: https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository"
  - "GitHub Docs, Setting your commit email address: https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences/setting-your-commit-email-address"
  - "GitHub Docs, About pull requests: https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests"
  - "Los pasos se corrieron con Git 2.55.0 sobre un repositorio de práctica local, 2027-01-01"
aliases: [git básico, primeros pasos con git, git desde cero, git para analistas]
creado: 2027-01-01
revisado:
---

# Git para empezar

Git para empezar es lo mínimo para guardar versiones de un trabajo propio, sean consultas, scripts o textos, subirlas a un repositorio compartido y volver atrás: cinco comandos para todos los días y tres cuidados.

Reemplaza a la carpeta con `consulta_final.sql`, `consulta_final2.sql` y `consulta_final_ahora_si.sql`. Hay un solo archivo, y Git guarda cada versión con su fecha, su autor y una línea que dice por qué cambió. Cómo lo hace por dentro está en [Git](git.md) y no hace falta para usarlo.

## Tres lugares por los que pasa un cambio

Un **repositorio** es una carpeta con historial: los archivos de siempre y, guardadas aparte, todas sus versiones. Suele haber una copia en tu máquina y otra compartida, por ejemplo en GitHub.

```mermaid
flowchart LR
  A[Tu carpeta] -->|git add elige| B[Preparado]
  B -->|git commit guarda| C[Historial en tu máquina]
  C -->|git push sube| D[Repositorio compartido]
  D -->|git pull trae| A
```

Un **commit** es una versión guardada: los archivos como estaban en ese momento y un mensaje. Se prepara antes de guardar para poder elegir: si tocaste tres archivos y dos son del mismo cambio, van juntos esos dos.

Guardar y subir son pasos distintos. Lo que tiene commit y no tiene push existe solo en tu máquina.

## Una sola vez: presentarte y bajar el repositorio

Git se instala desde [git-scm.com/downloads](https://git-scm.com/downloads) y se usa en una **terminal**, la ventana donde se escriben órdenes. En Windows, la instalación trae una que se llama Git Bash.

```sh
git config --global user.name "Ana Pérez"
git config --global user.email "ana@example.com"
git clone <dirección del repositorio>
cd <nombre del repositorio>
```

El nombre y el email quedan escritos en cada commit, y en un repositorio público los lee cualquiera. GitHub da una dirección `noreply` para no mostrar la propia; está en la configuración de email de la cuenta.

La dirección está en la página del repositorio en GitHub, en el botón verde **Code**. Si es privado, Git pide identificarse; con Git Credential Manager se abre el navegador para entrar con la cuenta. `git clone` crea una carpeta con los archivos y todo su historial, y `cd` entra en ella. Los comandos que siguen se escriben desde adentro: cada vez que abras la terminal, hay que volver a entrar con `cd`.

## El ciclo de todos los días

Ana quiere guardar una consulta nueva, `ventas-por-canal.sql`, en la carpeta `consultas` del repositorio.

1. Traé lo que subieron otros, antes de empezar: `git pull`.
2. Trabajá y guardá el archivo como siempre, adentro de la carpeta del repositorio.
3. Mirá qué cambió con `git status --short`:

   ```text
   ?? consultas/ventas-por-canal.sql
   ```

   `??` es un archivo que Git todavía no sigue, y `M`, uno modificado. Si la carpeta entera es nueva, la lista muestra solo `?? consultas/`. En los modificados, `git diff` muestra qué líneas cambiaron; en uno nuevo no muestra nada.
4. Prepará el archivo y guardá la versión:

   ```sh
   git add consultas/ventas-por-canal.sql
   git commit -m "Agregar consulta de ventas por canal"
   ```

5. Subila: `git push`.

Conviene un commit por cambio con sentido y no uno al final del día. El mensaje dice qué cambia en el resultado: «Excluir pedidos anulados» sirve dentro de seis meses; «cambios» no. `git log --oneline` muestra la lista:

```text
660d3c0 Excluir pedidos anulados
13cbbb7 Agregar consulta de ventas por canal
```

El código de la izquierda identifica cada versión. Si la lista es larga, se recorre con la flecha y se cierra con la tecla `q`.

## Volver atrás sin romper nada

| Situación | Comando |
|---|---|
| Ver cómo estaba un archivo en una versión | `git show 13cbbb7:consultas/ventas-por-canal.sql` |
| Recuperar esa versión del archivo | `git restore --source 13cbbb7 -- consultas/ventas-por-canal.sql`, y después `git add` y `git commit` |
| Sacar algo que preparaste por error | `git restore --staged <archivo>` |
| Descartar lo que escribiste desde el último `git add` o commit | `git restore <archivo>` |
| Deshacer un commit que ya subiste | `git revert <código>` |

> [!WARNING]
> `git restore <archivo>` borra lo que no estaba preparado ni tenía commit, y Git no lo puede recuperar. Con commit, casi todo vuelve: los casos están en [recuperar trabajo perdido](recuperar-trabajo-perdido-en-git.md).

## Lo que no se sube

- **Claves y contraseñas.** Borrarlas en el commit siguiente no alcanza, porque siguen en el historial. GitHub indica revocar o cambiar la clave primero.
- **Datos, y sobre todo los [personales](../../../Datos/Gobierno-y-calidad/privacidad-de-datos-personales.md).** En el repositorio van la consulta y las instrucciones para conseguir los datos.
- **Archivos pesados.** GitHub avisa arriba de 50 MiB y rechaza los de más de 100 MiB. Si hay que versionarlos igual, existe [Git LFS](git-lfs.md).

Para no depender de la memoria, un archivo `.gitignore` en la raíz lista lo que Git tiene que ignorar:

```text
datos/
*.xlsx
.env
```

Solo funciona con archivos que Git no sigue todavía. Para dejar de seguir uno, `git rm --cached <archivo>` lo saca sin borrarlo de tu carpeta, y después hacen falta commit y push. A los demás se les borra cuando hacen `git pull`.

> [!WARNING]
> Si subiste datos de personas, borrar el archivo no alcanza: las versiones viejas quedan en el historial y en las copias que otros bajaron. Avisá enseguida a quien administra el repositorio. Limpiar el historial se hace entre todos, con la [guía de GitHub](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository).

## Una rama para que alguien lo mire antes

Una **rama** es una línea de trabajo aparte: lo que guardás ahí no toca la principal, `main`.

```sh
git switch -c mediana-por-canal
# trabajar, add y commit como siempre
git push -u origin mediana-por-canal
```

El `-u origin …` hace falta solo la primera vez que se sube la rama. Después, en GitHub, se abre un **pull request**: la propuesta de sumar esos cambios a `main`, con las diferencias a la vista para comentarlas. Para volver, `git switch main`.

## Los tres mensajes que asustan al principio

- **`! [rejected] main -> main (fetch first)`**: alguien subió algo antes que vos. No se perdió nada. Juntá los dos trabajos y volvé a subir:

  ```sh
  git pull --no-rebase --no-edit
  git push
  ```

- **`Need to specify how to reconcile divergent branches`**: hiciste `git pull` con commits propios sin subir, y Git pregunta cómo juntarlos con los del otro. Es el mismo comando de arriba. `--no-edit` evita que se abra un editor de texto para escribir un mensaje.
- **`CONFLICT`**: dos personas cambiaron las mismas líneas y Git no elige por ustedes. Abrí el archivo: entre `<<<<<<<` y `=======` está lo tuyo, y desde ahí hasta `>>>>>>>`, lo del otro. Dejá el texto correcto, borrá esas tres marcas y cerrá con `git add <archivo>` y `git commit --no-edit`. Para volver a como estaba antes de juntar, `git merge --abort`. Los casos difíciles están en [resolver conflictos](resolver-conflictos-de-merge.md).

Lo que no conviene es borrar la carpeta y clonar de nuevo con trabajo sin subir: eso sí pierde los commits que solo estaban ahí.

## Un README que otra persona pueda seguir

El archivo `README.md` es lo primero que muestra GitHub. Para un análisis alcanza con cuatro cosas: qué pregunta contesta, de dónde salen los datos, cómo se corre y qué resultado tiene que dar. La prueba es que alguien lo siga sin preguntarte y llegue al mismo número (criterio de la base).

Para seguir, *Pro Git*, gratis en la web y con traducción al español: el capítulo 2.2 detalla cómo se guarda y el 2.4, cómo se deshace. Los comandos que faltan acá están en la ficha de [comandos de Git](comandos-de-git.md).
