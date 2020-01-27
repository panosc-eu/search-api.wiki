The data model consists of ten models
* Dataset - information about an experimental run, including optional File, Sample, Instrument and Technique
* Instrument - beam line where experiment took place
* Document - proposal which includes the dataset or published paper which references the dataset
* Member - proposal team member or paper co-author
* Role - operator, author
* Person - human who carried out experiment
* Technique - common name of scientific method used
* Parameter - scalar measurement with value and units
* File - name of file and optionally location
* Sample - extract of material used in the experiment


https://confluence.panosc.eu/display/wp3/Data+Model


The Dataset consists of 4 mandatory fields
* Persistent Identifier or PID (string)
* Title (string)
* creation date (date)
* isPublic (boolean)
and an optional
* size

The dataset can have one Instrument only and several Techniques, Parameters, Files and Samples

The Instrument model has three mandatory fields, 
* ID, Name and Facility

In general the API is readonly with no DELETE, POST/PUT or PATCH requests.