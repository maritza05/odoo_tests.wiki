# Welcome to the odoo_tests wiki!

## Configure the addons path:
We can add a folder to the addons path with the following line:

`./odoo.py -d v9dev --addons-path="custom-addons, addons" --save`

Where custom-addons is the new folder and addons the old one with the original files. 

## Creating a Module
After the creation of the module we must tell Odoo to load it in the __init__.py file. We can add the following line:
`from . import todo_model`
Here we used '.' because is in the same directory, we have to checkout the tree directories in the module for make an import statement.

## Making a little interface

`
<?xml version="1.0"?>
<openerp>
	<data>

		<!-- Action to open To-do Task list -->
		<act_window id="action_todo_task"
			name="To-do Task"
			res_model="todo.task"
			view_mode="tree,form" />

		<!-- Menu item to open To-do Task list -->
		<menuitem id="menu_todo_task"
			name="To-Do Tasks"
			parent="mail.mail_feeds"
			sequence="20"
			action="action_todo_task" />

	</data>
</openerp>`