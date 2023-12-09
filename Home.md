# pyvmcode: the Poplog abstract machine (REF VMCODE) demonstrator

This is a tutorial implementation of the interface described in Poplog's [REF VCODE](http://www.poplog.cs.rdg.ac.uk/popbook/ref/vmcode.html). The key idea of that interface is that functions are created using a Builder pattern (class `CodePlanter`) as a list of instructions. The build-methods typical add instructions and the data to the end of the growing list. 

The abstract machine (class `Engine`) itself is a stack-based machine that modelled roughly on the Poplog machine but is implemented quite naively. It has a separate stack of values (the 'value-stack') from the call-stack and the two are only indirectly connected.

In this implementation each instruction is implemented as a reference to a Python function followed by zero or more data values. The function itself takes the abstract machine (`Engine`) as an argument, which unsurprisingly includes a reference to the instructions being executed. Each instruction-function is responsible for operating on the Engine and bumping the "program counter" (`Engine.pc`) appropriately.

The build-methods that are implemented are:

- Basic instructions
  - `CodePlanter.VAR( name )`, will allocate space for a local variable in the function.
  - `CodePlanter.POP( name )`, adds a pop-instruction moving an element off the value-stack into the named variable.
  - `CodePlanter.PUSH( name )`, adds a push-instruction that copies the value of the named variable onto the value-stack.
  - `CodePlanter.CALL( name )`, adds a call-instruction that will run the `Procedure` object that the named variable has as its value.
  - `CodePlanter.PUSHQ( value )`, adds a push-quoted instruction that will push the value supplied onto the stack.

- Conditional instructions that are used in a way that mimics high level code
  - `CodePlanter.IF()`
  - `CodePlanter.THEN()`
  - `CodePlanter.ELSEIF()`
  - `CodePlanter.ELSE()`
  - `CodePlanter.ENDIF()`

- While loop instructions that mimic the way they are written in high level code
  - `CodePlanter.WHILE()`
  - `CodePlanter.DO()`
  - `CodePlanter.ENDWHILE()`

These conditional/looping code-planting methods deviate a little from Poplog's approach of planting `sysIFSO(label)` instructions insofar that they relieve the programmer of the need for explicit label management. There is actually a need for the Poplog instructions as well for writing completely non-standard control constructs. But this is actually more useful to begin with.

For example, to compile the expression `if x then 1 else -1 endif` you might issue the following:
```py
code_planter.IF()
code_planter.PUSH('x')
code_planter.THEN()
code_planter.PUSH('y')
code_planter.ELSE()
code_planter.PUSH('z')
code_planter.ENDIF()
```
Alternatively you would be more likely to take advantage of the fluent interface to write:
```py
code_planter.IF().PUSH('x').THEN().PUSH('y').ELSE().PUSH('z').ENDIF()
```

As can be seen, this accomplishes the same job as the following Pop-11 code but without the need for explicitly allocating labels:
```
lvars then_label = sysNEW_LABEL();
lvars end_label = sysNEW_LABEL();
sysPUSH("x");
sysIFNOT(L1);
sysPUSH("y")
sysGOTO(end_label);
sysLABEL(then_label);
sysPUSH("z")
sysLABEL(end_label);
```


