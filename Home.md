### Motivation

Current source control and comparison tools compare source files line by line and provide a plain text output of the differences between the source files. This plain text output typically includes the list of files modified, lines of text added, and lines of text removed from a file. This causes frustration for the reviewer as they are forced to compare each line of changes made to determine the type of change, and its meaning in the context of the original and the modified file. The SimpleDiff software is designed to eliminate this frustration by providing users with a visual of the semantic comparison of the source files. This will help to make code reviews quicker and easier for all parties involved. Consequently, less time will be needed to review individual lines of code by instead reviewing the summarized concepts that have been changed in each file.

### The Customer

The intended customers are teams who leverage GitHub’s Pull Request feature to collaborate on a single code base.  

### Scope

The proposed implementation will present a web based visual comparison of source files with respect to the semantics of the programming language used. The software will be designed to integrate with GitHub to help make code reviews easier. For example, when renaming a variable, our solution would provide a concise high level description indicating that a variable has been renamed in the file.

### Development Process

[Process Overview](https://github.com/itsAlexNguyen/SimpleDiff/wiki/Development-Process)