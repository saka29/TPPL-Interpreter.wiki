TPPL currently has 15 instructions:
* **PULL**: Change what item of the main stack is visible.
* **ADD**: Push an item with value 0 to the top of the main stack.
* **WIPE**: Increase the value of the current item visible by 1.
* **CLEAN**: Decrease the value of the current item visible by 1.
* **RIP**: Pop items starting from the visible to the bottom of the main stack and put those items in HOLD as a sequence.
* **TRASH**: Push whatever is in HOLD to the top of the TRASH stack.
* **DISCARD**: Empty HOLD.
* **TAKE n**: Pop the item with index n in the TRASH stack and put it in HOLD.
* **COPY n**: Just like TAKE, but it doesn't pop the value from TRASH.
* **APPEND**: Take the values in HOLD and push them to the bottom of the main stack as individual values.
* **EXIT**: Terminate the program.
* **CHECK s YES? n**: If the toilet paper in HOLD is equal to sequence s, then go to line n. If s is an integer larger than 3, compare with the sequence in TRASH at index s-3.
* **JUMP n**: Go to line N.
* **SPIN n**: Go N lines down. If N is negative, go N lines up.
* **SET**: Set the current visible item of the main stack to a user input (Integer 0 to 2).
* **GET**: Get an ASCII input, convert it to ternary, and push the values to the bottom of the stack.
* **FLUSH**: Output 1 ASCII character from the sequence in HOLD.