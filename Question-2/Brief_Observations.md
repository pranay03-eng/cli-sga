# Brief Observations – Question 2

## Command 1

### Command

```bash
mkdir -p ProjectWorkspace/{Documents,Reports}
```

### Observation

The `mkdir -p` command created the ProjectWorkspace directory along with the Documents and Reports subdirectories. The command completed successfully in a single execution. This provides an organized structure for storing project-related files and documentation. The workspace is now ready for use.

---

## Command 2

### Command

```bash
ls -R ProjectWorkspace
```

### Observation

The `ls -R` command displayed the contents of the ProjectWorkspace directory recursively. The output confirmed that both the Documents and Reports folders were created successfully. This verified that the required directory structure exists. No errors were encountered.

---

## Command 3

### Command

```bash
ls -ld ProjectWorkspace
```

### Observation

The `ls -ld` command displayed the directory permissions, ownership, and other details of the ProjectWorkspace directory. Initially, the directory had permissions `drwxrwxrwx+`, allowing broad access. This command helps verify the current security settings before making any changes. It executed successfully.

---

## Command 4

### Command

```bash
chmod 750 ProjectWorkspace
```

### Observation

The `chmod` command changed the directory permissions to **750**. This configuration gives full access to the owner, read and execute permissions to the group, and no permissions to others. It enhances the security of the project workspace by restricting unauthorized access. The permission change completed successfully.

---

## Command 5

### Command

```bash
ls -ld ProjectWorkspace
```

### Observation

The command was executed again to verify the updated permissions. The output confirmed that the permissions changed to `drwxr-x---+`. This indicates that only the owner has full control while access for others has been restricted. The workspace is now more secure.

---

## Command 6

### Command

```bash
umask
```

### Observation

The `umask` command displayed the current default permission mask as **0022**. This value removes write permissions for the group and others on newly created files and directories. Understanding the umask helps explain how default file permissions are assigned. The command executed successfully.