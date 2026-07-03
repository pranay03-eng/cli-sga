# Brief Observations – Question 3

## Command 1

### Command

```bash
echo "This is the original file." > original.txt
```

### Observation

The command created a new file named **original.txt** and stored sample text inside it. This file served as the source for creating both hard and symbolic links. The file was created successfully without any errors. It will be used to analyze Linux link behavior.

---

## Command 2

### Command

```bash
ln original.txt hardlink.txt
```

### Observation

The `ln` command created a hard link named **hardlink.txt**. Both filenames point to the same inode and therefore represent the same file. Any modifications to one file would be reflected in the other. The hard link was created successfully.

---

## Command 3

### Command

```bash
ln -s original.txt softlink.txt
```

### Observation

The `ln -s` command created a symbolic link named **softlink.txt**. Unlike the hard link, it stores only the pathname of the original file. The symbolic link has its own inode number. The command executed successfully.

---

## Command 4

### Command

```bash
ls -li
```

### Observation

The `ls -li` command displayed inode numbers for all files. The output confirmed that **original.txt** and **hardlink.txt** shared inode **1310801**, while **softlink.txt** had inode **1310802**. This verifies the fundamental difference between hard and symbolic links. The command completed successfully.

---

## Command 5

### Command

```bash
stat original.txt hardlink.txt softlink.txt
```

### Observation

The `stat` command displayed detailed metadata for each file, including inode numbers, permissions, ownership, timestamps, and link count. It confirmed that the original file and hard link shared the same metadata, while the symbolic link maintained separate metadata. This information helps understand how Linux manages file links.

---

## Command 6

### Command

```bash
rm original.txt
```

### Observation

The `rm` command deleted the original filename from the directory. Although the original file name was removed, the file data remained available because the hard link still referenced the same inode. This demonstrates how hard links preserve file data until all links are removed.

---

## Command 7

### Command

```bash
cat hardlink.txt
cat softlink.txt
```

### Observation

The `cat hardlink.txt` command successfully displayed the file contents, proving that the hard link still functions after deleting the original file. However, `cat softlink.txt` returned **"No such file or directory"** because the symbolic link points to a file path that no longer exists. This clearly demonstrates the behavioral difference between hard and symbolic links.
