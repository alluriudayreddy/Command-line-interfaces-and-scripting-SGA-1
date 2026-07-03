1. `lsof -u $(whoami) | head -n 15`

Explanation: This command listed the first 15 open files and processes for my current user (alluri-uday-reddy). I observed that the systemd process had multiple open file descriptors associated with my active session.

2. `ls -la /proc/$$/fd`

Explanation: This command displayed the file descriptors for my current shell session. It showed that standard input (0), standard output (1), standard error (2), and file descriptor 255 were linked to my terminal (/dev/pts/3).

3. `ls /fake_directory > standard_out.txt 2> error_out.txt`

Explanation: This command attempted to list a directory that does not exist while redirecting standard output to standard_out.txt and standard error to error_out.txt. Since the directory was missing, the error message was saved in error_out.txt, while standard_out.txt remained empty.

4. `cat error_out.txt`

Explanation: This command displayed the contents of the error log file. It confirmed that the standard error stream captured the message "ls: cannot access '/fake_directory': No such file or directory".

5. `ulimit -a`

Explanation: This command displayed the current resource limits for my shell session. I observed limits such as 1024 maximum open files, 1493312 KB maximum locked memory, 8192 KB stack size, and 45788 maximum user processes.

6. `cat standard_out.txt`

Explanation: This command displayed the contents of the redirected standard output file. The file was empty because the previous command generated only an error message and no standard output.