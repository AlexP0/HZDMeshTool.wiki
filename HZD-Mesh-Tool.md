The heart of the tool start with ReadCoreFile(), this function starts the parsing of core file by looking for LodMeshResources or MultiMeshResources until there is no space left in the file. It creates an Asset object which simply contains a list for each resources. The Asset is a global variable that gets used throughout the script to interact with the asset on file.

MeshResources objects will create child objects that will also create child objects as they read through the .core file. A sort of resource tree will be created through this process.

Once the core file has been parsed, the user will be able to import/export meshes.
The Import function will read through the .stream file using the information found in the .core by the Asset object and its children. It will gather vertex data, normals, face indices, etc into lists.
Once its done reading the .stream, it will create a mesh directly in blender using the data stored in the lists.