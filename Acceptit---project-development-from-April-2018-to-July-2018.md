We (that is [Jascha Beste](https://github.com/Askir), [Erik Ziegler](https://github.com/erksch), [Elias Maas](https://github.com/Xhenet)[Marcel Schmidberger](https://github.com/MarcelSchmidberger)) worked on accepit during the summer term of 2018 as part of the Software engineering course at the HPI. 
In this article, we will document the state of the project we started with, outline our progress in development and name a few features that could be worked upon for further development.

# The starting point

We picked up the project in a let's say difficult state. As all developers, we started the project by installation and then worked our self through the readme. Countless errors arose during our first contact. 
By writing regression tests we tackled the problems one by one to create a working baseline for further development. But this significantly slower initial progress down.

# Progress

The following are the main tasks we accomplished

* it actually works now (remove numerous Bugs and Problems)
* acceptance tests can be committed/ versioned in git
* add custom user story browser to improve acceptance testing workflow
* allow multiple And statements in a scenario
* allow whitespaces in scenario title
* improved error printing for syntax in scenarios and user stories
* acceptance tests testing accept its core functionality
* dramatically improve test coverage
* Add documentation for next developers


Next, we will lock at some of these items and describe why they posed challenges

## The main challenges

### Acceptance tests in git

#### Explaining the problem
When you commit in squeak all the squeak objects need to be transformed to textfiles. 
This is done in Squot/MetaChello. By iterating through all packages and classes it takes converts classes and methods into files. Methods are saved in a file with the filename being the selector of the method.
To retrieve the selector of a method the Object parser is used.  This is done in ```addMethodDefinitionsForClass:methodProperties:in:extensionMethod:``` And here lies the problem: scenarios and steps are not parsable by the object parser. Unfortunately, the ```parserClass``` of the class containing the method is not respected. So they try to parse steps with the Object parser and fail and so does the commit.  

#### Our solution
We solved this by overriding the method and use our custom Parsers for User stories and Libraries which have to use the suffix ACStory and ACLibrary respectively. More details [here](https://github.com/hpi-swa-teaching/AcceptIt/wiki/Things-to-note-when-working-on-acceptit#problems-resulting-from-this-implementation`)

### Understanding the Project

Due to a lack of documentation, we struggled to find out what already works or should work and what was out the scope of the project. So you could never tell for certain whether something was a missing feature or a bug. Furthermore, the functionality of acceptit was unclear as there were no tests displaying its usage. We had to reverse engineer it all. This experience showed us the importance of documentation and we are determined to prevent the next group from having the same fate. 

# Whats next

Here are a few ideas about what could be done next:

* expand user story browser
* work on a proper fix for the git problem
* expand functionality with ```Scenario Outline``` and ```Background``` ([more details](https://docs.cucumber.io/gherkin/reference/))
* add ```But``` step
* refactoring: some methods are tagged with ```self flag: #refactor```