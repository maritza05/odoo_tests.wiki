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
`<menuitem id="menu_todo_task" name="To-Do Tasks" parent="mail.mail_feeds" sequence="20" action="action_todo_task" />`

The <menuitem> defines a menu item under the Messaging menu (identified by mail.mail_feeds), calling the action_todo_task action, the sequence let us set the order of the menu options. 

Now we need to tell the module to use the new XML data file. That is done in the
__openerp__.py file using the data attribute. It defines the list of files to be loaded
by the module.

`'data': ['todo_view.xml'],`

##Formatting as a business document
The above provides a basic form view, but we can make some improvements to
make it nicer. For document models Odoo has a presentation style that mimics a
paper page. The form contains two elements: a <head> , containing action buttons,
and a <sheet> , containing the data fields:

`    <form>
         <header>
         <!-- Buttons go here-->
         </header>
         <sheet>
         <!-- Content goes here: -->
         <field name="name"/>
         <field name="is_done"/>
        </sheet>
    </form>    `