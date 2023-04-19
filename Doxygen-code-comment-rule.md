# Package definition
The file "__ init __.py" starts with the following package definition for Doxygen:
```
""" @package <Package name>
<Package short description>

<Package full description>
"""
```
Where:
- \<Package name\> has to be replaced by the name of the package
- \<Package short description\> has to be replaced by a short description of the package (no line break, two sentences maximum).
- \<Package full description\> has te be replaced by the full description of the package (line breaks, multiple sentences)

# Module definition
The main file of the module starts with the module definition for Doxygen:
```
"""@defgroup <Module name>
<Module short description>
"""
```
Where:
- \<Module name\> has to be replaced by the name of the module
- \<Module short description\> has to be replaced by a short description of the module (no line break, two sentences maximum).

# Class definition
The declaration of a class is followed by the following class definition for Doxygen:
```
"""@ingroup <Module name>
@anchor <Class name>
<Class short description>

<Class full description>
"""
```
Where:
- \<Module name\> has to be replaced by the name of the module
- \<Class name\> has to be replaced by the name of the class
- \<Class short description\> has to be replaced by a short description of the class (no line break, two sentences maximum).
- \<Class full description\> has to be replaced by the full description of the class (line breaks, multiple sentences)

Thanks to this definition the class can be referenced in other code comments by using the Doxygen special command ```@ref <Class name>```

# Class attribute definition
The declaration of the constructor "__ init __" of a class is followed by the following definition of its attributes for Doxygen:
```
""" @var <Attribute name 1>
<Attribute short description>\n
<Attribute full description>

(...)

@var <Attribute name n>
<Attribute short description>\n
<Attribute full description>
"""
```
Where:
- \<Attribute name\> has to be replaced by the name of the attribute 
- \<Attribute short description\> has to be replaced by a short description of the attribute (no line break, two sentences maximum).
- \<Attribute full description\> has to be replaced by the full description of the attribute (line breaks, multiple sentences). Line breaks must be done using the carriage return ```\n```

# Method definition
The declaration of a method is followed by the following method definition for Doxygen:
```
"""@ingroup <Module name>
<Method description>
@param[in] <Input name> : <Input description>
@param[out] <Output name> : <Output description>
@return <Return description>
"""
```
Where:
- \<Module name\> has to be replaced by the name of the module
- \<Method description\> has to be replaced by a short description of the method (no line break, two sentences maximum).
- The doxygen special command ```@param[in]``` is used to define an input if any:
  - \<Input name\> has to be replaced by the input name
  - \<Input description\> has to be replaced by a short description of the input (no line break, two sentences maximum).
- The doxygen special command ```@param[out]``` is used to define an output if any:
  - \<Output name\> has to be replaced by the output name
  - \<Output description\> has to be replaced by a short description of the output (no line break, two sentences maximum).
- The doxygen special command ```@return``` is used to define the returned value:
  - \<Return description\> has to be replaced by a short description of the returned value (no line break, two sentences maximum).
  - If no value is returned, then \<Return description\> has to be replaced by "None"

