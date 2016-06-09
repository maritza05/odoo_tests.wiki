# Welcome to the odoo_tests wiki!

## Configure the addons path:
We can add a folder to the addons path with the following line:

`./odoo.py -d v9dev --addons-path="custom-addons, addons" --save`

Where custom-addons is the new folder and addons the old one with the original files. 

## Creating a Module
* After the creation of the module we must tell Odoo to load it in the __init__.py file. We can add the following line:
`from . import todo_model`
Here we used '.' because is in the same directory, we have to checkout the tree directories in the module for make an import statement.
* The _inherit field is product.product, so we say that it inherits from product. 

*Next in colums we declare the fields of the Model.
`'edicion': fields.selection([('imagen', 'Imagen'), ('opcion2', 'Opcion 2'), ('opcion3', 'Opcion 3')], 'Edición')`
We say here, that we wan't a field named edicion and that is a selection field, in parenthesis we declare all the possible states. First the value of the state, next what we will see in the view.

## Making a little interface
*First in todo_view.xml we declare a form for the register. 
`<record id="view_form_todo_task" model="ir.ui.view">`
*Next we make a reference to the model:
`<field name="model">specific.product</field>`

*We call all the attributes in their tags:
`<field name="ancho"/>` 
between group tags, so we can get a uniform layout.

*Next in:
`<act_window id="action_todo_task" name="Producto Personalizado" res_model="specific.product" view_mode="tree,form" />`

We declare an action, the action will open the form that we created before.

*And in:
`<menuitem id="menu _todo_task" name="Nuevo Producto" parent="base.menu_base_partner" sequence="1" action="action_todo_task" />`

We declare a menu item, it will appear at the left of the screen with the name: Nuevo Producto. In parent we make a reference to "base.menu_partner", that's the ID of the sales menu. In sequence we say that it will appear in the position 1, so will appear at the top with the name "Nuevo Producto". When we selected this item the action will be the explained before. 

## A trick to update the module
` ./odoo.py -d v9dev -u todo_app `
This will upload the module right away.
