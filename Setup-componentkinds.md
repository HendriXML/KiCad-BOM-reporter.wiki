# Setup - fields
## Field definitions
Componentkinds are defined and mapped with library symbols (Key) in script: Script.Common.Electronics\BOM classes.xml

 ```xml
    <Procedure Identifier="InitSymbolComponentKindIndex">
      <Parameters>
        <Parameter Identifier="Index" Type="TAbstractBoxedValueMappingHashIndex"/>
      </Parameters>
      <Block>
        <inx:Index.MapValue Index="Index" Key="'Amplifier_Operational:'" Value="TComponentKind.ckOpAmp"/>
        <inx:Index.MapValue Index="Index" Key="'Connector_Generic:'" Value="TComponentKind.ckConnector"/>
        <inx:Index.MapValue Index="Index" Key="'Connector:'" Value="TComponentKind.ckConnector"/>
        <inx:Index.MapValue Index="Index" Key="':R'" Value="TComponentKind.ckResistor"/>
        <inx:Index.MapValue Index="Index" Key="'Device:R'" Value="TComponentKind.ckResistor"/>
        <inx:Index.MapValue Index="Index" Key="'Device:R_POT_TRIM'" Value="TComponentKind.ckVariableResistor"/>
        <inx:Index.MapValue Index="Index" Key="'Device:C_Small'" Value="TComponentKind.ckCapacitor"/>
        <inx:Index.MapValue Index="Index" Key="':C'" Value="TComponentKind.ckCapacitor"/>
        <inx:Index.MapValue Index="Index" Key="'Device:C'" Value="TComponentKind.ckCapacitor"/>
        <inx:Index.MapValue Index="Index" Key="'Device:L_Small'" Value="TComponentKind.ckInductor"/>
        <inx:Index.MapValue Index="Index" Key="':L'" Value="TComponentKind.ckInductor"/>
        <inx:Index.MapValue Index="Index" Key="'Device:L'" Value="TComponentKind.ckInductor"/>
        <inx:Index.MapValue Index="Index" Key="':CP'" Value="TComponentKind.ckPolarisedCapacitor"/>
        <inx:Index.MapValue Index="Index" Key="'Device:CP'" Value="TComponentKind.ckPolarisedCapacitor"/>
        <inx:Index.MapValue Index="Index" Key="':D'" Value="TComponentKind.ckDiode"/>
        <inx:Index.MapValue Index="Index" Key="'Device:D'" Value="TComponentKind.ckDiode"/>
        <inx:Index.MapValue Index="Index" Key="':D_Zener'" Value="TComponentKind.ckZenerDiode"/>
        <inx:Index.MapValue Index="Index" Key="'Device:D_Zener'" Value="TComponentKind.ckZenerDiode"/>
        <inx:Index.MapValue Index="Index" Key="'Device:Q_NPN_EBC'" Value="TComponentKind.ckBipolarJunctionTransitor"/>
        <inx:Index.MapValue Index="Index" Key="'Device:Q_NPN_CBE'" Value="TComponentKind.ckBipolarJunctionTransitor"/>
        <inx:Index.MapValue Index="Index" Key="'Device:Q_NPN_BCE'" Value="TComponentKind.ckBipolarJunctionTransitor"/>
        <inx:Index.MapValue Index="Index" Key="'Device:Q_NPN_ECB'" Value="TComponentKind.ckBipolarJunctionTransitor"/>
        <inx:Index.MapValue Index="Index" Key="'Device:Q_NPN_BEC'" Value="TComponentKind.ckBipolarJunctionTransitor"/>
        <inx:Index.MapValue Index="Index" Key="'Device:Q_NPN_CEB'" Value="TComponentKind.ckBipolarJunctionTransitor"/>

        <inx:Index.MapValue Index="Index" Key="'Device:Q_PNP_EBC'" Value="TComponentKind.ckBipolarJunctionTransitor"/>
        <inx:Index.MapValue Index="Index" Key="'Device:Q_PNP_CBE'" Value="TComponentKind.ckBipolarJunctionTransitor"/>
        <inx:Index.MapValue Index="Index" Key="'Device:Q_PNP_BCE'" Value="TComponentKind.ckBipolarJunctionTransitor"/>
        <inx:Index.MapValue Index="Index" Key="'Device:Q_PNP_ECB'" Value="TComponentKind.ckBipolarJunctionTransitor"/>
        <inx:Index.MapValue Index="Index" Key="'Device:Q_PNP_BEC'" Value="TComponentKind.ckBipolarJunctionTransitor"/>
        <inx:Index.MapValue Index="Index" Key="'Device:Q_PNP_CEB'" Value="TComponentKind.ckBipolarJunctionTransitor"/>
        <inx:Index.MapValue Index="Index" Key="'Transistor_BJT:'" Value="TComponentKind.ckBipolarJunctionTransitor"/>
        <inx:Index.MapValue Index="Index" Key="'Transistor_FET:'" Value="TComponentKind.ckFieldEffectTransitor"/>
      </Block>
    </Procedure>
```
With this setup the componentkind from KiCad schema symbols can be found, without setting it as a field value. Some component classes accept/manage multiple components componentkinds.  