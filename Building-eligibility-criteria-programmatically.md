## Prerequisites
To build eligibility criteria, one has to load a Phenotype Algorithm Specification Ontology (PASO) with PhenoMan.

```java
import org.smith.phenoman.man.PhenotypeManager;
// ...
PhenotypeManager manager = new PhenotypeManager("example.owl", false);
```

## Example Java code

### Setting up the remote FHIR server address
```java
import org.smith.phenoman.man.PhenoManSettings;
// ...
PhenoManSettings.HDS_SERVER_URL = "https://example.org/fhir";
```

### Building the query with eligibility criteria
Get an instance of the class `PatientFinder`. This instance will further on be used to build the query.
```java
import org.smith.phenoman.io.fhir.FHIRClient;
import org.smith.phenoman.io.fhir.search.eligibility_criteria.PatientFinder;
// ...
FHIRClient client   = FHIRMan.getHDSClient();
PatientFinder query = new PatientFinder(client, true);
```
The second parameter for the `new PatientFinder()` constructor determines if units will be provided for each criterion individually or derived from the ontology.

* **You can only add `AbstractSinglePhenotype` instances to the query (they are named abstractPhenotype1...n in the example code).**
* The following methods for adding inclusion and exclusion criteria can be chained to improve readability.

**Inclusion criteria:**

```java
query
  .inclusionCriteria(abstract1)                                   // add an abstract phenotype as inclusion
  .exclusionCriteria(abstract2, abstract3, ...)                   // add multiple abstract phenotypes as inclusion
  .inclusionCriteria(abstract4, restriction1, restriction2, ...); // add an abstract phenotype with restrictions
```

**Exclusion criteria:**
```java
query
  .exclusionCriteria(abstract5)                                   // add an abstract phenotype as exclusion
  .exclusionCriteria(abstract6, abstract7, ...)                   // add multiple abstract phenotypes as exclusion
  .exclusionCriteria(abstract8, restriction3, restriction4, ...); // add an abstract phenotype with restrictions
```