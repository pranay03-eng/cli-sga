# Brief Observations – Question 5

## Command 1

### Command

```bash
lsblk
```

### Observation

The `lsblk` command displays all available block storage devices connected to the system. It provides information about disks, partitions, and mount points. This command helps identify available storage resources before deployment. The command executed successfully.

---

## Command 2

### Command

```bash
df -h
```

### Observation

The `df -h` command displays mounted file systems along with their total, used, and available storage in a human-readable format. It helps monitor disk space usage and identify storage capacity. This information is important for planning application deployment.

---

## Command 3

### Command

```bash
df -i
```

### Observation

The `df -i` command displays inode utilization for each mounted file system. Inodes represent file metadata, and running out of inodes can prevent creating new files even if disk space is available. Monitoring inode usage helps maintain storage health.

---

## Command 4

### Command

```bash
du -sh .
```

### Observation

The `du -sh` command displays the total disk space used by the current directory. The `-s` option provides a summary, while `-h` displays the result in a human-readable format. This command helps estimate the storage consumed by project files.