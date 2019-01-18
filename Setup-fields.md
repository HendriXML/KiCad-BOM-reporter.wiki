# Setup - fields
## Field definitions
Fields are defined and mapped with names (Key) in script: Script.Common.Electronics\BOM classes.xml
```xml
    <Function Identifier="GetCustomFieldName" Type="string" IsDeterministic="true">
      <Parameters>
        <Parameter Identifier="Field" Type="TCustomField"/>
      </Parameters>
      <Block>
        <Case Expression="Field" Optimalisation="integermapping">
          <On Select="TCustomField.Unknown">
            <Execute Statement="Result:= ''"/>
          </On>
          <On Select="TCustomField.ComponentKind">
            <Execute Statement="Result:= 'ComponentKind'"/>
          </On>
          <On Select="TCustomField.Value">
            <Execute Statement="Result:= 'Value'"/>
          </On>
          <On Select="TCustomField.ValueMin">
            <Execute Statement="Result:= 'Value.Min'"/>
          </On>
          <On Select="TCustomField.ValueMax">
            <Execute Statement="Result:= 'Value.Max'"/>
          </On>
          <On Select="TCustomField.Footprint">
            <Execute Statement="Result:= 'Footprint'"/>
          </On>
          <On Select="TCustomField.InternalPartNumber">
            <Execute Statement="Result:= 'InternalPartNumber'"/>
          </On>
          <On Select="TCustomField.PartNumber">
            <Execute Statement="Result:= 'PartNumber'"/>
          </On>
          <On Select="TCustomField.Manufacturer">
            <Execute Statement="Result:= 'Manufacturer'"/>
          </On>
          <On Select="TCustomField.PowerRating">
            <Execute Statement="Result:= 'PowerRating'"/>
          </On>
          <On Select="TCustomField.PowerRatingMin">
            <Execute Statement="Result:= 'PowerRating.Min'"/>
          </On>
          <On Select="TCustomField.PowerRatingMax">
            <Execute Statement="Result:= 'PowerRating.Max'"/>
          </On>
          <On Select="TCustomField.VoltageRating">
            <Execute Statement="Result:= 'VoltageRating'"/>
          </On>
          <On Select="TCustomField.VoltageRatingMin">
            <Execute Statement="Result:= 'VoltageRating.Min'"/>
          </On>
          <On Select="TCustomField.VoltageRatingMax">
            <Execute Statement="Result:= 'VoltageRating.Max'"/>
          </On>
          <On Select="TCustomField.AmperageRating">
            <Execute Statement="Result:= 'AmperageRating'"/>
          </On>
          <On Select="TCustomField.AmperageRatingMin">
            <Execute Statement="Result:= 'AmperageRating.Min'"/>
          </On>
          <On Select="TCustomField.AmperageRatingMax">
            <Execute Statement="Result:= 'AmperageRating.Max'"/>
          </On>
          <On Select="TCustomField.Tolerance">
            <Execute Statement="Result:= 'Tolerance'"/>
          </On>
          <On Select="TCustomField.ToleranceMin">
            <Execute Statement="Result:= 'Tolerance.Min'"/>
          </On>
          <On Select="TCustomField.ToleranceMax">
            <Execute Statement="Result:= 'Tolerance.Max'"/>
          </On>
          <On Select="TCustomField.Technology">
            <Execute Statement="Result:= 'Technology'"/>
          </On>
          <On Select="TCustomField.Pins">
            <Execute Statement="Result:= 'Pins'"/>
          </On>
          <On Select="TCustomField.ForwardVoltage">
            <Execute Statement="Result:= 'ForwardVoltage'"/>
          </On>
          <On Select="TCustomField.ForwardVoltageMin">
            <Execute Statement="Result:= 'ForwardVoltage.Min'"/>
          </On>
          <On Select="TCustomField.ForwardVoltageMax">
            <Execute Statement="Result:= 'ForwardVoltage.Max'"/>
          </On>
          <On Select="TCustomField.ReverseVoltageRating">
            <Execute Statement="Result:= 'ReverseVoltageRating'"/>
          </On>
          <On Select="TCustomField.ReverseVoltageRatingMin">
            <Execute Statement="Result:= 'ReverseVoltageRating.Min'"/>
          </On>
          <On Select="TCustomField.ReverseVoltageRatingMax">
            <Execute Statement="Result:= 'ReverseVoltageRating.Max'"/>
          </On>
          <On Select="TCustomField.BreakSpeed">
            <Execute Statement="Result:= 'BreakSpeed'"/>
          </On>
          <On Select="TCustomField.Dimensions">
            <Execute Statement="Result:= 'Dimensions'"/>
          </On>
          <Otherwise>
            <Raise Expression="Exception.Create('Unmapped CustomField')"/>
          </Otherwise>
        </Case>
      </Block>
    </Function>
```
The names kan be used in classes that support them. Specification values can be added with those names in KiCad symbol fields, in PartKeepr category inifile sections, and in Part parameters as a stringvalue or a nominal value.  