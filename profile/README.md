## Hi there 👋

This repository brings together all deliverables from our innovation project in collaboration with IMEC, IDLab -- Ghent University, Inuits -- Elody, RedPencil, and Sirus.

## THE OVERVIEW BELOW IS AN INCOMPLETE DRAFT!!! 
## Overview repositories

Below a logical overview of the repositories, interlinked through the brief descriptions.

### Specifications

- [dcat-shape-annotation-specification](https://github.com/DiSHACLed/dcat-shape-annotation-specification)
    A vocabulary/ontology to
    - annotate DCAT *data sources* with corresponding SHACL shapes
    - represent *data-manipulating components* as DCAT entities with annotated SHACL shapes encoding (roughly);
        + what kind of data the component expects when *consuming* (its "input" shapes)
        + what kind of data the component *produces* (its "output" shapes)

- [discovery-specification](https://github.com/DiSHACLed/discovery-specification)
    Specification to search among DCAT entities by using their corresponding SHACL annotations as indices. Given a "search" query/shape, the specification identifies all (partially) relevant DCAT entities.
    An entity is (partially) relevant if the search query/shape (partially) [subsumes](https://github.com/DiSHACLed/subsumption-specification) the corresponding shapes with which it's annotated (see next bullet).

- [subsumption-specification](https://github.com/DiSHACLed/subsumption-specification)
    Specifies the notion of subsumption between a query/shape (LHS) and a shape (RHS), used to decide whether a search query/shacl is relevant for a annotated shape in the [discovery-specification](https://github.com/DiSHACLed/discovery-specification).

- [semantic-pipeline-specification](https://github.com/DiSHACLed/semantic-pipeline-specification)
    In this repo, we specify
    - how pipelines can be semantically defined as an inter-linked network of (framework-agnostic) *components* (each annotated with shapes according to the [dcat-shape-annotation-specification](https://github.com/DiSHACLed/dcat-shape-annotation)),
    - the constraints that encode the validity of a pipeline (e.g. the output-shapes of any component should be [contained](https://github.com/DiSHACLed/shacl-containment) to the input-shapes of the one succeeding it)
    - how such pipeline definitions can be compiled to deployable builds

- [semantic-application-specification](https://github.com/DiSHACLed/semantic-application-specification) In this repo, we specify
    - a "semantic application" as a *collection* (as opposed to a inter-linked network) of components reading/writing to a central database (as opposed to directly communicating with each other); this models the [semantic works](https://semantic.works/) framework
    - a static analysis of the *implicit* information flows between such components

### Implementations

- [subsumption-implementation](https://github.com/DiSHACLed/subsumption-implementation)
    Implementation of the [subsumption-specification](https://github.com/DiSHACLed/subsumption-specification) as a typescript library.

- [semantic-pipeline-compiler](https://github.com/DiSHACLed/semantic-pipeline-compiler)
    Compiler from semantic pipeline definitions (adherent to the [semantic-pipeline-specification](https://github.com/DiSHACLed/semantic-pipeline-specification)) to deployable docker builds

- [semantic-pipeline-validator](https://github.com/DiSHACLed/semantic-pipeline-compiler)
    Implementation of pipeline validator (as described in [semantic-pipeline-specification](https://github.com/DiSHACLed/semantic-pipeline-specification)). For containment, the below is used.

- [shacl-containment](https://github.com/DiSHACLed/shacl-containment) Quick recap of SHACL containment (as defined in literature) and partial reimplementation of [SHACL2FOL](https://github.com/paolo7/SHACL2FOL) extended to extract counter-examples for negative results.

- [flow-analyzer](https://github.com/DiSHACLed/flow-analyzer) A static flow analyzer for semantic applications that follow the [semantic-application-specification](https://github.com/DiSHACLed/semantic-application-specification).

- [app-dcat-catalog](https://github.com/DiSHACLed/app-dcat-catalog) A [semantic works app](https://semantic.works/) to maintain a DCAT catalog with SHACL-annotated entities (following the [dcat-shape-annotation-specification](https://github.com/DiSHACLed/dcat-shape-annotation-specification)), with the following services relevant for DiSHACLed:
    - [dcat-discovery-service](https://github.com/DiSHACLed/dcat-discovery-service) implementing the [discovery-specification](https://github.com/DiSHACLed/discovery-specification)
    - [shape-generation-service](https://github.com/DiSHACLed/shape-generation-service) to automatically annotate shapes to a freshly added data source; shapes are obtained by invoking one of the automated shape generation tools (see [shape-generation](https://github.com/DiSHACLed/shape-generation) for a comparison of said tools)

### Demonstrators

Below a collection of concrete examples to demonstrate the stack/specifications developed within DiShACLed, each with instructions on how to run/play with it locally.

- [demonstrator-water](https://github.com/DiSHACLed/demonstrator-flood)
    - [demonstrator-water-api](https://github.com/DiSHACLed/demonstrator-water-api)

- [demonstrator-flow](https://github.com/DiSHACLed/demonstrator-flow)
    demonstrating the [flow-analyzer](https://github.com/DiSHACLed/flow-analyzer) on a realistic example

- ...
