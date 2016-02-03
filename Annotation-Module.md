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
 | | | Art-50 | 50

Here "annotation-text-1-here" is the annotation text - which is linked to 3 different sections of 3 different pages. It could be in the same page (but in different locations) as well as in the case of the second annotation.

Topic | Category | Annotation | Section | Page
--------------- | -------------- | ------------- | -------- | -------
Environment | Environmental monitoring | annotation-text-2-here | Art-10 | 3
 | | | Art-10 | 3

Once the annotation is structured in above model, we can then show the annotations in the list as follows. Page number will be linked to specific annotation locations in the content (either text or pdf).

    Environment
        - Environment Monitoring
          - annotations-text-1-here
            - Pg 10 (annex-1), 12 (annex-3), 50 (Art-50)
          - annotations-text-2-here
            - Pg 10 (Art-10), 10 (Art-10)

Or we could now present this as follows 

    Environment
        - annotations-text-1-here
          - Environment Monitoring
            - Pg 10 (annex-1), 12 (annex-3), 50 (Art-50)
        - annotations-text-2-here
          - Environment Monitoring
            - Pg 10 (Art-10), 10 (Art-10)

### User Interface

#### Annotation Editor

Here's how annotation is added/inserted to the document.

----

Add first annotation ( in Environment Monitoring) in page 1 

![image](https://cloud.githubusercontent.com/assets/120488/12781563/3ee3bfc4-ca9d-11e5-9608-1fb6c19796ef.png)

![image](https://cloud.githubusercontent.com/assets/120488/12781570/536406d4-ca9d-11e5-83b7-f361ef819994.png)

--

Add new annotation in the same page

![image](https://cloud.githubusercontent.com/assets/120488/12781591/6f1a8718-ca9d-11e5-835d-1fb08cd454ce.png)

--

Select "Environment Monitoring", the list of annotations under "Environment Monitoring" will be listed. You will see the message that "Parent annotation text will be used" so you can't add/edit text there.

![image](https://cloud.githubusercontent.com/assets/120488/12781605/7fdb9c2c-ca9d-11e5-8f09-1a417fd8412f.png)

--

Now if you look at page 12, you will see link to parent annotation

![image](https://cloud.githubusercontent.com/assets/120488/12748423/3a156914-c9d2-11e5-9d97-e8f157659e2b.png)

--

Similarly in page 11, you will see link to child annotation. 

![image](https://cloud.githubusercontent.com/assets/120488/12748426/427a41c4-c9d2-11e5-89da-a6161c01a9e4.png)

--

Similarly adding more child annotations will show the links of parent and siblings as well when viewing annotation. 

![image](https://cloud.githubusercontent.com/assets/120488/12748539/0cd87792-c9d3-11e5-88f1-171ff5fdb9c2.png)

----

#### Annotation Viewer

Here's how annotations are viewed in a list. 


Here's how annotation is viewed in the document.


### Terminology

**Annotation** - Any note that can be added to the text or pdf content. 

**Section** - Annotation may be added to different articles of the content, to different annexes of different pages. These are called section.

**Category** - Each of the added annotation belongs to one and only one category. There are 95 categories defined so far. 

**Topic** - Each of the category belongs to one of these topics. Topics group the categories. There are 6 topics defined, which group 95 categories.

**Parent Annotation** - If the annotation points to more than one locations (could be in the same page or different pages) in the document, then the annotation that is created first is parent annotation; because subsequent annotations would link to that annotation.