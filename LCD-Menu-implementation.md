# The LCD Menu
The LCD menu is supposed to provide the following functions:
1. Display menu items on multiple layers of depth
2. dynamically expandable at runtime for things like radio station list, sound board list, ...
3. provide an easy way to connect menu items with function calls to the backend
4. handle rotary encoder

In order to separate the logic from the view components, an observer pattern is implemented.

## Menu entries format
It is necessary to agree upon a format to store the menu entries in. Ideas:
1. 