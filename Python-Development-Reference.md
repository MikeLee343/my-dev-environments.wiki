# Overview
* Python Development Environment Management Reference

# Requirements
* [**Python Development Container**](https://github.com/MikeLee343/my-dev-environments/wiki/Python-Development-using-Dev-Containers)

# pipenv
**pipenv** serves the purposes of **venv** and **pip**, managing concerns related to virtual environments, package installation and package dependencies.  pipenv, and its commands, manage **pipfile** and **pipfile.lock** files for the purpose of tracking dependencies within your Python projects.
## Useful Commands
* Initialize pipenv virtual environment, if not automatically activated
    * pipenv shell
* Install package \<package name> + dependencies
    * pipenv install \<package name>
* List installed packages + dependencies
    * pipenv graph
* Rehydrate project packages + dependencies from pipfile/pipfile.lock
    * pipenv install
* Uninstall package \<package Name> + dependencies
    * pipenv uninstall \<package name>

