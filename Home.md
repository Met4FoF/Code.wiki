# Welcome to the Met4FoF code wiki!
<img align="right" alt="Met4FoF logo" src="https://avatars1.githubusercontent.com/u/40608986?s=200&v=4"/>

*   [Introduction](#Introduction)
*   [Step-by-step guide](#Step-by-step-guide)
    1.  [Install Git](#Install-Git)
    1.  [Install Git Client (optional)](#Install-Git-Client-optional)
    1.  [Create local copy of the repository](#Create-local-copy-of-the-repository)
    1.  [Install Miniconda](#Install-Miniconda)
    1.  [Create virtual environment](#Create-virtual-environment)
    1.  [Ready for CLI executions](#Ready-for-CLI-executions)
    1.  [Prepare an IDE](#Prepare-an-IDE)
        *   [Install PyCharm](#Install-PyCharm)
*   [Useful links](#Useful-links)

## Introduction

Here you will be provided additional information around code writing and development in the EMPIR project 17IND12 Met4FoF.

On the following pages, you will find step by step instructions for a quick start working with the project's code and useful links to help you on your way with Git and other mandatory tools for the software development in the project.

## Step-by-step guide

We start with the installation of the mandatory tools and then install and configure the recommended tools to work with the code.

### Install Git

The installation of Git for all platforms is very well described [here](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

### Install Git Client (optional)

The installation of a sophisticated Git GUI can drastically simplify the work with Git. An overview of available software is provided [here](https://git-scm.com/download/gui/l). We made very good experiences with

*   [SourceTree](https://sourcetreeapp.com/)
*   [Gitkraken](https://www.gitkraken.com/)
*   [PyCharm Community Edition](https://www.jetbrains.com/pycharm/download/) Git integration.

Later in this step-by-step guide we will use PyCharm to execute the code and work on it, so you might want to try it, although the other two are even more intuitive and actually more powerful.

### Create a local copy of the repository

Once Git is installed, you are ready to [create a local copy of the repository](Create-local-copy-of-the-repository) and take a first glance at the code.

### Install Miniconda

We need a current [Python distribution](https://wiki.python.org/moin/PythonDistributions) and in this guide use [Miniconda](https://docs.conda.io/projects/conda/en/latest/user-guide/install/download.html#anaconda-or-miniconda), a slimmed down version of [Anaconda](https://www.anaconda.com/distribution/), to create a flexible and updateable runtime environment for [Python](https://www.python.org/).

There are excellent [installation instructions in the official docs](https://conda.io/en/latest/miniconda.html).

In case you already have a current Python implementation running you could skip this step.

### Create a virtual environment

We then create a virtual environment with Miniconda (alternatively using `pip`) to provide the currently needed packages of our project code. Detailed instructions and explanations you find on this wiki page.

### Ready for CLI executions

On the command line we can then execute all parts of the project code and of course, could use any tool we are used to for further development.

### Prepare an IDE

To work on the code, we recommend installing the IDE PyCharm Community Edition, because it offers excellent integration of virtual environments (of any kind) and comes with the most advanced coding tools.

#### Install PyCharm

(Coming soon: how to install and set up PyCharm)

#### Activating conda environment in PyCharm

After the environment has been created a new folder exists in your anaconda installation. To use this environment within PyCharm, the following steps have to be carried out:
1. Open the *Preferences* pane in PyCharm
2. In the navigation list on the list, go to "Project: <your_folder_name>"
3. In *Project Interpreter* click on "Show all" in the drop-down menu
4. Click the + on the bottom
5. Choose the Met4FoF environment
6. Back in the main *Preferences* window, go to *Project Structure*
7. Activate the folders "agentMET4FOF", "Met4FoF-SmartUpUnit" and the folder "PyDynamic" as *Source*

Now you should be able to run the examples from the sub-modules. Note that PyCharm updates the interpreter index. This can take some time.

## Useful links

Check out our [Git glossary](https://github.com/Met4FoF/Code/wiki/Git-glossary-(short-version)) to get insights into the Git vocabulary.
