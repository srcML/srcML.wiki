## Possible srcML Extension Functions ##

The format of a recommendation should include the following items:

1. **FunctionName** What should it's name in XPath be?
2. **Description (Optional)** Used if this can't be expressed within XPath.
3. **What does it match** What does this match?
4. **XPath** The XPath that it's replacing.

Please place the XPath within a category


Classes, Objects, ADTs...
---

##### TypeDefinitions()
<p>This would match all user defined type definitions structs, unions, classes, interfaces, annotations, enums and class enums.</p>
XPath `src:class | src:union | src:enum | src:interface | src:struct`

<br/>

#### DefaultCtors()
<p>Finds all possible default constructors including those with default parameters.</p>
XPath`/src:constructor[src:parameter_list[not(src:param)] or (count(src:parameter_list/src:param) = count(src:parameter_list/src:param/src:decl/src:init))]`

<br/>

#### CopyCtors()
<p>Matches all Possible or copy constructors include those with default parameters.</p>
XPath`//src:constructor[ (src:name | src:name/src:name[last()]) = (src:parameter_list/src:param[1]/src:decl/src:type/src:name | src:parameter_list/src:param[1]/src:decl/src:type/src:name[last()])] [( (count(src:parameter_list/src:param) - 1) = count(src:parameter_list/src:param/src:decl/src:init))]`

<br/>

#### SpecialFunctions()
<p>This would match all default, copy and move constructors, destructor, copy assignment and move assignment.</p>
XPath pending

<br/>

## Inspection Functions
<p>Complex XPaths which provide an AST-like functionality to assist with XPath evaluation.</p>

----
#### isStatic()
Languages: C, C++, C#, Java

Valid Tags:

* src:decl_stmt
* src:function_decl
* src:function
* src:event
* src:property
* src:class
* src:struct
* src:constructor
* src:constructor_decl

Expands to:`src:decl/src:type[src:specifier[.= 'static']] or src:type[src:specifier[.= 'static']] or src:specifier[.='static']`
<p>Check for the occurrence of a static keyword as a specifier.</p>
<br/>

#### blockIsStatic()

Languages: Java

Valid Tags:

* src:block

Expands to: `parent::src:static`

<p>checks to see if the current block has a parent that is a static element.</p>

