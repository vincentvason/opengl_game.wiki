# Laser Creation
For full source code, see <code>Laser</code> class in <code>[laser.cpp](https://github.com/vincentvason/opengl_game/blob/main/Trickshot/Trickshot/Components/laser.cpp)/.h</code>
The laser's constructor is used to define the weight of the laser and meshes that are considered for collision.
```
Laser::Laser(std::vector<Mesh> collision_meshes, float weight)
{
	m_weight = weight;
	m_collision_meshes = collision_meshes;
}
```
## Positioning & Attaching Laser to Camera
I define the Start Position and End Position relative to the camera as follows when drawing a mesh.
```
...
        m_src = glm::vec3(-0.04f, 0.02f, 0.0f);
	m_dst = glm::vec3(0.0f, 0.0f, 16.0f);

        generateMeshStructure(camera, m_src, m_dst);
...
```
Then, generate vertices by calculating weight as follows so my laser will be weight x-axis.
```
void Laser::generateMeshStructure(Camera camera, glm::vec3 src, glm::vec3 dst)
{
	std::vector<glm::vec4> points =
	{
		glm::vec4(src.x - m_weight / 2, src.y, src.z, -1.0),
		glm::vec4(dst.x - m_weight / 2, dst.y, dst.z, -1.0),
		glm::vec4(dst.x + m_weight / 2, dst.y, dst.z, -1.0),
		glm::vec4(src.x + m_weight / 2, src.y, src.z, -1.0)
	};
...
```
These vertices will be attached to the camera. It can be done by multiplying the points with the inverse of the view to turn the view matrix into a camera's model matrix.
```
        for (int i = 0; i < 4; i++)
	{
		points[i] = glm::inverse(camera.m_view_matrix) * (points[i] * -1.0f);
	}
...
```
# Get the collided point
This is a step to get a collided point.
1. Find the distance from the plane and see if there is any intersection.
2. Calculate the intersection point.
3. Check if the intersection point is in the triangle.

This process is done in <code>findIntersecion</code> function. 
```
bool Laser::findIntersection(glm::vec3 src, glm::vec3 dst, std::vector<glm::vec3> planes)
{
	//Plane Normal Vector
	glm::vec3 plane_normal_vector = glm::normalize(glm::cross(planes[1] - planes[0], planes[2] - planes[0]));
	
	//Find Distance to a plane
	float dist1 = glm::dot(src - planes[0], plane_normal_vector);
	float dist2 = glm::dot(dst - planes[0], plane_normal_vector);
	glm::vec3 intersect_point;
	
	//if there is no intersection or parallel, it's false
	if ((dist1 * dist2) >= 0.0f || dist1 == dist2)
	{
		return false;
	}
	else
	{
		// Find point on the line that intersects with the plane
		intersect_point = src + (dst - src) * (-dist1 / (dist2 - dist1));
	}

	// Find if the interesection point lies inside the triangle by testing it against all edges
	glm::vec3 test_vector;
	test_vector = glm::cross(plane_normal_vector, planes[1] - planes[0]);
	if (glm::dot(test_vector, intersect_point - planes[0]) < 0.0f)
	{
		return false;
	}

	test_vector = glm::cross(plane_normal_vector, planes[2] - planes[1]);
	if (glm::dot(test_vector, intersect_point - planes[1]) < 0.0f)
	{
		return false;
	}

	test_vector = glm::cross(plane_normal_vector, planes[0] - planes[2]);
	if (glm::dot(test_vector, intersect_point - planes[2]) < 0.0f)
	{
		return false;
	}
	
	m_next_normal_vector = plane_normal_vector;
	m_next_intersect = intersect_point;
	return true;
}
```
All triangles will be checked until find the intersection point.
```
bool Laser::findNextLaserLine(glm::vec3 src, glm::vec3 dst, std::vector<Mesh> meshes)
{
	for (int m = 0; m < meshes.size(); m++)
	{
		for (int t = 0; t < meshes[m].m_indices.size() / 3; t++)
		{
			std::vector<glm::vec3> triangle =
			{
				meshes[m].m_vertices[meshes[m].m_indices[t * 3]].position,
				meshes[m].m_vertices[meshes[m].m_indices[t * 3 + 1]].position,
				meshes[m].m_vertices[meshes[m].m_indices[t * 3 + 2]].position
			};

			if (findIntersection(src, dst, triangle) == true)
			{
				printf("T1: %.2f, %.2f, %.2f\n", triangle[0].x, triangle[0].y, triangle[0].z);
				printf("T2: %.2f, %.2f, %.2f\n", triangle[1].x, triangle[1].y, triangle[1].z);
				printf("T3: %.2f, %.2f, %.2f\n", triangle[2].x, triangle[2].y, triangle[2].z);
				m_collided = true;
				return true;
			}
		}
	}

	printf("False Collided\n");
	m_collided = false;
	return false;
}
```
Output:

![image](https://github.com/vincentvason/opengl_game/assets/15789782/17922a42-ec34-41f4-9c9a-e907bfbe3890)
