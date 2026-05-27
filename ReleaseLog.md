## 1.7.0

* Added DoubleListParameter
  * Double parameter with variable value count
* SimNetwork bugfixes
* Updated SimNetwork geometry representation
* Fixed SimNetwork geometry synchronization
* Fixed triangulation of faces with holes
* Geometry cleanup improvements

## 1.6.0

* Geometry algorithms updates
  * Added zero-area triangle removal
  * Added coplanar face merging
  * Added collinear edge merging
* Added taxonomy merging
* Added taxonomy JSON import/export

## 1.5.0

* Refactoring
* Bugfixes
* Geometry algorithms updates

## 1.4.0

* Improved linkes files handling
* Added custom math classes
  * Especially vector math with double values
* SimNetwork improvements
* Added Taxonomy localization
* DataMapping updates
* Added JSON exporter
* Added XMI exporter

## 1.3.0

 * Parameters with different types 
   * Primitive types double, int, string, bool
   * Enum Parameter, based on taxonomy entries. Pick a taxonomy entry as source, direct children can be used as values
 * SimMultiValueBigTables support different data types 
   * Supported types: double, int, string, bool, Null
 * GeometricSources for Parameter
   *  Parameter receive their values from geometry, similar to MultiValuePointer
 * New DataMapping 
   * Different Rule Types: Component, Parameter, Instance Face, Volume
   * Context sensitive Rules: Rules behave differently depending on their parent
     * Example: Parameter Rules in a Component Rule map the Value of the Parameter, Parameter Rules in a Instance Rule map the instance Value of the Parameter.
   * Allows direct mapping of Geometry without automatically generated components
   * Allows direct mapping of Instances
   * Replaces the old ExcelMapping
   * Mapping is performed into a SimMultiValueBigTable which can then be transferred to Excel
 * Geometric Relations
    * Define a directed relation between two BaseGeometries, can be tagged with a taxonomy entry

## 1.2.0

* Improved unit tests
* Calculation improvements
* Added Taxonomies
* Moved predefined slots and parameters to taxonomies
* Geometry algorithms updates

## 1.1.0

* Added Examples
* Geometry cleanup fixes
* Project fixes

## 1.0.0

* Initial Release of the SIMULTAN Data Model