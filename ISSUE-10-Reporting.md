# Introduction
This page is the location for all project reports related to the 2018 GSoC project titled [Recurrent Neural Networks applied in the time-series classification over a high resolution data](https://github.com/ESIPFed/GSoC/issues/10).

Student: [Evandro Carrijo](https://github.com/EvandroCT)
Mentor: [Lewis John McGibbney](https://github.com/lewismc)
ESIP PoC: [Annie Bryant Burgess](https://github.com/abburgess)

## Week 1: Community Bonding Period(23th April – 30th April)

Previous Action Items : None

Weekly Activity:
1. Took a first talk to [Lewis](https://github.com/lewismc) to establish a communication protocol;
2. Walked around the source code as much as the mailing list timeline to get familiar with the coding standards and workflow used within COAL project;
3. Put the project's testing toolkit (nosetests and Travis) into my study list;
4. I've also seen [this](https://groups.google.com/d/topic/coal-capstone/EO9LgYYahAY/discussion) discussion about feature extraction over very high-dimensionality data and pointed out a potential algorithm to tackle the issue;
5. Probed the threads related to Neural Networks and found those ones which I can use as resource in the project's scope:
* https://github.com/capstone-coal/pycoal/commit/3f58209288891d25e10a197c3f1a10c4b13ff7d4
* https://groups.google.com/d/topic/coal-capstone/Zb3Zvce_-Ig/discussion
* https://groups.google.com/d/topic/coal-capstone/82kqDt9lPAs/discussion

6. Also have read [this](https://groups.google.com/forum/#!topic/coal-capstone/MpNIhaXzl1s/discussion) interview to better understand the nontechnical aspects of the project, a good resource to become less layperson;
7. Probing the Issues page I found that the Classifier Callback would be the natural issue to solve, as the user will use this feature to choose the desired classification algorithm, mine included. I think this is also a good opportunity to get used to the source code and learn to perform the sanity tests workflow.

Next Week’s agenda :
1. Run the examples of the **examples** module;
2. Get used with ENVI datasets;
3. Discuss how orbital imagery can be used within project scope;
4. Analyze the [Classifier Callback](https://github.com/capstone-coal/pycoal/issues/122) issue and figure out how to colaborate.

Blockers/Problem Issues:

None yet.

Mentor’s comments : 
Things are going well... I am looking forward to Evandro taking on [Classifier Callback](https://github.com/capstone-coal/pycoal/issues/122) next week.

## Weeks 2, 3: Community Bonding Period(01th May – 13th May)

Previous Action Items :
1. Run the examples of the **examples** module;
2. Get used with ENVI datasets;
3. Discuss how orbital imagery can be used within project scope;
4. Analyze the [Classifier Callback](https://github.com/capstone-coal/pycoal/issues/122) issue and figure out how to colaborate.

Weekly Activity:
1. Tried to run the code of [Usage](https://capstone-coal.github.io/docs#usage) section of the Documentation Page in order to reproduce the same outcomes; got many issues. Also have ran the [example_mineral.py](https://github.com/capstone-coal/pycoal/blob/master/examples/example_mineral.py) code, successfully, but it took more time than expected and right now execution time is about 87h, unfinished;
2. After reading some docs (e.g. [ENVI Image Files](http://www.harrisgeospatial.com/docs/ENVIImageFiles.html) , [ENVI Header Files](http://www.harrisgeospatial.com/docs/enviheaderfiles.html)) and fetching many datasets at the *AVIRIS Data Portal*, got the feeling of the main features of the ENVI format such as the layout of the files' structure, interpolation methods and (no) compression;
3. It was agreed that we are going to start working with some of the AVIRIS and AVIRIS-NG flightlines that have some temporal and spatial coverage overlap, but Lewis will also look for a suitable orbital ENVI imagery;
4. Due to the complications while running through datasets, there was few time to perform the necessary tests to evaluate an eventual change of the mineral API. I'll talk to Lewis to grab some smaller dataset such that I can perform the sanity tests of coming changes.

Next Week’s agenda :
1. Grab a smaller dataset to be able to run and evaluate all available classification algorithms after the ISSUE-122 changes;
2. Talk to Lewis about a good region of study with a good spatiotemporal overlap and fetch it;
3. Perform activities of the 1st coding week of the project proposal, namely:
* Get remote sensed imagery of the same source acquired at different dates, which have all at least one common region;
* Use a shapefile to precisely specify a region to be clipped in all images (optional if all provided images have the exact same boundaries);
* Create a "daily basis" mosaic for those (possibly complementary) images that have more than one record within a day and overlapping regions.

Blockers/Problem Issues:
1. The time spent trying to make things work was expensive but, being optimistic, it was good for understanding the usage of the library as much as the computer resources constraints;
2. It'll be very important to work, at first, with a smaller scenario, under the risk of being unable to perform the sanity tests in a reasonable time.

Mentor’s comments :
