# SHACL validation of LHO-mapped laboratory data

This repository contains SHACL shapes that check whether laboratory data mapped to the [Livestock Health Ontology (LHO)](https://github.com/decide-project-eu/LivestockHealthOntology) are complete and consistent before they are combined, queried with SPARQL or shown in a dashboard.

I developed the LHO in the EU Horizon 2020 project [DECIDE](https://decideproject.eu/) to describe diagnostic data from veterinary laboratories in one shared model. The data come from different
laboratories and countries, and each laboratory exports its data in its own way. Mapping to the ontology gives the data a common meaning, but it does not guarantee that every record is complete or written in the same format. SHACL is used here for that second step.

The shapes cover four use cases:

| Use case                                         | LHO class             | Source of the RDF structure |
| ------------------------------------------------ | --------------------- | --------------------------- |
| Cattle, bovine respiratory disease (7 pathogens) | `LHO:CattleSample`  | Cattle Barometer            |
| Pigs, respiratory and enteric pathogens          | `LHO:PigSample`     | Pig Barometer               |
| Poultry, infectious bronchitis virus genotypes   | `LHO:PoultrySample` | Poultry Barometer           |
| Salmon, monthly mortality and biomass reports    | `LHO:SalmonSample`  | Scottish salmon use case    |

## How it works

```mermaid
flowchart LR
    A["Lab export<br/>(CSV, Excel, PDF)"] --> B["Python / RDFLib<br/>mapping to LHO"]
    B --> C["RDF data<br/>(Turtle)"]
    S["SHACL shapes<br/>shapes/lho-shapes.ttl"] --> V{"pySHACL<br/>validate.py"}
    O["LHO ontology v1.5<br/>(property declarations)"] --> V
    C --> V
    V -->|"no violations"| D["Use the data:<br/>SPARQL, dashboards,<br/>federated learning"]
    V -->|"violations or warnings"| R["Validation report<br/>reports/*_report.ttl"]
    R --> F["Fix the mapping<br/>or the source data"]
    F --> B
```

Each record (sample) in the data is a *focus node*. For every class there is a node shape, and each node shape has property shapes that say which properties a sample must have, how many values, and which values are allowed. pySHACL checks every sample against its shape and writes a report with one result per problem.

Results have two severity levels:

- **Violation**: the record cannot be used as it is (for example no test result, or a date that cannot be read).
- **Warning**: the record can be used, but a value needs attention (for example province "nan", left over from the conversion).

## The shapes

### Cattle sample shape

```mermaid
classDiagram
    class CattleSampleShape {
        targetClass LHO:CattleSample
        hasPathogen : exactly 1, one of BRSV BCV PI3 MH PM HS MB
        hasResult : exactly 1, LHO:0 or LHO:1
        hasDiagnosticTest : exactly 1, PCR Culture NPS
        hasSampleType : exactly 1, BAL Swab Autopsy TTA Missing Unknown
        hasDate : exactly 1, YYYY-MM-DD or DD/MM/YYYY
        hasCountry : exactly 1, IRI
    }
```

### All shapes

| Shape                     | Target                | What it checks                                                                                                                                                 | Severity  |
| ------------------------- | --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- |
| `CattleSampleShape`     | `LHO:CattleSample`  | one of the seven BRD pathogens, one result (0/1), one diagnostic test, one sample type, one date (YYYY-MM-DD or DD/MM/YYYY), one country                        | Violation |
| `PigSampleShape`        | `LHO:PigSample`     | one pig pathogen, one result (0/1), one diagnostic test, at most one production stage, one ISO date, one country                                               | Violation |
|                           |                       | sample type is one of the LHO sample type classes                                                                                                              | Warning   |
| `PoultrySampleShape`    | `LHO:PoultrySample` | one IBV genotype from the Poultry Barometer list (or "other"), one result, one production stage, one sample type, date as YYYY-MM-DD or YYYY-Qn                | Violation |
| `SalmonSampleShape`     | `LHO:SalmonSample`  | one mortality value (`LHO:CS58`, hasMortality), one biomass value, water type Seawater or Freshwater, at most one local authority, one ISO date, one country | Violation |
| `PlaceholderValueShape` | cattle, pig, poultry  | province, breed and production stage are not "nan". "Missing" and "Unknown" are accepted, because they are explicit categories in the barometer data           | Warning   |
| `DeclaredPropertyShape` | all four              | every LHO property used in the data is declared in the ontology (SPARQL-based constraint)                                                                      | Warning   |

## Example: from data to report

The folder `examples/` has a few synthetic records per use case. They follow the same structure as
the DECIDE data. `ideal_example.ttl` has one complete record per use case and passes every check.
The other files contain problems on purpose. Real laboratory data are not included in this repository.

**1. The data.** `LHO:ExampleCattleSample_4` has no test result:

```turtle
LHO:ExampleCattleSample_4 a LHO:CattleSample ;
    LHO:hasPathogen LHO:BVDV ;
    LHO:hasDiagnosticTest LHO:PCR ;
    LHO:hasSampleType LHO:BAL ;
    LHO:hasDate LHO:2022-07-01 ;
    LHO:hasCountry LHO:Ireland .
```

**2. The rule.** The cattle shape asks for exactly one result, 0 or 1:

```turtle
sh:property [
    sh:path LHO:hasResult ; sh:minCount 1 ; sh:maxCount 1 ; sh:in ( LHO:0 LHO:1 ) ;
    sh:message "Result must be given once, as LHO:0 (negative) or LHO:1 (positive)." ] ;
```

**3. The result.** pySHACL reports the problem and the sample:

```turtle
[] a sh:ValidationResult ;
    sh:focusNode LHO:ExampleCattleSample_4 ;
    sh:resultPath LHO:hasResult ;
    sh:resultSeverity sh:Violation ;
    sh:sourceConstraintComponent sh:MinCountConstraintComponent ;
    sh:resultMessage "Result must be given once, as LHO:0 (negative) or LHO:1 (positive)." .
```

The same sample gets a second violation, because its pathogen (BVDV) is not one of the seven BRD pathogens.

**Dates and sample types of the Cattle Barometer.** The cattle shape accepts a date written as
YYYY-MM-DD or as DD/MM/YYYY, the format of the Cattle Barometer data, and the six cattle sample
types of the LHO (BAL, Swab, Autopsy, TTA, Missing, Unknown). `LHO:ExampleCattleSample_3` has the
date `08/06/2022` and passes this check. It gets a warning, because its province is "nan".

### Results on the example files

| File                    | Samples | Problems planted                                                                        | Violations | Warnings |
| ----------------------- | ------- | --------------------------------------------------------------------------------------- | ---------- | -------- |
| `ideal_example.ttl`   | 4       | none (one complete record per use case)                                                 | 0          | 0        |
| `cattle_example.ttl`  | 5       | missing result, pathogen outside the BRD list, two results, province "nan"              | 3          | 1        |
| `pig_example.ttl`     | 4       | missing result, sample type outside the LHO classes, two production stages              | 2          | 1        |
| `poultry_example.ttl` | 4       | genotype "4/91" converted to "491", missing production stage, unreadable date           | 3          | 0        |
| `salmon_example.ttl`  | 4       | missing mortality, water type "sea", two local authorities, missing date                | 4          | 0        |

The ideal records pass with no violations and no warnings, and every planted problem is found.
The full output is in `reports/summary_examples.txt`, and the full SHACL reports are in `reports/`.



## How to run it

```bash
pip install -r requirements.txt

# validate the example files (ideal, cattle, pig, poultry, salmon)
python validate.py

# validate your own LHO-mapped RDF files
python validate.py path/to/your_data.ttl
```

On Windows PowerShell, put the path in quotes: `python validate.py "C:\Users\you\data\file.ttl"`.

For each file the script prints a summary (number of samples, violations and warnings, grouped by
message) and writes the full SHACL report to `reports/<file>_report.ttl`.

## Files

```
shapes/lho-shapes.ttl          SHACL shapes (node shapes, property shapes, one SPARQL constraint)
examples/ideal_example.ttl     one complete record per use case, passes all checks
examples/*_example.ttl         synthetic records for cattle, pig, poultry and salmon, with planted problems
ontology/LivestockHealthOntology_v1.5.rdf   LHO v1.5
validate.py                    runs pySHACL and summarises the report
reports/                       validation reports of the example files
```

## Related work

- Livestock Health Ontology: https://github.com/decide-project-eu/LivestockHealthOntology
- Noor, S., Bokma, J., Pardon, B., van Schaik, G., Hostens, M., 2024. Agri Semantics: developments to improve data interoperability to support farm information management and decision support systems in agriculture. Burleigh Dodds Science Publishing. https://doi.org/10.19103/AS.2023.0132.05
- Noor, S. et al., 2026. From data silos to actionable insights: a comparative evaluation of data access models and practical guidelines for animal health surveillance. Frontiers in Veterinary Science. https://doi.org/10.3389/fvets.2026.1962800

## License

The code (`validate.py`) is released under the MIT License (see `LICENSE`). The SHACL shapes and
example data are released under CC BY 4.0.

## Author

Saba Noor, Ghent University.


