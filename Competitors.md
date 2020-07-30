# This page is being moved to [notion.so](https://www.notion.so/3f3e69007196418c8d8e11753bd7e929?v=68a11620902a4461922f459e819d1d3b)

https://www.notion.so/3f3e69007196418c8d8e11753bd7e929?v=68a11620902a4461922f459e819d1d3b

Comparison of similar projects: web platforms for distributed scientific computing.

## Most Similar

Project | Sponsor | Focus | Backend | > Size | Description
--------|---------|-------|-------|------|------------
[ChRIS](#chris)    | Boston Children's Hospital, RedHat | Neuroimaging | Python, Docker |150 users|That's us!
[Galaxy](#galaxy) | Penn State, Johns Hopkins, OHSU, Cleveland Clinic | Genomics | Python, XML | 120 public instances, 9,500 citations | "web-based platform for data intensive biomedical research" ... "makes advanced computational tools usable by non experts." [(Afgan et. al, 2016)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4987906/) [slides](https://training.galaxyproject.org/training-material/topics/introduction/slides/introduction.html)
[CBrain](#cbrain) | McGill (Canada) | Neuroimaging | Ruby, Boutiques (Docker) | 500 users | Accessing and processing of large data on high-performance computing infrastructures. [poster](http://mcin.ca/wp-content/uploads/2017/08/CBRAIN_Poster_Doyle_HBM_2017.pdf) [demo](https://github.com/aces/cbrain/wiki/User-Guides)
[brainlife.io](#brainlife) | | | | |
[VIP](#vip) | INSA Lyon (France) | Neuroimaging | Boutiques (Docker) | 750 users |  Web portal for medical simulation and image data analysis on the European Grid Infrastructure. [poster](https://project.inria.fr/fli/files/2015/03/VIP-poster.pdf)
[Airavata](#airavata) | Apache | General | Java, ??? | ??? | Compose, manage, execute, and monitor large scale applications and workflows on distributed computing resources such as local clusters, supercomputers,computational grids, and computing clouds. [demo](https://cwiki.apache.org/confluence/display/AIRAVATA/PEARC17+Building+Science+Gateways+using+Apache+Airavata+Tutorial+Agenda?preview=/70257478/71764631/Airavata-PGA-Hands-On.pptx)
[Flywheel](#flywheel) | Commercial | Medical | Matlab, Python, R | 14 universities | Not open source
[Terra](#terra) | Broad Institute | Genetics | Jupyter Notebook | | Requires Google Cloud, not open source

### ChRIS

http://chrisproject.org/

- prettiest UI
- Openshift
- Swift storage
- Schema blind, no enforcement of file types

### Galaxy

https://usegalaxy.org/

- Most popular
- Does not use Docker
- File types can be denoted

### CBrain

http://mcin.ca/technology/cbrain/

- No workflows (chain tools using directed acyclic graph)
- No visualization
- Upload/download using SFTP

# Brainlife.io

https://brainlife.io/

### VIP

https://www.creatis.insa-lyon.fr/vip/

- Very old ([2013](http://dx.doi.org/10.1109/TMI.2012.2220154)) yet surprisingly still [in use](https://www.creatis.insa-lyon.fr/vip/news.html)
- No workflows
- No visualization
- Public instance is free to use
- Provides FreeSurfer v5.3.0 (recon-all)

### Airavata

https://airavata.apache.org/

Notes incomplete.

### Flywheel

https://flywheel.io

Is not open source.

### Terra

https://terra.bio

Based on [cromwell](https://cromwell.readthedocs.io/en/stable/) and Google Cloud Platform. Share Jupyter notebooks and customize VMS to run them.

[Intro playlist on YouTube](https://www.youtube.com/playlist?list=PLh_zJaZ9uQ7P0w6bMLWgL8oDul2EiNlv6)

## Other

Apache Taverna, [no longer maintained](https://github.com/apache/incubator-taverna-engine/blob/master/README.md#taverna-project-retired).

### Not Relevant

These are meant for developers, not users. Workflows are coded up in a programming language (opposed to created in a web browser).

- [Flyte](https://eng.lyft.com/introducing-flyte-cloud-native-machine-learning-and-data-processing-platform-fb2bb3046a59)

