## Introduction
Because of the fact that there is no public repository for the PhenoMan API and documentation is lacking, we will list all relevant phenotype class attributes on this page.

**This page is WIP and may be incomplete! The described Java classes and attributes are available in PhenoMan `v0.3.x`.**

## Phenotype Class Types
The PhenoMan is based on the [Core Ontology of Phenotypes (COP)](https://github.com/Onto-Med/COP) and provides the following Java classes to model the classes introduced by the COP.

<table>
  <tr><th>Java Class</th><th>Super Class</th><th>Description</th></tr>
  <tr><th>Category</th><td>Entity</td><td>...</td></tr>
  <tr><th>AbstractSinglePhenotype</th><td>AbstractPhenotype</td><td>...</td></tr>
  <tr><th>AbstractBooleanPhenotype</th><td>AbstractPhenotype</td><td>...</td></tr>
  <tr><th>AbstractCalculationPhenotype</th><td>AbstractPhenotype</td><td>...</td></tr>
  <tr><th>RestrictedSinglePhenotype</th><td>RestrictedPhenotype</td><td>...</td></tr>
  <tr><th>RestrictedBooleanPhenotype</th><td>RestrictedPhenotype</td><td>...</td></tr>
  <tr><th>RestrictedCalculationPhenotype</th><td>RestrictedPhenotype</td><td>...</td></tr>
</table>

`AbstractPhenotype` and `RestrictedPhenotype` are subclasses of `Phenotype`, which is a subclass of `Entity`.

The Classes `AbstractSinglePhenotype`, `AbstractCalculationPhenotype`, `RestrictedSinglePhenotype` and `RestrictedCalculationPhenotype` are not instantiatable. There are additional subclasses `AbstractSingleDecimalPhenotype`, `AbstractSingleDatePhenotype` and `AbstractSingleBooleanPhenotype`, respectively.

## Phenotype Class Attributes
