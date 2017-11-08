%META:TOPICINFO{author="SidVisser" date="1463742690" format="1.1"
version="1.8"}% %META:TOPICPARENT{name="TorusUserManual"}%

# Triangle meshes

With the inclusion of the **`triangle_mesh_mod`** module, TORUS' default
geometry structure—based on cells aligned to the octal grid—can be
extended to include arbitrary geometries in the form of triangle meshes.
Because of their versatility and simplicity, triangle meshes are the
golden standard in the computer graphics communities, making them a
powerful addition to TORUS.

## Basics

In its simplest form, a triangle mesh consist of two components:

  - a collection of points in space, called *vertices*, and
  - a collection of triplets of vertex-IDs, such that each triplet
    represents a *triangle* or *face*.

It is conventional that, for each triplet, the vertices are listed in
counter-clockwise order with respect to the surface normal. In the case
of orientable objects, the normal vector is directed outwards of the
object.

Triangle meshes are easily refined locally, so that relevant parts can
be represented in more detail than less relevant parts.

### Surface normals

Although the shape and volume of the object can be represented in
arbitrary accuracy, its surface will remain non-smooth due to its
piecewise nature. This can be problematic when computing the reflection
or refraction of light hitting the surface: these effects will appear in
a discretized manner. By assigning a normal vector to each vertex of a
triangle, the normal vector at any point on the surface can be obtained
via interpolation of these three normal vectors. Therefore, the triangle
mesh object is expanded with

  - a collection of normal vectors, and
  - a collection of triplets, one for each triangle, that lists the
    index of the normal vector at the corresponding vertex.

### Generation

Meshes are typically generated via either

  - modeling software in which the user 'draws' objects using various
    tools, e.g. [Blender](http://www.blender.org) or
    [Maya](http://www.autodesk.com/products/maya/),
  - automated, based on supplied image or video data.

Triangles meshes quickly grow in size as the level of detail or number
of objects increases and, as such, it is fairly common to encounter
meshes of 100k-1M triangles.

Due to its popularity, many file formats exist for storing and exporting
the models. The **`triangle_mesh_mod`** in TORUS is designed around the
Wavefront \*.obj file, which is a simple, text-based file format that is
widely supported.

tip When exporting meshes from Blender to \*.obj files, be sure to check
that the coordinate system, surface normals and materials are all set
appropriately.

## Usage in TORUS

When reading a triangle mesh into TORUS, it is processed in various ways
that rely on certain assumptions. We discuss each of the steps and
assumptions

### Naming and material

A single \*.obj file can contain multiple objects, which are all read
during the read-phase. For each object found, a `triangleMesh` object is
added to an array. The following properties are extracted for each
object:

  - given name/label of the object,
  - name/identifier of the material of which the object is made; this
    should be identical to the name/identifier given to a material,
  - node/vertex position in x,y,z,
  - 3 vertex IDs for each triangle,
  - normal vectors in x,y,z,
  - 3 normal IDs for each triangle.

### Topology

#### Open or closed

As part of the preprocessing, a simple test is performed to check the
integrity and topology of the mesh. The test checks if the surface has
no edges/borders and whether the triangle normals are oriented
consistently; if yes, the object is called *closed*, otherwise *open*.

warning Bear in mind that the mesh is generally **not** tested for:

  - self-intersections or self-tangency of objects
  - degenerate triangles
  - degenerate volumes
  - if the object orientation (inside/outside) matches with the
    direction of the normal vectors

tip Generically, closed objects have a well-defined interior and are
therefore the preferred type to work with. Open objects can also be
used, but require more know-how of the underlying code.

#### Inside or outside

Determining whether a point is inside or outside a given object is
essential for resolving the material's optical properties at that point.

Since closed objects have a well-defined set of interior points, it can
be tested unambiguously whether a given point belongs to this set or
not. The test is carried out as follows:

  - choose a ray (i.e. semi-infinite line) starting at the given point
    and with arbitrary direction,
  - count the number of intersections of this ray with the triangle
    mesh,
  - an *odd* number of intersections implies the point is *inside* the
    mesh,
  - no or an *even* number of intersections implies the point is
    *outside* the mesh.

Instead of choosing an arbitrary direction for each test ray, we fix all
directions along the positive z-axis.

If the testing direction is fixed, the test can also be used to obtain
consistent results for open objects without any modification. This is
the current implementation in TORUS.

### Intersecting objects

Whenever one point belongs to the interior of multiple objects—as is the
case when objects intersect—the first positively tested object is used.

## Implementation details

## Known issues

  - entering/exiting via seam or edge
  - triangles aligned with octal cells

\-- Main.SidVisser - 06 May 2016
