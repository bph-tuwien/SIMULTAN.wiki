

# Info

CODXF files store SimComponents, Assets/Resources and Networks. The file consists of the following Sections:

* Version Section\
  see [DXF Documentation - Version Section](FORMAT_dxf#version-section)
* Asset/Resource Section (`ASSETS`)\
  Contains the Assets/Resources, see [CODXF - Assets/Resources](FORMAT_codxf_assets)
* Entity Section (`ENTITIES`)\
  Contains the SimComponents, see [CODXF - Components](FORMAT_codxf_components)
* User-Defined Component List Section (`USER_COMPONENT_LISTS`)\
  Contains `SimUserComponentList`, see [CODXF - User Component Lists](FORMAT_codxf_usercomponentlists)
* Network Section (`NETWORKS`)\
  Contains `SimFlowNetwork`, see [CODXF - Networks](FORMAT_codxf_networks)
* SimNetwork Section (`SIMNETWORKS`)\
  Contains `SimNetworks`, see [CODXF - SimNetworks](FORMAT_codxf_simnetworks)
* ValueMapping Section (`VALUEMAPPINGS`)\
  Contains `SimValueMapping`, see [CODXF - ValueMappings](FORMAT_codxf_valuemappings)
* EOF Section (`EOF`)

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  The SIMNETWORKS section is only available starting from Version 12
  </summary>

  The SIMNETWORKS section is only available starting from Version 12

</details>

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  Before Version 12, the USER_COMPONENT_LIST section was named ENTITIES
  </summary>

  Before Version 12, the `USER_COMPONENT_LIST` section was named `ENTITIES`

</details>

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  In Version 6-8, the component list section has been optional
  </summary>

  In Version 6-8, the component list section (`ENTITIES`) has been optional

</details>

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  Before Version 4, an additional section IMPORTANT has been stored
  </summary>

  Before Version 4, an additional section `IMPORTANT` has been stored after the network section

</details>

# Version History

 * 18: BigTables now support different types
 * 19: SimParameters with different types
 * 20: Added Geometry References
 * 21: ExcelMapping rework
 * 22: Bigfix
 * 23: Taxonomy Localization
 * 24: -- (reserved but has never been used)
 * 25: Multislots
 * 26: Added more details to SimNetwork ports
 * 27: Multigeometry