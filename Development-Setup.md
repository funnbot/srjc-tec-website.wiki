### Install Basic Tools

- [Visual Studio Code](https://code.visualstudio.com/) (VS Code)
> Visual Studio Code (a.k.a. `VS Code`, `vscode`, or sometimes just  `code`).
> Is a completely separate product from `Visual Studio`

- [git](https://git-scm.com/downloads)
> [GitHub](https://github.com) is basically a server that is running the same `git` software and storing a copy of the same git repository (repo) that is on your local machine. The version on GitHub is called a `remote` by default, named, `origin`. When working on a fork (copy), the original `remote` repository ([funnbot/srjc-tec-website](https://github.com/funnbot/srjc-tec-website)) is known as `upstream`. Therefore, a `pull request` is you requesting that `upstream` pull the changes from your `origin` into itself.

> A local git repo folder will contain a hidden `.git/` folder.  

- [Deno](https://docs.deno.com/runtime/getting_started/installation/)

> Deno is an alternative to Node.JS (and npm) for running javascript code.

### Setup

- Using your GitHub credentials, complete first time git setup.
```sh
git config --global user.name "John Doe"
git config --global user.email johndoe@example.com
```

- Fork this repository. [How to fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo)

- Launch vscode and clone your fork. [How to clone in VS Code](https://code.visualstudio.com/docs/sourcecontrol/intro-to-git#_clone-a-repository-locally)

- Install the [recommended extensions](../.vscode/extensions.json)

And finally, with the project open in vscode

```sh
# install dependencies
deno install --allow-scripts

# start local development server
deno run dev

# or start the server and open the site in a new browser tab
deno run dev -- --open
```

## Building

To create a production version of your app:

```sh
deno run build
```

You can preview the production build with `deno run preview`.

