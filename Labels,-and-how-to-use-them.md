# Issue type
These are labels indicating what kind of a ticket this is. They relate to how their topic relates to the project as a whole.

## bug
Issues about something not working as intended. Original post should include the following information:
* platform (operating system, architecture)
* version of package in question
* steps suitable to reproduce the problem
* error message/console output
* if you are willing to share: log files

## enhancement
Issues that introduce new functionality. Original post should include the following information:
* description of desired functionality
* a (prosaic) description of a use case

Optionally add suggestions/ideas about how to implement the feature. As always, [
PRs](https://github.com/elbenfreund/hamsterlib/blob/develop/CONTRIBUTING.rst) are always welcome. :)

## duplicate
Indicates that the issues topic has been addressed in another one before and all discussion/comments should happen in the referenced thread instead.

## question
Indicates that the issue is less about actual code/functionality but concerns a question about the package.

## wontfix
Indicates that the subject of the issue has been evaluated and considered, but will not be dealt with. Issue thread should give a rationale of why so.

# Contribution helpers
These labels purpose is to encourage potential contributers to find something to work on and to lower the entry barrier by pointing out skills needed to address the issue.

## easy
Indicates [low-hanging fruits](http://www.urbandictionary.com/define.php?term=low-hanging%20fruit). These tickets generally should fit the following requirements:
* no comprehensive knowledge of the entire code base needed
* no particular 3rd party library familiarity required
* most likely does not involve long term effort
* no elaborate design decisions involved

## help needed
Designates issues which seem to require a certain skill currently not available to the core developers. Such issues are unlikely to be solved unless a contributer with the required skill set steps forward to help out. Giving pointers to domain specific resources or best practices may already be enough. This does not necessarily imply that all the actual coding has to be done by the person providing the desired skill.

## maintenance
Indicates issues that are neither bugs nor features or qualify for proper refactoring but instead deal with all those little errors that one usually encounters while browsing the code base while dealing with a different issue. Prime examples are poor documentation, bad naming, typos etc...

## documentation
Those issues do not require actual coding or even necessarily python knowledge at all but deal with documenting the project itself. It may be used to indicate improvements to the code documentation, in which case a basic familiarity with the language and code layout is highly desirable. However, it may also be used for issues dealing with front end user facing documentation that elaborates on how to use the package in a plain natural language.

## research needed
Indicates issues that raise questions that require further research about best practices, available alternative solutions, external libraries or licensing issues.

# Process indication
Labels indicating the issues status within the established workflow.

## in progress
Work on the issue has been started already. If possible try not to start new work on it but rather try to get in touch with whoever is assigned to the issue.

## needs review
A pull request has been created and needs to be reviewed before this issue may be closed.

## ready
The issue has been screened by the core devs and may be worked upon at your leisure :)