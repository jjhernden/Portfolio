This project demonstrates a state of the art security system where the master panel requires a series of bi-colored chips to be placed end to end in
a specific sequence in order to gain access. A random number of chips is given and in order to unlock the master panel. The chips must be assembled
to create the correct color combination. The security system always start with blue and always ends with green. Chips are placed end to end 
such that the adjacent colors match and the starting and ending chips are color matched to the corresponding markers.
 
As an example, you are given the following chips:

[Blue, Yellow]
[Red, Green]
[Yellow, Red]
[Orange, Purple]

The result that successfully links the blue and green markers is:

[Blue,Yellow] [Yellow, Red] [Red, Green]

In this instance, [Orange, Purple] is not used.

This projects finds the longest sequence within the bag of chips. 

Since the chips are given at random, there is always a chance that the chips do not meet the correct parameters to unlock the master panel. 