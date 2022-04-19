- [1. Repository structure](#1-repository-structure)
- [2. Local testing](#2-local-testing)
- [3. Develop through Gitlab](#3-develop-through-gitlab)
  - [3.1. Find the project ID](#31-find-the-project-id)
- [4. Develop locally](#4-develop-locally)

# 1. Repository structure

```
├── checker/
│   ├── checker.sh
│   ├── input/
│   │   ├── test0
│   └── output/
│       ├── test0.ref
├── Dockerfile
├── local.sh
└── src/
    └── skel.c
```

A typical assignment will have the above structure with the following files and folders of interest to students:
- **src/** - Here the student will develop his/hers solution according to the assignment's specification
- **local.sh** - A utility script used to check the assignment locally. It simulates a Gitlab pipeline

# 2. Local testing

**Prerequisites**: [Docker](https://docs.docker.com/engine/install/ubuntu/#install-using-the-convenience-script) installed on the system and available to the user.

Simply run ```./local.sh```. It will build a local image that will run the checker in an environment similar to a Gitlab pipeline.

# 3. Develop through Gitlab

To submit an assignment that was solved using Gitlab an **access token** and a **project ID** are required.

Create an [access token](https://docs.gitlab.com/ee/user/profile/personal_access_tokens.html#create-a-personal-access-token).

**NOTE**: The access scopes for the token are: **api** and **read_api**.

**NOTE**: Make sure to store the access token after creating it. Once the page is closed you will **not** be able to retrieve the token.

## 3.1. Find the project ID
1. Go to your project page
2. The ID is found under the project name

![project_id](https://user-images.githubusercontent.com/24795454/163970448-e4e47e5e-7739-4d09-a60b-b621ed5a0e33.png)

Finally, go to your course on Moodle, fill in the token and the project ID, and click Submit. Moodle will archive all the files found in your **src/** directory, run them through the Gitlab pipeline and then grade your assignment. The checker output will be added as teacher feedback.

# 4. Develop locally

Archive all the files found in your **src/** directory and upload them to the correct assignment on Moodle. After the submission is checked, the checker output will be added as teacher feedback
