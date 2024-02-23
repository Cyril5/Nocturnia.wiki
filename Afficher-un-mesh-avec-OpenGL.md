Class Mesh

* Contient une matrice4 : ModelMatrix initié à 1.f (Matrice d'identité)
* Structure Vertex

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


