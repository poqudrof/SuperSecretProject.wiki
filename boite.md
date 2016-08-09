## Boite Object

A Boite is an object with optional functions, these functions will decide how the boite looks and behave. 

### create 

Starts the behaviour of the boite. Nothing can happen until it is called ? Or it does with errors ?

### input 

What a boite takes as input. An input box is created for each input, as well as a multi-input box. The 
multi-input box can be useful to stream data from object to object. 

### apply 

What the box does. You can access directly the input and output fields there. 

### output 

What the boite gives away. It is a string of the different names with commas (`,`) separating the outputs. 
All the output data is passed, the names indicate which one can be used. 



### delete

Clean allocated data, disable rendering and so on. 

### update 

Update the boite itself. This is used to update the graphics, or the behaviour of the boite.

### draw 

Draw info about what is in the boite, or what it does.  

