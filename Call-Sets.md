# GATK / Hail
***
These call sets are generated using the Broad Institute's [GATK4 Germline SNPs/INDELs](https://github.com/gatk-workflows/gatk4-germline-snps-indels) workflow. They are run with GATK4 on a [Cromwell GCP Deployment](https://github.com/hall-lab/cromwell-deployment). The resulting outputs are then further analyzed using [Hail](https://hail.is/).
## Directory Structures
### Cromwell Inputs/Outputs Structure
Naming: callset-foo [??]
* README [outputs?]
* gatk
  * cromwell [executions, outputs]
  * inputs [WDL, sample lists, workflow JSON, SNPs lists, etc.]
  * outputs [have cromwell find and copy]
* hail [need 'final' product]
  * QC
  * annotations
  * hail_notes
  * merged
  * phenotypes
### Analysis Directory Structure **WIP**
Naming: callset-foo-analysis [??]
* user [scratch space with subdirectories for each user]