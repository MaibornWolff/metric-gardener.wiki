This post explains informally how coupling is implemented in metric-gardener. For a detailed reasoning, please ask Cedrik and take a look into his master’s thesis.

For starters, dependencies can be categorized as two things:

* Fully Qualified Type Name (alias FQTN): In general, classes and interfaces in a file are categorized as FQTNs. 
* (Public) Accessors: In general, attributes and methods in a file are categorized as accessors. We mainly consider public accessors, meaning attributes and methods that are public and can be used outside of a file or class since we calculate dependencies (not sure if protected is also considered).

Calculating the coupling consists of many steps. The main file for this analysis is src/parser/metrics/coupling/coupling.ts. The steps are outlined as:

* GenericParser class processes the data, both coupling data and metric for every file.
* For each file, the possible dependency is being collected in the Coupling class
* The respective collectors collect the relevant data in a file (preprocessing = FQTNs and accessors, processing = usages candidates)
* Once the collectors stored data of each file, the CouplingCalculator class calculates the coupling metrics using the collected data (postprocessing)

## Coupling class
The coupling class has the following attributes and they are mainly used while processing files:

* fqtnCollector: it collects the FQTNs and stores them in a cache for later usage 
* publicAccessorCollector:  it collects the public accessors and stores them in a cache for later usage 
* usageCollector: it collects the imports and match them to their respective FQTN or accessor if applicable

### Processing files

The bread and butter that 1. defines every FQTN and accessor and 2. processes the candidates, the FQTNs and accessors that are indeed imported inside a single File. When called for every file, it basically creates the data that is afterwards used for calculations of the dependency analysis.

_Written by Kevin Pham and reviewed by My Linh Dao (May 2024)_