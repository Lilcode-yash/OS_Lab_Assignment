Q10: Signal Handling Program

This program demonstrates signal handling using SIGTERM and SIGINT.
The parent process runs indefinitely and handles each signal differently.

One child process sends SIGTERM after 5 seconds.
Another child process sends SIGINT after 10 seconds.

Note:
fork() and UNIX signals are not supported on Windows (Git Bash),
so execution is not possible in this environment.
# OS_Lab_Assignment
