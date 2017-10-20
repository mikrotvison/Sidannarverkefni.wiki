### Class names and function names
#### Use upper case letters as word separators, lower case for the rest of a word
#### First character in a name is **upper case**
#### No underbars ('_')
* Example<br/>
ThisIsMyClass();<br/>
ThisIsMyFunction();<br/>

### Variable names
#### Use upper case letters as word separators, lower case for the rest of the word
#### First character in a name is **lower case**
#### No underbars ('_')
* Example<br/>
thisIsMyVariable<br/>

### Constant names
#### All uppercase
* Example<br/>
public static final int SIZE = 3;<br/>

### Spaces
#### Spaces around operators
* Example<br/>
x = i + 1;<br/>

#### No spaces at in the beginning and end of parantheses
* Example<br/>
**Do:** (i + 1)<br/>
**Don't:** ( i + 1 )<br/>

#### Spaces before and after brackets and parantheses
* Example<br/>
**Do:** x = 2 * (y + 1) - 3;<br/>
**Don't:** x = 2 *(y+1)-3;<br/>

### Loops
#### Put space before the loops parantheses
#### Put brace associated with a control statement on the next line
#### Indented to the same level as the control statement
#### Statements within the braces are indented to the next level.
#### Newline is after each loop
* Example<br/>
while (x == y)<br/>
{<br/>
    Something();<br/>
    SomethingElse();<br/>
}<br/>
<br/>
SomethingOutsideTheloop();<br/>

#### else and else if is written on the next line
* Example<br/>
if (x != 2)<br/>
{<br/>
    Something();<br/>
}<br/>
else<br/>
{<br/>
    SomethingElse();<br/>
}<br/>