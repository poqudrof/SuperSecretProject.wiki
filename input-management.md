## Introduction 

By default the inputs are located on top of the boite and the output is on the bottom. 

### Where is the data flow stored ?

When a boite is running, it starts by filling its inputs from its `input_bangs`. Here is the priority order: 

1. Specific inputs: names are ignored. e.g.: the input `x` gets a input named `value`. 
2. Generic inputs: named outputs fill the inputs with the corresponding names. e.g. : the multi-input receives a `graphics` input that gets assigned to its `graphics` value. 
3. Default values: usually the boites have a default value so that they work when they are instanciated. It gets overridden when its replaced.  

There are two types of input: the generic input, also called multi-input, and a set of specific inputs. 


### How the data goes out ?

The full `data` set flows in the output. 
- It is filled with the incoming values, variables named in the `input` function. Some data can cascade like this.
- It is filled with the `output` values named in the `output` function. The output is usually computed in the 
`update` or `apply` methods. 

### Links

Between the boites, there are `links`, they represent the connection they are made of : 
* An output boite: the boite where the link comes from.
* An input boite: the boite where the link goes to. 
* An input bang: in which slot the incoming data goes. 
