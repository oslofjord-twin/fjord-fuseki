# fjord-fuseki

## Purpose

This component hosts the RDF/OWL knowledge base used by the monitor synthesizer. It runs Apache Jena Fuseki and exposes SPARQL query/update endpoints for ontology-driven monitor construction.

In this artefact, the synthesizer (`rm-synth`) depends on this service to:

- discover monitorable constraints and composition structure
- resolve monitor templates and template parameters
- resolve available targets and locations

## Key Files

- `Dockerfile`: Builds a Fuseki runtime image and launches Fuseki with custom config.
- `config.ttl`: Fuseki assembler/service configuration for dataset `Monitoring`.
- `aligned.ttl`: Main ontology and instance data loaded into Fuseki.
- `catalog-v001.xml`: XML catalog scaffold.

## Runtime Configuration

`config.ttl` defines:

- Service name: `Monitoring`
- Query endpoints: `/Monitoring`, `/Monitoring/sparql`, `/Monitoring/query`
- Update endpoint: `/Monitoring/update`
- GSP endpoints: `/Monitoring/get` and `/Monitoring/data`
- Dataset mode: persistent + inference model wrapper

Inference model details:

- Uses OWL FB rule reasoner.
- Uses in-memory base model with external content loaded from `/fuseki/aligned.ttl`.

## Docker Behavior

The Docker build:

1. Installs Java runtime and tooling.
2. Copies ontology and Fuseki config.
3. Rewrites `aligned.ttl` host references (`localhost` -> `of-sim`) to align with compose networking assumptions.
4. Downloads and unpacks Fuseki zip, then starts server with `--update --config /fuseki/config.ttl`.

## External Interfaces

- Port: `3030`
- Main endpoint used by synthesizer: `http://of-fuseki:3030/Monitoring`
