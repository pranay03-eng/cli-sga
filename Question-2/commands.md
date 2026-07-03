# Commands Executed – Question 2

## 1. Create Project Workspace

```bash
mkdir -p ProjectWorkspace/{Documents,Reports}
```

---

## 2. Display Directory Structure

```bash
ls -R ProjectWorkspace
```

---

## 3. Check Default Permissions

```bash
ls -ld ProjectWorkspace
```

Output:

```
drwxrwxrwx+ 4 codespace codespace 4096 Jul 3 17:07 ProjectWorkspace
```

---

## 4. Modify Permissions

```bash
chmod 750 ProjectWorkspace
```

---

## 5. Verify Updated Permissions

```bash
ls -ld ProjectWorkspace
```

Output:

```
drwxr-x---+ 4 codespace codespace 4096 Jul 3 17:07 ProjectWorkspace
```

---

## 6. Display Umask

```bash
umask
```

Output:

```
0022
```