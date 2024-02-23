Référence : (https://youtu.be/1yOVQv7wPm4?list=PL6xSOsbVA1eYSZTKBxnoXYboy7wc4yg-Z&t=671)

## Matrice d'identité
![image](https://github.com/Cyril5/Nocturnia/assets/73618602/6b80b38d-8fa7-4034-b65c-44223a311c09)

## Matrices
* ViewMatrix (LookAt)
* PerspectiveMatrix (FieldOfView, ViewportSize, nearPlane, farPlane)

## Caméra
Code à mettre avant l'utilisation du programme de shader :  glUseProgram(shaderProgram)
```
glm::vec3 camPosition(0.f,0.f,2.f);
glm::vec3 worldUp(0.f,1.f,0.f);
glm::vec3 camFront(0.f,0.f,-1.f);
glm::mat4 ViewMatrix(1.f); // Créer une matrice d'identité ViewMatrix
ViewMatrix = glm::lookAt(camPosition,camPosition + camFront, worldUp);

float fov = 90.f; // field of view de la caméra
float nearPlane = 0.1f;
float farPlane = 1000.0f;
glm::mat4 ProjectionMatrix(1.f); // Créer une matrice d'identité ProjectionMatrix
ProjectionMatrix = glm::perspective(glm::radians(fov,(float)width/(float)height),nearPlane,farPlane);
```

Le mieux est de gérer la projection dans une classe Camera

## Unit Uniforms
```
glUniformMatrix4fv(glGetUniformLocation(shader,"ModelMatrix"), 1, GL_FALSE, glm::value_ptr(ModelMatrix));
glUniformMatrix4fv(glGetUniformLocation(shader,"ViewMatrix"), 1, GL_FALSE, glm::value_ptr(ViewMatrix));
glUniformMatrix4fv(glGetUniformLocation(shader,"PerspectiveMatrix"), 1, GL_FALSE, glm::value_ptr(ProjectionMatrix));
```
Vous pouvez appeler directement la méthode qui modifie la valeur d'un uniform (ex : SetMatrix4fv) du shader

