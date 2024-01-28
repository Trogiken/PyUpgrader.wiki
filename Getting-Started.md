Common information for getting this library setup.

## Installation
Be sure that this library is in some way installed on client machines to function properly.

Install the latest version run `pip install pyupgrader`.  
Install a specific version run `pip install pyupgrader==x.x.x`

## Setting Up
Before we can start using PyUpgrader, we first have to use its CLI to prepare the project folder.
Running `pyupgrader -p absolute/path/to/project-folder` will create a hash database as well as a config.yaml file in a separate folder called _.pyupgrader._ You may also use the `-h` flag for a list of the many options available for a more granular hash database.

## Importing
```python
import pyupgrader
import os

pyupgrader_url = r"https://raw.githubusercontent.com/{Owner}/{Repo}/{Branch}/{path/to/.pyupgrader}"  # Replace with your info inside the {}
local_project_path = os.path.dirname(__file__)  # Assuming the entry point module is in the upper most directory

update_manager = pyupgrader.UpdateManager(pyupgrader_url, local_project_path)
```

## Usage
Expanding on [Importing](#Importing), we will make a simple program that 