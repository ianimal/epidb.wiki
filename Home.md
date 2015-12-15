
## Assets
* TACC HPC Allocation: EpiDB
* TACC Data Allocation: 10 TB (under Eric's $WORK directory)
* iPlant Shared Storage Space: TBD
* Agave applications: TBD

## Timeline
* Dec 15-Jan 15: Pipeline operations on Lonestar4
* Jan 15-Jan 30: Transition to Lonestar5
* Jan 30-Feb 28: Develop Agave-based apps using LS5
* TBD

## Lonestar4
* SGE scheduler, Centos 5.5
* Does not mount TACC global $WORK filesystem
* Corral archive available on compute nodes
* https://portal.tacc.utexas.edu/user-guides/lonestar
* Current home for SAVP agave app pipeline

## Lonestar5
* SLURM scheduler, Centos 6.7
* Mounts TACC global $WORK filesystem
* Corral archive available on compute nodes, but only via NFS
* User guide in process
* New home for SAVP and EpiDB agave apps

## Agave API
* TACC's Science-as-a-Service platform
* Basis for iPlant Science APIs
* http://agaveapi.co/documentation/

## End of Day
* Workflow management system
* Integrate Docker and Agave apps
* Simple, programmable syntax for workflow
* Will be CWL-compatible (2016)
* https://github.com/joestubbs/endofday

## Project Members
* James Koltes
* Eric Fritz-Waters
* Matt Vaughn
* James Carson
* Brian Beck
* Jim Reecy