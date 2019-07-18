# Call Sets
***
# GATK / Hail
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