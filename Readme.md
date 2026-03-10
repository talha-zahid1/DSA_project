# Undo/Redo Module

## Module Name
`undo_redo`

## Purpose
This module handles **undo and redo operations** for a text editing system.  
It keeps track of previous and current content states using **stacks implemented with linked lists**, allowing a user to revert to a previous state (undo) or restore a reverted state (redo).  

The module now **safely handles empty stack cases**, returning a message if an undo or redo operation is not possible.

---

## Data Structures Used

**Singly Linked List (Stack)**  

- `undo_top` → top of the undo stack.  
- `redo_top` → top of the redo stack.  
- Each node stores a string representing a content state and a pointer to the previous node.  

---

## Class Variables

- `string old_content` → stores the previous state before the current edit (mandatory).  
- `string current_content` → stores the current text content.  

---

## Methods

### 1. Edit(string new_con, string old_con)
- Updates `old_content` and `current_content`.  
- Pushes `old_content` onto the **undo stack**.  
- **Usage:** Pass both new content and previous content.  

### 2. pushUndo()
- Pushes `old_content` onto the undo stack.  
- Ensures the previous state is saved before changing current content.  

### 3. popUndo()
- Pops the top value from the undo stack.  
- Updates `current_content` with the popped value.  
- **If the stack is empty:** prints `"Undo Stack is Empty"` and returns.  
- **Usage Order:** Always call **pushRedo() before popUndo()** to preserve the current state.  

### 4. pushRedo()
- Pushes `current_content` onto the redo stack.  
- Allows a previously undone action to be restored later.  

### 5. popRedo()
- Pops the top value from the redo stack.  
- Updates `current_content` with the popped value.  
- **If the stack is empty:** prints `"Redo Stack is Empty"` and returns.  
- **Usage Order:** Always call **pushUndo() before popRedo()** to maintain undo history.  

### 6. getCurrentContent()
- Returns the current content stored in the module.  
- Allows UI or main project to display or use the latest content.  

---

## How to Use This Module

### When a user edits content:
```cpp
undo_redo module;
module.Edit(newText, oldText); // Saves old content in undo stack
### When a user wants to undo:

```cpp
module.pushRedo();  // Save current content to redo stack
module.popUndo();   // Revert to previous content
string current = module.getCurrentContent();
### Important: pushRedo() must be called before popUndo():
### When a user wants to redo:

```cpp
module.pushUndo();  // Save current content to undo stack
module.popRedo();   // Restore previously undone content
string current = module.getCurrentContent();



Notes

Module handles empty stack cases internally, preventing crashes

Module does not handle user prompts or menu options; UI should still manage:

Asking the user whether to undo/redo

Clearing redo stack when a new edit is made

Module is independent and ready for integration into any text or file editing system

Summary

This module provides a robust, safe, and efficient implementation of undo and redo operations using linked-list-based stacks.
It manages current content, previous states, and redo history, while handling empty stack cases gracefully.
Integration with a UI allows users to edit, undo, and redo content reliably.