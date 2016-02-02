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

#### Current annotation structure



### Potential Solution

Topic contains multiple categories. Each category may have one or more annotation. Each annotation may be linked to multiple pages at multiple instances.

"**Environment**" Topic has 4 categories viz

* Environmental impact assessment and management plan
* Environmental monitoring
* Water use
* Environmental protections

Say "**Environment monitoring**" has two different kinds of annotations linked to 5 pages. First annotation is linked to 3 pages and second to 2 pages. However first annotation may linked to different sections of 3 different pages. 

This should be the structure of the first annotation.

Topic | Category | Annotation | Section | Page
--------------- | -------------- | ------------- | -------- | -------
Environment | Environmental monitoring | annotation-text-1-here | annex-1 | 10
 | | | annex-3 | 12
 | | | Arts-50 | 50

Here "annotation-text-1-here" is the annotation text - which is linked to 3 different sections of 3 different pages. It could be in the same page (but in different locations) as well as in the case of the second annotation.

Topic | Category | Annotation | Section | Page
--------------- | -------------- | ------------- | -------- | -------
Environment | Environmental monitoring | annotation-text-2-here | Art-10 | 3
 | | | Arts-10 | 3

