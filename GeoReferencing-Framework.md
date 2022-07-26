Georeferencing now uses the WGS84 reference system, commonly known as latitude/longitude.
Therefore, one georeference is given as:
* **x** - longitude in degrees [-180, 180]
* **y** - latitude in degrees [-90, 90]
* **z** - height in meters (relative to the reference ellipsoid, see [here](https://www.esri.com/news/arcuser/0703/geoid1of3.html) for more information)

## Buildings (simgeo)

Although georeferences are registered in the GeometryViewer, this page will mostly document how these references are used to determine the final position of every vertex in a building.

**Requirements:** At least 3 different georeferences are needed and they must not be collinear in object and WGS84 space. Furthermore, they must not lie in a plane perpendicular to the tangent plane of the reference ellipsoid of one of the references, i.e. they should span a plane which is ideally parallel to the tangent plane (have roughly the same height values). Finally, there should be a triple which is as orthogonal as possible in object and WGS space.

Transforming a geometry model into a common world space based on its georeferences consists of 2 steps:
1. Interpolate and extrapolate WGS84 coordinates for all vertices in the geometry model which are not referenced. 
2. Transform WGS84 coordinates to their Cartesian space (see [here](https://gssc.esa.int/navipedia/index.php/Ellipsoidal_and_Cartesian_Coordinates_Conversion)).

**ad 1.)** Since WGS84 coordinates are embedded in a non-linear space (ellipsoidal coordinates) they cannot be interpolated linearly. Instead, from the 3 locally "best" references, 1 center and 2 almost orthogonal directions in object and WGS space are computed. Then, the azimuths of both directions are computed using an iterative solution for Vincenty's indirect problem. For each vertex without reference, the direction vector from the reference origin to the vertex position in object space is computed and the signed angles between it and the 2 reference directions are measured. Using these angles the azimuths of the reference directions are interpolated/extrapolated and the final WGS84 coordinates are obtained by running an iterative solution for Vincenty's direct problem with the interpolated azimuth and the distance in meters given in object space. Vertices directly above/below each other are ensured to have the same latitude/longitude coordinates and only differ in height.
The locally "best" georeferences are characterized by the following properties:
* The origin is set to be the closest georeference (in object space) to the currently interpolated vertex.
* The endpoint of the first axis is chosen to be the farthest georeference compared to the origin.
* The endpoint of the second axis is chosen to maximize the area spanned by the triangle.

**ad 2.)** This is quite simple since it involves just the transformation of ellipsoidal coordinates into a Cartesian coordinate system (similar to spherical coordinates) - WGS world space. This Cartesian coordinate system is centered at the middle of the earth and 1 unit corresponds to 1 meter.

Additional to that, all vertices are offsetted by a representative center (e.g. first vertex position in WGS world space) to increase accuracy for floating point numbers.


## GeoMaps (gmdxf)

GeoMaps contain georeferences associated to normalized image coordinates.
Rendering of maps requires generation of a base mesh which is orthogonal in WGS space and aligned with the most horizontal georeference direction in texture space. 
For each vertex, WGS coordinates have to be interpolated from the given set of image georeferences. This is done via Thin-Plate-Spline interpolation using a 2D position space (long/lat) and a 2D value space (texture coordinates). Maps are placed at a unique height relative to the geoid which cooresponds to the height of the center georeference.

