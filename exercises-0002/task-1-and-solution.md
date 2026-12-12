# Task and Solution

## Task 1

1. Modify the ```ls /tmp /tmp1``` so that, the output for current execution of the command is written to ```tmp/file_list``` file
2. Errors from each execution are appended to ```tmp1/file_errors```

Task notes: 
1. You don't need to create ```tmp1```. The directory must be absent to generate ```stderr``` output.
2. The task must be completed using a single command

---

## Solution

![task 01](./images/task-1.png)

- the command will create ```/tmp/file_list```
- the command won't create ```/tmp2/file_errors``` file, because ```/tmp1``` doesn't exist and shell cannot create a file in a folder that doesn't exist
- the shell reports redirection error and cancels execution of ```ls```
- file ```/tmp/file_list``` will be empty 

