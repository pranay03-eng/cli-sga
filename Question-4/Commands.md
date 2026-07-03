# Commands Executed – Question 4

## Display Open File Descriptors

```bash
ls -l /proc/$$/fd
```

---

## Display Resource Limits

```bash
ulimit -a
```

---

## Redirect Standard Output

```bash
echo "Linux File I/O Test" > output.txt
```

Verify:

```bash
cat output.txt
```

Output:

```
Linux File I/O Test
```

---

## Redirect Standard Error

```bash
ls nonexistentfile 2> error.txt
```

Verify:

```bash
cat error.txt
```

Output:

```
ls: cannot access 'nonexistentfile': No such file or directory
```

---

## Verify Open File Descriptors

```bash
ls -l /proc/$$/fd
```