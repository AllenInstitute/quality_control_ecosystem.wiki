# QC Reports Overview

In brief, QC reports are comprised of multiple QC modules. A QC module is a group of metrics & plots that are  unified by concept/purpose 
(e.g. evaluating animal stress, evaluating fluorescent signal quality). The name of the module should provide information about it's purpose and what is being evaluated. Each module has a clear qc outcome of pass, flag or fail, and follow-up actions are recommended depending upon what types of issues arise.

At the top of each report is a Report Summary table which lists all the report's qc modules and their current QC status and provides internal jump links to each of the modules. ![image](https://github.com/AllenInstitute/quality_control_ecosystem/assets/37673624/53226e81-8af0-43ea-adac-521b15f45b1a)

More Details information about report components can be found below

# Report Components

## Metrics, Plots & Images

## Modules
A QC module is a group of metrics & plots that are  unified by concept/purpose 
(e.g. evaluating animal stress, evaluating fluorescent signal quality). The name of the module should provide information about it's purpose and what is being evaluated. Each module has a clear qc outcome of pass, flag or fail, and follow-up actions are recommended depending upon what types of issues arise.

There are 3 basic types of modules in a report: 
* **Informational:** these provide information and context but quality control is not applied to these sections. 
These modules have a "-" in the report summary table and have a light gray banner behind the modules themselves
![informational_module](https://github.com/AllenInstitute/quality_control_ecosystem/assets/37673624/8706e172-c6e1-42be-acb5-69eea20f7fd1)

* **Automated:** modules comprised of numeric metrics to which thresholds are automatically applied on the back end. 
These modules are marked with "(automated)" in the report summary table and the module banners. Additionally any flags or thresholds that are automatically applied list "MouseSeeks" as the source and then reference the specific automated threshold in the notes section.
![automated_modules](https://github.com/AllenInstitute/quality_control_ecosystem/assets/37673624/f406bd6a-6fa6-4b54-9ecd-7f10bf215107)


* **Manual:** usually a mix of numeric metrics and images or plots. Human evaluation is required and controlled language tags are used to capture known issues. Manual modules will be listed as "incomplete" in the report summary table and module banners until a human and submitted qc. Once QC has been submitted the QC operators name will be recorded along with their evaluation.

![manual_module](https://github.com/AllenInstitute/quality_control_ecosystem/assets/37673624/36dcde9a-b99c-4b5b-a71c-f3f3abd15ae4)

## Module Anatomy
### Current QC Status and History

Current QC Status and qc history are located in the top left portion of a module: 
![qc_status_history](https://github.com/AllenInstitute/quality_control_ecosystem/assets/37673624/3c51386e-d84b-4540-a259-82be2d96b886)

**Current Status**

The current status table shows the overall current status as well as all the individual tags (flags or fails) that are currently active. 
The overall current status is just dictated by whatever the most severe tag is, and there are 4 options:  

* incomplete: for manual modules, this means that manual review has not been submitted yet and that it still needs to be done
* pass: there aren't any issues with the data
* flag: there are issues with the data that require a follow-up action but the data is still a candidate for public release
* fail: there are severe issues with the data that impact is candidacy for public release

All currently active tags are listed with their severity in the table below the overall status. This table also lists the 'source' aka who assigned them (the indiviudal qcer or 'mouseseeks' if automated) and then what controlled language tag or automated threshold was identified. 

Current Status Table Example: 
![current_status_fail](https://github.com/AllenInstitute/quality_control_ecosystem/assets/37673624/5771bfd5-c15d-47eb-b63a-3659a0fc419c)

**QC History**

This table lives just below the current status table and shows a record of all previous qc decisions even though they are no longer active. For example you may see the history of some tag being applied and then later removed by a project lead. Or in another example perhaps a project lead overrides some automated thresholds. 

### Automated thresholds

### Controlled language tags

### Follow-up actions































