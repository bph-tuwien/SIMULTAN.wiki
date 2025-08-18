### Content

- [Info](#info)
- [Entities](#entities)
  - [SimMultiValueBigTable](#simmultivaluebigtable)
    - [Example](#example)
  - [SimMultiValueField3D](#simmultivaluefield3d)
    - [Example](#example-1)
  - [SimMultiValueFunction](#simmultivaluefunction)
    - [Example](#example-2)
- [Enumerations](#enumerations)
    - [SimMultiValueType](#simmultivaluetype)

# Info

MVDXF files store SimMultiValues. The file consists of two sections:

* Version Section\
  see [DXF Documentation - Version Section](FORMAT_dxf#version-section)
* Entity Section\
  Contains the SimMultiValues, see [Entities](#entities)

# Entities

## SimMultiValueBigTable

* 0 (`ENTITY_START`, type = string)\
  Value: `BIG_TABLE`
* 100 (`ENTITY_CLASS_NAME`, type = string)\
  Value: `SIMULTAN.Data.MultiValues.SimMultiValueBigTable`
* 900 (`ENTITY_LOCAL_ID`, type = int64)\
  see [SimId](FORMAT_dxf#simid)
* 1101 (`MV_TYPE`, type=int32/enum)\
  Value: 2, see [SimMultiValueType](#SimMultiValueType)
* 1103 (`MV_NAME`, type=string)\
  Value: See `SimMultiValueBigTable.Name`
* 1102 (`MV_CANINTERPOLATE`, type=bool)\
  Value: See `SimMultiValueBigTable.CanInterpolate`
* 1104 (`MV_UNIT_X`, type=string)\
  Value: See `SimMultiValueBigTable.UnitX`
* 1105 (`MV_UNIT_Y`, type=string)\
  Value: See `SimMultiValueBigTable.UnitY`
* 1106 (`MV_UNIT_Z`, type=string)\
  Value: See `SimMultiValueBigTable.UnitZ`
* 1116 (`MV_COL_NAMES`, [int32/array](FORMAT_dxf#arrays))\
  Value: Column Header Array Count, See `SimMultiValueBigTable.ColumnHeaders`
  * 909 (`STRING_VALUE`, type=string)\
    Value: See `SimMultiValueBigTableHeader.Name`
    *Remark*: In older version 909 and 910 were used interchangeably
* 1117 (`MV_COL_UNITS`, [int32/array](FORMAT_dxf#arrays))\
  Value: Column Header Array Count, See `SimMultiValueBigTable.ColumnHeaders`
  * 909 (`STRING_VALUE`, type=string)\
    Value: See `SimMultiValueBigTableHeader.Unit`
    *Remark*: In older version 909 and 910 were used interchangeably
* 1120 (`MV_ROW_NAMES`, [int32/array](FORMAT_dxf#arrays))\
  Value: Row Header Array Count, See `SimMultiValueBigTable.RowHeaders`
  * 909 (`STRING_VALUE`, type=string)\
    Value: See `SimMultiValueBigTableHeader.Name`
    *Remark*: In older version 909 and 910 were used interchangeably
* 1123 (`MV_ROW_UNITS`, [int32/array](FORMAT_dxf#arrays))\
  Value: Row Header Array Count, See `SimMultiValueBigTable.RowHeaders`
  * 909 (`STRING_VALUE`, type=string)\
    Value: See `SimMultiValueBigTableHeader.Unit`
    *Remark*: In older version 909 and 910 were used interchangeably
* 1119 (`DATA_ROW_COUNT`, int32)\
  Value: Number of rows in the table data
* 901 (`DATA_COLUMN_COUNT`, int32)\
  Value: Number of columns in the table data
* 1122 (`MV_DATA`, string/int32-list)\
  Value: List of values in a row, separated by `;` (`DELIMITER_WITHIN_ENTRY`).\
  Each entry starts with a type identifier character (except for NULL values). The following formats are used
  * `d`: Double in F8 format
  * `n`: 32-bit Integer
  * `u`: Unsigned 32-bit Integer (starting from Version 30)
  * `l`: 64-bit Integer (starting from Version 30)
  * `m`: Unsigned 64-bit Integer (starting from Version 30)
  * `s`: Escaped string. Linebreaks are replaced with `\n`, `;` is replaced with `\;` and `\` is replaced with `\\`.
  * `b`: Boolean. `1` means True, `0` means False
  
  Repeats `DATA_ROW_COUNT` number of times.
* 1121: (`ADDITIONAL_INFO`, [string/multiline](FORMAT_dxf#string-multiline))\
  Value: See `SimMultiValueBigTableHeader.AdditionalInfo`

<details>
  <summary>
  <img align=top  src="./icons/version_hint.png" />
  Before Version 18, 1122 (MV_DATA) contained double values
  </summary>

  Before Version 18, 1122 (`MV_DATA`) contained double values (F8 format) in a row, separated by `_|_` (`DELIMITER_WITHIN_ENTRY`).
</details>

### Example

<details>
  <summary>Click to Expand</summary>

```
0
BIG_TABLE
100
SIMULTAN.Data.MultiValues.SimMultiValueBigTable
899
00000000-0000-0000-0000-000000000000
900
99
1101
2
1103
table name
1102
1
1104
unit column
1105
unit row
1106
-
1116
2
909
column header 1
909
column header 2
1117
2
909
column unit 1
909
column unit 2
1120
3
909
row header 1
909
row header 2
909
row header 3
1123
3
909
row unit 1
909
row unit 2
909
row unit 3
1119
3
901
2
1122
1.00000000_|_2.00000000
1122
3.00000000_|_4.00000000
1122
5.00000000_|_6.00000000
1121
Additional Text[NewLine]With New Line

```
</details>

## SimMultiValueField3D

* 0 (`ENTITY_START`, type = string)\
  Value: `VALUE_FIELD`
* 100 (`ENTITY_CLASS_NAME`, type = string)\
  Value: `SIMULTAN.Data.MultiValues.SimMultiValueField3D`
* 900 (`ENTITY_LOCAL_ID`, type = int64)\
  see [SimId](FORMAT_dxf#simid)
* 1101 (`MV_TYPE`, type=int32/enum)\
  Value: 1, see [SimMultiValueType](#SimMultiValueType)
* 1103 (`MV_NAME`, type=string)\
  Value: See `SimMultiValueField3D.Name`
* 1102 (`MV_CANINTERPOLATE`, type=bool)\
  Value: See `SimMultiValueField3D.CanInterpolate`
* 1104 (`MV_UNIT_X`, type=string)\
  Value: See `SimMultiValueField3D.UnitX`
* 1105 (`MV_UNIT_Y`, type=string)\
  Value: See `SimMultiValueField3D.UnitY`
* 1106 (`MV_UNIT_Z`, type=string)\
  Value: See `SimMultiValueField3D.UnitZ`
* 1107 (`MV_NRX`, type=int32)\
  Value: Number of entries along X-Axis
* 1110 (`MV_NRY`, type=int32)\
  Value: Number of entries along Y-Axis
* 1113 (`MV_NRZ`, type=int32)\
  Value: Number of entries along Z-Axis
* 1116 (`MV_XAXIS`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Number of entries along X-Axis, See `SimMultiValueField3D.XAxis`
  * 910 (`X_VALUE`, type=double)\
    See `SimMultiValueField3D.XAxis`
* 1117 (`MV_YAXIS`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Number of entries along Y-Axis, See `SimMultiValueField3D.YAxis`
  * 910 (`X_VALUE`, type=double)\
    See `SimMultiValueField3D.YAxis`
* 1118 (`MV_ZAXIS`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Number of entries along Z-Axis, See `SimMultiValueField3D.ZAxis`
  * 910 (`X_VALUE`, type=double)\
    See `SimMultiValueField3D.ZAxis`
* 1119 (`MVDATA_ROW_COUNT`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Number of data entries, See `SimMultiValueField3D.Field`
  * 910 (`X_VALUE`, type=double)\
    Value: Index along the X-Axis. Only the integer part of the number is used.
  * 920 (`Y_VALUE`, type=double)\
    Value: Index along the Y-Axis. Only the integer part of the number is used.
  * 930 (`Z_VALUE`, type=double)\
    Value: Index along the Z-Axis. Only the integer part of the number is used.
  * 940 (`W_VALUE`, type=double)\
    Value: The data value at the location described by the previous three elements.

### Example

<details>
  <summary>Click to Expand</summary>

```
0
VALUE_FIELD
100
SIMULTAN.Data.MultiValues.SimMultiValueField3D
899
98478ed1-d3f4-4873-95b6-412e5e23aac5
900
101
1101
1
1103
field name
1102
1
1104
unit X
1105
unit Y
1106
unit Z
1107
4
1110
2
1113
3
1116
4
910
0.10000000
910
0.20000000
910
0.40000000
910
0.50000000
1117
2
910
1.10000000
910
4.40000000
1118
3
910
-1.50000000
910
-1.20000000
910
-1.10000000
1119
24
910
0.00000000
920
0.00000000
930
0.00000000
940
1.00000000
910
1.00000000
920
0.00000000
930
0.00000000
940
1.50000000
910
2.00000000
920
0.00000000
930
0.00000000
940
2.00000000
910
3.00000000
920
0.00000000
930
0.00000000
940
2.50000000
910
0.00000000
920
1.00000000
930
0.00000000
940
3.00000000
910
1.00000000
920
1.00000000
930
0.00000000
940
3.50000000
910
2.00000000
920
1.00000000
930
0.00000000
940
4.00000000
910
3.00000000
920
1.00000000
930
0.00000000
940
4.50000000
910
0.00000000
920
0.00000000
930
1.00000000
940
5.00000000
910
1.00000000
920
0.00000000
930
1.00000000
940
5.50000000
910
2.00000000
920
0.00000000
930
1.00000000
940
6.00000000
910
3.00000000
920
0.00000000
930
1.00000000
940
6.50000000
910
0.00000000
920
1.00000000
930
1.00000000
940
7.00000000
910
1.00000000
920
1.00000000
930
1.00000000
940
7.50000000
910
2.00000000
920
1.00000000
930
1.00000000
940
8.00000000
910
3.00000000
920
1.00000000
930
1.00000000
940
8.50000000
910
0.00000000
920
0.00000000
930
2.00000000
940
9.00000000
910
1.00000000
920
0.00000000
930
2.00000000
940
9.50000000
910
2.00000000
920
0.00000000
930
2.00000000
940
10.00000000
910
3.00000000
920
0.00000000
930
2.00000000
940
10.50000000
910
0.00000000
920
1.00000000
930
2.00000000
940
11.00000000
910
1.00000000
920
1.00000000
930
2.00000000
940
11.50000000
910
2.00000000
920
1.00000000
930
2.00000000
940
12.00000000
910
3.00000000
920
1.00000000
930
2.00000000
940
12.50000000

```
</details>





## SimMultiValueFunction

* 0 (`ENTITY_START`, type = string)\
  Value: `FUNCTION_FIELD`
* 100 (`ENTITY_CLASS_NAME`, type = string)\
  Value: `SIMULTAN.Data.MultiValues.SimMultiValueFunction`
* 900 (`ENTITY_LOCAL_ID`, type = int64)\
  see [SimId](FORMAT_dxf#simid)
* 1101 (`MV_TYPE`, type=int32/enum)\
  Value: 2, see [SimMultiValueType](#SimMultiValueType)
* 1103 (`MV_NAME`, type=string)\
  Value: See `SimMultiValueFunction.Name`
* 1102 (`MV_CANINTERPOLATE`, type=bool)\
  Value: See `SimMultiValueFunction.CanInterpolate`
* 1104 (`MV_UNIT_X`, type=string)\
  Value: See `SimMultiValueFunction.UnitX`
* 1105 (`MV_UNIT_Y`, type=string)\
  Value: See `SimMultiValueFunction.UnitY`
* 1106 (`MV_UNIT_Z`, type=string)\
  Value: See `SimMultiValueFunction.UnitZ`
* 1108 (`MV_MIN_X`, type=double)\
  Value: see `SimMultiValueFunction.Range`
* 1109 (`MV_MAX_X`, type=double)\
  Value: see `SimMultiValueFunction.Range`
* 1111 (`MV_MIN_Y`, type=double)\
  Value: see `SimMultiValueFunction.Range`
* 1112 (`MV_MAX_Y`, type=double)\
  Value: see `SimMultiValueFunction.Range`
* 1114 (`MV_MIN_Z`, type=double)\
  Value: see `SimMultiValueFunction.Range`
* 1115 (`MV_MAX_Z`, type=double)\
  Value: see `SimMultiValueFunction.Range`
* 1118 (`MV_ZAXIS`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Number of data entries, See `SimMultiValueField3D.ZAxis`
  * 910 (`X_VALUE`, type=double)\
    Value: The entries on the z-Axis. See `SimMultiValueField3D.ZAxis`
* 1119 (`MVDATA_ROW_COUNT`, type=[int32/nested lists](FORMAT_dxf#nlists))\
  Value: Number of graphs, See `SimMultiValueField3D.Graphs`
  * 910 (`X_VALUE`, type=double)\
    Value: X-Coordinate of the graph point, See `SimMultiValueFunctionGraph.Points`
  * 920 (`Y_VALUE`, type=double)\
    Value: Y-Coordinate of the graph point, See `SimMultiValueFunctionGraph.Points`
  * 930 (`Z_VALUE`, type=double)\
    Value: Z-Coordinate of the graph point, See `SimMultiValueFunctionGraph.Points`
  * 940 (`W_VALUE`, type=int32)\
    Value: list continue code
* 1120 (`MV_ROW_NAMES`, type=[int32/array](FORMAT_dxf#arrays))\
   Value: Number of graph names, See `SimMultiValueFunction.Graphs`
  * 909 (`STRING_VALUE`, type=string)\
    Value: Name of the graph, See `SimMultiValueFunctionGraph.Name`

### Example

<details>
  <summary>Click to Expand</summary>

```
0
FUNCTION_FIELD
100
SIMULTAN.Data.MultiValues.SimMultiValueFunction
899
98478ed1-d3f4-4873-95b6-412e5e23aac5
900
103
1101
0
1103
field name
1102
1
1104
unit X
1105
unit Y
1106
unit Z
1108
0.00000000
1109
3.00000000
1111
-1.00000000
1112
1.00000000
1114
0.20000000
1115
0.70000000
1118
3
910
0.20000000
910
0.50000000
910
0.70000000
1119
2
910
0.00000000
920
-1.00000000
930
0.20000000
940
1
910
0.00000000
920
1.00000000
930
0.20000000
940
1
910
2.00000000
920
0.00000000
930
0.20000000
940
-1
910
0.50000000
920
-1.00000000
930
0.70000000
940
1
910
0.00000000
920
-1.00000000
930
0.70000000
940
-1
1120
2
909
graph 1
909
graph 2
```
</details>

# Enumerations

### SimMultiValueType

* 0: `SimMultiValueType.Function`
* 1: `SimMultiValueType.Field3D`
* 2: `SimMultiValueType.BigTable`