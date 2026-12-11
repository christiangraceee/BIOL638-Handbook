# Generating a DNA Reverse Complement in Python

DNA strands are complementary and antiparallel. Generating a reverse complement is a common operation in bioinformatics, particularly in sequence alignment, primer design, and genome analysis.

## Example

```python
sequence = "ATGCCGTA"

complement = {
    "A": "T",
    "T": "A",
    "G": "C",
    "C": "G"
}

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

## Understanding the Code

- Dictionaries store complementary nucleotide pairs.
- `[::-1]` reverses the original sequence.
- A `for` loop iterates through each nucleotide.
- The complementary nucleotides are combined into a new sequence.

## Useful Tips

- Convert sequences to uppercase before processing.
- Validate that sequences contain only A, T, G, and C before using this example.
- Remember that a complement and a reverse complement are different operations.

## Biological Applications

Reverse complements are useful for identifying genes on opposite DNA strands, designing PCR primers, and analyzing sequencing data.
