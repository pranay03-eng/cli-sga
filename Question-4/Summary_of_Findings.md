# Summary of Findings

The investigation demonstrated how Linux manages file access using file descriptors. The shell maintained standard input, standard output, standard error, and additional descriptors for internal operations and log files. Output redirection (`>`) successfully stored command output in `output.txt`, while error redirection (`2>`) captured error messages in `error.txt`.

The `ulimit -a` command displayed the resource limits configured for the current shell, including limits for open files, stack size, and user processes. These mechanisms help Linux efficiently manage system resources while providing reliable file input and output operations.