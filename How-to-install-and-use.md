## How can I install SwaLint?
### Latest release

There are two ways of installing the latest release. You can either use a SAR file or Metacello.

#### SAR file
Go to the [latest release of SwaLint](https://github.com/hpi-swa-teaching/SwaLint/releases/latest), download the .sar file, drag and drop it into your image and choose "install SAR".  

#### Metaclleo
1. Make sure you have [metacello](https://github.com/Metacello/metacello) installed.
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



### Latest develop version

#### Metaclleo
1. Make sure you have [metacello](https://github.com/Metacello/metacello) installed.
2. Load the project with (it might ask you to click "Proceed" several times):
```Smalltalk
[Metacello new
  baseline: 'SwaLint';
  repository: 'github://hpi-swa-teaching/SwaLint:develop/packages';
  get;
  load: #default]
    on: MetacelloSkipDirtyPackageLoad
    do: [:e | e resume: false]
```

## How do I use SwaLint?
Click ```Apps > SwaLint Code Critics``` and the overview window will open.

On the left you will see all _Categories_ you can choose from. If you select one, the corresponding classes will be added in the middle window. The _Classes_ you select here are those, which will be linted.
The _Rules_ for the linting can be chosen on the right. In the top right corner you will see the _Linter Rules Categories_ you can choose from, among them you will find the concrete _Linter Rules_. If you select one you will see its description in the right bottom corner.  
You can also load and save your custom profile (set of linting rules) or load a preselected set of linter rules (defined by the SwaLint developers) when you right click in the _Linter Rules_ window. But be aware: It will only select rules whose categories are already selected in the window above. The profile saving is global, so you can also load those rules when opening a new linter instance.  
If you have made your selection you can choose whether you want to make a one time linting by clicking the _Run Selected_ button or configure the linter to run on every code change by clicking _Start AutoLinting_ that will show a defects-overview inspired by the _Test Auto Runner_.  
Furthermore you will find plenty of configuration options when clicking the _Options_ button. You can primarily set thresholds and enabled/disable the appearance of extra rules.