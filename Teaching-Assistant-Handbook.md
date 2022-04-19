- [1. Introduction](#1-introduction)
- [2. Gitlab Setup](#2-gitlab-setup)
- [3. Moodle Setup](#3-moodle-setup)

# 1. Introduction

To setup an assignment, you must setup a private repository on Gitlab where the submissions will be checked and a public one from where the students can fork their own private repositories. Also a special block must be added at the course page level on Moodle that will handle the pulling of data from Gitlab.

# 2. Gitlab Setup

The private and public repositories must have the following structure:

```
├── checker/
│   ├── checker.sh
│   ├── input/
│   │   ├── test0
│   └── output/
│       ├── test0.ref
├── Dockerfile
├── .gitlab-ci.yml
├── local.sh
└── src/
    └── skel.c
```

It is recomended to fork www.example.com/user/base-checker for a faster start.

A typical assignment will have the above structure with the following files and folders of interest to teaching assitants:
- **src/** - Here the student will develop his/hers solution according to the assignment's specification. Here, you can add a skeleton for the assignment.
- **local.sh** - A utility script used to check the assignment locally. It simulates a Gitlab pipeline.
- **Dockerfile** - Used to build the docker image for the Gitlab pipeline. The following is an example that should satisfy most cased:
```
FROM jokeswar/base-ctl
COPY ./checker ${CHECKER_DATA_DIRECTORY}
```
**NOTE**: The **base-ctl** image is based on the ubuntu:20.04 image and has the following afditional packages installed: build-essential and python3.
**NOTE**: When the image is build the entire checker is copied into the docker image, to prevent user changing tests.

- **.gitlab-ci.yml** - The definition of the pipeline. You **must** change the image used to the one you built.
- **checker/** - The checker directory.
- **checker/checker.sh** - The entry point of the checker.

# 3. Moodle Setup

First, set up a Moodle [assignment](https://docs.moodle.org/311/en/Assignment_activity) with the following additional settings:
- Submission types &rarr; Submission types &rarr; File submissions
- Submission types &rarr; Maximum number of uploaded files &rarr; 1
- Submission types &rarr; Maximum submission size &rarr; 50kb
- Submission types &rarr; Accepted file types &rarr; zip
- Feedback types &rarr; Offline grading worksheet &rarr; true (enables feedback download)

Next, add a new VMChecker block in the current page by clicking on **Add a block** and selecting **VMChecker block** from the list.

![add_block](https://user-images.githubusercontent.com/24795454/164005615-a502d467-887a-40b9-8bd9-9a5a473a2f76.png)

Click on the gear and select **Configure VMChecker block**. Here you must fill in a couple of options for the **VMChecker settings** header:
- Enable autograding of submissions - If you want the assignment to be automatically graded with the mark from the checker
- Gitlab repository ID - The project ID of your private repository
- Gitlab private token - The previously generated private access token
- Assignment - From the list select the assignment you want VMChecker to manage

Save!

