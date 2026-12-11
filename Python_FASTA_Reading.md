# Reading FASTA Files in Python

FASTA is a common file format used in bioinformatics to store DNA, RNA, and protein sequences. Each sequence begins with a header identified by the greater-than symbol (>).

## Example FASTA File

```text
>Sequence_1
ATGCGTACGT
>Sequence_2
GCTAGCTAGC
```

## Reading a FASTA File

```python
with open("sequences.fasta", "r") as infile:
    for line in infile:
        line = line.strip()

        if line.startswith(">"):
            print("Sequence ID:", line[1:])
        elif line:
            print("Sequence:", line)
```

## Expected Output

```text
Sequence ID: Sequence_1
Sequence: ATGCGTACGT
Sequence ID: Sequence_2
Sequence: GCTAGCTAGC
```

## Useful Commands

| Command | Function |
|---|---|
| `open()` | Opens a file |
| `strip()` | Removes surrounding whitespace |
| `startswith()` | Checks the beginning of a string |
| `line[1:]` | Removes the first character |
| `for` | Iterates through the file |

## Bioinformatics Applications

Reading FASTA files is a fundamental step in sequence analysis, genome annotation, sequence alignment, and phylogenetics.

This example processes sequences line by line. FASTA records containing multiple sequence lines require concatenation to reconstruct the complete sequence.
