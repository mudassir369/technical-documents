# Text Based Linux Commands 

## 1.cat

**Description:**
- Displays file content on terminal.
- Used to create files.
- Fast for small files.

**Syntax:**
```bash
cat <file>

```

**Examples:**
```bash
cat file.txt
```
Display entire content of `file.txt`.

```bash
cat > file.txt
```
Create and insert data in `file.txt`.

```bash
cat >> file.txt
```
it append the content in a existing file `file.txt`.

```bash
cat file.txt > file1.txt
```
it will create `file1.txt` and copy the data of `file.txt`.

---

## 2.less

**Description:**
- Displays file content one page at a time.

- Allows scrolling forward/backward.

- Preferred over `cat` for large files.
  
**Syntax:**
```bash
less <file>
```


**Important Tags:**
- `-N`  display line number at starting of the line
- `-p`  p stand for pattern and it use for searching for a pattern
  
**Examples:**
```bash
less file.txt
```
it will display content one page at a time.

```bash
less -N file.txt
```
it shows the line number.

```bash
less -p mountblue file.txt
```
search for mountblue in `file.txt`.

---

## 3.more

**Description:**
- Displays file content page by page (forward only).
- Older version of `less`.
  
**Syntax:**
```bash
more <file>
```

**Examples:**
```bash
more file.txt
```
display data of `file.txt`.

```bash
more -5 file.txt
```
it display line one to line five.

```bash
file +5 file.txt
```
it display line five to the end.

---

## 4.tail

**Description:**
- Displays last lines of a file.
- By default it display last ten lines.
  
**Syntax:**
```bash
tail <file>
```

**Examples:**
```bash
tail file.txt
```
Displays last ten lines of `file.txt`.

```bash
tail -n 15 file.txt
```
displayslast 15 lines of `file.txt`.

---

## 5.grep

**Description:**
- Searches for patterns inside files or input.
- It can search a word in multiple files at a time.
  
**Syntax:**
```bash
grep [options] "pattern" <file>
```
**Important Tags / Flags:**
- `-i` Case insensitive
- `-w` Match whole word
- `-v` Invert match

**Examples:**
```bash
grep mountblue file.txt
```
Search for mountblue in `file.txt`.

```bash
grep -i MountBlue file.txt
```
`-i` it use for case insensitive.

```bash
grep -w mount file.txt
```
It search for word mount in `file.txt`.

```bash
grep -v mountblue file.txt
```
It display all the lines except lines that contain mountblue.

---

## 6.sort

**Description:**
- Sorts lines of text files alphabetically or numerically.
  
**Syntax:**
```bash
sort <file>
```
**Important Tags / Flags:**

- `-n` Numeric sort
- `-r` Reverse order

**Examples:**
```bash
sort file.txt
```
Sort lines in alphabetically order.

```bash
sort -n file.txt
```
Sort lines in numerically order.

```bash
sort -r file.txt
```
It will sort in reverse order.

---

## 7.wc

**Description:**

- Counts lines, words, and characters in files
  
**Syntax:**
```bash
wc <file>
```
**Important Tags / Flags:**

- `-l` Line count
- `-w` Word count
- `-c` Character count

**Example Output:**
```bash
wc file.txt
```
It shows all the things number of lines, number of words and number of charactars in `file.txt`.

```bash
wc -l file.txt
```
It displays number of lines in `file.txt`.

```bash
wc -w file.txt
```
It displays number of words in `file.txt`.

```bash
wc -c file.txt
```
It displays number of characters in `file.txt`.


---


