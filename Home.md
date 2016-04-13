# Welcome to the odoo_tests wiki!

## Configure the addons path:
We can add a folder to the addons path with the following line:

`./odoo.py -d v9dev --addons-path="custom-addons, addons" --save`

Where custom-addons is the new folder and addons the old one with the original files. 