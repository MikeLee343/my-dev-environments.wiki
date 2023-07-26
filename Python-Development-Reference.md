# Overview
* Python Development Environment Management Reference

# Requirements
* [**Python Development Container**](https://github.com/MikeLee343/my-dev-environments/wiki/Python-Development-using-Dev-Containers)

# pipenv
In the context of the development container we are working with, **pipenv** takes the place of **venv** and **pip**, managing the virtual environment, package installation and package dependencies.  To this end, pipenv maintains and supports **pipfile** and **pipfile.lock** files for the purposes of tracking dependencies within the pipenv virtual environment of your project's development container.
## Common Commands
* Initialize pipenv virtual environment, if not automatically activated
    * pipenv shell
* Install package <package name> + dependencies
    * pipenv install package_name
* List installed packages + dependencies
    * pipenv graph
* Rehydrate project packages + dependencies from pipfile/pipfile.lock
    * pipenv install
* Uninstall package <package Name> + dependencies
    * pipenv uninstall <package name>

