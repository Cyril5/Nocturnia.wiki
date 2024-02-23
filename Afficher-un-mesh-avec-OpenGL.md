Class Mesh

* Contient une matrice4 : ModelMatrix initié à 1.f (Matrice d'identité)
* Structure Vertex
* Liste (vector) de Vertex pour les vertices
* Liste de GLuint pour les indices

## Buffers 
* Binder le VertexArrayObject (VAO)
* Générer le VBO (VertexBufferObject)
* Génerer le EBO (ElementBufferObject) pour les indices
* Lier les VBOs au VAO
* Unbind le VAO
* Unbind le VBO et le EBO

## Structure vertex
```
struct Vertex
{
  glm::vec3 position;
  glm::vec3 color;
  glm::vec2 texcoord;
  glm::vec3 normal;
}
```
## Vertex Shader
```
layout (location = 0) in vec3 vertex_position;
layout (location = 1) in vec3 vertex_color;
layout (location = 2) in vec2 vertex_texcoord;

out vec3 vs_position;
out vec3 vs_color;
out vec2 vs_texcoord;

uniform mat4 ModelMatrix;

void main()
{
   vs_position = vs_position = vec4(ModelMatrix * vec4(vertex_position,1.f)).xyz;
   vs_color = vertex_color;
   vs_texcoord = vec2(vertex_texcoord.x,vertex_texcoord.y * -1.f);
   
   gl_Position = ModelMatrix * vec4(vertex_position,1.f);
}
```
### Perspective
```
layout (location = 0) in vec3 vertex_position;
layout (location = 1) in vec3 vertex_color;
layout (location = 2) in vec2 vertex_texcoord;

out vec3 vs_position;
out vec3 vs_color;
out vec2 vs_texcoord;

uniform mat4 ModelMatrix;
uniform mat4 ViewMatrix;
uniform mat4 ProjectionMatrix;

void main()
{
   vs_position = vs_position = vec4(ModelMatrix * vec4(vertex_position,1.f)).xyz;
   vs_color = vertex_color;
   vs_texcoord = vec2(vertex_texcoord.x,vertex_texcoord.y * -1.f);
   
   gl_Position = ProjectionMatrix * ViewMatrix * ModelMatrix * vec4(vertex_position,1.f);
}
```


## Constructeur
* Un tableau de structure de vertex
* Initialiser le contenu des liste des vertices et les indices
* Préparer le VAO
* Initialiser la matrice ModelMatrix


## Init Model Matrix

`this->position= glm::vec3(0.f);`
`this->rotation= glm::vec3(0.f);`
`this->scale= glm::vec3(1.f);`

```
this->ModelMatrix = glm::mat4(1.0f);
ModelMatrix = glm::translate(ModelMatrix, position...);
ModelMatrix = glm::rotate(ModelMatrix, rotationX...);
ModelMatrix = glm::rotate(ModelMatrix, rotationY...);
ModelMatrix = glm::rotate(ModelMatrix, rotationZ...);
ModelMatrix = glm::scale(ModelMatrix, ...);
```


## Rendu
* La méthode de rendu prend en paramètre une reférence "&" d'un programme shader (&Shader) 
* Activer le programme de shader (shader->use)
* Mettez à jour la matrice ModelMatrix avant de binder le VAO
* Dessiner les vertices
* Dessiner les élements avec glDrawElements(GL_TRIANGLES,indices.size(),GL_UNSIGNED_INT,0);

Appeler ceci dans la boucle de rendu :
```
shader->setMat4fv(this->ModelMatrix,"ModelMatrix"); // Mise à jour des uniforms

shader->use()

glBindVertexArray(this->VAO); // Bind VAO

glDrawElements(GL_TRIANGLES,this->indices.size()... // Render
```

## Destructeur
Dans le destructeur supprimez le VAO, le VBO puis le EBO


