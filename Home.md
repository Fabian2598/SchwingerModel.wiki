The Schwinger model code for two degenerate flavors has two classes: **GaugeConf** and **HMC**, which contain the relevant functions/properties of the gauge configurations and the Hybrid Monte Carlo algorithm. Some other modules are added to perform the matrix operations, statistical analysis, global variables and operator overloading. We describe briefly the content of the `.h`  files in the `include` directory



**class GaugeConf** 
* Intializes and stores the gauge configuration.
* Computes and stores the plaquettes.
* Computes and stores the staples.
* Measures the average plaquette value.

**class HMC** (declared in hmc.h)
* Intializes random momenta.
* Computes the force for the gauge term.
* Computes the force for the fermionic term.
* Performs the leapfrog algorithm.
* Computes the action (needed for the accept/reject step).
* Accept/reject step.
* Updates the configuration with leapfrog and the accept/reject step.
