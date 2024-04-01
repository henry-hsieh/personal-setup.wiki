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

The environment uses [base16-shell](https://github.com/chriskempson/base16-shell) to manage themes. Because the C shell script is not provided by base16-shell, you should change your shell to bash. Type `base16_<Tab>` in the CLI, and then the following [FZF](#fzf) window will pop out. Choose your favorate theme and execute it in bash shell.

![base16-shell](images/base16-shell.png)

## Utilities
### FZF
