##Make Instructions

###The Makefile for the core library is found here:
 
`HROS5-Framework/Linux/build`

To compile core framework libraries: `$ make all`

Any time changes are made to core libraries, you will need to recompile: `$ make clean && make all`

###The Makefile for projects & utilities is found here: 

`HROS5-Framework/Linux/project` 

To compile projects & utilities: `$ make all` in the respective project folders.

Any time changes are made to projects, you will need to recompile: `$ make clean && make all`