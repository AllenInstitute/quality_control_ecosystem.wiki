# QC Reports Overview

In brief, QC reports are comprised of multiple QC modules. A QC module is a group of metrics & plots that are  unified by concept/purpose 
(e.g. evaluating animal stress, evaluating fluorescent signal quality). The name of the module should provide information about it's purpose and what is being evaluated. Each module has a clear qc outcome of pass, flag or fail, and follow-up actions are recommended depending upon what types of issues arise.

At the top of each report is a Report Summary table which lists all the report's qc modules and their current QC status and provides internal jump links to each of the modules. 

[[https://github.com/AllenInstitute/quality_control_ecosystem/blob/main/images/wiki/qc_report_overview/Report_overview.png]]

More Details information about report components can be found below

# Module Types

There are 3 basic types of modules in a report: 
* **Informational:** these provide information and context but quality control is not applied to these sections. 
These modules have a "-" in the report summary table and have a light gray banner behind the modules themselves
[[https://github.com/AllenInstitute/quality_control_ecosystem/blob/main/images/wiki/qc_report_overview/informational_module.png]]


* **Automated:** modules comprised of numeric metrics to which thresholds are automatically applied on the back end. 
These modules are marked with "(automated)" in the report summary table and the module banners. In certain circumstances operators may override automated thresholds. If a manual override of an automated threshold occurs it is tracked.
[[https://github.com/AllenInstitute/quality_control_ecosystem/blob/main/images/wiki/qc_report_overview/automated_modules.png]]


* **Manual:** usually a mix of numeric metrics and images or plots. Manual modules require human evaluation and controlled language tags are used to capture known issues. Manual modules will be listed as "incomplete" in the report summary table and module banners until a human and submitted qc. Once QC has been submitted the QC operators name will be recorded along with their evaluation.
[[https://github.com/AllenInstitute/quality_control_ecosystem/blob/main/images/wiki/qc_report_overview/manual_module.png]]



# Module Anatomy
There are 3 basic components to all non-informational, qc-able  modules: 
* **QC Status & History**: shows the current overall qc status of the module (ie what QC decision was made) as well as the history of qc decisions.
* **Flag & Failure Tags**: Tags of known issues that reviewers can apply to a particular module.
* **Metrics & Plots**: The metrics and plots that are being evaluated either manually or automated.
[[https://github.com/AllenInstitute/quality_control_ecosystem/blob/main/images/wiki/qc_report_overview/ModuleAnatomy.png]]


## Current QC Status and History

Current QC Status and qc history are located in the top left portion of a module: 
![qc_status_history](https://github.com/AllenInstitute/quality_control_ecosystem/assets/37673624/3c51386e-d84b-4540-a259-82be2d96b886)

### Current Status

The current status table shows the overall current status as well as all the individual tags (flags or fails) that are currently active. 
The overall current status is just dictated by whatever the most severe tag is, and there are 4 options:  

* **incomplete**: for manual modules, this means that manual review has not been submitted yet and that it still needs to be done
* **pass**: there aren't any issues with the data
* **flag**: there are issues with the data that require a follow-up action but the data is still a candidate for public release
* **fail**: there are severe issues with the data that impact is candidacy for public release

All currently active tags are listed with their severity in the table below the overall status. This table also lists the 'source' aka who assigned them (the indiviudal qcer or 'mouseseeks' if automated) and then what controlled language tag or automated threshold was identified. 

**Current Status Example**
In the example below you will see that the overall status is Fail. This is an automated section where there was 1 failure tag, 2 flag tags and another tag that had a manual override.

[[https://github.com/AllenInstitute/quality_control_ecosystem/blob/main/images/wiki/qc_report_overview/current_status_fail.png]]


### QC History

This table lives just below the current status table and shows a record of all previous qc decisions even though they are no longer active. For example you may see the history of some tag being applied and then later removed by a project lead. Or in another example perhaps a project lead overrides some automated thresholds.

**History Example**
In this example of qc history you see that the section was previously passed without incident, but if you look at the current status there is an active flag.
[[https://github.com/AllenInstitute/quality_control_ecosystem/blob/main/images/wiki/qc_report_overview/qc_status_history.png]]


## Flag & Failure Tags
Flags and Failure tags are added to reports in different ways depending upon the module type. 

### Controlled Language Tags
Manual modules utilize "Controlled language tags" which are brief descriptions that capture known issues that a simple metric and threshold do not cover. A more detailed description for the tags can be found by clicking the "information" icon next to the tag.

[[https://github.com/AllenInstitute/quality_control_ecosystem/blob/main/images/wiki/qc_report_overview/Controlled_language_tags_manual.png]]

Operators may select as many controlled language tags as apply to a module.  The severity and follow-up actions of each tag are tracked in a back-end database and appear in the current qc status section and follow-up actions section as soon as qc is submitted for that module.


### Automated Thresholds
Automated thresholds are used in both manual and automated modules and are applied to numeric metrics. Thresholds for numeric metrics are stored in a back-end database and are automatically applied. The "source" column in the qc status and history tables will show-up as "MouseSeeks" for all automatic thresholds. These metrics that exceed their automatic threshold will turn yellow or red in the metrics table.
[[https://github.com/AllenInstitute/quality_control_ecosystem/blob/main/images/wiki/qc_report_overview/automated_threshold_fail.png]]

QC-ers can manually override these thresholds when necessary by selecting the pencil button to the right of the metric and providing a reason for the override. The metric will then appear with the manual override status in the current status section. 

[[https://github.com/AllenInstitute/quality_control_ecosystem/blob/main/images/wiki/qc_report_overview/Automatic_threshold_override.png]]

[[https://github.com/AllenInstitute/quality_control_ecosystem/blob/main/images/wiki/qc_report_overview/manual_override_results.png]] 


























