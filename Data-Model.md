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


The **Dataset** consists of 4 mandatory fields
* Persistent Identifier or PID (string)
* Title (string)
* creation date (date)
* isPublic (boolean)

and an optional
* size (measurement with units(bytes))

The dataset can have one **Instrument** only and several **Techniques**, **Parameters**, **Files** and **Samples**

The **Instrument** model has three mandatory fields, 
* ID (string, e.g. a DOI)
* Name (String, e.g. Loki)
* Facility (string e.g. ESS)


The Technique model has two mandatory fields
* PID (string)
* name (string) 

The parameter model is intended for scientific measurements. It has two mandatory fields
* name (string, e.g. sample_pressure)
* value (number e.g 22)

and one mandatory where applicable field
* units (string e.g. bar)

In general the API is readonly with no DELETE, POST/PUT or PATCH requests.