# Introduction
This repository is about matching schema components in KiCad with stock components in a PartKeepr database. This is realized in a few XML scripts to keep it maintainable. These scripts can be executed from within a single [executable](https://github.com/HendriXML/KiCad-BOM-reporter/wiki/XmlScriptInterpreter) developed by me. The tool also delivers the possiblity to add the components to a PartKeepr project.

The reason why I've chosen this platform is because I liked the challenge. Also all of the logic is within scripts and therefore customizable and expandable.

The total [setup](https://github.com/HendriXML/KiCad-BOM-reporter/wiki/Setup) about precise matching, with very little data entry burden. It is also about getting information fast and easy. Specifications in reports are enhanced with calculated information, for example the e-serie of values and what the maximum voltage or amperage a resistor can take. 

I will explain how the matching is realised.

## Component specifications
Different components can have different requirements that must be matched.
For example:
* a resistor has a resistance value, a minimal power rating, a footprint.
* a capacitor has a capacitance value, a minimal voltage rating, a footprint.

These differences are implemented by the following specification classes:
* Resistors
* Capacitors
* Inductors
* Zener diodes
* Connectors
* Generic components

Within classes it is possible to have different component kinds, like unipolar and bipolar capacitors. 

## Collecting schema component specifications
The component kind (and corresponding component class) of a schema component is mostly determined from its library identifier (Device:R for example).
Resistance, capacitance, inductance, zenervoltage values are parsed from the value field. Different formats are possible, values are stored and matched by scaled integer values. This means it doesn't matter how values are formatted.
Parameters can also originate from default values, like a 250mW powerrating of normal resistors.
These values can be overruled by adding them as extra fields.

## Collecting stock component specifications from PartKeepr
The component kind (and corresponding component class) of a component in PartKeepr is mostly determined by the category it has been assigned to.
This information must be added to the description of such a category (or one of its ancestors).
For example

```
[Resistor]
ComponentKind=Resistor
Footprint=THT
```
Or a subcategory resistor
```
[Resistor]
PowerRating=250mW
Technology=metal film
Tolerance=2%
```

Resistance, capacitance, inductance, zenervoltage values are parsed from the component name. Different notations are possible, values are stored and matched by scaled integer values. This means it doesn't matter how values initially where formatted when matching them.
Requirements can also originate from category values, like a 250mW powerrating of normal resistors .
These values can be overruled by adding them as extra Part Parameters. Text parameters and numeric parameters are both supported. From a numeric parameter the nominal value, the prefix and the unit are used to create a text value, which is processed the standard way.

## Schema component and stock component matching
Schema components and stock components both are handled in a similar way. For each component it’s specification class is determined by reading the data into a specification object of such a class and the asking the object if it’s valid or not. (In this way available data can be treated differently in each class, without outside knowledge on how.) More special specification classes are tried before the more generic.
The first valid specification object of the schema or stock component is added to the list belonging to it’s specification class (so resistors are seperated from capacitors). Components don’t have specification data, only “instance data” such as a designator or a stock location, instead specification objects manage a list of components, starting with a single one.

The next step is bundle identical specifications, this is done by first sorting the list and then walking trough it. If a specification object is equal to the previous one, the components are moved and the identical specification object is removed.
So resisors with the same value, power rating etc. are grouped in the component list of the same specification object. 

At this point schema specifications and stock specifications are still in seperate but very similar lists. This is required because when matching schema specifications with stock specifications they don’t need to be identical. For some specification requirements better values are allowed. (Better tolerances, poweratings etc.).

The next step is to match each schema specification with each stock specification of the same specification class. If they match than add (but not move) the stock component to the schema specification in a stock component list. (Stock components might match multiple times with schema specifications). 

Requirements that must match exactly can be indexed to speed up the matching process.

After these steps we end up with categorized and bundled specifications which contain schema components and their matching stock components.