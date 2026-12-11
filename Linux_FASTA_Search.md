# Searching and Counting FASTA Sequences in Linux

FASTA files contain biological sequences identified by headers beginning with the greater-than symbol (>). Linux commands can be used to quickly inspect and summarize these files.

## Display Sequence Headers

```bash
grep "^>" sequences.fasta
```

The caret symbol (^) indicates the beginning of a line.

## Count the Number of Sequences

```bash
grep -c "^>" sequences.fasta
```

This counts the number of FASTA headers, which corresponds to the number of sequence records in a properly formatted FASTA file.

## Search for a Specific Gene

```bash
grep "^>" sequences.fasta | grep -i "rpoB"
```

The -i option makes the search case-insensitive.

## Count Sequences in Compressed Files

```bash
zcat sequences.fasta.gz | grep -c "^>"
```

This counts sequence records without permanently decompressing the file.

## Useful Commands

| Command | Function |
|---|---|
| `grep` | Search for matching patterns |
| `grep -c` | Count matching lines |
| `grep -i` | Perform case-insensitive searches |
| `wc -l` | Count lines in a file |
| `head` | Preview the beginning of a file |

## Bioinformatics Applications

These commands are useful for inspecting genome assemblies, identifying sequence annotations, and checking datasets before downstream analysis.

Note that counting lines is not equivalent to counting biological sequences because FASTA sequences may span multiple lines.
