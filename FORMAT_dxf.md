### Content

- [General Remarks about the DXF format and its usage in SIMULTAN](#general-remarks-about-the-dxf-format-and-its-usage-in-simultan)
  - [Sections](#sections)
  - [Version Section](#version-section)
- [Special Types](#special-types)
    - [Multi-line Strings](#multi-line-strings)
    - [Arrays](#arrays)
    - [Nested Lists](#nested-lists)
    - [Entity Sequence](#entity-sequence)
    - [Complex Entity](#complex-entity)
  - [DXF Data Types](#dxf-data-types)
    - [SimID](#simid)
    - [Color](#color)
    - [Quaternion](#quaternion)
    - [DateTime](#datetime)
    - [CultureInfo](#cultureinfo)
- [Old](#old)
        - [Table of Contents](#table-of-contents)
    - [DXF File Structure](#dxf-file-structure)
      - [Lists within Objects](#lists-within-objects)
    - [General Codes: \[-11, 1000\]](#general-codes--11-1000)
    - [Type-Specific Codes](#type-specific-codes)

# General Remarks about the DXF format and its usage in SIMULTAN

The DXF file format produces human readable files with Unicode encoding. The file consists of code – value pairs. The code carries the semantics, the value – the specific data. In the example below, the code `0` signifies the beginning of an object, the value `PARAMETER` gives the type of the object.

```
0
PARAMETER
```

If the parser encounters an unfamiliar code, it is ignored. If the value of a familiar code cannot be parsed to the expected type, it is replaced by a default value. This makes the DXF file format both robust and backward compatible.

## Sections

A section is a special type of entity which only contains other entities. It always starts with the entity start code "0" (`ENTITY_START`) with value "SECTION", followed by code "2" (`ENTITY_NAME`) with the name of the section.
After that, the entities in this section are contained. The end of the section is marked with a section end entity with code "0" (`ENTITY_START`) with value "ENDSEC".

<details>
<summary>Example</summary>

```
0
SECTION
2
VERSION_SECTION
<!-- Items here -->
0
ENDSEC
```
</details>

## <a name="version-section">Version Section</a>

If present, the first section in a file is a version section with name `VERSION_SECTION`. The section contains a single entity `FILE_VERSION` with an entry `10` and the version number as value.

<details>
  <summary>Example</summary>

```
0
SECTION
2
VERSION_SECTION
0
FILE_VERSION
10
<!-- Version Number -->
0
ENDSEC
```

</details>

# Special Types

### <a name="string-multiline">Multi-line Strings</a>

Strings with linebreaks are stored in a single line by replacing the linebreak with `[NewLine]`.

Example Text for Additional Info (1121):

```
Text
with
new
line
```

is serialized to

```
1121
Text[NewLine]with[NewLine]new[NewLine]line
```

### <a name="arrays">Arrays</a>

Arrays are not specifically marked in the DXF structure. They consist of a user-defined start code where the value contains the number of items.
Each item is then serialized separately.

Example: A list of strings as column header names (1116), `{a,b,c}`, could be serialized as

```
1116
3
910
a
910
b
910
c
```

### <a name="nlists">Nested Lists</a>

Also called List of Lists. Nested Lists consist of a user-defined entry which contains the number of lists. Items are then serialized separately, with a user-defined list-continue code stating whether the current list ends 
(-1: `LIST_END`) or continues (1: `LIST_CONTINUE`).

Example: The nested list {{a,b,c},{d,e}} of strings for the column header names (1116) could be serialized as

```
1116
2
910
a
920
1
910
b
920
1
910
c
920
-1
910
d
920
1
910
e
920
-1
```

### Entity Sequence

A list that contains further entities. Consists of a user-defined code which states the number of elements in the list. Then a list start entity with key 0 (`ENTITY_START`) with value `ENTSEQ` follows. 
After the start tag all items in the collection are serialized. Usually, the items will be [Complex Entities](#complex-entity). The end of the list is marked by the two entities `0; SEQEND` followed by `0; ENTCTN`.

Example: A nested list of two empty child component entities (`1407`) could be serialized as:

```
1407
2
0
ENTSEQ
0
COMPONENT
0
SEQEND
0
COMPONENT
0
SEQEND
0
SEQEND
0
ENTCTN
```

Due to performance reasons, empty lists only write the start tag, but not the three entity start entries. Example of the same list as above, but with 0 elements:

```
1407
0
```

### Complex Entity

Complex Entities are entities which contain other entities. For example, SimComponents contain other SimComponents, as well as SimParameters and other entities.

Complex Entities are serialized like regular entities, but are followed by an additional entity with key 0 (`ENTITY_START`) and value (`SEQEND`).

Example: The complex entity component could be serialized as

```
0
COMPONENT
0
SEQEND
```

## DXF Data Types

### <a name="simid">SimID</a>

A SimID consists of a global Id (`ENTITY_GLOBAL_ID`, 899) and a local Id (`ENTITY_LOCAL_ID`, 900). The default value for the global Id is the Empty GUID `00000000-0000-0000-0000-000000000000`. The default value for the local Id `0`.
When a Id belongs to the same project the containing file belongs to, the global Id may contain an Empty GUID (see default) instead of the actual project Id. Parsers have to treat an empty GUID exactly the same as the project's GUID.

_Remarks_: Before Version 4, each type (Component, Parameter, Table, ...) had it's own Id system. Starting with Version 6, all of them use a combined system. The Version 4-6 are intermediate version where some object were already translated and some others were work in progress. When importing old projects, ids have to be translated to ensure that each object gets a unique Id. The default implementation uses the following translation rules:

 * Components in Version <= 8 receive new Ids starting from `1`. `0` is not used and kept free for the empty Id. A maximum of `1073741824` (`2^30`) Components is expected.
 * ValueFields in Version <= 5 receive new Ids starting from `1074741824` (2^30 + 1M) in the order they are encountered. A maximum of 1M ValueFields is expected. Note, that also references to ValueFields inside Parameters have to be updated.
 * Calculations in Version <= 4 receive new Ids starting from `1075741824` (2^30 + 2M) in the order they are encountered. A maximum of 1M Calculations is expected.
 * Parameters in Version <= 4 receive new Ids starting from `1076741824` (2^30 + 3M) in the order they are encountered. A maximum of 1M Parameters is expected. Note, that also references inside Calculations have to be updated.
* Instances in Version <= 8 receive new Ids starting from `1077741824` (2^30 + 4M) in the order they are encountered. A maximum of `1073741824` (`2^30`) Instances is expected.

### <a name="color">Color</a>

Colors are serialized in hexadecimal ARGB format (`#AARRGGBB`).

### <a name="quaternion">Quaternion</a>

Quaternions are serialized by concatenating their components separated by a `,`. Example: The quaternion with x = 3, y = 4, z = 5, w = 6 will be serialized as `3,4,5,6`. The identity quaternion is serialized as `Identity`.

This implementation matches the default `ToString`/`Parse` methods of the `System.Window.Media.Media3D.Quaternion` struct with an InvariantCulture.

### <a name="datetime">DateTime</a>

DateTimes are always serialized in UTC Ticks stored as int64. See the [Microsoft Docs](https://docs.microsoft.com/en-us/dotnet/api/system.datetime.ticks?view=netframework-4.7.2#remarks) for the the exact definition of Ticks.

### <a name="cultureinfo">CultureInfo</a>

CultureInfo are serialized as their country code. See the [Microsoft Docs](https://learn.microsoft.com/en-us/dotnet/api/system.globalization.cultureinfo.name?view=netframework-4.7.2).

# Old


##### Table of Contents  
[File Structure](#structure)     
[General Codes](#general)  
[Type-Specifc Codes](#type)

<a name="structure"/>

### DXF File Structure

Each file is organized in sections and has an EOF marker.

```
0                         | CODE:  object start <-- the ASSET SECTION starts here
SECTION                   | VALUE: reserved keyword for type "Section"
2                         | CODE:  object name
ASSETS                    | VALUE: reserved keyowrd for the asset section
....                      | ... content of the asset section ...
0                         | CODE:  object start <-- the asset section ends here
ENDSEC                    | VALUE: reserved keyword for type "End of Section"
```
```
0                         | CODE:  object start <-- the ENTITY SECTION starts here
SECTION                   | 
2                         |
ENTITIES                  |
...                       | ... content of the entity section (components) ...
0                         | CODE:  object start <-- the entity section ends here
ENDSEC                    | VALUE: reserved keyword for type "End of Section"
```
```
0                         | CODE:  object start
EOF                       | VALUE: reserved keyword for type "End of File"
```
#### Lists within Objects

Objects can contain two types of lists – simple and complex. Simple lists contain *implicit objects*. The example below shows a simple list of 3d points within an object. The parser of type **GeometricRelationship** has to know that the objects in the list have 3 entries each. In contrast to all other code-value pairs, the sequence of codes is relevant - in this case it has to be `910`, `920`, `930` for each entry.

```
0                        | CODE:  object start <-- the OBJECT starts here
GEOM_RELATIONSHIP        | VALUE: object of type GeometricRelationship
...                      |
1623                     | CODE:  number of entries in a geometric path
2                        | VALUE: two entries
910                      | CODE:  x-coordinate <-- start of FIRST ENTRY
2.56                     | VALUE: value of the x-coordinate
920                      | CODE:  y-coordinate
3.5                      | VALUE: value of the y-coordinate
930                      | CODE:  z-coordinate <-- end of FIRST ENTRY
0.01                     | VALUE: value of the z-coordinate
910                      | CODE:  x-coordinate <-- start of SECOND ENTRY
4.56                     |
920                      |
3.5                      |
930                      | CODE:  z-coordinate <-- end of SECOND ENTRY
0.01                     | VALUE: value of the z-coordinate
1650                     | CODE:  some other code...
...                      |
0                        | CODE:  object start <-- the NEXT OBJECT starts here
GEOM_RELATIONSHIP        | VALUE: object of type GeometricRelationship
```

A complex list consists of *explicit objects*. The example below shows the list of sub-components within a component object.

```
0                        | CODE:  object start <-- the component starts here
COMPONENT                | VALUE: the object is of type Component
...                      | ... some component content ....
1407                     | CODE:  number of sub-components
3                        | VALUE: 3 sub-components
0                        | CODE:  object start <-- a LIST starts here
ENTSEQ                   | VALUE: reserved keyword for "Sequence Start"
0                        | CODE:  object start <-- the FIRST sub-component starts here
COMPONENT                | VALUE: the object is of type Component
...                      |
0                        | CODE:  object start <-- the SECOND sub-component starts here
COMPONENT                | VALUE: the object is of type Component
...                      |
0                        | CODE:  object start <-- the THIRD sub-component starts here
COMPONENT                | VALUE: the object is of type Component
...                      |
0                        | CODE:  object start <-- the LIST ends here
SEQEND                   | VALUE: reserved keyword for "End of Sequence"
0                        | CODE:  object start <-- the original component continues here
ENTCTN                   | VALUE: reserved keyword for "Entity continues"
...                      | ... some more component content ....
```

<a name="general"/>

### General Codes: [-11, 1000]

These codes can be used in all types without restrictions.

```diff
   code                          type            semantics
   ______________________________________________________________________
-  -11                                           invalid                .
-  <anything>                    any                                    .
+  0                                             object start           .
+  SECTION                       string const                           .
-  0                                                                    .
-  SECTION                                                              .
-  2                                             object name            .
-  ASSETS                        string const                           .
+  100                                           qualified class name   .
+  ParameterStructure.Component  string                                 .
-  900                                           object id              .
-  6784                          long                                   .
+  901                                           number of elements in  .
+  3                             int             a simple list          .
-  902                                           time stamp             .
-  07/09/2018 04:10:47           DateTime                               .
+  903                                           id of referenced object.
+  405                           long                                   .
-  904                                           string key             .
-  Schicht_02                    string                                 .
+  909                                           string value           .
+  some string                   string                                 .
-  910                                           x coordinate value of  .
-  2.3489                        number          context specific type  .
+  920                                           y coordinate value     .
+  23489                         number          context specific type  .
-  930                                           z coordinate value of  .
-  2.3489                        number          context specific type  .
+  940                                           w coordinate value of  .
+  1.0                           number          context specific type  .
-  950                                           5th coordinate value of.
-  45.8                          number          context specific type  .
+  960                                           6th coordinate value of.
+  45.8                          number          context specific type  .
-  970                                           7th coordinate value of.
-  45.8                          number          context specific type  .
+  980                                           8th coordinate value of.
+  45.8                          number          context specific type  .
-  990                                           9th coordinate value of.
-  45.8                          number          context specific type  .
+  1000                                          10th coordin. value of .
+  45.8                          number          context specific type  .
```


<a name="type"/>

### Type-Specific Codes

The codes are grouped in the following sections:
```
[ 1001 -  1100]: Parameter                          (*.padxf)
[ 1101 -  1300]: MultiValue                         (*.mvdxf)
[ 1301 -  1400]: Calculation                        (saved only within components)
[ 1401 -  1500]: Component                          (*.codxf)
    [ 1421 -  1430]: Component -> AccessTracker
    [ 1431 -  1440]: Component -> AccessProfile
    [ 1451 -  1460]: TypedComponent
[ 1501 -  1600]: FlowNetwork                        (saved in the component file)
[ 1601 -  1700]: GeometicRelationship               (saved only within components)
[ 1701 -  1800]: Mapping2Component                  (saved only within components)
[ 5001 -  5050]: Important Parameter Visualisations (saved only within components)
[ 6001 -  7000]: Excel Mapping                      (*.etdxf)
[ 7001 -  8000]: Assets                             (saved in the component file)
[ 8001 -  9000]: ChatItmes                          (saved only within components)
[ 9001 - 10000]: Users                              (*.simuser?)
[20001 - 21000]: HierarchicalProjects               (*metadxf)
```