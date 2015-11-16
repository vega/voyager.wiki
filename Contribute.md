Interested in helping to improve Voyager? 
Here are some ways to contribute. 

- Find a bug? Report it, or better yet, fix it and send a pull request! Bug reports should be submitted as issues on GitHub. Please include sufficient details that others can reproduce the bug.

- Fix [bugs](https://github.com/uwdata/voyager/labels/bugs) and add new features to Voyager.  There are a number of issues that we have labelled as [help-wanted issues](https://github.com/uwdata/voyager/issues?q=is%3Aopen+label%3A%22help+wanted%22) in the issue tracker.

- Voyager shares a number of common components with PoleStar.  We have [a number of ideas for extension in the PoleStar’s Contribute page](https://github.com/uwdata/polestar/wiki/Contribute#common-interface-for-polestar-and-voyager-and-other-vegavegalite-applications). 

Also feel free to take a look at contribute pages of relevant projects. 
- [Vegalite: Contribute](https://github.com/uwdata/vegalite/wiki/Contribute)
- [PoleStar: Contribute](https://github.com/uwdata/polestar/wiki/Contribute)
- [Compass: Contribute](https://github.com/uwdata/compass/wiki/Contribute)

## Tutorial 

- Help us write a tutorial for Voyager 

## Common Interface for Voyager and Polestar applications.

### Data Management
- implement raw data viewer

- persistent storage for sharing uploaded data 

### Features for analysis
- Filter
    - Quick Filter/Dynamic Query UI ([#2](https://github.com/uwdata/polestar/issues/2))
    - Add more complex filter UI
- Sorting ([#113](https://github.com/uwdata/polestar/issues/113))
- More Complex UI for Data Transformation (depending on vegalite’s derive new values feature) 

- implement better univariate summary, possibly with histograms 
([#144](https://github.com/uwdata/polestar/issues/144))

- extend schema viewer e.g., allow organizing fields into group, manual ordering ([#261](https://github.com/uwdata/polestar/issues/261))

- UI & Back-end for Data Transformation
  - In-memory Data Management Layer
  - Data Management Server

### Features for Provenance & History
- extend bookmark views ([#263](https://github.com/uwdata/polestar/issues/263))
- allow annotating visualizations ([#199](https://github.com/uwdata/polestar/issues/199))
<!-- - add history view -->

### Feature for sharing & integrating 
- export to Vega-Editor 
- export to lyra feature ([#7](https://github.com/uwdata/polestar/issues/7))