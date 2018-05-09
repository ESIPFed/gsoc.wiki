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
