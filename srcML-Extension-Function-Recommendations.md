## Possible srcML Extension Functions ##

The format of a recommendation should include the following items:

1. **function_name** What should it's name in XPath be?
2. **Description (Optional)** Used if this can't be expressed within XPath.
3. **What does it match** What does this match?
4. **XPath** The XPath that it's replacing.

Please place the XPath within a category


Classes, Objects, ADTs...
---

##### type_definitions()
<p>This would match all user defined type definitions structs, unions, classes, interfaces, annotations, enums and class enums.</p>
XPath `src:class | src:union | src:enum | src:interface | src:struct`

<br/>

#### default_constructor()
<p>Finds all possible default constructors including those with default parameters.</p>
XPath`/src:constructor[src:parameter_list[not(src:param)] or (count(src:parameter_list/src:param) = count(src:parameter_list/src:param/src:decl/src:init))]`

<br/>

#### copy_constructor()
<p>Matches all possible or copy constructors include those with default parameters.</p>
XPath`//src:constructor[ (src:name | src:name/src:name[last()]) = (src:parameter_list/src:param[1]/src:decl/src:type/src:name | src:parameter_list/src:param[1]/src:decl/src:type/src:name[last()])] [( (count(src:parameter_list/src:param) - 1) = count(src:parameter_list/src:param/src:decl/src:init))]`

<br/>

#### special_methods()
<p>This would match all default, copy and move constructors, destructor, copy assignment and move assignment.</p>
XPath pending

<br/>

## Inspection Functions
<p>Complex XPaths which provide an AST-like functionality to assist with XPath evaluation.</p>

----
#### is_static()

Languages: C,C++,C#,Java

Valid Tags:

* decl_stmt
* function_decl
* function
* event
* property
* class
* struct
* constructor
* constructor_decl


XPath:

```XPath
src:decl/src:type/src:specifier[.= 'static'] or src:type/src:specifier[.= 'static'] or src:specifier[.='static']
```

Check for the occurrence of a static keyword as a specifier.

<br/>
#### block_is_static()

Languages: Java

Valid Tags:

* block


XPath:

```XPath
parent::src:static
```

checks to see if the current block has a parent that is a static element.

<br/>
#### is_abstract()

Languages: C++,C#,Java

Valid Tags:

* src:function_decl
* src:class
* src:struct
* src:destructor_decl
* src:property
* src:event
* src:function


XPath:

```XPath
(    src:type/src:specifier[.='abstract']
    or src:specifier[.='abstract']
    or src:literal[@type='number'][.='0']
    or src:block[
        (src:private | src:protected | src:public)[
            (src:function_decl | src:destructor_decl)[
                src:literal[@type='number'][.='0']
            ]
        ]
    ]
    or ancestor::node()[name()='struct' or name()='class'][1][@type='interface']
    or (ancestor::src:event | ancestor::src:property)[src:type/src:specifier[.='abstract']]
)
or
(
    @type='interface' and not(src:name/src:name[.='@'])
)
```

Checks the following circumstances: for C# and Java, searches for the abstract        keyword OR of the current item is declared within an interface and for
        java it makes sure that it isn't a default method.
        For C++, it simply looks for the occurance of a literal that is zero.
        XPath break down:
        
 * `src:type/src:specifier[.='abstract']` - C# -matches properties and events with the explicity abstract specifier 
 * `src:specifier[.='abstract']` - C#, Java - matches the abstract specifier for classes.
 * `src:literal[@type='number'][.='0']` - C++ - matches the 0 literal from a function_decl or destructor_decl
 * `src:block[(src:private | src:protected | src:public)[(src:function_decl | src:destructor_decl)[src:literal[@type='number'][.='0']]]]` - C++ - checks to see if a class contains an abstract function or destructor declaration because it it does it means the class abstract.
 * `ancestor::node()[name()='struct' or name()='class'][1][@type='interface' and not(src:annotation) ]` - C#, java - Checks ancestors for either a struct OR class (in reverse document order or ancestor order), accounting for nested classes, and attempts to see if the class is an interface and not a java annotation.
 * `(ancestor::src:event | ancestor::src:property)[src:type/src:specifier[.='abstract']]` - C# - This is used to validate if a special function get, set, add and remove are abstracte because they are within an abstract event.
 * `(@type='interface' and not(src:annotation)` - C#, Java - Checks to see if the class is an interface (meaning that it's an abstract class) and making sure that the interface isn't the declaration of a java annotation.

<br/>
#### is_default()

Languages: C++

Valid Tags:

* src:function_decl
* src:constructor_decl
* src:destructor_decl
* src:function


XPath:

```XPath
src:specifier[.='default'] | src:type/src:specifier[.='default']
```

Checks in java to see if function_decl has the default specifier as part of the type.        In C++ checks to see if a function_decl has = default as a default implementation.

<br/>
#### has_default_property_value()

Languages: Java

Valid Tags:

* src:function_decl


XPath:

```XPath
src:default
```

Checks for the use of the default keyword within java within a function declaration.

<br/>
#### is_final()

Languages: C++,C#,Java

Valid Tags:

* src:function_decl
* src:function
* src:class
* src:struct
* src:decl_stmt

XPath:

```XPath
src:specifier[.='final']
  or
src:decl[src:type[src:specifier[.='final']]]
  or
src:type[src:specifier[.='final']]
```

Checks for the use of the final keyword.
<br/>


#### is_synchronized()

Languages: Java

Valid Tags:

* src:function
* src:function_decl


XPath:

```XPath
src:type[src:specifier[.='synchronized']]
```

Checks for the use of the synchronized keyword as part of the type of a function or function_decl

<br/>
#### is_transient()

Languages: Java

Valid Tags:

* src:decl_stmt
* src:decl


XPath:

```XPath
src:decl/src:type/src:specifier[.='transient']
  or
src:type/src:specifier[.='transient']
```

Checks for the use of the transient keyword as part of the type of a variable declaration or declaration statement.

<br/>
#### is_native()

Languages: C#,Java

Valid Tags:

* src:function_decl

XPath:

```XPath
src:type[src:specifier[.='native']] or src:type/src:attribute/src:expr/src:call/src:name[.='DllImport']
```

Checks for the use of the native keyword in java and in C# checks for the    use of pinvoke (use of DLLImport attributte).

<br/>
#### is_private()

Languages: C++,C#,Java

Valid Tags:

* src:function_decl
* src:function
* src:constructor
* src:constructor_decl
* src:destructor
* src:destructor_decl
* src:decl_stmt
* src:class
* src:class_decl
* src:struct
* src:struct_decl
* src:enum
* src:property
* src:event
* src:using
* src:typedef
* src:package


XPath:

```XPath
(
    parent::src:private
    or src:specifier[.='private']
    or src:type/src:specifier[.='private']
    or src:decl/src:type/src:specifier[.='private']
)
or
(
    (ancestor::src:unit[@language='C#' or @language='Java'])
    and (
        not(
            src:specifier[.='public']
            or src:type/src:specifier[.='public']
            or src:decl/src:type/src:specifier[.='public']
            or src:specifier[.='protected']
            or src:type/src:specifier[.='protected']
            or src:decl/src:type/src:specifier[.='protected']
            or src:specifier[.='internal']
            or src:type/src:specifier[.='internal']
            or src:decl/src:type/src:specifier[.='internal']
        ) and (
            ancestor::node()[name()='property' or name()='event' or name()='class' or name()='struct' or name()='unit'][1]
                [
                    ( name()='class' and not(./@type='interface')) or
                    ( name()='struct') or
                    (
                        ( name()='property' or name()='event') and
                        not(src:type/src:specifier[.='public'] or src:type/src:specifier[.='protected'] or src:type/src:specifier[.='internal']) and
                        not(
                            (ancestor::node()[name()='class' or name()='struct'])[1][./@type='interface']
                        )
                    )
                ]
        )
    )
)
```

Only applies to class, struct (in c++, C# and Java), interfaces(C# and Java) and annotations (in Java) members.    Function and other declarations that do not occur within a something with an explicit or implicit scope specification
    is assumed to not be private.
    This will also match default private items.

<br/>
#### is_protected()

Languages: C++,C#,Java

Valid Tags:

* src:function_decl
* src:function
* src:constructor
* src:constructor_decl
* src:destructor
* src:destructor_decl
* src:decl_stmt
* src:class
* src:class_decl
* src:struct
* src:struct_decl
* src:enum
* src:property
* src:event
* src:using
* src:typedef
* src:package


XPath:

```XPath
(
        (parent::src:protected) or 
        (
            (
                (src:specifier[.='protected']) or
                (src:type/src:specifier[.='protected']) or 
                (src:decl/src:type/src:specifier[.='protected'])
                and not(
                    (src:specifier[.='internal']) or
                    (src:type/src:specifier[.='internal']) or 
                    (src:decl/src:type/src:specifier[.='internal'])
                )
            )
            or 
            (
                not(
                    src:specifier[.='public']
                    or src:type/src:specifier[.='public']
                    or src:decl/src:type/src:specifier[.='public']
                    or src:specifier[.='private']
                    or src:type/src:specifier[.='private']
                    or src:decl/src:type/src:specifier[.='private']
                    or src:specifier[.='internal']
                    or src:type/src:specifier[.='internal']
                    or src:decl/src:type/src:specifier[.='internal']
                ) and (
                    ancestor::node()[name()='property' or name()='event' or name()='class' or name()='struct' or name()='unit'][1]
                    [
                        (
                            ( name()='property' or name()='event') and
                            not(src:type/src:specifier[.='public'] | src:type/src:specifier[.='private'] | src:type/src:specifier[.='internal']) and
                            not(
                                (ancestor::node()[name()='class' or name()='struct'])[1][./@type='interface']
                            )
                        )
                    ]
                )
            )
        )
    )
```

Only applies to class, struct (in c++, C# and Java), interfaces(C# and Java) and annotations (in Java) members.    Function and other declarations that do not occur within a something with an explicit or implicit scope specification
    is assumed to not be protected.
    This will also match default protected items.

<br/>
#### is_public()

Languages: C++,C#,Java

Valid Tags:

* src:function_decl
* src:function
* src:constructor
* src:constructor_decl
* src:destructor
* src:destructor_decl
* src:decl_stmt
* src:class
* src:class_decl
* src:struct
* src:struct_decl
* src:enum
* src:property
* src:event
* src:using
* src:typedef
* src:package


XPath:

```XPath
(
        (parent::src:public) or 
        (
            (
                (src:specifier[.='public']) or
                (src:type/src:specifier[.='public']) or 
                (src:decl/src:type/src:specifier[.='public'])
            )
            or 
            (
                not(
                    src:specifier[.='protected']
                    or src:type/src:specifier[.='protected']
                    or src:decl/src:type/src:specifier[.='protected']
                    or src:specifier[.='private']
                    or src:type/src:specifier[.='private']
                    or src:decl/src:type/src:specifier[.='private']
                    or src:specifier[.='internal']
                    or src:type/src:specifier[.='internal']
                    or src:decl/src:type/src:specifier[.='internal']
                ) and (
                    ancestor::node()[name()='property' or name()='event' or name()='class' or name()='struct' or name()='unit'][1]
                    [
                        (
                            (name()='class' and (./@type='interface'))
                        )
                        or 
                        (
                            ( name()='property' or name()='event') and
                            (
                                (src:type/src:specifier[.='public'])
                            )or (
                                not(
                                    src:type/src:specifier[.='protected']
                                    or src:type/src:specifier[.='private']
                                    or src:type/src:specifier[.='internal']
                                )
                                and
                                (
                                    ancestor::node()[name()='class' or name()='struct' or name()='unit'][1][@type='interface']
                                )
                            )

                        )
                    ]
                )
            )
        )
    )
```

Only applies to class, struct (in c++, C# and Java), interfaces(C# and Java) and annotations (in Java) members.    Function and other declarations that do not occur within a something with an explicit or implicit scope specification
    is assumed to not be public.
    This will also match default public items.

<br/>
#### is_internal()

Languages: C#

Valid Tags:

* src:function_decl
* src:function
* src:constructor
* src:constructor_decl
* src:destructor
* src:destructor_decl
* src:decl_stmt
* src:class
* src:class_decl
* src:struct
* src:struct_decl
* src:enum
* src:property
* src:event


XPath:

```XPath
(
        (
            (
                (src:specifier[.='internal']) or
                (src:type/src:specifier[.='internal']) or 
                (src:decl/src:type/src:specifier[.='internal'])
                and not(
                    (src:specifier[.='protected']) or
                    (src:type/src:specifier[.='protected']) or 
                    (src:decl/src:type/src:specifier[.='protected'])
                )
            )
            or 
            (
                not(
                    src:specifier[.='public']
                    or src:type/src:specifier[.='public']
                    or src:decl/src:type/src:specifier[.='public']
                    or src:specifier[.='private']
                    or src:type/src:specifier[.='private']
                    or src:decl/src:type/src:specifier[.='private']
                    or src:specifier[.='protected']
                    or src:type/src:specifier[.='protected']
                    or src:decl/src:type/src:specifier[.='protected']
                ) and (
                    ancestor::node()[name()='property' or name()='event' or name()='class' or name()='struct' or name()='unit'][1]
                    [
                        (
                            (name() ='unit') or
                            (
                                ( name()='property' or name()='event') and
                                (src:type/src:specifier[.='internal']) and
                                not(src:type/src:specifier[.='protected']) and
                                not(
                                    (ancestor::node()[name()='class' or name()='struct'])[1][./@type='interface']
                                )
                            )
                        )
                    ]
                )
            )
        )
    )
```

Only applies to class, struct (in c++, C# and Java), interfaces(C# and Java) and annotations (in Java) members.    Function and other declarations that do not occur within a something with an explicit or implicit scope specification
    is assumed to not be internal.
    This will also match default internal items within in C# and Java.

<br/>
#### is_volatile()

Languages: C,C++,C#,Java

Valid Tags:

* src:function_decl
* src:function
* src:decl_stmt
* src:decl
* src:property
* src:event
* src:typedef


XPath:

```XPath
src:type/src:specifier[.='volatile'] or src:specifier[.='volatile'] or src:decl/src:type/src:specifier[.='volatile']
```



<br/>
#### is_const()

Languages: C,C++,C#

Valid Tags:

* src:function_decl
* src:function
* src:decl_stmt
* src:decl
* src:property
* src:event
* src:typedef


XPath:

```XPath
src:type/src:specifier[.='const'] or src:specifier[.='const'] or src:decl/src:type/src:specifier[.='const']
```

Checks to see if a type, variable declaration or function is const.

<br/>
#### is_inline()

Languages: C,C++

Valid Tags:

* src:function_decl
* src:function
* src:namespace


XPath:

```XPath
src:type/src:specifier[.='inline'] or src:specifier[.='inline']
```

Checks to see if a namespace or function is declared inline. Doesn't check to    see if a function is implicitly inline.

<br/>
#### is_restrict()

Languages: C,C++

Valid Tags:

* src:decl_stmt
* src:decl


XPath:

```XPath
src:type/src:specifier[.='restrict'] or src:decl/src:type/src:specifier[.='restrict']
```

Checks to see if variable is declared restrict.

<br/>
#### is_register()

Languages: C,C++

Valid Tags:

* src:decl_stmt
* src:decl


XPath:

```XPath
src:type/src:specifier[.='register'] or src:decl/src:type/src:specifier[.='register']
```

Checks to see if variable is declared with register.

<br/>
#### is_mutable()

Languages: C,C++

Valid Tags:

* src:decl_stmt
* src:decl
* src:lambda


XPath:

```XPath
src:type/src:specifier[.='mutable'] or src:decl/src:type/src:specifier[.='mutable'] or src:specifier[.='mutable']
```

Checks to see if variable or lambda is declared mutable.

<br/>

#### is_thread_local()

Languages: C,C++

Valid Tags:

* src:decl_stmt
* src:decl


XPath:

```XPath
src:type/src:specifier[.='thread_local']    or src:type/src:specifier[.='_Thread_local']
    or src:decl/src:type/src:specifier[.='thread_local']
    or src:decl/src:type/src:specifier[.='_Thread_local']
```

Checks to see if variable is thread local.

<br/>
#### is_constexpr()

Languages: C++

Valid Tags:

* src:decl_stmt
* src:decl


XPath:

```XPath
src:type/src:specifier[.='constexpr']
```

Checks to see if a function declared as a constexpr.

<br/>
#### is_override()

Languages: C++,C#,Java

Valid Tags:

* src:function
* src:function_decl
* src:event
* src:property


XPath:

```XPath
src:specifier[.='override'] or src:type/src:specifier[.='override'] or src:type/src:annotation/src:name[.='Override']
```

Checks to see if a function specifies that it's an override. In java the Override annotation is searched for.

<br/>
#### is_friend()

Languages: C++

Valid Tags:

* src:function
* src:function_decl
* src:event
* src:property


XPath:

```XPath

```

Checks to see something is a friend.

<br/>
#### is_virtual()

Languages: C++

Valid Tags:

* src:function
* src:function_decl
* src:destructor_decl
* src:event
* src:property

XPath:

```XPath
(
    ancestor::src:unit[@language='C++']
        and
    (
        src:type/src:specifier[.='virtual'] or
        src:specifier[.='virtual'] or
        src:specifier[.='override'] or
        src:specifier[.='final']
    )
)
or
(
    ancestor::src:unit[@language='C#']
    and
    (
        (src:type/src:specifier[.='virtual'] or
        src:type/src:specifier[.='override'] or
        src:type/src:specifier[.='final'] or
        src:type/src:specifier[.='sealed'] or
        src:type/src:specifier[.='abstract'])
        or
        (
            ancestor::node()[name()='property' or name()='event' or name()='class' or name()='struct' or name()='unit'][1]
            [
                (
                    (name()='property' or name()='event')
                    and
                    (
                        (src:type/src:specifier[.='virtual'] or
                        src:type/src:specifier[.='override'] or
                        src:type/src:specifier[.='final'] or
                        src:type/src:specifier[.='sealed'] or
                        src:type/src:specifier[.='abstract'])
                    )
                    or
                    (
                        ancestor::node()[name()='class' or name()='struct' or name()='unit'][1][name()='class' and (./@type='interface')]
                    )
                )
                or
                (name()='class' and (./@type='interface'))
            ]
        )
    )
)
or
(
    ancestor::src:unit[@language='Java']
    and
    (
        not(src:type/src:specifier[.='final'])
        and
        not(ancestor::src:class[1]/src:specifier[.='final'])
    )
)
```

Check to see if a function is virtual (this doesn't include overridability in derived classes for C++ and C# but it does for java).


<br/>
#### is_overridable()

Languages: C++, C#, Java

Valid Tags:

* src:function
* src:function_decl
* src:event
* src:property

XPath:

```XPath
(
    ancestor::src:unit[@language='C++']
    and 
    (
        (src:type/src:specifier[.='virtual']) or
        (src:specifier[.='override'])
    )
    and
        not(src:specifier[.='final'])
    and
        not(ancestor::node()[name()='struct' or name()='class'][1][src:specifier[.='final']])
)
or
(
    ancestor::src:unit[@language='C#']
    and 
    (
        (
            (src:type/src:specifier[.='virtual']) or
            (src:type/src:specifier[.='override']) or
            (src:type/src:specifier[.='abstract'])
        )and not(src:type/src:specifier[.='sealed' or .='final'])
        
        or
        (
            ancestor::node()[name()='property' or name()='event' or name()='class' or name()='struct' or name()='unit'][1]
            [
                (
                    (name()='property' or name()='event') and
                    (
                        (src:type/src:specifier[.='virtual']) or
                        (src:type/src:specifier[.='override']) or
                        (src:type/src:specifier[.='abstract'])
                    )
                    or(
                        ancestor::node()[name()='class' or name()='struct' or name()='unit'][1][name()='class' and (./@type='interface')]
                    )
                )
                or
                (name()='class' and (./@type='interface'))
            ]
        )
    )
    and
        not(ancestor::node()[name()='class' or name()='struct' or name()='unit'][1][src:specifier[.='sealed' or .='final']])
)
or
(
    ancestor::src:unit[@language='Java']
    and
    not(src:type/src:specifier[.='final'])
    and 
    not( ancestor::src:class/src:specifier[.='final'])
)
```

Checks to see if a function or function declaration can be virtually overridden in a deriving class.

<br/>
#### has_auto_specifier()

Languages: C++

Valid Tags:

* src:decl_stmt
* src:decl


XPath:

```XPath
src:decl/src:type/src:specifier[.='auto']
  or
src:type/src:specifier[.='auto']
```

Checks to see if declaration has the auto specifier.

<br/>
#### block_is_extern()

Languages: C++

Valid Tags:

* src:decl_stmt
* src:decl


XPath:

```XPath
parent::src:extern
```

Checks to see if a block declares everything as extern.

<br/>
#### has_linkage_specifier()

Languages: C++

Valid Tags:

* src:decl_stmt
* src:decl


XPath:

```XPath
parent::src:extern
```

Checks to see if declaration uses extern specifier.

<br/>
#### is_extern()

Languages: C++,C#

Valid Tags:

* src:decl_stmt
* src:function_decl
* src:function


XPath:

```XPath
(parent::src:extern) or (src:type/src:specifier[.='extern']) or (src:decl/src:type/src:specifier[.='extern'])
```

Checks to see if a block is an extern block.

<br/>
#### has_deduced_type()

Languages: C++,C#

Valid Tags:

* src:decl_stmt
* src:decl
* src:function_decl
* src:function
* src:lambda


XPath:

```XPath
src:type/src:name[.='auto'] or src:decl/src:type/src:name[.='auto'] or src:type/src:name[.='var'] or src:decl/src:type/src:name[.='var']
```

Checks to see if a function or declaration uses the auto(in C++) or var (in C#) type.

<br/>
#### function_is_deleted()

Languages: C++

Valid Tags:

* src:constructor_decl
* src:destructor_decl
* src:function_decl


XPath:

```XPath
src:specifier[.='delete']
```

Checks to see if a function, constructor or destructor is specified with = delete.

<br/>
#### is_explicit()

Languages: C++,C#

Valid Tags:

* src:constructor
* src:constructor_decl
* src:function
* src:function_decl


XPath:

```XPath
src:type/src:specifier[.='explicit'] or src:specifier[.='explicit']
```

Checks to see if an explicit conversion operator or constructor explicit.

<br/>
#### is_bitfield()

Languages: C++,C#,C,Java

Valid Tags:

* src:decl
* src:decl_stmt


XPath:

```XPath
(src:range or src:decl/src:range) and (./parent::src:decl_stmt or name()='decl_stmt')
```

Checks to see if a decl or decl_stmt is a bitfield declaration

<br/>
#### is_member()

Languages: C++,C

Valid Tags:



XPath:

```XPath
(
        ancestor::src:unit[@language='C']
            and
        (
            parent::src:block[
                parent::src:enum or
                parent::src:struct or
                parent::src:union
            ]
            or
            parent::src:decl_stmt[
                 parent::src:block[
                    parent::src:enum or
                    parent::src:struct or
                    parent::src:union
                ]
            ]
        )
    )
    or 
    (
        ancestor::src:unit[@language='C++']
            and
        (
            parent::src:public or
            parent::src:protected or
            parent::src:private or
            parent::src:decl_stmt[
                parent::src:public or
                parent::src:protected or
                parent::src:private
            ] or 
            parent::src:block[parent::src:enum]
        )
    )
```

Checks to see if the current item is a member of a class, union, struct or enum, this works for    src:typedef,
    src:function,
    src:function_decl,
    src:using,
    src:decl_stmt,
    src:decl,
    src:class,
    src:struct,
    src:enum,
    src:friend (once created),
    src:class_decl, 
    src:struct_decl,
    src:union,
    src:union_decl,
    src:constructor,
    src:constructor_decl,
    src:destructor,
    src:destructor_decl,

<br/>
#### is_pointer()

Languages: C++,C#,C

Valid Tags:

* src:type
* src:function_decl
* src:decl
* src:decl_stmt
* src:param
* src:argument

XPath:

```XPath
    (name()='decl' and src:type/src:modifier[.='*']) or
    ((name()='decl_stmt' or name()='param')and src:decl/src:type/src:modifier[.='*']) or
    (name()='argument' and src:expr/src:modifier[.='*']) or
    ((name()='type' or name()='name')and src:modifier[.='*']) or
    (name()='function_decl' and src:modifier[.='*'])
```

Checks to see if a type is a pointer type.

If the tag provided is a function declaration it is checked to see if it's a function pointer.
<br/>

#### is_parameter_pack()

Languages: C++

Valid Tags:

* src:type
* src:decl
* src:param
* src:argument

XPath:

```XPath
(name()='decl' and src:type/src:modifier[.='...']) or
(name()='param' and
    (
        src:decl/src:type/src:modifier[.='...']
          or
      src:type/src:modifier[.='...']
    )
) or
(name()='argument' and src:expr/src:modifier[.='...']) or
(name()='type' and src:modifier[.='...'])
```
Is true for varargs and template parameter packs.
<br/>


#### is_generic() AND is_template()

Languages: C++, C#, Java

Valid Tags:

 * src:using
 * src:function_decl
 * src:function
 * src:union
 * src:union_decl
 * src:class
 * src:class_decl
 * src:struct_decl
 * src:struct
 * src:constructor
 * src:constructor_decl

XPath:

```XPath
(
    ancestor::src:unit[@language='C#']
    and
    (
        (name()='class' or name()='struct' or name()='function' or name()='function_decl')
          and
        (src:name[last()]/src:argument_list[@type='template'] or src:name/src:name[last()]/src:argument_list[@type='template'])
    )
)
or
(
    ancestor::src:unit[@language='C++']
      and
    src:template

)
or
(
    ancestor::src:unit[@language='Java']
      and
    (
        (
            (name()='class') and (src:name[last()]/src:argument_list[@type='template'] or src:name/src:name[last()]/src:argument_list[@type='template'])
        )
        or
        (
            (name()='function' or name()='function_decl') and src:type/src:argument_list[@type='template']
        )
    )
)
```
Checks to see if a one of the given tags is a template or generic.
<br/>


#### is_aligned()

Languages: C, C++

Valid Tags:

 * src:function_decl
 * src:function
 * src:union
 * src:union_decl
 * src:class
 * src:class_decl
 * src:struct_decl
 * src:struct
 * src:type
 * src:decl_stmt
 * src:type


XPath:

```XPath
(src:type/src:alignas or src:alignas or src:decl/src:type/src:alignas)
```
Checks if there is the alignment specification.
<br/>

#### is_noexcept()

Languages: C++

Valid Tags:

 * src:function_decl
 * src:function


XPath:

```XPath
(src:noexcept or src:throw/src:argument_list[count(src:argument) = 0])
```
Checks to see if noexcept was give if there is an empty throw exception specification.
<br/>


#### is_atomic()

Languages: C++, C

Valid Tags:

 * src:decl
 * src:decl_stmt
 * src:type


XPath:

```XPath
(
    src:name[
        src:name[.='std']/following-sibling::src:operator[.='::']/following-sibling::src:name[
            src:name[.='atomic']/following-sibling::src:argument_list[@type='template'][count(src:argument) = 1]
        ]
    ]
      or
    src:name[
        src:name[.='atomic']/following-sibling::src:argument_list[@type='template'][count(src:argument) = 1]
    ]
      or
    src:type[
        src:atomic
          or 
        src:name[
            src:name[.='std']/following-sibling::src:operator[.='::']/following-sibling::src:name[
                src:name[.='atomic']/following-sibling::src:argument_list[@type='template'][count(src:argument) = 1]
            ]
        ]
        or
        src:name[
            src:name[.='atomic']/following-sibling::src:argument_list[@type='template'][count(src:argument) = 1]
        ]
    ]
      or
    src:atomic
      or
    src:decl/src:type[
        src:atomic
          or
        src:name[
            src:name[.='std']/following-sibling::src:operator[.='::']/following-sibling::src:name[
                src:name[.='atomic']/following-sibling::src:argument_list[@type='template'][count(src:argument) = 1]
            ]
        ]
        or
        src:name[
            src:name[.='atomic']/following-sibling::src:argument_list[@type='template'][count(src:argument) = 1]
        ]
    ]
)
```
Checks if a type uses either the _Atomic keyword or a type that resembles std::atomic with or with out the namespace qualifier.
<br/>


#### is_reference()

Languages: C++, C#

Valid Tags:

 * src:decl
 * src:decl_stmt
 * src:type
 * src:param
 * src:argument


XPath:

```XPath
(
    ancestor::src:unit[@language='C#']
    and
    (
        src:decl/src:type/src:specifier[.='ref'] or
        src:type/src:specifier[.='ref'] or 
        src:specifier[.='ref']
    )
)
or
(
    ancestor::src:unit[@language='C++']
      and
    src:decl/src:type/src:modifier[.='&'] or
    src:type/src:modifier[.='&'] or 
    src:modifier[.='&'] or
    src:expr/src:modifier[.='&']
)
```
Checks to see if the reference specifier/modifier is used. 
<br/>


#### is_rvalue_reference()

Languages: C++

Valid Tags:

 * src:decl
 * src:decl_stmt
 * src:type
 * src:param
 * src:argument


XPath:

```XPath
(
    src:decl/src:type/src:modifier[.='&&'] or
    src:type/src:modifier[.='&&'] or 
    src:modifier[.='&&'] or
    src:expr/src:modifier[.='&&']
)
```
<br/>

#### is_noreturn()

Languages: C, C++

Valid Tags:

 * src:function_decl
 * src:function

XPath:

```XPath
(
    src:type/src:specifier[.='_Noreturn']
      or
    src:type/src:attribute/src:expr/src:name[.='noreturn']
)
```
<br/>
