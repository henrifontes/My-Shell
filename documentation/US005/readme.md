# (My Shell) US005 – Shell Initialization and REPL Loop

---

## 1. Introduction

In the context of the shell development, this User Story is about coding the basis of the system, creating a minimum version of the shell capable of executing commands and returning the results to the user constantly. 

---

## 2. Requirements

- The shell system must be consistently reading the user input and giving it the control back again through the prompt.

- The shell system must execute the typed commands and then return the result to the user, working under the REPL (Read-Eval-Print Loop) fundamental.

- The shell system must terminate gracefully when the user types `exit` or when the system detects EOF.

### 2.1 Acceptance Criteria

1. On startup, the shell must display a prompt and, after each command finishes executing, display the prompt again and wait for new input, remaining active across an unlimited number of commands without terminating between them.

2. When the user enters a command, the shell must execute it, make its output available to the user, and capture its exit status before returning control to the prompt.

3. The shell must terminate gracefully — releasing its allocated resources and returning control to the parent process — both when the user types the `exit` command and when EOF is detected (`Ctrl+D` on an empty line in an interactive session, or the end of a redirected/piped input stream).

### 2.2 Dependencies/References

This US is the application and consolidation of all the previous ones:

- The Sequence Diagram ([US001](../US001/readme.md)) describes the interaction between the user and the system that this US implements.
- The shell developed here follows all the technical constraints defined in the Non-Functional Requirements ([US002](../US002/readme.md) / [`nfr.md`](../global/nfr.md)).
- Its behavior is based on the use cases and domain concepts modeled in the Use Case Diagram ([US003](../US003/readme.md)) and the Domain Model ([US004](../US004/readme.md)).

---

## 3. Analysis

1. The shell must work under the REPL (Read-Eval-Print Loop) fundamental, which means:
   - **Read**: The shell reads the user input in a controlled and secure way.
   - **Eval**: The shell has to interpret the raw input before executing it.
   - **Print**: The shell prints the result of the command execution, if it was successful or not.
   - **Loop**: The shell must restart this loop over and over again until the user types `exit` or EOF is detected.

2. The shell must manage the user inputs taking into account the limits and the security of the system:
   - **Buffer Limit**: a buffer is defined to keep the storage of the user input under control in the memory. Initially, it's set to 1024 characters, and when this limit is exceeded, the shell must handle the overflow appropriately, increasing the buffer size in 1024 characters more.
   - **Special Characters**: special characters will be treated correctly and safely to avoid unexpected behaviors. Those are: white spaces (` `), new lines (`\n`), tabs (`\t`), alert (`\a`) and carriage return (`\r`).

3. For promoting robustness and security in the shell:
   - The shell code must differentiate between an empty line (Enter), the `exit` command and the EOF signal (Ctrl+D): the first one is considered a valid command, just implicating on another print of the prompt, while the second and third ones implicate on a graceful termination of the shell.
   - The shell must handle the case of an invalid command, printing an error message and returning control to the prompt without crashing or terminating.

4. In this US, the shell process (main process) must wait until the child process (command execution) finishes, capturing its exit status and returning control to the prompt. This is a blocking behavior that will be changed in future USs when the shell is able to execute commands in the background.

---

## 4. Design

1. Shared Responsibilities:
   - `main.c`: initializes the shell, starting the REPL loop, and handles the general termination.
   - `shell.c`: implements the REPL loop, parsing the user input and calling the executor to execute the commands extracted.
   - `input.c`: responsible for reading and parsing the inputs, handling the buffer limit, delimiters, and special characters.
   - `executor.c`: responsible for executing the commands (`execvp()`), handling the child process creation, and capturing the exit status.



---

## 5. Implementation

(To be completed.)

---

## 6. Acceptance Tests

(To be completed.)

---

## 7. Demonstration

(To be completed.)

---

## Observations

(To be completed.)
