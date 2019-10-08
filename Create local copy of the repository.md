<img width="300" align="right" alt="Git clone" src="https://git-scm.com/book/en/v2/images/centralized_workflow.png"/>

To view the code or work on it on your local machine you create a copy of the repository from GitHub ideally by cloning it with Git. This way you ensure that you are always able to easily integrate the latest upstream changes.

## Preparation

The following commands assume you already have Git installed. In case you do not have Git installed go [here](Home#Install-Git) and return after finishing the appropriate installation for your platform.

## Clone the repository

To clone the repository locally, you go to any folder on your machine (i.e. `~/your/local/folder/`) and execute

```bash
$ git clone --recurse-submodules https://github.com/Met4FoF/Code Met4FoF_Code
```

where `Met4FoF_Code` in the command stands for the folder you want the repository to go into. This folder does not need to exist before you execute the command. It will be created as a subfolder and your local repository will be created inside of that subfolder. You will end up with the project's code in If you do not specify a folder, the repository will be cloned to the subfolder `Code`, which is the repository's name.

## Deal with empty submodules' folders

If you used a [GUI client](Home#Install-Git-Client-optional) or otherwise missed the option `--recurse-submodules`, the subfolders for the submodules will be empty. In this case navigate to the root folder of the repository and execute

```bash
$ git submodule init
$ git submodule update
```

This is further described in the section [*Cloning a Project with Submodules*](https://git-scm.com/book/tr/v2/Git-Tools-Submodules#) of the Git book.

## Proceed with the next step

[Install Miniconda](Home#Install-Miniconda)
