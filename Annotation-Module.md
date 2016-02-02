The annotation module is the core of the ResourceContracts. This living wiki document attempts to summarize the concept and working of the annotation module. 

### Technology used
[annotator.js](http://annotatorjs.org/) for annotating text based documents

[annotorious.js](http://annotorious.github.io/) for the annotating pdf, and used as annotatos.js plugin

### Background

Each annotation belongs to one annotation category. There are 95 such categories defined [here](https://docs.google.com/spreadsheets/d/1tRRcib0VNynipkk83m4Be1vRaSslCKHzoIxmmC1oPLQ/edit#gid=432371003). Each of the category belong to the topic (used to call cluster at several instances in the past). 

Several issues have been raised about linking annotation to multiple pages. Once such good use-case is from https://github.com/NRGI/resourcecontracts.org/issues/71


> Eg. Art 7 says "Company must have an EIA". Art. 50 says "Company must pay a fine if it does not comply with EIA".

> I want just one annotation that says: "The company must prepare an EIA and will be fined if it doesn't comply with it".

> But I want the annotation to link physically to Arts 7 and 50.

### Potential Solution

