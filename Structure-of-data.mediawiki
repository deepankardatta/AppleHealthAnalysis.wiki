Apple Health data exported from an iPhone has the following files:

* export.xml - an Apple Health XML file
* export_cda.xml - data in Clinical Document Architecture (CDA) format

These files contain data from [https://developer.apple.com/documentation/healthkit/ HealthKit aware apps].

==export.xml==
This is the main store of data that the package will look at. One thing to note, after exploring all the data, is that data has different levels of granularity.

Currently the package only imports data that are labelled "Record". At some point I will work out what to do with "Workout", "Workout Event", etc.

==export_cda.xml==
This is generated to the [https://en.wikipedia.org/wiki/Clinical_Document_Architecture Clinical Document Architecture] format. I currently haven't got round to looking at this yet, and I suspect it will be more of use to users whose health care providers can supply data in this format.