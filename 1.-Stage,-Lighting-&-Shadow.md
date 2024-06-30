# Mesh Creation

## Stage Creation
Stage is created by using <code>Stage</code> class in <code>[stage.cpp](https://github.com/vincentvason/opengl_game/blob/main/Trickshot/Trickshot/Components/stage.cpp)/.h</code> as a code below.
- <code>room_size</code> is a vector that determines the size of stages.
- <code>texture_top</code>, <code>textures_side</code> and <code>textures_bottom</code> are groups of Textures for walls, ceiling, and floor. Each group consists of diffuse, specular, normal, and displacement layers.
- <code>camera_pos</code> is a vector of Camera Position from 0 to 1. For example, (0.0f, 0.0f, 0.0f) is top-left, (0.5f, 0.5f, 0.5f) is center and (1f, 1f, 1f) is bottom-right of the room.
- <code>camera_thresold</code> is an invisible barrier between a stage boundary and camera position. This camera threshold prevents a player from face-culling.

![image](https://github.com/vincentvason/opengl_game/assets/15789782/6055cf91-e495-479c-bd9c-ceb6733e7215)

```
Stage::Stage(glm::vec3 room_size, std::vector<Texture> texture_top, std::vector<Texture> textures_side, std::vector<Texture> textures_bottom, glm::vec3 camera_pos, float camera_thresold)
{

...
	
```

## Indices & Face Culling
A group of meshes will be drawn for each side from (0,0,0) to <code>room_size</code> coordination. Each mesh consists of vertices, indices, and textures. The order of indices has two types: Clockwise and Counter-clockwise. These orders affect the direction of the triangle's face.

The direction of the Triangle is determined by its normal vector, which is a cross product from two vectors along the vertices.

![image](https://github.com/vincentvason/opengl_game/assets/15789782/8b78efd5-78b4-42cc-856f-d5e89071edd1)

I separated vertices, indices and textures for each side of the wall for easier debugging.

```
        float limx = room_size[0];
	float limy = room_size[1];
	float limz = room_size[2];
...
        std::vector<Vertex> vertices_side1 =
	{
		//Wall
		Vertex{glm::vec3(0.0f, 0.0f, limz), glm::vec3(0.0f, 0.0f, limz), glm::vec3(0.0f, 0.0f, 0.0f), glm::vec2(0.0f, 0.0f)},
		Vertex{glm::vec3(limx, 0.0f, limz), glm::vec3(0.0f, 0.0f, limz), glm::vec3(0.0f, 0.0f, 0.0f), glm::vec2(0.0f, limx)},
		Vertex{glm::vec3(limx, limy, limz), glm::vec3(0.0f, 0.0f, limz), glm::vec3(0.0f, 0.0f, 0.0f), glm::vec2(limy, limx)},
		Vertex{glm::vec3(0.0f, limy, limz), glm::vec3(0.0f, 0.0f, limz), glm::vec3(0.0f, 0.0f, 0.0f), glm::vec2(limy, 0.0f)},
	};
...
        std::vector<GLuint> indices_ccw = { 0, 1, 2, 0, 2, 3 };
...
        m_meshes.push_back(Mesh(vertices_side1, indices_ccw, textures_side));
```
## Camera Starting Position
After all meshes are drawn, the camera position is set according to the position of the room including the threshold.
```
...
        m_camera_start_position = room_size * camera_pos;
	
	for (int i = 0; i < 3; i++)
	{
		m_camera_start_position[i] = std::min(m_camera_start_position[i], room_size[i] - camera_thresold);
		m_camera_start_position[i] = std::max(m_camera_start_position[i], camera_thresold);
	}

	m_room_size = room_size;
	m_camera_threshold = camera_thresold;
}
```

<code>m_camera_threshold</code> is used in the [main](https://github.com/vincentvason/opengl_game/blob/main/Trickshot/Trickshot/main.cpp) function for set up camera position.

```
...
        // Creates camera object
	Camera camera(WIDTH, HEIGHT, stage.m_camera_start_position, 0.002f);
...
```

# Shader Program
See [default.vert](https://github.com/vincentvason/opengl_game/blob/main/Trickshot/Trickshot/Shaders/default.vert), [default.geom](https://github.com/vincentvason/opengl_game/blob/main/Trickshot/Trickshot/Shaders/default.geom), and [defealt.frag](https://github.com/vincentvason/opengl_game/blob/main/Trickshot/Trickshot/Shaders/default.vert) file.

## Model-View-Projection Matrix
I used Vertex Shader to apply for each position from the location of each vertex multiplied by <code>u_camera_matrix</code> which is obtained from <code>setReferenceMatrices</code> function in [camera.cpp](https://github.com/vincentvason/opengl_game/blob/main/Trickshot/Trickshot/Components/camera.cpp)/.h.

### Model (Model to World) Matrix
Model Matrix is not used in stage creation since only the transition is applied, but full model matrix calculation can be found in <code>[model.cpp](https://github.com/vincentvason/opengl_game/blob/main/Trickshot/Trickshot/Components/model.cpp)/.h</code>
```
...
        glm::mat4 translation_matrix = glm::translate(glm::mat4(1.0f), translation);
	glm::mat4 rotation_matrix = glm::mat4_cast(rotation);
	glm::mat4 scale_matrix = glm::scale(glm::mat4(1.0f), scale);
...
```
Model Matrix is calculated by the multiplication of three matrices including Translation, Rotation, and Scales.

![image](https://github.com/vincentvason/opengl_game/assets/15789782/c0dbd36b-db2d-411e-ba02-e7bb43f1c3c5)

### View (World to View) Matrix
View Matrix calculation is in <code>[camera.cpp] (https://github.com/vincentvason/opengl_game/blob/main/Trickshot/Trickshot/Components/camera.cpp)/.h</code>. This matrix changes position from the world to align with the camera position and orientation.
```
...
        m_view_matrix = glm::lookAt(m_position, m_position + m_orientation, m_up);
...
```
There are three parameters:
- <code>eye</code>: is the position of the camera's viewpoint.
- <code>center</code>: is the position of the reference viewpoint that looking to. It should be eye position + normalised vector of orientation.
- <code>up</code>: is vector that define up position. In OpenGL it will be Y-Positive (0,1,0).

![image](https://github.com/vincentvason/opengl_game/assets/15789782/6a9f2e70-4ba6-49dd-ad75-70961726bc92)

For View Matrix Calculation, please see the [document](https://registry.khronos.org/OpenGL-Refpages/gl2.1/xhtml/gluLookAt.xml).

### Projection (View to Projection) Matrix
Projection Matrix calculation is in <code>[camera.cpp](https://github.com/vincentvason/opengl_game/blob/main/Trickshot/Trickshot/Components/camera.cpp)/.h</code>. This matrix cliping position from the view in 3-D into 2-D. 
```
...
        m_projection_matrix = glm::perspective(glm::radians(fov_deg), (float)m_width / m_height, near_plane, far_plane);
...
```
There are four parameters:
- <code>fovy</code>: The field of view angle, in degrees, in the y direction. This determines the field of view in the x direction.
- <code>aspect</code>: Ratio of x (scene's width) to y (scene's height). This determines the field of view in the x direction.
- <code>near_plane</code> and <code>far_plane</code>: Distance from the viewer to the near and far clipping plane, respectively.

![image](https://github.com/vincentvason/opengl_game/assets/15789782/a100c807-a05f-49f3-b533-79ffd94d2dee)

For View Matrix Calculation, please see the [document](https://registry.khronos.org/OpenGL-Refpages/gl2.1/xhtml/gluPerspective.xml).

### Finalization
In this project, we multiply View and Projection as Camera Matrix then send it to the shader's program through uniform. Model Matrix also be send on uniform through model function (which is not used in this project.)

In [camera.cpp](https://github.com/vincentvason/opengl_game/blob/main/Trickshot/Trickshot/Components/camera.cpp):
```
...
        m_camera_matrix = m_projection_matrix * m_view_matrix;
...
```
In [default.vert](https://github.com/vincentvason/opengl_game/blob/main/Trickshot/Trickshot/Shaders/default.vert):
```
...
// Imports the camera matrix
uniform mat4 u_camera_matrix;
// Imports the transformation matrices
uniform mat4 u_translation_matrix;
uniform mat4 u_rotation_matrix;
uniform mat4 u_scale_matrix;

gl_Position = u_model_matrix * u_translation_matrix * u_rotation_matrix * u_scale_matrix * vec4(l_position, 1.0f);
data_out.camera_position = u_camera_position;
...
```
In [default.frag](https://github.com/vincentvason/opengl_game/blob/main/Trickshot/Trickshot/Shaders/default.frag):
```
...
vec3 view_direction = normalize(io_camera_position - io_position);
...
```
# Lighting & Shadow
## Point Lights
This project uses Point Light. <code>io_light_position</code> is sent from [main.cpp](https://github.com/vincentvason/opengl_game/blob/main/Trickshot/Trickshot/main.cpp)/.h and calculates intensity and diffuse lighting.
```
vec4 pointLight()
{
	//Intensity Attenuation
	float a = 1.0f;
	float b = 0.7f;
	vec3 light_vector = io_light_position - io_position;
	float distance = length(light_vector);
	float intensity = 1.0f / ((a * distance * distance) + (b * distance) + 1.0f);

	...

	//Diffuse Lighting
	//vec3 normal = normalize(io_normal_vector);
	vec3 normal = normalize(texture(u_normal0, texture_coordinator).xyz * 2.0f - 1.0f);
	vec3 light_direction = normalize(light_vector);
	float diffuse = max(dot(normal, light_direction), 0.0f);
	
	...
}
```
## Specular Textures
Specular Texture defines parts of the surface that might be dirty, scratched or darker. This means that these areas of the surface will react differently to the light source. This project also uses Blinn-Phong lighting for specular light. The angle between the surface normal and the halfway vector is used to calculate reflection instead of finding the angle between the view vector and the reflection vector.

Bling-Flong lighting can solve the problem that specular light is not shown if the angle of view and reflection is over 90 degrees. The reason is the dot product of two vectors contains a cosine function, which will result in a negative if over 90 degrees.
```
...
        float specular = 0.0f;

	//Blinn-Phong Lighting
	if(diffuse != 0.0f)
	{
		float specular_light = 0.50f;
		vec3 view_direction = normalize(io_camera_position - io_position);

		//Blinn-Phong Lighting
		vec3 half_way_vector = normalize(view_direction + light_direction);

		float specular_amount = pow(max(dot(normal, half_way_vector), 0.0f), 16);
		specular = specular_amount * specular_light;
	}
...
```
## Normal Mapping
Normal Textures will increase the resolution of a lighting effect from vertices to pixels by storing the normal vectors in a texture. This texture will reduce unnecessary vertices and retain performance. However, if meshes are transformed, normal vectors in normal texture will not transform along with a mesh. Therefore, normal mapping is needed, to transform normal vectors along the meshes.

![image](https://github.com/vincentvason/opengl_game/assets/15789782/17ba191f-d3eb-4792-af7a-401f9097aa9e)

This normal texture can be mapped using tangent space theory. Normal Vector can be obtained by extracting Tangent Matrix (the one normal vector before mapping), Bi-tangent Matrix, and Normal Matrix.

![image](https://github.com/vincentvason/opengl_game/assets/15789782/c01f5ae7-2392-49c8-964a-bb4be89e713c)

The calculation behind TBN Matrix can be followed by this [link](https://learnopengl.com/Advanced-Lighting/Normal-Mapping).

![image](https://github.com/vincentvason/opengl_game/assets/15789782/de999b52-cd00-48c2-8af4-0f323368052a)

Normal Mapping is mainly processed in [default.geom](https://github.com/vincentvason/opengl_game/blob/main/Trickshot/Trickshot/Shaders/default.geom) as a code below.
```
    // Edges of the triangle
    vec3 edge0 = gl_in[1].gl_Position.xyz - gl_in[0].gl_Position.xyz;
    vec3 edge1 = gl_in[2].gl_Position.xyz - gl_in[0].gl_Position.xyz;

    // Lengths of UV differences
    vec2 delta_uv0 = data_in[1].texture_coordinator - data_in[0].texture_coordinator;
    vec2 delta_uv1 = data_in[2].texture_coordinator - data_in[0].texture_coordinator;

    // one over the determinant
    float det_delta_matrix = (delta_uv0.x * delta_uv1.y - delta_uv1.x * delta_uv0.y);

    vec3 tangent = vec3((1.0f / det_delta_matrix) * (delta_uv1.y * edge0 - delta_uv0.y * edge1));
    vec3 bitangent = vec3((1.0f / det_delta_matrix) * (-delta_uv1.x * edge0 + delta_uv0.x * edge1));

    vec3 t_normal = normalize(vec3(data_in[0].model_matrix * vec4(tangent, 0.0f)));
    vec3 b_normal = normalize(vec3(data_in[0].model_matrix * vec4(bitangent, 0.0f)));
    vec3 n_normal = normalize(vec3(data_in[0].model_matrix * vec4(cross(edge1, edge0), 0.0f)))

    mat3 tbn_matrix = mat3(t_normal, b_normal, n_normal);
    mat3 inv_tbn_matrix = transpose(tbn_matrix); // TBN is an orthogonal matrix and so its inverse is equal to its transpose

    ...
    // Change all lighting variables to TBN space
    io_position = inv_tbn_matrix * gl_in[0].gl_Position.xyz;
    io_light_position = inv_tbn_matrix * data_in[0].light_position;
    io_camera_position = inv_tbn_matrix * data_in[0].camera_position;
    
```
and apply in [default.frag](https://github.com/vincentvason/opengl_game/blob/main/Trickshot/Trickshot/Shaders/default.frag) as below.
```
vec3 normal = normalize(texture(u_normal0, texture_coordinator).xyz * 2.0f - 1.0f);
```



