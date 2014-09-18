####bool is_const()

Languages: C, C++, C#

Update current version of this.

Valid Tags

* decl
* decl_stmt
* type
* argument
* param
* function
* function_decl
* event
* property
* typedef
* using (type alias)



####bool is_readonly()

Languages: C#

looks for readonly specifier.

Valid Tags

* decl
* decl_stmt
* type



####bool is_protected_internal()

Languages: C#

Same is is public or is private

Valid Tags

* class
* class_decl
* struct
* struct_decl
* function
* function_decl
* constructor
* constructor_decl
* destructor
* destructor_decl



####bool is_out_param()

Languages: C#

looks for out specifier.

Valid Tags

* param
* decl
* type
* argument (only within a generic parameter list)



####bool accepts_variable_arguments()

Languages: C, C++, C#, Java

These work on varargs or ... or params (not for templates, or variable number of generic parameters)

Valid Tags

* function
* function_decl
* constructor
* constructor_decl
* C++ Only (these work on templates ONLY)
* class
* class_decl
* struct
* struct_decl
* union
* union_decl
* template
* using (type alias)



####bool is_new_override()

Languages: C#

Checks for the new specifier applied to a method

Valid Tags

* function
* function_decl



####bool is_sealed()

Languages: C#

looks for is sealed specifier

Valid Tags

* function
* function_decl
* class
* class_decl
* struct
* struct_decl
* event
* property



####bool is_async()

Languages: C#

looks for is async specifier

Valid Tags

* function
* function_decl



####bool is_implicit()

Languages: C#

checks for the implicit keyword of the implicit conversion operator.

Valid Tags

* function
* function_decl



####bool is_yield()

Languages: C#

looks for yield in break or return.

Valid Tags

* return
* break



####bool is_extension_method()

Languages: C#

Checks if a method is an extension method.

Valid Tags

* function
* function_decl



####bool is_pure() (Add in addition to is_abstract)

Languages: C++

Is simply called is_abstract

Valid Tags

* function
* function_decl



####bool is_main()

Languages: C, C++, C#, Java

Returns true for the main function

Valid Tags

* function
* function_decl



####bool is_extern_c()

Languages: C, C++

Extension of current function.

Valid Tags

* function
* function_decl
* constructor
* constructor_decl
* destructor
* destructor_decl



####bool is_in_extern_c_context()

Languages: C, C++

Checks to see if the declaration is within an extern "C" block.

Valid Tags

* function
* function_decl
* constructor
* constructor_decl
* destructor
* destructor_decl
* struct
* struct_decl
* class
* class_decl
* decl
* decl_stmt
* enum
* union
* union_decl



####bool is_global()

Languages: C, C++

Checks to see if something isn't within a namespace or other type of block.

Valid Tags

* function
* function_decl
* decl_stmt
* union
* union_decl
* class
* class_decl
* struct
* struct_decl
* namespace
* using
* typedef
* enum



####bool is_operator()

Languages: C, C++, C#



Valid Tags

* function
* function_decl



####number min_required_arguments()

Languages: C, C++, C#, Java



Valid Tags

* constructor
* constructor_decl
* function
* function_decl
* C++ template related only
* template
* union
* union_decl
* class
* class_decl
* struct
* struct_decl



####number param_count()

Languages: C, C++, C#, Java



Valid Tags

* constructor
* constructor_decl
* function
* function_decl
* C++ template related only
* template
* union
* union_decl
* class
* class_decl
* struct
* struct_decl



####bool is_function_template_specialization ()

Languages: C++

difficult to implement

Valid Tags

* function
* function_decl
* constructor
* constructor_decl



####bool is_volatile ()

Languages: C, C++, C#, Java

for C++ add volatile qualifier check for functions and function declarations. add ASM for

Valid Tags

* anything



####bool is_copy_assignment_operator()

Languages: C++



Valid Tags

* function
* function_decl



####bool is_move_assignment_operator()

Languages: C++



Valid Tags

* function
* function_decl



####bool has_ref_qualifier()

Languages: C++



Valid Tags

* function
* function_decl



####bool has_const_ref_qualifier()

Languages: C++



Valid Tags

* function
* function_decl



####bool has_rvalue_qualifier()

Languages: C++



Valid Tags

* function
* function_decl



####node_set get_ref_qualifiers()

Languages: C++

returns all function qualifiers

Valid Tags

* function
* function_decl



####node_set get_return_type()

Languages: C, C++, C#, Java



Valid Tags

* function
* function_decl



####bool has_trailing_return_type()

Languages: C++



Valid Tags

* function
* function_decl



####bool has_return_type()

Languages: C++, C#

Returns false for things such as some conversion operators, constructors and destructors OR for things declared auto in C++.

Valid Tags

* function
* function_decl
* constructor_decl
* destructor
* destructor_decl



####bool return_is_empty()

Languages: C, C++, C#, Java

Checks to see if the return call doesn't have an expression.

Valid Tags

* functions
* lambda
* delegate
* constructor
* destructor



####bool has_return()

Languages: C, C++, C#, Java

Checks the current block or sub-block for return statements

Valid Tags

* block
* function
* while
* if
* elseif
* else
* try
* catch
* finally
* do
* for
* foreach
* switch
* lambda
* delegate
* using_stmt
* fixed
* lock
* synchronized
* fixed
* unsafe
* constructor
* destructor
* delegate
* Anything that has a block as a child



####number return_count()

Languages: C, C++, C#, Java

This avoids the searching of things which are not the current function but could contain a return such as a lambda, delegate or an anonymous class definition.

Valid Tags

* function
* constructor
* destructor



####node_set get_returns()

Languages: C, C++, C#, Java

This avoids the searching of things which are not the current function but could contain a return such as a lambda, delegate or an anonymous class definition.

Valid Tags

* function
* constructor
* destructor



####bool has_throw_stmts()

Languages: C++, C#, Java

Uses scope rules to determine if there is a throw statement within the current function, constructor etc...

Valid Tags

* function
* constructor
* destructor
* delegate
* lambda
* block
* Anything that has a block as a child



####node_set get_throw_stmts()

Languages: C++, C#, Java

Uses scope rules to determine if there is a throw statement within the current function, constructor etc...

Valid Tags

* function
* constructor
* destructor
* delegate
* lambda
* block
* Anything that has a block as a child



####bool has_attributes() OR bool has_annotations()

Languages: C++, C#, Java

Searches for an attribute or annotation based on language and returns true if the current item has attributes or annotations.

Valid Tags

* Literally ANYTHING IN JAVA
* C++ and C#
* class
* class_decl
* struct
* struct_decl
* union
* union_decl
* function
* function_decl
* constructor
* constructor_decl
* destructor
* destructor_decl



####number attribute_count() or number annotation_count()

Languages: C++, C#, Java

Searches for an attribute or annotation based on language and returns true if the current item has attributes or annotations.

Valid Tags

* Literally ANYTHING IN JAVA
* C++ and C#
* class
* class_decl
* struct
* struct_decl
* union
* union_decl
* function
* function_decl
* constructor
* constructor_decl
* destructor
* destructor_decl



####bool is_delegate_decl()

Languages: C#

Checks of the function declaration is a delegate type declaration.

Valid Tags

* function_decl



####node_set get_parameters()

Languages: C, C++, C#, Java

Returns a set of parameters for a function, constructor 1

Valid Tags

* function
* function_decl
* constructor
* constructor_decl
* Works for templates and generic functions
* template
* union
* union_decl
* class
* class_decl
* struct
* struct_decl
* lambda
* delegate



####bool has_function_try()

Languages: C++



Valid Tags

* function
* function_decl
* constructor
* constructor_decl



####bool is_KNRC()

Languages: C



Valid Tags

* function



####bool is_member_specialization()

Languages: C++

Checks to see if a function declared outside of a class is a full specialization of the template that owns it.

Valid Tags

* function
* function_decl
* constructor
* constructor_decl
* destructor
* destructor_decl



####bool is_explicit_specialization ()

Languages: C++

Checks to see if the current item is a full specialization of a template this doesn't work for functions, or constructors.

Valid Tags

* union
* union_decl
* class
* class_decl
* struct
* struct_decl



####number template_count()

Languages: C++

Returns the number of times that the template keyword is used prior to a function or constructor or type declaration.

Valid Tags

* function
* function_decl
* constructor
* constructor_decl
* union
* union_decl
* class
* class_decl
* struct
* struct_decl



####bool has_friends()

Languages: C++

Checks to see if the current type has any friend declarations.

Valid Tags

* union
* union_decl
* class
* class_decl
* struct
* struct_decl



####node_set get_friends()

Languages: C++

Returns all friend declarations.

Valid Tags

* union
* union_decl
* class
* class_decl
* struct
* struct_decl



####bool is_template_parameter() or bool is_generic_parameter()

Languages: C++, C#, Java

Checks if the current parameter (or in the case of templates arguments because it's marked wrong) is part of template.  *Note: future work on this is to figure out if it's possible to resolve a name to a template parameter within the current scope.

Valid Tags

* param
* argument



####bool is_template_parameter_pack ()

Languages: C++

Checks if the current parameter is a template parameter pack

Valid Tags

* argument
* param



####bool is_template_template_parameter()

Languages: C++

checks if the current parameter of a template is a template template parameter

Valid Tags

* argument
* param



####bool is_template() or bool is_generic()

Languages: C++, C#, Java

Checks to see if the type declaration is generic OR has template that includes functions and constructors also. When applied to decl, param, type name or any other type of argument that isn't part of the declaration of a template this returns if the type is being instantiated using type arguments.

Valid Tags

* class
* class_decl
* union
* union_decl
* struct
* struct_decl
* decl
* decl_stmt
* call
* name
* type
* param
* argument



####bool has_default_argument()

Languages: C, C++, C#

Checks to see if a parameter (in C++ this can also be used on generic parameters) has a default value.

Valid Tags

* param
* argument



####number enum_decl_count()

Languages: C, C++, C#, Java

returns the number of enum values.

Valid Tags

* enum



####node_set get_enum_decls()

Languages: C, C++, C#, Java

Returns all of the enum value declarations.

Valid Tags

* enum



####bool is_out_param()

Languages: C#

Checks if either a generic parameter or regular parameter is an out parameter.

Valid Tags

* param
* argument



####bool is_ref_param()

Languages: C#

Checks a parameter to see if it was specified with ref.

Valid Tags

* param



####bool is_in_param()

Languages: C#

Checks a parameter to see if it was specified using in.

Valid Tags

* param



####bool is_constrained()

Languages: C#, Java

This works on generic parameters, types and methods. It simply checks to see if there are any constraints on any of the generic arguments.

Valid Tags

* function
* function_decl
* class
* class_decl
* struct
* struct_decl
* decl
* type
* param
* argument



####bool is_bound()

Languages: Java

Checks to see if a generic parameter is bound or not.

Valid Tags

* argument



####bool is_upper_bound()

Languages: java

checks for an upper bound generic parameter (Not sure if I can actually do this but I'm gonna try)

Valid Tags

* argument



####bool is_lower_bound()

Languages: java

checks for a lower bound on a generic parameter (Not sure if I can actually do this but I'm gonna try)

Valid Tags

* argument



####bool is_anonymous()

Languages: C, C++, Java

Returns true of there is no name specified.

Valid Tags

* namespace
* class
* struct
* union
* decl
* param
* argument (template parameter only).



####bool is_nested()

Languages: C, C++, C#, Java

Checks to see if a statement is inside another statement (for all statements), for type declarations it checks if the type inside another type declaration, for namespaces it checks if it is inside another namespace (or package for Java)

Valid Tags

* Any statement
* Any type declaration
* namespace
* package



####bool is_class_template_partial_specialization()

Languages: C++

Checks to see if a class template is a partial specialization

Valid Tags

* union
* union_decl
* class
* class_decl
* struct
* struct_decl



####bool enum_specifies_integer_type()

Languages: C++, C#, Java

Looks to see if an enum has a super.

Valid Tags

* enum



####bool is_complete()

Languages: C, C++, C#

Checks to see if specified type is a partial type in C#, or a declaration in C++ or C

Valid Tags

* enum



####bool enum_is_scoped()

Languages: C++

Checks if an enum is an enum class.

Valid Tags

* enum



####bool is_access_decl()

Languages: C++

Checks to see if a using is a C++03 just name style using declaration. (e.g. using std::cout)

Valid Tags

* using



####bool is_type_alias()

Languages: C++

Checks to see if the using is a C++11 type alias

Valid Tags

* using



####bool is_using_namespace()

Languages: C++

Checks to see if using is using a namespace.

Valid Tags

* using



####bool has_initializers()

Languages: C++

Checks to see if a constructor has an member initialization list.

Valid Tags

* constructor



####bool is_move_constructor()

Languages: C++

Checks to see if the constructor could be a move constructor.

Valid Tags

* constructor



####bool is_copy_constructor()

Languages: C++

Checks to see if the constructor could be a copy constructor

Valid Tags

* constructor



####bool is_default_constructor()

Languages: C++

Checks to see if the constructor could be a default constructor.

Valid Tags

* constructor



####bool is_converting_constructor()

Languages: C++

Checks to see if the constructor could be used for conversion with the assignment operator.

Valid Tags

* constructor



####bool has_local_storage()

Languages: C, C++

Checks to see if a variable declaration has local storage specified.

Valid Tags

* decl_stmt
* decl
* type
* param



####bool is_local()

Languages: C, C++, C#, Java

Checks variable declarations to see if they are local to a function. For, classes and other type declarations occur within a function.

Valid Tags

* class
* class_decl
* union
* union_decl
* struct
* struct_decl
* decl
* decl_stmt
* type
* param
* argument



####bool has_init()

Languages: C, C++, C#, Java

Checks for an initialization within a declaration statement or the init that's part of other statements such as a for, using_stmt, or synchronize.

Valid Tags

* Any statement
* decl
* decl_stmt
* param
* argument



####bool is_scoped_to_file()

Languages: C, C++

Checks if a variable declaration, type declaration or function is scoped to a file because it is static OR it's within an anonymous namespace.

Valid Tags

* Any declaration!



####bool is_static_data_member ()

Languages: C, C++, C#, Java

Checks any variable declaration to see if it's static and declared within a type.

Valid Tags

* decl_stmt



####node_set get_owning_function()

Languages: C, C++, C#, Java

Takes any expression, declaration or any thing and returns a function, lambda or delegate that it's part of.

Valid Tags

* Anything



####bool is_single_decl()

Languages: C, C++, C#, Java

Checks a declaration to see if it has more then one variable declared in it's declaration.

Valid Tags

* decl_stmt



####bool is_multi_decl()

Languages: C, C++, C#, Java

opposite of is_single_decl

Valid Tags

* decl_stmt



####node_set compute_prev_decl_type()

Languages: C, C++, C#

Computes the node set that make up the type of a declaration within a multi-declaration statement.

Valid Tags

* decl



####bool is_array()

Languages: C, C++, C#, Java

Checks to see if a declaration is an array.

Valid Tags

* argument
* param
* type
* decl_stmt
* decl



####bool is_event_function()

Languages: C#

Checks to see if the current function or function_decl is part of an event

Valid Tags

* function
* function_decl



####bool is_property_function()

Languages: C#

test to see if the function is get or set.

Valid Tags

* function
* function_decl



####bool defined_event_function()

Languages: C#

Checks to see if the user defined at least one event function.

Valid Tags

* event



####bool has_add()

Languages: C#

Checks to see if the user defines the add function of an event.

Valid Tags

* event



####bool has_remove()

Languages: C#

Checks to see if the user defines the remove function of an event.

Valid Tags

* event



####bool defined_property_function()

Languages: C#

Checks to see if the user defined get and/or set function.

Valid Tags

* property



####bool has_get()

Languages: C#

Checks to see if the user defines the get function of a property.

Valid Tags

* property



####bool has_set()

Languages: C#

Checks to see if the user defines the set function of a property.

Valid Tags

* property



####bool is_indexer()

Languages: C#

Checks to see if the property is an indexer property.

Valid Tags

* property



####bool is_simple_asm()

Languages: C, C++

Not sure

Valid Tags

* ASM



####bool is_closure()

Languages: C++, C#

Works in both languages but doesn't matter accept in C#, checks if something is either a lambda or delegate.

Valid Tags

* lambda
* delegate



####bool has_capture_all_by_reference()

Languages: C++

Checks if the capture is only a capture all by reference or const reference or if the capture argument is the all by reference capture.

Valid Tags

* lambda
* capture
* argument



####node_set get_capture_variable_names()

Languages: C++

Returns the names of all variables captured using the capture list.

Valid Tags

* lambda
* capture



####bool is_capture_all_by_value()

Languages: C++

Checks if a lambda only uses a capture all by value or if the capture argument is the all by value capture.

Valid Tags

* lambda
* capture
* argument



####bool captures_named_variable()

Languages: C++

Checks the capture of lambda to see if it captures any variable by name or if called on a capture argument then it returns true if the current argument is a named capture.

Valid Tags

* lambda
* capture
* argument



####bool is_function_try()

Languages: C++

Checks if the current try is a function based try.

Valid Tags

* try



####bool has_finally()

Languages: C#, Java

Checks for the finally clause of a try.

Valid Tags

* catch
* try



####node_set get_caught_exception_parameter()

Languages: C++, C#, Java

Collects all of the exception types from all catch clauses and returns them in a node set.

Valid Tags

* try
* catch
* finally



####node_set remaining_catches()

Languages: C++, C#, Java

Returns all catch statements which follow either the current try or catch.

Valid Tags

* try
* catch
* finally



####bool is_resource_try()

Languages: Java

Checks the try's resource parameter to see if this is a resource based try.

Valid Tags

* try



####node_set get_condition()

Languages: C, C++, C#, Java

Gets a condition from a statement with a condition such as a while, or for statement.

Valid Tags

* do
* while
* for
* switch
* if
* elseif
* turnary



####bool contains_indexing_expr()

Languages: C, C++, C#, Java

Checks to see if the current expression contains an indexing expression.

Valid Tags

* name
* expr
* expr_stmt
* init
* decl
* decl_stmt
* argument
* param
* condition
* incr



####node_set get_indexing_expr()

Languages: C, C++, C#, Java

Returns the name that contains the indexing expression.

Valid Tags

* name
* expr
* expr_stmt
* init
* decl
* decl_stmt
* argument
* param
* condition
* incr



####bool array_has_static_size()

Languages: C, C++, C#, Java

Checks if the array has a static size within it's declaration.

Valid Tags

* decl
* decl_stmt
* type



####bool has_call()

Languages: C, C++, C#, Java

Checks to see if an expression contains a call.

Valid Tags

* expr
* expr_stmt
* argument
* param
* init
* condition
* incr



####node_set get_function_call_name()

Languages: C, C++, C#, Java

Gets the of the function that's being called (this isn't the qualified name).

Valid Tags

* call



####bool is_member_call()

Languages: C, C++

In C this matches the same pattern as a member function call(in C++) which happens to simply be a function pointer call in C. This only works in C/C++ because the scope operator is the same as the member access operator in C# and Java.

Valid Tags

* call



####bool is_cuda_kernel_call()

Languages: C, C++

Checks to see if the current call is a CUDA kernel call.

Valid Tags

* call



####node_set get_true_expr()

Languages: C, C++, C#, Java

Gets the true expression from a turnary or if. this returns all then's from all ifs and elseifs

Valid Tags

* if
* elseif
* turnary



####node_set get_false_expr()

Languages: C, C++, C#, Java

Gets the false expression from a turnary or if.

Valid Tags

* if
* elseif
* turnary



####bool is_member_operator()

Languages: C, C++, C#, Java

This includes any scope operators or member access operators such as -> or .

Valid Tags

* operator



####bool is_global_scope_operator()

Languages: C++, C#

Checks to see if the use of an operator is being used to denote a global scope.

Valid Tags

* operator



####bool is_pointer_member_operator()

Languages: C, C++, C#



Valid Tags

* operator



####bool is_bitwise_operator()

Languages: C, C++, C#, Java



Valid Tags

* operator



####bool is_arithmetic_operator()

Languages: C, C++, C#, Java



Valid Tags

* operator



####bool is_multiplicative_operator()

Languages: C, C++, C#, Java

= * and *=

Valid Tags

* operator



####bool is_additive_operator()

Languages: C, C++, C#, Java



Valid Tags

* operator



####bool is_shift_operator()

Languages: C, C++, C#, Java



Valid Tags

* operator



####bool is_relational_operator()

Languages: C, C++, C#, Java



Valid Tags

* operator



####bool is_equality_operator()

Languages: C, C++, C#, Java



Valid Tags

* operator



####bool is_comparison_operator()

Languages: C, C++, C#, Java



Valid Tags

* operator



####bool is_logical_operator()

Languages: C, C++, C#, Java



Valid Tags

* operator



####bool is_asignment_operator()

Languages: C, C++, C#, Java



Valid Tags

* operator



####bool is_compound_assignment()

Languages: C, C++, C#, Java



Valid Tags

* expr
* expr_stmt



####bool is_shift_assign_operator()

Languages: C, C++, C#, Java



Valid Tags

* operator



####bool is_unsigned_shift_operator()

Languages: Java



Valid Tags

* operator



####string get_char_type()

Languages: C, C++, C#, Java

Returns the type of the character.

Valid Tags

* literal



####bool is_ranged_for()

Languages: C++, Java

Checks if the for loop is a ranged for.

Valid Tags

* for



####bool has_break()

Languages: C, C++, C#, Java

Checks using scope rules and attempts to locate a break statement within some scope.

Valid Tags

* switch
* do
* while
* foreach
* for
* foreach
* Anything that has a block as a child



####number case_count()

Languages: C, C++, C#, Java

Counts the number of case labels in a switch.

Valid Tags

* switch



####node_set get_case_labels()

Languages: C, C++, C#, Java

Returns a node_set that has all case labels.

Valid Tags

* switch



####bool has_default_case()

Languages: C, C++, C#, Java

Checks if there is a default label within a switch statement.

Valid Tags

* switch



####bool is_continue_to_label()

Languages: Java

Checks to see if a continue statement is a continue to label statement.

Valid Tags

* continue



####bool is_break_to_label()

Languages: Java

Checks to see if a break statement is a continue to label statement.

Valid Tags

* continue



####bool is_goto_case()

Languages: C#

Checks if a goto is a goto case statement.

Valid Tags

* goto



####bool is_rethrow()

Languages: C++, C#, Java

Checks if the current throw is a rethrow statement (meaning it's just throw).

Valid Tags

* throw



####bool is_within_catch()

Languages: C++, C#, Java

Checks if the current element is within a catch statement, uses scope rules

Valid Tags

* Anything



####bool is_within_finally()

Languages: C#, Java

Checks if the current element is within a catch statement

Valid Tags

* Anything



####bool is_fixed()

Languages: C#

Checks to see if the current declaration is within a fixed statement's init.

Valid Tags

* decl
* init
* name
* type
* expr
* Any thing that can occur within the init, see grammar



####bool is_resource()

Languages: C#, Java

Checks to see of the declaration is part of the init block of a using, lock , synchronized, java's resource try fixed or related.

Valid Tags

* Any thing that can occur within the init, see grammar



####bool is_nullable()

Languages: C#

Checks for ? and the Nullable<T> type

Valid Tags

* decl
* param
* type
* decl_stmt
* argument



####bool is_unsafe()

Languages: C#

Determine if something is within the scope of an unsafe block or function or if the function, function_decl constructor etc... then this also tree.

Valid Tags

* function
* function_decl
* constructor
* constructor_decl
* destructor
* destructor_decl
* Anything other then a function declaration.



####bool is_mutually_exclusive()

Languages: C#, Java

checks to see if a declaration is within a lock or synchronized function or block

Valid Tags

* Anything



####bool get_type_definitions()

Languages: C, C++, C#, Java

Return everything that's a type definition: (doesn't include their declarations).

Valid Tags

* Anything including unit



####bool is_class()

Languages: C++, C#, Java

Simple inspection tools for inspecting type declarations

Valid Tags

* anything



####bool is_enum()

Languages: C, C++, C#, Java

Simple inspection tools for inspecting type declarations

Valid Tags

* anything



####bool is_enum_class()

Languages: C++

Simple inspection tools for inspecting type declarations

Valid Tags

* anything



####bool is_interface()

Languages: C#, Java

Simple inspection tools for inspecting type declarations

Valid Tags

* anything



####bool is_partial()

Languages: C#

Simple inspection tools for inspecting type declarations

Valid Tags

* anything



####bool is_struct()

Languages: C, C++, C#

Simple inspection tools for inspecting type declarations

Valid Tags

* anything



####bool is_union()

Languages: C, C++

Simple inspection tools for inspecting type declarations

Valid Tags

* anything



####bool is_delegate_type()

Languages: C#

Simple inspection tools for inspecting type declarations

Valid Tags

* anything



####node_set is_annotation()

Languages: Java

Simple inspection tools for inspecting type declarations

Valid Tags

* anything



####node_set statements()

Languages: C, C++, C#, Java

Returns all child statements

Valid Tags

* block
* unit
* if
* for
* do
* while
* foreach
* else
* elseif
* fixed
* synchronized
* fixed
* unsafe
* using
* switch
* Anything that can have one ore more sub statements.



####node_set declarations()

Languages: C, C++, C#, Java

Returns all declarations, doesn't include parameters.

Valid Tags

* unit
* Anything that can have one ore more sub statements.



####node_set functions()

Languages: C, C++, C#, Java

Returns all child functions, constructors, and destructor, as well as their decl versions.

Valid Tags

* unit
* Anything that can have one ore more sub statements.



####node_set member_functions()

Languages: C, C++, C#, Java

Returns all functions constructors, and destructors, as well as their decl versions. So long as those occur within a class, struct union, interface, annotation or enum and are not static.

Valid Tags

* unit
* Anything that can have one ore more sub statements.



####node_set members()

Languages: C, C++, C#, Java

Reruns all members functions, constructors, destructors, events and properties of a class. If this is called when the context is an enum it returns the enum names as well.

Valid Tags

* enum
* struct
* class
* union



####node_set data_members()

Languages: C, C++, C#, Java

Returns all non-static data members of a class.

Valid Tags

* enum
* struct
* class
* union



####node_set public_members()

Languages: C, C++, C#, Java

Returns all public members.

Valid Tags

* enum
* struct
* class
* union
* namespace
* package



####node_set private_members()

Languages: C, C++, C#, Java

Returns all private members.

Valid Tags

* enum
* struct
* class
* union
* namespace
* package



####node_set protected_members()

Languages: C, C++, C#, Java

Returns all protected members.

Valid Tags

* enum
* struct
* class
* union



####node_set internal_members()

Languages: C, C++, C#, Java

Returns all internal members.

Valid Tags

* enum
* struct
* class
* union
* namespace
* package



####node_set protected_internal_members()

Languages: C, C++, C#, Java

Returns all protected internal members.

Valid Tags

* enum
* struct
* class
* union
* namespace



####bool comment_is_formatted()

Languages: C, C++, C#, Java

Checks if the comment has formatting

Valid Tags

* comment



####node_set comment_describes()

Languages: C, C++, C#, Java

Try and get what the comment describes by looking for the next relevant element (locating the relevant or described element uses a heuristic to determine if something is being described based on the following tag, this may return more then one tiem if apears to document multiple things).

Valid Tags

* Comment

