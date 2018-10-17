# Setup - fields
## Field definitions
Fields are defined and mapped with names (Key) in script: Script.Common.Electronics\BOM classes.xml

 ```xml
   <Procedure Identifier="InitCustomFieldIndex">
      <Parameters>
        <Parameter Identifier="Index" Type="TAbstractBoxedValueMappingHashIndex"/>
      </Parameters>
      <Block>
        <inx:Index.MapValue Index="Index" Key="'ComponentKind'" Value="TCustomField.cfComponentKind"/>
        <inx:Index.MapValue Index="Index" Key="'Footprint'" Value="TCustomField.cfFootprint"/>
        <inx:Index.MapValue Index="Index" Key="'PartNumber'" Value="TCustomField.cfPartNumber"/>
        <inx:Index.MapValue Index="Index" Key="'Manufacturer'" Value="TCustomField.cfManufacturer"/>
        <inx:Index.MapValue Index="Index" Key="'PowerRating'" Value="TCustomField.cfPowerRating"/>
        <inx:Index.MapValue Index="Index" Key="'VoltageRating'" Value="TCustomField.cfVoltageRating"/>
        <inx:Index.MapValue Index="Index" Key="'AmperageRating'" Value="TCustomField.cfAmperageRating"/>
        <inx:Index.MapValue Index="Index" Key="'Tolerance'" Value="TCustomField.cfTolerance"/>
        <inx:Index.MapValue Index="Index" Key="'Technology'" Value="TCustomField.cfTechnology"/>
        <inx:Index.MapValue Index="Index" Key="'Pins'" Value="TCustomField.cfPins"/>
      </Block>
    </Procedure>
```
The names kan be used in classes that support them. Specification values can be added with those names in KiCad symbol fields, in PartKeepr category inifile sections, and in Part parameters as a stringvalue or a nominal value.  