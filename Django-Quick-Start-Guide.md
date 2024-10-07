
# Django Quick Start Guide

These steps assume you are using VSCode, though they were done on Linux. [Full Documentation](https://docs.djangoproject.com/en/5.1/intro/install/) is available for reference.

## Table of Contents
- [Installing Dependencies](#installing-dependencies)
- [Setting Up Git](#setting-up-git)
- [Create a Virtual Environment](#create-a-virtual-environment)
- [How to Git Clone a Project](#how-to-git-clone-a-project)
- [Working with Git and VSCode](#working-with-git-and-vscode)
- [Working with GitHub and VSCode](#working-with-github-and-vscode)
- [Managing and Installing Libraries](#managing-and-installing-libraries)
- [Quick Intro to Django](#quick-intro-to-django)
- [How To Create an App](#how-to-create-an-app)
- [Adding a Web Page in an App](#adding-a-web-page-in-an-app)
- [Using Bootstrap](#using-bootstrap)
- [Viewing the Admin Panel](#viewing-the-admin-panel)
- [REF: Starting a New Django Project](#ref-starting-a-new-django-project)
- [REF: Uploading a New Project to GitHub](#ref-uploading-a-new-project-to-github)
- [REF: Installing Bootstrap](#ref-installing-bootstrap)

## Installing Dependencies

1. **Install Python**: [Python Installation Guide](https://code.visualstudio.com/docs/python/python-tutorial)  
   - Download from [python.org](https://www.python.org/downloads/).
   - **Windows Users**: Enable the "Add Python ... to PATH" option during installation.
   - To verify installation, open the terminal (`Ctrl + ~`) and run:
     ```bash
     python --version
     ```

2. **Setup PIP**: [PIP Installation Guide](https://pip.pypa.io/en/stable/installation/)  
   - PIP is typically included with Python. Verify with:
     ```bash
     python -m pip --version
     ```
   - If not, download and run `get-pip.py`:
     ```bash
     curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
     python get-pip.py
     ```

3. **Install Django**: [Django Installation Guide](https://docs.djangoproject.com/en/stable/intro/install/)  
   - Run:
     ```bash
     python -m pip install Django
     ```
   - Verify the installation:
     ```python
     python
     import django
     print(django.get_version())
     ```

## Setting Up Git

1. **Install Git**: [Git Installation Guide](https://code.visualstudio.com/docs/sourcecontrol/intro-to-git)  
   - Download from [git-scm.com](https://git-scm.com/).
   - Verify installation with:
     ```bash
     git
     ```

2. **Configure Git**:
   ```bash
   git config --global user.name "Your Name"
   git config --global user.email your.email@example.com
   ```

## Create a Virtual Environment

1. **Install `virtualenv`**:
   ```bash
   pip install virtualenv
   ```
2. **Create Virtual Environment** using the Command Palette (`Shift + Ctrl + P`):
   - Choose `Venv` and select your Python package.
   - Use `requirements.txt` for packages when prompted.
3. **Activate Virtual Environment**:
   - Windows (CMD):
     ```bash
     .venv\Scripts\activate.bat
     ```
   - Windows (PowerShell):
     ```bash
     .venv\Scripts\activate.ps1
     ```
   - Mac/Linux:
     ```bash
     source .venv/bin/activate
     ```

4. **Verify Activation**:
   ```bash
   pip -V
   ```

## How to Git Clone a Project

1. **Go to the GitHub Project**: [Project URL](https://github.com/Con-Rez/autoDetailProject).
2. **Clone the Repository**:
   - Click the `< > Code` button and copy the HTTPS clone URL.
   - Use the Command Palette (`Shift + Ctrl + P`) and select `Git: Clone`.
3. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

## Working with Git and VSCode

1. **Create a Branch**:
   - Use the Command Palette (`Shift + Ctrl + P`) and select `Git: Create Branch...`.
   - Name your branch according to the feature you are implementing.
2. **Stage and Commit Changes**:
   - Open the Source Control menu in VSCode to stage and commit changes.
3. **Merge Changes**:
   - Use `... > Branch > Merge Branch...` from the Source Control Menu.

## Working with GitHub and VSCode

1. **Install GitHub Extension**: "GitHub Pull Requests" in VSCode.
2. **Create a Pull Request**:
   - After committing, use the extension or select "Create Pull Request" in the left navbar.
   - Set the base to `main`, and fill in a name and description.
   - Monitor feedback on GitHub until the pull request is approved.

## Managing and Installing Libraries

1. **List Installed Dependencies**:
   ```bash
   pip freeze -l
   ```
2. **Update `requirements.txt`**:
   - Add new dependencies manually or use:
     ```bash
     pip freeze -l > requirements.txt
     ```
3. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

## Quick Intro to Django

- Django uses an **app folder structure** where each folder represents a specific functionality within the project.
- The **project folder** holds global resources, while each **app** has local resources.
- Follow best practices for project structure: [Best Practices](https://www.geeksforgeeks.org/best-practice-for-django-project-working-directory-structure/).

## How To Create an App

1. **Create App**:
   ```bash
   python manage.py startapp appName
   ```
2. **Register App** in `urls.py` and `settings.py`.
3. **Define Views** in `views.py` and map them in `urls.py`.
4. **Return Templates** with `render()` in views.

## Adding a Web Page in an App

1. **Create Template** in the app’s `templates` folder.
2. **Define View** in `views.py` and return the template.
3. **Map the View** in the app's `urls.py`.

## Using Bootstrap

1. **Add Bootstrap to Templates**:
   ```html
   {% load bootstrap5 %}
   {% bootstrap_css %}
   {% bootstrap_javascript %}
   {% bootstrap_messages %}
   ```
2. [Bootstrap Documentation](https://getbootstrap.com/docs/5.3) for more info.

## Viewing the Admin Panel

1. **Start Server**:
   ```bash
   python manage.py runserver
   ```
2. **Access Admin**: Visit `http://127.0.0.1:8000/admin`.
3. **Create Superuser**:
   ```bash
   python manage.py createsuperuser --username=joe --email=joe@example.com
   ```

## REF: Starting a New Django Project

1. **Create a Folder** for the project.
2. **Start New Project**:
   ```bash
   django-admin startproject autoDetailProject
   ```
3. **Run Development Server**:
   ```bash
   python manage.py runserver
   ```
4. **Apply Migrations**:
   ```bash
   python manage.py migrate
   ```

## REF: Uploading a New Project to GitHub

1. **Initialize Repository** in VSCode’s Source Control menu.
2. **Stage and Commit** all files.
3. **Publish Branch** and follow prompts for GitHub login.

## REF: Installing Bootstrap

1. **Install Django Bootstrap**:
   ```bash
   pip install django-bootstrap-v5
   ```
2. **Add to `INSTALLED_APPS`** in `settings.py`:
   ```python
   'bootstrap5',
   ```

