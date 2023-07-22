# Motivation

## Setup - Step 1a \[Windows]
- Requirement(s):
	- Chocolately Windows Package Manager 
	- PowerShell session as Administrator
- Step(s):
	- Using Chocolatey, install Pyenv (pyenv-win)
		- > choco install pyenv-win

## Setup - Step 1b \[Linux]
- Requirement(s):
	- Administrator access
- Step(s):
	- Using pyenv-installer script, install Pyenv
		- > curl -L https://github.com/pyenv/pyenv-installer/raw/master/bin/pyenv-installer | bash
		- Update shell files, per script output
- Resource(s):
	- https://github.com/pyenv/pyenv-installer

## DRAFT Setup - Step 1c \[macOS]
- Requirement(s):
	- Brew macOS Package Manager 
	- Administrator access
- Step(s):
	- Using Brew, install Pyenv
		- > choco install pyenv-win

## Setup - Step 2
- Step(s):
	- Using Pyenv, install required versions(s) of the Python interpreter + desired global version (Use current version at Python.org if you don't have a preference.), repeating "install" step (below) for all required versions + global version.
		- > pyenv update
		- > pyenv install --list
		- > pyenv install \<version>
		- > pyenv versions
	- Using Pyenv, set global version of Python interpreter to desired (or current) version.
		- > pyenv global \<version\>
	- Using the global Python interpreter environment, install Pipenv and add Pipenv to the user's PATH.
		- > pip install pipenv --user
		- > python -m site --user-site <- \[Save output for Windows/macOS]
		- \[For Windows\macOS?] Add user site-packages binary directory to your User PATH environment variable using saved output, replacing "site-packages" with "Scripts".  (i.e. "C:\\Users\\userid\\AppData\\Roaming\\Python\\Python311\\Scripts")
		- Restart session, if necessary.

## Usage
- Using Pipenv, create a Python Virtual Environment for your new project.
	- Within your desired shell, create and navigate to the new directory that will be used for your new project.
	- > pipenv --python \<project version>

## VSCode Integration
- Using the Command Palette in VSCode, use the "Python: Select Interpreter" command to set the project/workspace's Python interpreter to the version used to create the project's virtual environment in the previous section.
- Congratulations, your Python Environment is ready for use with VSCode!

Option + Shift + F - Invokes document auto-formatter.  Uses autopep8 for Python.

## VSCode Integration w/Dev Containers
- Dev Containers could technically have these tools installed as part of their setup/imaging.
- Their necessity is slightly diminished as containers probably will use just 1 python interpreter version and 1 virtual environment with a set dependency taxonomy.
- That said, pipenv likely still required/useful to building and scanning.  pyenv maybe still useful for installation, so this is all still good.  I just need to build a container that meets my specs.  Once built, the motion converts to usage and simplfies setup to using a properly configured dev container image.
- Should I start developing without a dev container then migrate it in?

## Background and Findings
- VSCode Integration
	- Manual selection of a project's/workspace's virtual environment is generally the best option for VSCode setup as Pipenv's default behavior is to store Python virtual environment assets in a shared area apart from project directories/workspaces.  (VSCode's Python extension cannot auto-resolve default Python virtual environments when stored this way.)
	- A "python.defaultInterpreterPath" entry in a project/workspace-level settings.json file can nudge VSCode to use the right Python virtual environment on the initial opening of a freshly cloned repository, however the uniqueness of virtual environment paths between user environments makes this option useless.
	- Once associated, VSCode will automatically activate the linked Python virtual environment on terminal open for the given project.  (Project/workspace associations are cached by to the Python extension.)
- Dependency Management
	- *Direct dependencies* are established when a local project downloads and requires certain 3rd party packages to leverage their functionality.  
	- *Transitive dependencies* are established when *direct dependencies* do the same, downloading/establishing their own direct dependencies, establishing transitive relationships to the local project.
	- *Sub-dependencies* include the direct dependencies of transitive dependencies, and so on.  *Sub-dependencies* are worth mentioning as they are excluded and generally not tracked by most dependency management schemes, including the scheme used by Pipenv.
	- Project dependencies can establish circular relationships, making it difficult for some schemes to deterministically track the direct and transitive dependencies required to install/deploy an application.
	- Pipenv implements a number of improvements over Pip, particularly related to dependency tracking and dependency resolution, resulting in more deterministic installations across environments.