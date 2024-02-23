## Fragment Shader
```
struct Material
{
  vec3 ambient;
  vec3 diffuse;
  vec3 specular;
  sampler2D diffuseTex;
  sampler2D specularTex;
}

uniform Material material;
```