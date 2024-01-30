Common information for getting this library setup. This is by no means the only way of using the library, see the other pages for more information on the features you have access to.

## Installation
Be sure that this library is in some way installed on client machines to function properly.

Install the latest version run `pip install pyupgrader`  
Install a specific version run `pip install pyupgrader==x.x.x`

## Setting Up
Before we can start using PyUpgrader, we first have to use its CLI to prepare the project folder.

### CLI Usage
Running `pyupgrader -p absolute/path/to/project-folder` will create a hash database as well as a config.yaml file in a separate folder called _.pyupgrader._ You may also use the `-h` flag for a list of the many options available for a more granular hash database.

### Config.yaml
`cleanup`: Whether or not the folder that contains the downloaded files should be deleted after the update is complete.  
`description`: A short description of the version of the application. This can be retrieved client side to display information.  
`hash_db`: Do **NOT** modify this attribute. This is used internally to find the hash database dynamically.  
`required_only`: Should the update process download and update only the changed files or should it reinstall everything. Note that if this is _true_ and there are no changes, [NoUpdateError](https://github.com/Trogiken/PyUpgrader/blob/0ee0ab8a69f953b6acc9252f2f918dcb52465b46/pyupgrader/update.py#L29) will be raised.  
`startup_path`: The relative path from the project folder to the module that you wish to run after an update is complete.  
`version`: Using the _packing.version_ module, is the current version of the project.

### Uploading
After creating a hash database and configuring the _config.yaml_ file, you may now upload your project to your repository.

_Note that you will have to follow this process every time you wish to update your program_


## Importing
```python
import pyupgrader
import os

pyupgrader_url = r"https://raw.githubusercontent.com/{Owner}/{Repo}/{Branch}/{path/to/.pyupgrader}"  # Replace with your info inside the {}
local_project_path = os.path.dirname(__file__)  # Assuming the entry point module is in the upper most directory

update_manager = pyupgrader.UpdateManager(pyupgrader_url, local_project_path)
```

## Usage
Expanding on [Importing](#Importing), the following program checks if there is an update, if one is found it will initiate the update process.
```python
import sys

if __name__ == '__main__':
    update_check = update_manager.check_update()
    if update_check.get('has_update'):
        local_version = update_check.get('local_version')
        web_version = update_check.get('web_version')

        print(f"{local_version} -> {web_version}")
        actions_file = update_manager.prepare_update()
    
    if os.path.exists(actions_file):
        update_manager.update(actions_file)
```

If a update has been detected, the program calls `UpdateManager.prepare_update()`, after downloading the necessary files, this returns the file path of a _actions file_ used to tell the internal update process what and how to update. If this actions file has been created `UpdateManager.update()` is called. This function will start the internal process and immediately close the application.

_Make sure you never use PyUpgrader globally in your modules. ie. Use functions or `if __name__ == '__main__'` as shown above._