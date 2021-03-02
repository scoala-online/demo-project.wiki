# Project Setup

This file will explain the process of setting up the tools needed for using the project and for creating other projects like this.

## Prerequisites

First, a few things are needed in order to work with the project: 

### Git

- **Git** is used for version control, it can be downloaded __[here](https://git-scm.com)__.
### JDK

- We are developing in **JDK 11**, so we need to download any **JDK > 11** ( **OpenJDK** can be downloaded from __[here](http://jdk.java.net/archive/)__).

### Node

It is recommended that **Node** is installed through **NVM** ( *Node Version Manager* ).

> In case **Node** is already installed on your machine, you have to uninstall it by going to **Apps & Features** -> **Node** -> **Uninstall**.
Additionally, you have to remove any leftover files in **AppData/Roaming/** and **AppData/Local**. The directories you need to remove are **npm** and **npm cache**.

---

- **NVM** is used for easily updating and managing the versions of **Node**, which is critical for properly working with **NX**.
> We are developing using the current **LTS** ( *Long Term Support* ) version.
>> **NVM** can be found __[here](https://github.com/coreybutler/nvm-windows)__ ( or __[here](https://github.com/nvm-sh/nvm)__, if you are using Linux/Mac )
- Now, for installing **Node** you need to open your terminal of choice as **Administrator**
  - Run `nvm install 14.16.0` ( *Current Node LTS* )
  - Run `nvm use 14.16.0`

### NPM

- **NPM** ( *Node Package Manager* ) is used for managing project dependencies and other packages. It comes with the installation of **Node**, but it is good to make sure you are using the latest version.
  - Run `npm i -g npm@latest`

### Git CZ

- **Git CZ** is used as a wrapper to **git commit** for making better structured commits
  - Run `npm i -g git-cz`

### NX

- **NX** is the monorepo management tool that we use
  - Run `npm i -g nx@11.4.0` 

---

# Installation

> The project may rely on some environment variables in order to work

1. First, clone the repo
  - Run `git clone https://github.com/scoala-online/demo-project`
  > Or use any preferred software ( *such as GitKraken* ) in order to do this

2. Run `npm install`
  > This will install all the dependencies of the project

3. The apps now can be ran ( *served* ) by running these commands:
```
nx serve java-api
nx serve react-app
```

---

# Creating a Workspace

