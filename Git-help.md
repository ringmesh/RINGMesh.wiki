# First steps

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
