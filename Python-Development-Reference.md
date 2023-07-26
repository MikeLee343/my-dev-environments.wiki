# Overview
* Python Development Environment Management Reference

# Requirements
* [**Python Development Container**](https://github.com/MikeLee343/my-dev-environments/wiki/Python-Development-using-Dev-Containers)

# pip -> pipenv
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

