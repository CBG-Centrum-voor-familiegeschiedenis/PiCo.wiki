Welcome to the PiCo wiki! Here we post the minutes of the last meeting, which was: **February 2025**.

During the last meeting, we discussed three topics:

- Releasing a new version of the PiCo Model to phase out dependencies on the bio ontology, as the bio ontology is no longer maintained. picom:event will replace bio:event and concomitant concepts are included in the PiCo Terminology (picot).

- How to deal with the event-related data in the person-centred PiCo Model, such as marriage dates, divorce dates, marriage location, or registration dates. Here we concluded that we: 1) should store information as much as possible in existing properties related to the Person Observations, for example by dating the start and end of a marriage, i.e. date of marriage and divorce. 2) look for properties related to the source, for example the start and end date of the registration period. 3) Event-related information is only added if option 1 and 2 are not sufficient. However, the PiCo model will only support basic information like dates and location.

- The Digital Dutch Heritage Network (NDE) guidelines differ from the PiCo Model for describing place names and sources. We suggested minor modifications on the NDE guidelines for modeling place names to allow accurate descriptions of historical place names. We will implement the guideline that each sdo:ArchiveComponent needs a sdo:creator. The information in this field will be identical to the guidelines for the Records in Context hasOrhadAccumulator property, as PiCo already encourages data providers to describe their sources with both PiCo and RiCo.

The next meeting will be in April 2026.