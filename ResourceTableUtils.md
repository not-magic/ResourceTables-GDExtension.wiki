# ResourceTableUtils

**Inherits:** `Object`

Utilities to make managing resource tables easier.

## Methods

<a name="method-import_csv"></a>
### `int import_csv(StringName resource_class_name, PackedStringArray resource_paths, String path) static`

Exposed in case users want to automate CSV editing. _resource_class_name_ is the name of the resource class you 
are editing. _resource_paths_ is a list of all of the path names you wish to import data for. _path_ is 
the output path for the .csv file.

If paths are in the .csv but not found in _resource_paths_, they will be created, and if paths are in the 
_resouce_paths_ but are not in the .csv they will be deleted. You can use this then for bulk edits of resources.

<a name="method-export_csv"></a>
### `int export_csv(StringName resource_class_name, PackedStringArray resource_paths, String path) static`

Exposed in case users want to automate CSV editing. _resource_class_name_ is the name of the resource class you 
are editing. _resource_paths_ is a list of all of the path names you wish to export. _path_ is the output 
path for the .csv file.

<a name="method-find_generator_scripts"></a>
### `Array find_generator_scripts() static`

Used by the `export_resource_tables.gd` script to find resource generator scripts.

<a name="method-find_or_create_resource"></a>
### `Resource find_or_create_resource(StringName class_name, String path) static`

This is a utility function for table generator scripts.

Godot doesn't like automation of deleting and re-creating resources, so this is a utility to find or create resource
files so you can edit or create them with the same API. The intended use case is to create the generated tables. 
Be aware that the items lists will need to be cleared or assigned if you are updating them.

<a name="method-find_resources_of_type"></a>
### `Array find_resources_of_type(StringName class_name) static`

This is a utility function for table generator scripts.

It finds all resources of a type and anything that inherits from it. The intended use case is to find resources
to assign to generated table items arrays.

If you want to do custom tables you can filter on these results as well.
