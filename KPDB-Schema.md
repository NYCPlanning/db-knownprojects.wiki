Field | Definition
-- | --
Source | The name of the dataset the project came from
Record ID | The ID of the project from the source dataset
Record name | The name of the project as provided by the source
Borough | The borough the project is located within
Status | The current phase of the project
Type | The type of project. For DOB jobs this would be NB, Alt, etc.
Units gross | The proposed number of units associated with the project as reported in the source data
Units net | The number of future units that should be counted as part of the project after removing completed DOB units and deduplication
Units built within 5 years | The number of units that should be completed within the next 5 years
Units built within 5-10 years | The number of units that should be completed within the next 10 years
Units built after 10 years | The number of units that should be completed sometime after 10 years from this year
Phasing assumption rational | The planner’s rationale for the timeline of a project
Phasing: Assumed or Known | Boolean.  True if the phasing assumptions are known 
NYCHA | Boolean. True if this is a NYCHA project
Group Quarters | Boolean. True if this is a Group Quarters project
Senior Housing | Boolean. True if this is a Senior Housing project
Assisted Living | Boolean. True if this is an Assisted Living project
Inactive | Flag to indicate if the project is inactive or not. If we do not include DOB inactive jobs we will exclude this field
Project ID | ID the groups records together into a single project