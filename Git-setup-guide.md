The following will explain how to set up this git repo in your squeak image

## 1. create an empty folder for your git repo

navigate to your squeak image and create a folder in your Contents\Resources (e.g Contents\Resources\acceptit)

## 2. Open git browser

Open the git browser under Apps/Git Browser in the menu bar 

## 3. Clone Project

Right Click the project area and choose clone project. Now enter the clone URL from the github repo ``https://github.com/hpi-swa-teaching/AcceptIt.git`` and name it ``AcceptIt``

## 4. Checkout Changes

**The master should not be checked out! ** the master is not adapted for squeak git and might break your repo if checked out

To import changes visit the branch ``origin\develop``.
Run 
```smalltalk
Metacello new
  baseline: 'AcceptIt';
  repository: 'github://hpi-swa-teaching/AcceptIt/packages';
  get;
  load
```
in a workspace.
Now right click on the latest commit and select ``checkout objects``.

If you are prompted with missing MTFTestCase Classes then install it seperatly:

```
Metacello new
    baseline: 'Project12';
    repository: 'github://hpi-swa-teaching/Morphic-Testing-Framework:master/packages';
    load.
```
