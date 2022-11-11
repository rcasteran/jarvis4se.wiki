# Module definition
The file "__ init __.py" starts with the following module definition for Doxygen :
```
""" @package <Package name>
<Package short description>

<Package full description>
"""
```
Where:
- \<Package name\> has to be replaced by the name of the module
- \<Package short description\> has to be replaced by a short description of the module (no line break, two sentences maximum).
- \<Package full description\> has te be replaced by the full description of the module (line breaks, multiple sentences)

# Class definition
The declaration of a class is followed by the following class definition for Doxygen:
```
""" @anchor <Class name>
<Class short description>

<Class full description>
"""
```
Where:
- \<Class name\> has to be replaced by the name of the class
- \<Class short description\> has to be replaced by a short description of the class (no line break, two sentences maximum).
- \<Class full description\> has to be replaced by the full description of the class (line breaks, multiple sentences)

Thanks to this definition the class can be referenced in other code comments by using the Doxygen special command ```@ref <Class name>```

# Method definition
The declaration of a method is followed by the following method definition for Doxygen:
```
""" <Method description>
@param[in] <Input name> <Input description>
@param[out] <Output name> <Output description>
@return <Return description>
"""
```
Where:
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

