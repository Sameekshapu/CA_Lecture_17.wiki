Welcome to the CA_Lecture_17 wiki!

Register File : 

For every add,subtract and other similar operations, we need two operands that has to come from register file and result has to go to register file.It's nothing but array of flip-flop.

It may be 2D array of flip-flop or 1D array of registers, each register being 32 bit. In any of the case, it has provision for 

INPUT:
Two Read Register    -   5 bit Each
One Write Register   -   5 bit
One Write Data       

OUTPUT: 
Two Read Data  

It has a total of 32 into 32 bits of storage and it has provision for reading two 32-bit values and writing one 32-bit value. 
So these are the two outputs (Refer Slide Time: 32:32) which have been labeled as read data 1 and read data 2
and 1 input which is labeled as write data.


MIPS Components - Program Memory

Usually one could work with design which has a single memory and data or one could have seperate one.

Lets have a look on two seperate memory 
The instruction memory is something from where we only read instructions we do not modify this.Memories are sequential elements but in this
present context we will not be changing the state of it so it will act like combinational circuit because we will assume that the contents of these are fixed we are not changing it.

Address is supplied to it, address is an input, instuction which comes from the program is the output. 
As like that of combinational circuit, it responds instantly
to the input.
 

      
