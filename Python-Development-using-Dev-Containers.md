# Value Proposition
* Support development environment tooling isolation between projects on a single desktop via **VSCode Dev Containers**.
* Simplified Python interpreter version management via **pyenv**.
* Simplified virtual environment and dependency management via **Pipenv**.

# Requirements
* **Windows, MacOS or Linux Desktop**
* [**Visual Studio Code**](https://code.visualstudio.com/)
* [**Docker Desktop**](https://www.docker.com/products/docker-desktop/)

# Setup Guide
1. Create a new directory for your project or git clone the desired repository into your local project directory.  

2. Open your project directory in Visual Studio Code.

3. Confirm the following Extensions are installed in your Visual Studio Code instance.
    * Dev Containers
    * Remote Development

4. Reopen the active project directory in a Dev Container.
    * Open the Command Palette and run the **Dev Containers: Reopen in Container** command. 
    * From the Command Palette, select the following configuration options:
        * **From a predefined container configuration definition...**
        * **Python 3 & PostgreSQL** 
        * **3.11-bullseye (default)** 
        * **Ok** or **[Enter]**
    * Replace the default Dev Container Name with a descriptive name for your development environment.
    * Hit [Enter] or select the **Create Dev Container** option under the Command Palette.
    * Allow the Dev Containers extension to complete the process of downloading the configuration template and building a new Ubuntu-based Dev Container instance, pre-configured for Python development, based on specifications from the template. Upon completion, VSCode will automatically start up and attach itself to the newly created Dev Container for development activities.

5. Using the Visual Studio Terminal, install **pyenv** within your newly created and attached Python Dev Container.
    * Run the following command to download and execute the installation script maintained at [**pyenv-installer**](https://github.com/pyenv/pyenv-installer/):
        ```
        curl https://pyenv.run | bash
        ```
    * Open your **.profile** file using the following command:
        ```
        code ~/.profile
        ```
    * Append and save the following bash commands to the end of the file:
        ```
        export PYENV_ROOT="$HOME/.pyenv"
        command -v pyenv >/dev/null || export PATH="$PYENV_ROOT/bin:$PATH"
        eval "$(pyenv init -)"
        ```
    * Open your **.bashrc** file using the following command:
        ```
        code ~/.bashrc
        ```
    * Append and save the following bash commands to the end of the file:
        ```
        export PYENV_ROOT="$HOME/.pyenv"
        command -v pyenv >/dev/null || export PATH="$PYENV_ROOT/bin:$PATH"
        eval "$(pyenv init -)"
        ```