# Welcome to the SwaLint wiki!
## What is SwaLint?
SwaLint is a code critics tool for Smalltalk projects. It provides you over 150 different rules from ten different categories, that will lint your code to make it easier for you to find defects and code smells, give you an overview over your software system and its metrics to increase the overall code quality. 
## How can I install it?

There are two ways of installing the latest release. You can either use a SAR file or Metacello.

#### SAR file
Go to the [latest release of SwaLint](https://github.com/hpi-swa-teaching/SwaLint/releases/latest), download the .sar file, drag and drop it into your image and choose "install SAR".  

#### Metaclleo
1. Make sure you have [metacello-work](https://github.com/dalehenrich/metacello-work) installed.
2. Load the project with (it might ask you to click "Proceed" several times):
```Smalltalk
[Metacello new
  baseline: 'SwaLint';
  repository: 'github://hpi-swa-teaching/SwaLint:release/packages';
  get;
  load: #default]
    on: MetacelloSkipDirtyPackageLoad
    do: [:e | e resume: false]
```

## How do I use it?

## How can I contribute?

## What are our plans for the future?
