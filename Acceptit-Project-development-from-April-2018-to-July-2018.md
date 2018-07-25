We (that is ) worked on accepit during the summer term of 2018 as part of the Software engineering course at the HPI. 
In this article, we will document the state of the project we started with, outline our progress in development and name a few features that could be worked upon for further development.

# The starting point

We picked up the project in a let's say difficult state. As all developers, we started the project by installation and then worked our self through the readme. Countless errors arose during our first contact. 
By writing regression tests we tackled the problems one by one to create a working baseline for further development. But this segnificantly slower initial progress down.

# Progress

The following are the main tasks we accomplished

* it actually works now (remove numerous Bugs and Problems)
* acceptance tests can be committed/ versioned in git
* add custom user story browser to improve acceptance testing workflow
* allow multiple And statements in a scenario
* allow whitespaces in scenario title
* improved error printing for syntax in scenarios and user stories
* acceptance tests testing acceptits core functionality
* dramatically improve test coverage
* Add documentation for next developers


Next we will lock at some of these items and discribe why they posed challenges

## The main challenges

### Acceptance tests in git

#### Explaining the problem
When you commit in squeak all the squeak objects need to be transformed to textfiles. 
This is done in Squot. By iterating through all packages and classes 

#### Our solution

# Whats next

Here are a few ideas about what could be done next:

* expand userstory browser 