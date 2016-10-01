## Boite Object

A Boite is an object with optional functions, these functions will decide how the boite looks and behave. 

## Storage 
`@internal_data` is stored on the disk when the boite is saved. It is also filled when loaded and can 
be used an initialization in the create method. 

## Methods 

### create 

Starts the behaviour of the boite. It is call when the boite is created. 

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

### draw 

Draw info about what is in the boite, or what it does. 
Warning: it is skipped in headless / shipped mode.  
