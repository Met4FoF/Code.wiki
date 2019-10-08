When working with Python we should always work in so-called virtual environments, in which our project specific dependencies are satisfied without polluting or breaking other projects' dependencies and to avoid breaking all our dependencies in case of an update of our Python distribution.

In case you have Miniconda or Anaconda installed, you can [use the provided `environment.yml`](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#creating-an-environment-from-an-environment-yml-file). Otherwise we expect you to be [managing your packages with `pip`](https://pypi.org/project/pip/), so you can [use the also provided `requirements.txt`](https://pip.pypa.io/en/stable/user_guide/#requirements-files).

# Create environment with Mini-/Anaconda using the `environment.yml`

To create a virtual environment with Mini-/Anaconda you only have to navigate to the location of the `environment.yml` file and execute

```bash
$ conda env create -f environment.yml
```

To use this environment you only have to issue

```bash
$ conda activate Met4FoF_Code
```
Details about the process you can find in the [official docs](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#creating-an-environment-from-an-environment-yml-file).

# Create environment with `pip` using the `requirements.txt`

WIP
