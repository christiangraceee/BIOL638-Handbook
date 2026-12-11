# Linux File and Directory Management

These commands help organize files and navigate through directories in a Linux terminal.

## Show the Current Directory

Use `pwd` to print the current working directory.

```bash
pwd
```

## List Files

Use `ls` to list files and directories.

```bash
ls
ls -l
ls -lah
```

The `-l` option shows detailed information, `-a` includes hidden files, and `-h` displays file sizes in a human-readable format such as KB or MB.

## Move Between Directories

Use `cd` to change directories.

```bash
cd project
cd ..
cd ~
```

`cd ..` moves to the parent directory, while `cd ~` returns to your home directory.

## Create a Directory

Use `mkdir` to create a new directory.

```bash
mkdir results
mkdir -p project/data/raw
```

The `-p` option creates any missing parent directories.

## Copy and Move Files

Use `cp` to copy a file and `mv` to move or rename it.

```bash
cp sample.txt sample_backup.txt
mv old_name.txt new_name.txt
mv results.txt results/
```

## Find Files

Use `find` to search for files by name.

```bash
find . -name "*.fastq"
find . -type f -name "*.txt"
```

The period (`.`) means to search from the current directory.

## Remove Files

Use `rm` carefully to remove files.

```bash
rm temporary.txt
```

Always verify the filename before using `rm`, because deleted files may not be recoverable.

## Bioinformatics Tip

Keeping raw data, scripts, and results in separate directories helps prevent accidental changes to original sequencing files.

A common project structure is:

```text
project/
├── data/
│   ├── raw/
│   └── processed/
├── scripts/
└── results/
```
