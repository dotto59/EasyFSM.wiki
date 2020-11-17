# Constructors
**FiniteState();**

Constructor. No parameters required.

# Functions
**void Reset();**

Resets all states definitions. Called by the constructor.

**void Write(int idState, int idCond, int idAction, int idParam, int idNext);**

Adds a new rule to the FiniteState database. Write has 5 parameters:
1) Current state code
2) Condition required for the state change
3) The Action to be performed if Condition is met
4) Optional integer parameter (if not used, simply put a zero)
5) Next state at the end of action

Please note the library allows a maximum of 32 conditions!
  
**void SetFunctions(bool (\*condCheck)(int), void (\*doAction)(int));**

Callback functions. Pass the addresses of the functions to be called back to check the current state conditions and to perform an action.

**int State();**

Returns the current state code.

**int Next();**

Searches for the next current state condition. Returns C_BREAK if no more conditions are found.

**void Set(int newState);**

Sets current state.

**int Condition();**

Returns current state condition

**int Action();**

Returns current state action

**int Param();**

Returns current state interger parameter

**int NextState();**

Returns the next state for current condition

**void SetNext();**

Sets the "next" state based on current condition. Equivalent to "```Set(NextState());```".

**void Execute();**

The main library procedure. Cycles all conditions in the database for current state, and calls the action function when the first condition is met, and jumps to the next status as defined.

# Predefined Symbols

**S_HALT**

Null state (start), do nothing

**C_ELSE**

Default condition (ELSE)

**A_NONE**

No actions

**C_BREAK**

Returned by Next() function when there is no more condition to be checked.

