### Naming Conventions
* **Classes**	MyClass
* **Member functions**	myFunction
* **Member variables**	meaningfulName
* **Handles of GUIs**   uicontroltypeMeaningfulName

### Readability and Understandability
* avoid complex and condensed expressions
* use meaningful variable names
* do not add unnecessary spaces and blank lines
* use brackets for "if" statements (and also for similar statements such as e.g. "while")

### Commit Policy
* if you add new functions/classes ensure everything is documented properly
* all code should follow the coding conventions
* commit often! In particular: Make atomic commits, which means that each commit should contain exactly one self-contained change - do not mix unrelated changes, and do not create inconsistent states
* never "hide" unrelated fixes in bigger commits
* use issue related flags in front of each commit when appropriate, i.e. if your issue has the tag I-01, put [I-01] in front of the commit message
* write descriptive commit messages, which are self-contained, so people do not have to research the historical context to make sense of them