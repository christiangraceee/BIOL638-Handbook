# Generating a DNA Reverse Complement in Python

DNA strands are complementary and antiparallel. Generating a reverse complement is a common operation in bioinformatics, particularly in sequence alignment, primer design, and genome analysis.

## Example

```python
sequence = "ATGCCGTA"

# Normalize the sequence
sequence = sequence.upper()

# Define complementary nucleotide pairs
complement = {
    "A": "T",
    "T": "A",
    "G": "C",
    "C": "G"
}

# Validate the DNA sequence
if not sequence or any(base not in "ATGC" for base in sequence):
    print("Invalid DNA sequence. Only A, T, G, and C are allowed.")

else:
    reverse_complement = ""

    for nucleotide in sequence[::-1]:
        reverse_complement += complement[nucleotide]

    print("Original sequence:", sequence)
    print("Reverse complement:", reverse_complement)
```

## Expected Output

```text
Original sequence: ATGCCGTA
Reverse complement: TACGGCAT
```

## Invalid Sequence Example

If the input sequence is "ATGCXYZ", the program returns:

```text
Invalid DNA sequence. Only A, T, G, and C are allowed.
```

## Understanding the Code

- `.upper()` converts lowercase nucleotides to uppercase.
- `any()` checks whether the sequence contains invalid nucleotides.
- `not sequence` prevents empty sequences from being processed.
- Dictionaries store complementary nucleotide pairs.
- `[::-1]` reverses the original sequence.
- A `for` loop iterates through each nucleotide.
- The complementary nucleotides are combined into a new sequence.

## Useful Tips

- Normalize sequences before processing.
- Validate nucleotide composition to prevent dictionary errors.
- Remember that a complement and a reverse complement are different operations.
- Always check input data before performing biological sequence analysis.

## Biological Applications

Reverse complements are useful for identifying genes on opposite DNA strands, designing PCR primers, and analyzing sequencing data.
