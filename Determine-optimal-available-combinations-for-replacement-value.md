Process of this task

* Available values are retrieved from stock components, using user defined specifications
  * these specifications configured for resistors in this section: [CombinationTarget.Input.Resistor]
* Those values are matched with E-serie values, unmatched e-serie values are excluded from simulation
  * The max e-serie can be used to limit values
* Many combinations in different configurations are simulated
  * The granularity setting is used to limit the possible combinations to: 5.000.000, 50.000.000, 500.000.000, 5.000.000.000  (ExtraCoarse, Coarse, Fine, ExtraFine).
* The best combination is refined using available values
  * Only when Refine=1
* The best combination is matched with stock components, also reporting their location and specifications
  * With UseStock=No|Source|SourceAndMatch this behavior can be changed. 

The configurations that are simulated:
![Configurations](./Images/ResistorConfigurations.png)
