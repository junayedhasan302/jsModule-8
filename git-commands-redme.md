# Git Bash / VS Code Terminal Commands

## 1. pwd (Print Working Directory)
**Syntax**
```bash
pwd
```

**Example**
```bash
pwd
```

**Output**
```text
/c/projects/programming Hero/JavaScript/jsModule-8
```

**Description:** Shows your current directory.

---

## 2. ls (List Files & Folders)
**Syntax**
```bash
ls
```

**Example**
```bash
ls
```

**Description:** Lists all files and folders in the current directory.

---

## 3. cd (Change Directory)
**Syntax**
```bash
cd folderName
```

**Example**
```bash
cd jsModule-8
```

**Description:** Moves into the specified folder.

---

## 4. cd .. (Go Back)
**Syntax**
```bash
cd ..
```

**Example**
```bash
cd ..
```

**Description:** Moves to the parent directory.

---

## 5. touch (Create a File)
**Syntax**
```bash
touch fileName.extension
```

**Example**
```bash
touch app.js
```

**Example**
```bash
touch jsErrorProblem-1.js
```

**Description:** Creates an empty file.

---

## 6. touch (Create Multiple Files)
**Syntax**
```bash
touch file-{start..end}.extension
```

**Example**
```bash
touch jsErrorProblem-{7..15}.js
```

**Description:** Creates multiple files at once.

---

## 7. mkdir (Make Directory)
**Syntax**
```bash
mkdir folderName
```

**Example**
```bash
mkdir images
```

**Description:** Creates a new folder.

---

## 8. rm (Remove File)
**Syntax**
```bash
rm fileName
```

**Example**
```bash
rm app.js
```

**Description:** Deletes a file.

---

## 9. rm -r (Remove Folder)
**Syntax**
```bash
rm -r folderName
```

**Example**
```bash
rm -r images
```

**Description:** Deletes a folder and its contents.

---

## 10. cp (Copy File)
**Syntax**
```bash
cp source destination
```

**Example**
```bash
cp app.js backup.js
```

**Description:** Copies a file.

---

## 11. mv (Rename File)
**Syntax**
```bash
mv oldName newName
```

**Example**
```bash
mv app.js index.js
```

**Description:** Renames a file.

---

## 12. mv (Move File)
**Syntax**
```bash
mv fileName folderName/
```

**Example**
```bash
mv app.js src/
```

**Description:** Moves a file to another folder.

---

## 13. clear (Clear Terminal)
**Syntax**
```bash
clear
```

**Example**
```bash
clear
```

**Shortcut**
```text
Ctrl + L
```

**Description:** Clears the terminal screen.

---

## Note

❌ Wrong
```bash
$ touch app.js
```

✅ Correct
```bash
touch app.js
```

> `$` is the terminal prompt, **not** part of the command.