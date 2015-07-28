Zooniverse Aggregation Code
(mostly for Panoptes)

The main bit of code is in the algorithms folder. The main code is in the aggregation_api.py file. In aggregation_api.py, there is a class Aggregation. The constructor for Aggregation takes three params
- project_name
- environment
- project_id

The first two options are mostly just for development - in production they can be ignored. Project_id is the numerical id of the project according to Panoptes. Note if project_name and project_id are both none, Aggregation tries to work for Ourboros projects (currently just Penguins).

