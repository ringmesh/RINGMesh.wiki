# First steps

## Get help
This wiki page provides valuable information to use git.
Use `git help` command to obtain more information about it.
To obtain more information about a specific git command:

`
git help command
`

For instance, `git help add` provides information about the use
of the `git add` command.

## Create a git repository
`git init` is the git command to create a git repository.

`
mkdir my_repository_name
cd my_repository_name
git init
`

Note: this step is a priori not necessary if you develop in RINGMesh.

## Clone a repository
`git clone` is the git command to clone a git repository. In the case of cloning RINGMesh:

`
git clone https://github.com/ringmesh/RINGMesh.git
`

If you need to clone a repository without installing a version of the files (so you only get the .git directory containing all the changesets of the repository):

`
git clone --bare https://github.com/ringmesh/RINGMesh.git
`

This second kind of cloning is generally not recommended for a classic development in RINGMesh.

## Set your personal information
You can define several personal features in git. Two features are mandatory:
* Your name.
* Your email.

Generally, this information is common to all your repositories. To define them in your system (/where/is/your/home/directory/.gitconfig):

`
git config --global user.name "FirstName Surname"
git config --global user.email your_email@something
`

You can also define this information locally (in /where/is/my/repository/.git/config) by replacing `--global` by `--local`. The local definition, if any, has priority over the global definition. Contrary to the global definition, you have to be in the repository directory to define the local configuration with `git config --local`.

# File managements

## Add new files
`git add` is the git command to add one or more files to the repository:

`
git add file_one [file_two [...]]
`

`[X]` means that `X` is optional.

## Remove files
`git rm` is the git command to remove one or more files from the repository:

`
git rm file_one [file_two [...]]
`

`git rm` also removes the file from the computer. To just remove
the file from the repository but keep it in the computer:

`
git rm --cache file_one [file_two [...]]
`

## Move a file
Use `git mv` to move a file from a location to another:

`
git mv /path/to/file_I_want_to_move /new/path/moved_file
`

You can use this command to rename a file.

Note: If you want to move or rename a file, DO NOT remove it then
change manually its path and readd it to git. Why? Because for git
the file before moving has to relation at all this the file after
moving. If you need to track the changes of this file through time,
you will get a disconnection due to the remove and readd. `git mv`
permits git to know that the files before and after moving are the
same and avoid any tracking disconnection.

## Cancel your changes
If you changed a file but want to revert your changes:

`
git checkout -- file_one [file_two [...]]
`

## Find the guilty developer
Use `git blame` to know which developers changed each line of a file
(latest change for each file):

`
git blame file
`

## What have I done?
To know all the changes you have done since the last commit, use
`git status`. You will see the modified files, the added files, the
removed files, and the untracked files.
