# Report Components Overview
The QC System needs to support a diversity of projects and report types. To that end we have developed a system of building qc reports that is modular and flexible. Reports are broken down into individual components[(see the Report Overview page for more info)](https://github.com/AllenInstitute/quality_control_ecosystem/wiki/QC-Report-Overview) and each of those components has a collection in the database where with descriptions and other pertinent information.

## Controlled Language Tags
Specific information about controlled language tags are stored in the controlled_language_tags collection. 

### template & fields
A json template for creating new controlled language tags and adding them to the database can be found in this the database_templates folder of this repo as [template_controlled_language_tags](database_templates/template_controlled_language_tags.json). Each document in the controlled language tags collection contains the following fields: 

* **name_db:** _string_; internal database lookup name, must be unique
* **name_display** _string_; how the controlled language tag will be displayed in the report / webapp
* **description** _string_; further detailed description of the tag
* **example_images** _array of strings_; filepaths on the network to example images (still or gif) of the controlled language tag
* **identification_type** _ENUM: ['human', 'algorithm']_; how the controlled language tag is identified, 'human': manual human review, 'algorithm': algorithm identified
* **attempt_data_recollection** _boolean_; true- attempt to retake the session, false- do not attempt to retake the session
* **follow-up_actions** _array of strings_; name_db from follow-up_actions collection, list all follow-up actions as items in array
* **impacted_data_streams** _array of strings_; name_db from data_streams collection, list all impacted datastreams as items in array
* **module_groups** _array of strings_; name_db from module_groups collection, list all module groups whose modules utilize this controlled language tag

[[https://github.com/AllenInstitute/quality_control_ecosystem/blob/main/images/wiki/report_component_database/controlled_language_tags.png]]

### Database Relationship Diagram
Controlled language tags reference the follow-up_actions and module_groups collections and are referenced by the modules collection:
[[https://github.com/AllenInstitute/quality_control_ecosystem/blob/main/images/wiki/report_component_database/controlled_language_tags_UML.png]]

## Follow-up Actions
Specific information about follow-up actions are stored in the follow-up_actions collection. 

### template & fields
A json template for creating new follow-up actions and adding them to the database can be found in this the database_templates folder of this repo as [template_follow-up_actions](database_templates/template_follow-up_actions.json). Each document in the follow-up_actions collection contains the following fields: 

* **name_db:** _string_; internal database lookup name, must be unique
* **name_display** _string_; how the controlled language tag will be displayed in the report / webapp
* **description** _string_; further detailed description of the tag

[[https://github.com/AllenInstitute/quality_control_ecosystem/blob/main/images/wiki/report_component_database/follow-up_actions.png]]

### Database Relationship Diagram
Follow-up actions are referenced by the controlled_language_tags collection:
[[https://github.com/AllenInstitute/quality_control_ecosystem/blob/main/images/wiki/report_component_database/follow-up_actions_UML.png]]

## Metrics
Specific information about metrics are stored in the metrics collection. 

### template & fields
There are multiple templates for creating new metrics. 
* generic template:
* template for numeric metrics:
* template for visual metrics such as plots or images:

A generic metrics document contains the following fields:

* **name_db:** _string_; internal database lookup name, must be unique
* **name_display** _string_; how the metric name will be displayed in the report / webapp
* **description** _string_; further detailed description

[[https://github.com/AllenInstitute/quality_control_ecosystem/blob/main/images/wiki/report_component_database/metrics.png]]

### Database Relationship Diagram
Metrics are referenced by the modules collection:
[[https://github.com/AllenInstitute/quality_control_ecosystem/blob/main/images/wiki/report_component_database/metrics_UML.png]]

# Report Components Database Relationships Diagram
![MouseSeeks_db](https://github.com/AllenInstitute/quality_control_ecosystem/assets/37673624/790d6975-2247-43e5-8a93-19284b50eaf3)
