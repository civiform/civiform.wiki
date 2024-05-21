GitHub Codespaces have built-in configuration to start working on CiviForm without downloading any code or software.

GitHub codespaces can be accessed via:
* The GitHub Website
* VSCode

## Creating a Codespace on the Website

1. Open [GitHub repository](https://github.com/civiform/civiform) in your browser
1. Log in to your GitHub account
1. Click “Code”
1. Create a codespace

<details>
  <summary>Screenshot</summary>

![Create a codespace](https://github.com/civiform/civiform/assets/86739416/8bf0d7a5-7d16-424e-b798-78f2baa001ef)

</details>

## Accessing your codespace via SSH
You can ssh into your codespace in the built-in terminal in VS Code, or via the Github CLI.

The [Github CLI](https://cli.github.com/) makes it easy to start, stop, launch, and ssh into codespaces, with commands like `gh cs ssh`.

You can also use the CLI to forward ports, copy files, and create or delete codespaces.

## Syncing Settings
You can bring your VS Code settings and dotfiles into your codespace with Settings Sync or setting up a dotfiles repo. More info is at [Personalizing GitHub Codespaces for your account](https://docs.github.com/en/codespaces/setting-your-user-preferences/personalizing-github-codespaces-for-your-account)

## More on Codespaces

Codespaces are currently supported via VSCode in the browser or on your desktop. (IntelliJ is potentially coming soon, but it is still in beta). We recommend using the desktop version, as it's generally faster, and most contributors use it (leaving the browser-based version mostly unsupported at the moment).

VSCode will show hundreds of compile errors like "controllers.routes cannot be resolved". You can ignore this [known issue](https://github.com/civiform/civiform/issues/7098) for now (or feel free to try fixing it :)).

Once in a codespace, you can navigate to the terminal and run any of the [common commands](https://github.com/civiform/civiform/wiki/Common-CLI-Commands) to allow you to test and run CiviForm code changes. You can also access the codespace CLI on your local terminal through [`gh codespace ssh`](https://cli.github.com/manual/gh_codespace_ssh). You will just need to [authenticate the CLI](https://cli.github.com/manual/gh_auth_login) first.

## How to preserve terminal history

By default, the codespace won't save terminal history when it is stopped and started again. In order to save this history, you'll need to add the following to the .bashrc file in the codespace (by running `nano ~/.bashrc`, `vi ~/.bashrc` or through file -> open folder):
<details><summary>See code</summary>

```
# Append history to a file in the persistent storage volume
export HISTFILE="$HOME/.bash_history"
# Ensure unlimited history size
export HISTSIZE=-1 
export HISTFILESIZE=-1
```

And these were recommended as well:

```
# Don't put duplicate lines or lines stating with a space in history.
HISTCONTROL=ignore

# append to the history file, don't overwrite it.
shopt -s histappend
```
</details>

> [!NOTE]
> The .bashrc file gets reset when the codespace is rebuilt, so this will need to be re-added upon a rebuild. Rebuilding should only be necessary if there are updates to the devcontainer. If you'd like to keep your history before rebuilding, you can use [cp](https://cli.github.com/manual/gh_codespace_cp) to copy from `~/.bash_history`
>

Additionally, the codespace will automatically install extensions, such as docker and java tools. If you find there are other extensions that would be beneficial, please add them to the [devcontainer.json file](https://github.com/civiform/civiform/blob/main/.devcontainer/devcontainer.json), so all contributors can benefit from them.

## Tips and Tricks

> [!NOTE]
> When using codespaces, it is recommended to only create one at a time and stop your containers whenever you aren’t using them to not use extra compute resources. Codespaces time out after 30 minutes of inactivity by default; you can [configure this limit](https://docs.github.com/en/codespaces/setting-your-user-preferences/setting-your-timeout-period-for-github-codespaces) if you'd like.
>
> If you use multiple containers at one time, we will hit the codespace limit faster.

Note that stopping a container is different from deleting a container. If you want to keep the data you’ve added to your local civiform instance, you should keep using the same container and switch branches within the container. Deleting a container will have the same effect as starting from scratch with the docker resources.

## Manually stop a codespace

To manually stop a codespace, you can: 
1. From within the codespace, click on the codespace name (bottom left) and select "Stop current codespace" from the menu options. <details><summary>Screenshot</summary>![Stopping codespace from codespace menu](https://github.com/civiform/civiform/assets/86739416/2caefef1-90a6-4d6e-9c8e-506e7672a5b9)</details>
2. From within the codespace, type command shift P and search "Stop codespace" to find the same option. <details><summary>Screenshot</summary>![Stopping codespace after command shift P](https://github.com/civiform/civiform/assets/86739416/205778b0-5ba9-41ca-9898-f0419d0a8495)</details>
3. From the github repository page, click the code dropdown and select stop codespace in the menu there. <details><summary>Screenshot</summary>![Stopping codespace from repository menu](https://github.com/civiform/civiform/assets/86739416/fb14afc9-34a3-4e12-b127-31b8ca974cc2)</details>