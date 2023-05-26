# Report Building Overview
The QC System needs to support a diversity of projects and report types. To that end we have developed a system of building qc reports that is modular and flexible. Reports are broken down into individual components[(see the Report Overview page for more info)](https://github.com/AllenInstitute/quality_control_ecosystem/wiki/QC-Report-Overview) and each of those components has a collection in the database where with descriptions and other pertinent information.

##Controlled Language Tags
Controlled language tags are 
**Fields**
* name_db: String
    * 
* name_display: String
    * description: 

* description: String
    * description: 

* example_image: Array
    * description: 

* identification_type: ENUM: []
* attempt_data_recollection_default: Boolean
* default_actions: Array
* impacted_data_streams: Array
[controlled language tags template json](database_templates/template_qc_tags.json) 

# Database Relationships Diagram
![MouseSeeks_db](https://github.com/AllenInstitute/quality_control_ecosystem/assets/37673624/790d6975-2247-43e5-8a93-19284b50eaf3)
