These are some of the Standards we agreed upon when working on the project.
## Commit

### Commitmessage

This commit will... "Add the login screen. Ref #24"

* start capizalized
* point at the end
* add Referece

## Branch naming

initials-IssueNumber-short description

## Review

Code should be reviewed by at least one person, not involved writing it.

## Testing

use TDD
new code needs test coverage

# Coding Standards

* no linebreak in single line methods
* no space between ^ and return value
* point at the end of method if there is no explicit return

Something like this
```
methodName: aValue
 ^self doSomethingWith: aValue

anotherMethodName: aValue
 
 self value: doSomethingWith: aValue.
 self dontForgetThePointAtTheEnd.

```
## General
Use common coding practice when writing new code: Write small methods, refactor relentlessly, improve the system, write regressiontests when fixing bugs
