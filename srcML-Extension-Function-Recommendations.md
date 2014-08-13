## Possible srcML Extension Functions ##

The format of a recommendation should include the following items:

1. **FunctionName** What should it's name in XPath be?
2. **Description (Optional)** Used if this can't be expressed within XPath.
3. **What does it match** What does this match?
4. **XPath** The XPath that it's replacing.

Please place the XPath within a category


Classes, Objects, ADTs...
---
<div>
##### TypeDefinitions()
<p>This would match all user defined type definitions structs, unions, classes, interfaces, annotations, enums and class enums.</p>

XPath `src:class | src:union | src:enum | src:interface | src:struct`


1. DefaultCtors()
2. Finds all possible default constructors including those with default parameters.
3. `/src:constructor[src:parameter_list[not(src:param)] or (count(src:parameter_list/src:param) = count(src:parameter_list/src:param/src:decl/src:init))]`

1. CopyCtors()
2. Matches all Possible or copy constructors
3. `//src:constructor[ (src:name | src:name/src:name[last()]) = (src:parameter_list/src:param[1]/src:decl/src:type/src:name | src:parameter_list/src:param[1]/src:decl/src:type/src:name[last()])] [( (count(src:parameter_list/src:param) - 1) = count(src:parameter_list/src:param/src:decl/src:init))]`


1. SpecialFunctions()
2. This would match all default, copy and move constructors, destructor, copy assignment and move assignment
3. Not sure what the XPath would be off hand.