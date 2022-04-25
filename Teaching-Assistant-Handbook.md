- [1. Introduction](#1-introduction)
- [2. Gitlab Setup](#2-gitlab-setup)
  - [2.1. Find the project ID](#21-find-the-project-id)
- [3. Moodle Setup](#3-moodle-setup)
- [4. Grading an assignment](#4-grading-an-assignment)
  - [4.1. Download all submissions](#41-download-all-submissions)
  - [4.2. Download grading worksheet](#42-download-grading-worksheet)
  - [4.3. Import grades](#43-import-grades)
- [5. Utilities](#5-utilities)
  - [5.1. Test your assignment](#51-test-your-assignment)
  - [5.2. Resubmit](#52-resubmit)

# 1. Introduction

To set up an assignment, you must create a private repository on Gitlab where the submissions will be checked and a public one from where the students can fork their own private repositories. Also, a special block must be added at the course page level on Moodle that will handle the pulling of data from Gitlab.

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

It is recommended to fork www.example.com/user/base-checker for a faster start.

A typical assignment will have the above structure with the following files and folders of interest to teaching assistants:
- **src/** - Here the student will develop their solution according to the assignment's specification. Here, you can add a skeleton for the assignment.
- **local.sh** - A utility script used to check the assignment locally. It simulates a Gitlab pipeline.
- **Dockerfile** - Used to build the docker image for the Gitlab pipeline. The following is an example that should satisfy most cases:
```
FROM jokeswar/base-ctl
COPY ./checker ${CHECKER_DATA_DIRECTORY}
```
**NOTE**: The **base-ctl** image is based on the ubuntu:20.04 image and has the following additional packages installed: build-essential and python3.

**NOTE**: When the image is built the entire checker is copied into the docker image, to prevent the user from changing tests.

- **.gitlab-ci.yml** - The definition of the pipeline. You **must** change the image used to the one you built.
- **checker/** - The checker directory.
- **checker/checker.sh** - The entry point of the checker.

**NOTE**: You will need to generate an [access token](https://docs.gitlab.com/ee/user/profile/personal_access_tokens.html#create-a-personal-access-token) that will allow VMChecker to access Gitlab's API. Also, the project ID for the private repository is needed.

## 2.1. Find the project ID

1. Go to your project page
2. The ID is found under the project name

![project_id](https://user-images.githubusercontent.com/24795454/163970448-e4e47e5e-7739-4d09-a60b-b621ed5a0e33.png)

# 3. Moodle Setup

First, set up a Moodle [assignment](https://docs.moodle.org/311/en/Assignment_activity) with the following additional settings:
- Submission types &rarr; Submission types &rarr; File submissions
- Submission types &rarr; Maximum number of uploaded files &rarr; 1
- Submission types &rarr; Maximum submission size &rarr; 50kb
- Submission types &rarr; Accepted file types &rarr; zip
- Feedback types &rarr; Offline grading worksheet &rarr; true (enables feedback download)

Next, add a new VMChecker block on the current page by clicking on **Add a block** and selecting **VMChecker block** from the list.

![add_block](https://user-images.githubusercontent.com/24795454/164005615-a502d467-887a-40b9-8bd9-9a5a473a2f76.png)

Click on the gear and select **Configure VMChecker block**. Here you must fill in a couple of options for the **VMChecker settings** header:
- Enable autograding of submissions - If you want the assignment to be automatically graded with the mark from the checker
- Gitlab repository ID - The [project ID](#21-find-the-project-id) of your private repository
- Gitlab [private token](https://docs.gitlab.com/ee/user/profile/personal_access_tokens.html#create-a-personal-access-token) - The previously generated private access token
- Assignment - From the list select the assignment you want VMChecker to manage

**WARNING**: There is a one-to-one relationship between and assignment and a VMChecker block. Make sure there is **only one** VMChecker block per assignment.

Save!

# 4. Grading an assignment

## 4.1. Download all submissions

1. Go to the course page on Moodle
2. Click on the assignment
3. Click on the gear and from the drop down select **Download all submissions**

![download_all](https://user-images.githubusercontent.com/24795454/165136031-2bfaa0b1-4cdd-46e8-bd72-45435235e2e2.png)

**NOTE**: If you do not have permissions, the assignment page will show the upload form only.

## 4.2. Download grading worksheet

1. Go to the course page on Moodle
2. Click on the assignment
3. Click on **View all submissions**
4. From grading action select **Dowload grading worksheet**

![download_worksheet](https://user-images.githubusercontent.com/24795454/165139873-eb8bc93f-9814-43a7-a926-83c1d0320ccb.png)

**NOTE**: You can grade submissions and give feedback in the donwloaded csv.

## 4.3. Import grades

1. Go to the course page on Moodle
2. Click on the assignment
3. Click on **View all submissions**
4. From grading action select **Upload grading worksheet**

![upload_worksheet](https://user-images.githubusercontent.com/24795454/165139881-5fcc1496-1cf4-4fa7-bf32-4cf14d3108d6.png)

5. Upload the worksheet downloaded previously
6. After you preview the changes click **Confirm**

# 5. Utilities

## 5.1. Test your assignment

## 5.2. Resubmit
