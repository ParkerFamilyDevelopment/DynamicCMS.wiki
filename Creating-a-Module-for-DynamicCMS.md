In order for your module to work, officially all it needs is a file named index.php in a directory with a dedicated name.

However, in order to meet our guidelines for inclusion (being considered an "official" module) it must contain the following:
name.txt: The Name of the Module

author.txt: The Name of the Author

functions.php: This file contains functions that will work with only your module, if you need a function to work globally place it in the custom_functions.php file located in the includes directory.

installer_functions.php: This file contains the actions that will be performed when installing your module via our Module Manager.

uninstaller_functions.php: This file contains actions that will be performed when deleting your module via our Module Manager.

index.php: This file serves as the root of your module and is accessible via /?mod=module_directory_name

Any other actions that you create should be a PHP file and can be accessed via its name as follows. action.php can be accessed via 
/?mod=module_directory_name&act=action