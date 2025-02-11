## General

Current Version: 15

* In PlainText format, all numbers end with ;
* Bool = 1 byte, 0 = False, else True
* String: `int32;string`. Example: `4;asdf`

## Format

```
	Name			Size Plaintext		Version		Description

HEADER
	FormatType		char(UTF16)					Either B for binary or T for Plaintext
	Version			string			
	ModelID			string			>= 8, < 12			Guid in N format
	ModelID			ulong			[5-7]
	ModelPermissions	ulong			>= 6			Flags
	GeometryPermissions	ulong			>= 6			Flags
	LayerPermissions	ulong			>= 6			Flags
	CleanupTolerance	double			>= 13
	LayerCount		int32
	VertexCount		int32
	EdgeCount		int32
	EdgeLoopCount		int32
	PolylineCount		int32			>= 3
	FaceCount		int32
	VolumeCount		int32
	LinkedModelCount	int32			>= 2
	ProxyCount		int32			>= 4
	GeoRefCount		int32			>= 7
	ValueMappingCount	int32			>= 11
	NextUsabelId		ulong			>= 10			The next usable Id for BaseGeometies.
	
CONTENT

	ModelName		string
	IsVisible		bool


	Layers (# LayerCount)
	{
		ID		ulong
		ParentID	ulong (or empty when no parent exists)
		Name		string
		IsVisible	bool
		ColorR		byte
		ColorG		byte
		ColorB		byte
		ColorA		byte
		ColorFromParent	bool
	}

	Vertices (# VertexCount)
	{
		ID		ulong
		Name		string
		LayerID		ulong
		IsVisible	bool
		HasParent	bool			>= 5
		ParentModelID	ulong			[5-7] 			only when HasParent is not 0
		ParentModelID	string			>= 8 			Guid in N format, only when HasParent is not 0
		ParentGeometryIDulong			>= 5			only when HasParent is not 0
		ParentName	unlong			>= 5			only when HasParent is not 0
		PositionX	double
		PositionY	double
		PositionZ	double
		ColorR		byte
		ColorG		byte
		ColorB		byte
		ColorA		byte
		ColorFromParent	bool
	}
	
	Edges (# EdgeCount)
	{
		ID		ulong
		Name		string
		LayerID		ulong
		IsVisible	bool
		HasParent	bool			>= 5
		ParentModelID	ulong			[5-7] 			only when HasParent is not 0
		ParentModelID	string			>= 8 			Guid in N format, only when HasParent is not 0
		ParentGeometryIDulong			>= 5			only when HasParent is not 0
		ParentName	unlong			>= 5			only when HasParent is not 0
		Vertex1		ulong
		Vertex2		ulong
		ColorR		byte
		ColorG		byte
		ColorB		byte
		ColorA		byte
		ColorFromParent	bool
	}
	
	EdgeLoops (# EdgeLoopCount)
	{
		ID		ulong
		Name		string
		LayerID		ulong
		IsVisible	bool
		HasParent	bool			>= 5
		ParentModelID	ulong			[5-7] 			only when HasParent is not 0
		ParentModelID	string			>= 8 			Guid in N format, only when HasParent is not 0
		ParentGeometryID ulong			>= 5			only when HasParent is not 0
		ParentName	unlong			>= 5			only when HasParent is not 0
		BaseEdgeID  ulong			>= 16
		BaseEdgeOrientation byte	>= 16
		EdgeCount	int32
		EdgeIDs[]	ulong (# EdgeCount)
		ColorR		byte
		ColorG		byte
		ColorB		byte
		ColorA		byte
		ColorFromParent	bool
	}

	Polylines (# PolylineCount)
	{
		ID		ulong
		Name		string
		LayerID		ulong
		IsVisible	bool
		HasParent	bool			>= 5
		ParentModelID	ulong			[5-7] 			only when HasParent is not 0
		ParentModelID	string			>= 8 			Guid in N format, only when HasParent is not 0
		ParentGeometryID ulong			>= 5			only when HasParent is not 0
		ParentName	unlong			>= 5			only when HasParent is not 0
		EdgeCount	int32
		EdgeIDs[]	ulong (# EdgeCount)
		ColorR		byte
		ColorG		byte
		ColorB		byte
		ColorA		byte
		ColorFromParent	bool
	}
	
	Faces (# FaceCount)
	{
		ID		ulong
		Name		string
		LayerID		ulong
		IsVisible	bool
		HasParent	bool			>= 5
		ParentModelID	ulong			[5-7] 			only when HasParent is not 0
		ParentModelID	string			>= 8 			Guid in N format, only when HasParent is not 0
		ParentGeometryID ulong			>= 5			only when HasParent is not 0
		ParentName	unlong			>= 5			only when HasParent is not 0
		BoundaryID	ulong
		BaseEdgeID  ulong			only in 15
		HoleCount	int32
		HoleIDs[]	ulong (# HoleCount)
		Orientation	byte
		ColorR		byte
		ColorG		byte
		ColorB		byte
		ColorA		byte
		ColorFromParent	bool
	}
	
	Volumes (# VolumeCount)
	{
		ID		ulong
		Name		string
		LayerID		ulong
		IsVisible	bool
		HasParent	bool			>= 5
		ParentModelID	ulong			[5-7] 			only when HasParent is not 0
		ParentModelID	string			>= 8 			Guid in N format, only when HasParent is not 0
		ParentGeometryIDulong			>= 5			only when HasParent is not 0
		ParentName	unlong			>= 5			only when HasParent is not 0
		FaceCount	int32
		FaceIDs[]	ulong (# FaceCount)
		ColorR		byte
		ColorG		byte
		ColorB		byte
		ColorA		byte
		ColorFromParent	bool
	}

	ProxyGeometry
	{
		ID		ulong
		Name		string
		LayerID		ulong
		IsVisible	bool
		HasParent	bool			>= 5
		ParentModelID	ulong			[5-7] 			only when HasParent is not 0
		ParentModelID	string			>= 8 			Guid in N format, only when HasParent is not 0
		ParentGeometryIDulong			>= 5			only when HasParent is not 0
		ParentName	unlong			>= 5			only when HasParent is not 0
		VertexID	ulong
		SizeX		double
		SizeY		double
		SizeZ		double
		PositionCount	int32
		(# PositionCount) { 
			PosX	double
			PosY	double
			PosZ	double
		}
		NormalCount	int32
		(# NormalCount) {
			NormalX	double
			NormalY	double
			NormalZ	double
		}
		IndicesCount	int32
		Index[]		int32 (#IndicesCount)
		ColorR		byte
		ColorG		byte
		ColorB		byte
		ColorA		byte
		ColorFromParent	bool
	}

	GeoReferences (# GeoRefCount)
	{
		VertexID	ulong
		ReferencePosX	double
		ReferencePosY	double
		ReferencePosZ	double
	}

	ValueMappings (# ValueMappingCount)			>= 11
	{
		ValueMappingLocalId		long			>= 11
	}

	ActiveValueMappingLocalId	long			>= 11

	Linked Models (# LinkedModelCount)
	{
		Path		string						<  12 	Path relative to current file
		FileId		int32						>= 12	Resource file Id of the linked file
	}
```