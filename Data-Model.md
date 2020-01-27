The data model consists of ten models
* Dataset
* Instrument 
* Document
* Member
* Role
* Person
* Technique
* Parameter
* File 
* Sample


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