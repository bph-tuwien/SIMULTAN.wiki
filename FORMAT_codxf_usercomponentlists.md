**Content**

- [Entities](#entities)
  - [SimUserComponentList](#simusercomponentlist)

# Entities

## SimUserComponentList

* 0 (`ENTITY_START`, type=string)\
  Value: `USER_LIST`
* 100 (`CLASS_NAME`, type=string)\
  Value: `SIMULTAN.Data.Components.SimUserComponentList`
* 21001 (`NAME`, type=string)\
  Value: Name of the List
* 21002 (`ROOT_COMPONENTS`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Number of root components
  * 900 (`ENTITY_LOCAL_ID`, type=int64)\
  see [SimId](FORMAT_dxf#simid)
  * 899 (`ENTITY_GLOBAL_ID`, type=int64)\
  see [SimId](FORMAT_dxf#simid)

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  In Versions <= 11, the code 900 contains global and localId.
  </summary>
  In Versions <= 11, the code 900 contains global and localId in the format `{globalId}: {localId}`.
</details>

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  In Versions <= 11, an additional endcode was given at the end of each list.
  </summary>
  In Versions <= 11, an additional `0`: `ENTCTN` was given at the end of each element in the list.
</details>