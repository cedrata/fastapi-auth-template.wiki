# Introduction
In this wiki page all the used conventions and best practices to write code for this project will be presented. A lot of inspiration has been taken by **[pep8](https://pep8.org/)**, maybe some things are different but nothing will be undocumented, so just read this wiki section to know about all the conventions used to write this code 😄.

# Naming conventions
All naming conventions (variables, classes, enums, modules ...) are listed in the following [table](https://namingconvention.org/python/) reported here for simplicity (with some add-ons marked as bold text):
| Type                        | Public              | Internal            |
|-----------------------------|---------------------|---------------------|
| Packages                    | lower_with_under    |                     |
| Modules                     | lower_with_under    | _lower_with_under   |
| Classes                     | CapWords            | _CapWords           |
| Exceptions                  | CapWords            |                     |
| Functions                   | lower_with_under()  | _lower_with_under() |
| Global/Class Constants      | CAPS_WITH_UNDER     | _CAPS_WITH_UNDER    |
| Global/Class Variables      | lower_with_under    | _lower_with_under   |
| Instance Variables          | lower_with_under    | _lower_with_under   |
| Method Names                | lower_with_under()  | _lower_with_under() |
| Function/Method Parameters  | lower_with_under    |                     |

## Interfaces
Since the it has been decided to use the OOP "interface" concept to write an interface module and class use the same conventions as written above but remember to add an "i" before of everything like so:
- ```i_module``` to identify a module containing one or more interfaces.
- ```IClass``` to identify a class containing methods sigantures (interface).

| Type                        | Public              | Internal            |
|-----------------------------|---------------------|---------------------|
| Modules                     | i_lower_with_under  | _i_lower_with_under |
| Classes                     | ICapWords           | _ICapWords          |

## Ignoring return types
In addiction to that I want to add [this section](https://namingconvention.org/python/underscore.html) synthesized in the following sentence, to ignore the return type of a function/method simply use the underscore. An example is added to make it clearer: ```_ = function_that_return_something()```. This is done in order to make clear that the method is able to return something and eventually a value can be stored.

# Formatting
To assicure consinstency in the code aspect a formatter has been used, for this project [black](https://pypi.org/project/black/) has been chosed. To help install the required extensions on your Text Editor/IDE to use the formatter directly from your UI.\
Important is to remember to always order your imports, VSCode allows you to do it by right-clicking and select "order imports..." after the python extension is installed.