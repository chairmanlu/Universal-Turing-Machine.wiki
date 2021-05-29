# Plan

Goal: Universal Turing Machine that takes in some format input for the source code of another Turing machine and an input and simulates it on that input. Use case: educational (GUI is preferred). 
* Have an option to display the machine running; default is just to return the result. 

## Input format
* Machine (JSON):
  * Alphabet (array of characters)
  * States (array of strings)
  * Start state (string)
  * Transition function: dictionary of tuples of all non-sink transitions.
  * Accepting state (string)
  * Rejecting state (string)
* Input: string
  
## Interface
Still have to decide between GUI and command line. Probably have a GUI for the visual simulation option (reach goal). 

## Implementation Components

### Parsing and validating
* Parse the raw JSON
* Convert the machine into our data structure for a machine and validate 
* Validate the input (check that the input only contains symbols from the alphabet)
* Load the input given the current state of the UTM i.e. starting from where the head is right now

### Turing Machine Module
* Alphabet stored as a set of characters
* States - array of strings (to store mapping between enumerated states and input state names)
* current state - integer (index of the current state string); set this to be the start state string's index in the beginning
* Transition function - 2D array; T[i][a] represents reading symbol a while at state i. 
  * Missing transitions in the input go to reject state; TODO: think about how to efficiently store the transition function, because don't want to make a huge array if lots of missing transitions.
  * In the array, we have (L/R, b, j); b is the character you write, j is the state, L/R is the direction of the head
* Accepting state - integer
* Rejecting state - integer

* Tape: 
  - Two lists representing the portions of the tape that the TM has seen that are to the left and right of the head respectively (also makes configuration printing easy)

### Turing Machine Engine (what does UTM do on each step):
* Overall function to process one step
* Loading processed input
* Reset TM and load new input

Helpers:
* Write functions for:
 - Moving head
 - Writing characters
* Print the configuration 

## Driver

### Command Line Arguments
* Timeout
* Granularity of simulation -- how many steps are you going to show at a time? (flag for if you're actually doing this or not)
* Manage new inputs between runs of the same TM

Have to setup some wrapper that parses command line arguments and does the right stuff.

## Future Goals
* GUI for input as well as output
* Add some more customization
  - Multiple tapes
  - Multiple heads
  - Multiple accept states
  - Multiple reject states
* Edit tape in the middle of the run