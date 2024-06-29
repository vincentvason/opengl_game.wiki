# Mesh Creation

## Stage Creation
Stage is created by using <code>Stage</code> class in <code>[stage.cpp](https://github.com/vincentvason/opengl_game/blob/main/Trickshot/Trickshot/Components/stage.cpp)/.h</code> as a code below.
- <code>room_size</code> is a vector that determines the size of stages.
- <code>texture_top</code>, <code>textures_side</code> and <code>textures_bottom</code> are groups of Textures for walls, ceiling, and floor. Each group consists of diffuse, specular, normal vectors, and displacement layers.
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

# Lighting and Shadow
Lighting and Shadow are processed in Default Shader Program (See [default.vert](https://github.com/vincentvason/opengl_game/blob/main/Trickshot/Trickshot/Shaders/default.vert), [default.geom](https://github.com/vincentvason/opengl_game/blob/main/Trickshot/Trickshot/Shaders/default.geom), and [defealt.frag](https://github.com/vincentvason/opengl_game/blob/main/Trickshot/Trickshot/Shaders/default.vert) file).

## Vertex Shader (Model-View-Projection Matrix)
I used Vertex Shader to apply for each position from the location of each vertex multiplied by <code>u_camera_matrix</code> which is obtained from <code>setReferenceMatrices</code> function in [camera.cpp](https://github.com/vincentvason/opengl_game/blob/main/Trickshot/Trickshot/Components/camera.cpp)/.h.



