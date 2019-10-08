## Description of the Mesh Component
The MeshComponent is basically a container for a 3D model. Once loaded, it will contain all the informations about a 3D mesh.
It's created calling the method in ComponentsManager
```cpp
MeshComponent* create_new_mesh_component(const std::string& vertex_shader_path,
			                 const std::string& fragment_shader_path,
			                 const std::string& model_path,
			                 const std::vector<std::string>& textures_path);
```
You **should not** change vertex_shader_path/fragment_shader_path and use the default ones, this because the engine is not built to support every shader.

`textures_path` is a **vector** of textures, because you can choose to pass only 1 texture for the whole model, or to pass N textures, with N=Number of meshes in the 3D Model. For example if you have a tree model with two meshes, you can pass two textures, one for the trunk and one for the crown of the tree.

You can choose to:
* Set a mesh **as static**: it can't be moved but it saves a bit of resources skipping few updates inside the engine.
* Set a mesh **as visible/hidden**: you can change the mesh visibility, for example to hide it when you don't need it.

## Mesh Memory
