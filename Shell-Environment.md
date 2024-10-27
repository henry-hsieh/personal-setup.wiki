# Introduction to Shell Environment

The main shell of the environment is bash. The environment also provides basic tcsh settings in case the startup shell is tcsh. It's strongly recommended changing your shell to bash by executing `bash` in your CLI.

Following image is the prompt after you correctly setup the environment.

![Prompt](images/prompt.png)

## Settings of Shells

The environment provides preset initial files, i.e., `.bashrc` and `.cshrc`, for bash and tcsh, respectively. If you want to add additional settings to the initial file, you can create following files based on your needs:

- `~/.bashrc.pre`: Execute the bash script before executing main settings of `.bashrc`.
- `~/.bashrc.post`: Execute the bash script after executing main settings of `.bashrc`.
- `~/.cshrc.pre`: Execute the tcsh script before executing main settings of `.cshrc`.
- `~/.cshrc.post`: Execute the tcsh script after executing main settings of `.cshrc`.

## Appearances

The environment uses [tinty](https://github.com/tinted-theming/tinty), which is a [theming manager](https://github.com/tinted-theming/home) of base16 and base24, to manage themes.

- The gallery can be found [here](https://tinted-theming.github.io/base16-gallery/). You can type `tinty list` in CLI to see the full list of the themes.
- Type `tinty apply theme-name` in CLI to apply your favorite theme.

![tinty-apply](images/tinty-apply.png)

## Utilities
### FZF
