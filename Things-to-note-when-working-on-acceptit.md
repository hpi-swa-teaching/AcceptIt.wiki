# Introduction to Acceptit Parsers and Compilers
Acceptit works by overriding `parserClass` and `compilerClass` for the *ACLibrary* and *ACUserStory* classes. The corresponding classes in the code are *ACLibraryParser*, *ACScenarioParser* and *ACLibraryCompiler*, *ACScenarioCompiler* respectively. These classes have one important callback that is overriden that enables us to parse **Cucumber Style** Syntax to normal Smalltalkcode. These callbacks are `parse:class:` and `compile:in:notifying:ifFail:`.  
There are a few more methods overridden in the parsers and compilers, which are used for less important callbacks from the system. The UserStory Parser class also functions as our **ShoutParser** for Userstories (handles sytling in the browser), while the Library with it's steps has it's own ShoutParser class.  


`compile:` and `parse` essentially do the same thing. They get the code from the system which will either be a normal method or a code snippet in cucumber syntax, translate that code snippet to real Smalltalk code and then call the normal **Parser** and **Compiler** with that translated code.  
If for whatever reason the code cannot parse through the corresponding grammar and semantic classes. The compilers either throw an OhmError to highlight to the user what went wrong (`Expected a 'Given' instead of 'give'`) or try to proceed with the untranslated code. This is important in case of the library because we want to enable to write normal code outside of step definitions aswell.

Grammars and Semantic in Acceptit are realized with the [Ohm-S Framework](https://github.com/hpi-swa/Ohm-S). We have three of those in total. Our grammars decide wether a string is a valid instance of the corresponding language, while the semantics decide what to do with that string if it is a valid sentence. In our case the String gets parsed to a dictionary, which is then translated to Smalltalk code in the ACTranslator.
1. UserStory Grammar/Semantic: A UserStory in accpetits context is anything like this:
```
example story
As a developer
I want to eat cookies
In order to be happy
```
This isn't really parsed to any smalltalk code but just saved in the userstory classes to display as definition in the browser instead of the normal class definition.

2. Scenario Grammar/Semantic: A Scenario in acceptits context is anything like this:
```
Given I open the cookie jar
When I take out on cookie
And eat that cookie
Then I should be able to taste a cookie on my tongue
```

3. Library Grammar/semmantic: These are responsible of parsing a step that could look like this:
```
(given) I open the :aJar
   aJar openBy: self.
```

# Problems resulting from this implementation
1. Everytime the grammar or semantic is changed it is important not to forget to recompile the corresponding grammar class. So for example if I want to remove the braces around step definitions and write `given` isntead of `(given)` I have to call `ACLibraryGrammar recompile` in the workspace afterwards for the changes to take effect.

2. To commit our custom compiled methods, a method inside of MetaCello was overridden. This method is called: `addMethodDefinitionsForClass:methodProperties:in:extensionMethod:` it is located in an extra package called **acceptit-GITPATCH**. Sadly MetaCello doesn't respect `parserClass` and always uses the default Parser which can **only** parse smalltalk code. Fixing this is very difficult though. So as a work around we've come to the conclusion that all Library just have to have the suffix *ACLibrary* and all userstories have to have the suffix *ACStory* which will then be checked inside of the overridden method.

3. Testing with coverage is disabled. Sadly because of some metaprogrammin happening in the ACUserStory class, testing with coverage in SmalltalkCI leads to a crash. If you try test coverage inside the image it should work out fine though. The corresponding issue in the smalltalk-vm can be found [here](https://github.com/OpenSmalltalk/opensmalltalk-vm/issues/267)
