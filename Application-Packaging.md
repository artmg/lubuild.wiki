## Introduction

This page covers the process for taking application source code which has been developed, and packaging it ready for delivery to (L)ubuntu systems.

Specifically, it focusses on taking code in an existing **GitHub** repository, and using **Launchpad** to build the binaries and make them available for distribution via a Personal Package Archive (PPA).

It does not cover packaging of _Click_ or _Snappy_ applications, only .DEB packages.

## Research

* [Introduction to PPAs](http://developer.ubuntu.com/en/publish/other-forms-of-submitting-apps/ppa/) 

If you want to go further and submit the package for inclusion in the Ubuntu Software Centre, then start from http://developer.ubuntu.com/en/publish/other-forms-of-submitting-apps/my-apps-packages/


### to be checked

These links are still to be combed through for potential value...


## Steps

### code into Launchpad

According to https://answers.launchpad.net/launchpad/+question/250434 your code MUST be in Launchpad for it to build. You can either Upload it with **dput** or request an import...

* build your source package - https://help.launchpad.net/Packaging/PPA/BuildingASourcePackage
* dput - https://help.launchpad.net/Packaging/PPA/Uploading



### Choose between GitHub and Launchpad 'extras'

Assuming the code is in GitHub, and packages are in Launchpad, what about all those additional storage features:
* documentation
* bug trackers
* etc  

How do you choose which site to use for these? If you DON'T own the GitHub repo, then this makes your choice easier (i.e. you have no choice), but you might want to:
1. ensure that the Launchpad features explicitly direct users to the GitHub features
2. consider using Launchpad features ONLY for packaging relating documentation

## Other Notes

### Launchpad for code

If you had source code versions ALSO hosted on Launchpad, these articles may be of interest...
* To keep GitHub code versions mirrored into Launchpad http://design.canonical.com/2015/01/auto-syncing-revision-history-from-github-to-launchpad/
* Some ideas about syncing versions back from Launchpad to GitHub: http://stackoverflow.com/questions/10072713/launchpad-and-github-sync



