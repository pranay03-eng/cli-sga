# Commands Executed – Question 3

## Create Original File

```bash
echo "This is the original file." > original.txt
```

---

## Create Hard Link

```bash
ln original.txt hardlink.txt
```

---

## Create Symbolic Link

```bash
ln -s original.txt softlink.txt
```

---

## Display Inode Numbers

```bash
ls -li
```

Output:

```
1310801 original.txt
1310801 hardlink.txt
1310802 softlink.txt -> original.txt
```

---

## Display Metadata

```bash
stat original.txt hardlink.txt softlink.txt
```

---

## Delete Original File

```bash
rm original.txt
```

---

## Verify Links

```bash
ls -li
```

Output:

```
1310801 hardlink.txt
1310802 softlink.txt -> original.txt
```

---

## Read Hard Link

```bash
cat hardlink.txt
```

Output:

```
This is the original file.
```

---

## Read Symbolic Link

```bash
cat softlink.txt
```

Output:

```
cat: softlink.txt: No such file or directory
```