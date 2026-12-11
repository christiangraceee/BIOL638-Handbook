
# Calculating GC Content in Python

GC content represents the percentage of guanine (G) and cytosine (C) nucleotides in a DNA sequence. It is commonly used in genomic sequence analysis.

## Example

```python
sequence = "ATGCGTACGCTA"
sequence = sequence.upper()

if sequence and all(base in "ATGC" for base in sequence):
    gc_count = sequence.count("G") + sequence.count("C")
    gc_content = (gc_count / len(sequence)) * 100

    print(f"GC content: {gc_content:.2f}%")
else:
    print("Invalid DNA sequence")
```

## Expected Output

```
GC content: 50.00%
```

## Useful Tips

- Use `.upper()` to standardize nucleotide sequences.
- Use `.count()` to count specific nucleotides.
- Use `len()` to determine sequence length.
- Validate the sequence before performing calculations.

GC content can be useful for comparing genomic regions and investigating nucleotide composition across organisms.
