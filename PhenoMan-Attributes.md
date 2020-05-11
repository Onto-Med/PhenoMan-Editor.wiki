## Introduction
Because of the fact that there is no public repository for the PhenoMan API and documentation is lacking, we will list all relevant phenotype class attributes on this page.

**This page is WIP and may be incomplete! The described Java classes and attributes are available in PhenoMan `v0.3.x`.**

## Phenotype Class Types
The PhenoMan is based on the [Core Ontology of Phenotypes (COP)](https://github.com/Onto-Med/COP) and provides the following Java classes to model the classes introduced by the COP.


|Java Class                        |Super Class        |Description|
|----------------------------------|-------------------|-----------|
|**Category**                      |Entity             |...|
|**AbstractSinglePhenotype**       |AbstractPhenotype  |...|
|**AbstractBooleanPhenotype**      |AbstractPhenotype  |...|
|**AbstractCalculationPhenotype**  |AbstractPhenotype  |...|
|**RestrictedSinglePhenotype**     |RestrictedPhenotype|...|
|**RestrictedBooleanPhenotype**    |RestrictedPhenotype|...|
|**RestrictedCalculationPhenotype**|RestrictedPhenotype|...|

`AbstractPhenotype` and `RestrictedPhenotype` are subclasses of `Phenotype`, which is a subclass of `Entity`.

The Classes `AbstractSinglePhenotype`, `AbstractCalculationPhenotype`, `RestrictedSinglePhenotype` and `RestrictedCalculationPhenotype` are not instantiatable. There are additional subclasses `AbstractSingleDecimalPhenotype`, `AbstractSingleDatePhenotype` and `AbstractSingleBooleanPhenotype`, respectively.

## Phenotype Class Attributes

|Attribute Name            |Data Type               |Description|Present in|
|--------------------------|------------------------|-----------|----------|
|name                      |String                  |unique name/ID|Entity|
|oid                       |String                  |...|Entity|
|mainTitle                 |Title                   |...|Entity|
|titles                    |Map<String, Title>      |...|Entity|
|labels                    |Map<String, Set<String>>|Synonymes|Entity|
|descriptions              |Map<String, Set<String>>|description/definition in multiple languages, the key of the Map is the language identifier|Entity|
|codes                     |Map<String, Code>       |related code system codes (e.g. from SNOMED-CT or LOINC)|Entity|
|relatedConcepts           |Set<String>             |strings or links to other concepts|Entity|
|phenotypeCategories       |String[]                |...|Category, AbstractPhenotype|
|units                     |List<String>            |...|AbstractSinglePhenotype, AbstractCalculationPhenotype|
|function                  |Function                |...|AbstractSinglePhenotype|
|resourceType              |ResourceType            |...|AbstractSinglePhenotype|
|validityPeriod            |TimePeriod              |...|AbstractSinglePhenotype|
|eligibilityCriterion      |EligibilityCriterion    |...|AbstractSinglePhenotype|
|artDecorDatatype          |String                  |...|AbstractSinglePhenotype|
|datatype                  |OWL2Datatype            |...|AbstractSinglePhenotype, AbstractCalculationPhenotype, RestrictedSinglePhenotype, RestrictedCalculationPhenotype|
|abstractPhenotypeName     |String                  |...|RestrictedPhenotype|
|score                     |BigDecimal              |...|RestrictedPhenotype|
|phenotypeRange            |DataRange               |...|RestrictedSinglePhenotype, RestrictedCalculationPhenotype|
|generatedTitle            |String                  |...|RestrictedSinglePhenotype, RestrictedCalculationPhenotype|
|negated                   |boolean                 |...|RestrictedSinglePhenotype, RestrictedCalculationPhenotype|
|manchesterSyntaxExpression|String                  |...|RestrictedBooleanPhenotype|
|isMainResult              |boolean                 |...|AbstractBooleanPhenotype, AbstractCalculationPhenotype, RestrictedBooleanPhenotype|
|formula                   |String                  |...|AbstractCalculationPhenotype, RestrictedBooleanPhenotype|
|variables                 |Set<String>             |...|AbstractCalculationPhenotype, RestrictedBooleanPhenotype|
|value                     |BigDecimal              |...|AbstractCalculationPhenotype|
|some                      |boolean                 |...|PhenotypeRange of RestrictedSinglePhenotype|
|all                       |boolean                 |...|PhenotypeRange of RestrictedSinglePhenotype|