## Git flow

* Understanding Git Flow
	+ please [read this philosophy] (www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)
	+ and [this cheets] (danielkummer.github.io/git-flow-cheatsheet/index.html)
	+ any activity related to new functionality or experiments is doing only with Features (see git flow) - NO new custom branches
	+ any activity related to fixing unwanted state of production is doing only with Hostfixes (see git flow) - NO new custom branches
* Merge conflicts
	+ that would be great an author of a commit was asked about which lines should be taken info account. Cause now we have problems with new code overridings which force us to loose the time again.
* Commits messages
	+ We should not use some messages for git commit like: "fix", "fixes", "error" etc. Message should be more meaningful, cause we won't find out if real problems start comming

### Branches and naming conventions
* master - production enviroment
* develop - development enviroment
* feature - for features
* release - for releases
* hotfix -  for hot fixes

### Command line cheats
![Git flow command line cheats](http://dl2.joxi.net/drive/0000/3172/44132/151014/9dfdf14fc4.jpg)

### GUI programms
* [windows, mac](https://www.sourcetreeapp.com)
* [linux](http://www.syntevo.com/smartgit) free for non-commercial use

## Other
### JavaScript 3-rd party code using
It is not a good idea to write in `bower.json` version `latest`. We should write the version we are currently working on, otherwise we have what we have - spending dozen of time on project installation figuring out why it is not working after 6 months.