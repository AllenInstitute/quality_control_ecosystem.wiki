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
Current QC Status and qc history are located in the top left portion of a module.
![image](https://github.com/AllenInstitute/quality_control_ecosystem/assets/37673624/94042948-5a2b-450a-b2fe-32e206543fb3)

There are 4 options for the overall current status:
* incomplete: for manual modules, this means that manual review has not been submitted yet and that it still needs to be done
![qc_current_status](https://github.com/AllenInstitute/quality_control_ecosystem/assets/37673624/0de79955-bc10-4834-8cd3-ef32ce74b2f8)

* pass: there aren't any issues with the data

![image](https://github.com/AllenInstitute/quality_control_ecosystem/assets/37673624/021fcf42-1e47-4686-be84-581a338ea2c0)
![image](https://github.com/AllenInstitute/quality_control_ecosystem/assets/37673624/26f29c0a-6540-4fb8-8502-23c0f33b6a20)


* flag: there are issues with the data that require a follow-up action but the data is still a candidate for public release
![qc_current_status_flag](https://github.com/AllenInstitute/quality_control_ecosystem/assets/37673624/2332f1e1-6c46-44d4-b807-2280602344d5)

* fail: there are severe issues with the data that impact is candidacy for public release
![image](https://github.com/AllenInstitute/quality_control_ecosystem/assets/37673624/f7ada32c-8859-4ca1-aa2c-7edc56c4bad6)

The current status is dictated by the most severe tag. For example if a module has 3 tags that indicate a flag, and 1 that indicates a fail, the current status will be fail. 






## Controlled language tags

## Follow-up actions































