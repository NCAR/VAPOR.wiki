# VAPOR Coding Convention
Note: this is the [VAPOR](https://www.vapor.ucar.edu/) coding convention formatted using Markdown. The official wiki page for this convention could be found [here](https://wiki.ucar.edu/pages/viewpage.action?pageId=330997517). 


To improve readability and consistency in the code, we have adopted the following coding conventions. Many of these conventions are adapted from the those of the VTK and VTK-m project.

Source Files
============
1. All code must be valid by the C++11 specification.
2. All code must be compatible with UCAR's modified BSD license.
3. Copyright notices should appear at the top of all source, configuration, and text files. The statement should have the following form (with the year replaced with the year the file was created):
  
  ```c++
  //*************************************************************
  // 
  // Copyright (C) 2016 
  // University Corporation for Atmospheric Research
  // All Rights Reserved 
  // 
  // *************************************************************
  ```
  
4. All include files should use include guards starting right after the copyright statement. The naming convention of the include guard macro is that it should start with the namespace (if any), followed by an `_`, followed by the file base name, followed by `_H`, all in caps. For example:

  ```C++
  #ifndef VAPOR_PARAMSMGR_H
  #define VAPOR_PARAMSMGR_H
  .
  .
  #endif
  ```
5. Any public class should generally be declared in its own header file, and defined in its own source file. **The class name and file names should match, including case.** Use camel case for naming (first letter of each word capitalized, e.g. `ThisIsMySuperCoolClass`). The file name should be in a directory whose name matches the name space. There are several exceptions to this rule:

   1. Templated classes and template specialization often require the implementation of the class to be broken into pieces. Sometimes a specialization is placed in a header with a different name.
   2. Many VAPOR features are not encapsulated in classes. Functions may be collected by purpose or co-located with associated class.
   3. Groups of small, related classes may be grouped in the same file.

6. Include statements should be ordered with system/external dependencies first, and local dependencies last. The rationale for this is that if there are compilation conflicts the compiler will report the error in the "local" file.
7. The indentation follows the Allman style. The curly brace (scope delimiter) for a block is placed on the line following the prototype or control statement and is indented with the outer scope (i.e. the curly brace does not line up with the code in the block). Conditional clauses (including loop conditionals such as `for` and `while`) must be in braces below the conditional. That is, instead of

   ```C++
   if (test) {clause; }
   ```
	
   use
	
   ```C++
   if (test) 
   {
     clause; 
   } 
   ```
   The rational for this requirement is to make it obvious whether the clause is executed when stepping through the code with the debugger. The one exception to this rule is when the clause contains a control-flow statement with obvious side effects such as return or break.
  
8. Limit all lines to 80 characters whenever possible. Avoid deeply nested clauses and limit the number of lines in function/method to approximately one "page".
Use two space indentation or tabs. Be consistent throughout the file.

Name Spaces
============
1. VAPOR has several namespaces. The declaration of each namespace should be on its own line, and the code inside the namespace bracket should not be indented.
2. References to classes and functions should be fully qualified with the namespace. This make it easier to establish classes and functions from different packages and to find source and documentation for the referenced class. The global `using namespace` statement should be avoided. Instead for convenience use:

   `using namespace::name`

   For example:

   `using std::vector`
  

Classes
=======
1. Use only alphanumeric characters in names. Use capitalization to demarcate words within a name (camel case). The exception is preprocessor macros and constant numbers that are, by convention, represented in all caps and a single underscore to demarcate words.
2. All public class methods and members should use camel case. E.g. `GetValue()`.
3. All private class method and members should be prefixed with an underscore, have a lower-case first letter, and use camel case for subsequent words. E.g. `_getValue()`.
4. Classes are documented with Doxygen-style comments before classes, methods, and functions.
5. Exposed classes should not have public instance variables outside of exceptional situations. Access is given by convention through methods with names starting with Set and Get or through overloaded operators.
6. Static classes should not be used outside of exceptional circumstances.
7. Multiple inheritance is strongly discouraged in VAPOR classes, with the notable exception of Qt GUI classes that inherit from auto-generated Qt classes.

GUI Naming Conventions.
======================
The following describes how files and objects are named in the GUI.

1. *[objectName]* **GUI**

   Indicates a user-interface defined in a `.ui` file, which gets compiled into a header file to be included.  All Subtabs and promoted Widgets will need their own GUI to define their structure and layout. Example:
  
   ```
   TFWidgetGUI.ui/.h
   VariablesWidgetGUI.ui/.h
   TwoDVariablesSubtab.ui/.h
   ```
  
2. *[objectName]* **Widget**

   Indicates a functionally implemented *reusable* GUI component.  These objects are "promoted Qt widgets" that can be plugged into subtabs or any other UI element.  These object will inherit from its associated `[objectName]GUI`. Example:
  
   ```
   TFWidget.cpp/.h
   VariablesWidget.cpp/.h
   ```
3. *[objectName]* **Subtab**

	 Indicates a functionally implemented composition of UI elements.  These UI elements may consist of the reusable promoted "Widgets" described above.  They may also be stand-alone Qt elements such as push-buttons and sliders.  Signals and slots for the stand-alone Qt elements will need to be implemented here. Examples:
	
   ```
   TwoDVariablesSubtab.cpp/.h
   HelloVariablesSubtab.cpp/.h
   TwoDAppearanceSubtab.cpp/.h
   HelloAppearanceSubtab.cpp/.h
   ```

Misc.
==== 
1. Whenever possible, use templates to resolve data types like float, double, or vectors to make code as flexible as possible.
2. (Do we want to enforce fixed width integer/floats?)