# Working with Compressed Genomic Files in Linux

Bioinformatics datasets are frequently compressed using gzip to reduce storage requirements. Common examples include FASTA, FASTQ, and genomic annotation files.

## Common Commands

| Command | Function |
|---|---|
| `gzip file.fasta` | Compress a FASTA file |
| `gunzip file.fasta.gz` | Decompress a file |
| `gzip -k file.fasta` | Compress while preserving the original file |
| `zcat file.fasta.gz` | Display compressed file contents |
| `zless file.fasta.gz` | Explore compressed file contents interactively |

## Previewing Compressed Files

```bash
zcat genome.fna.gz | head -n 10
```

This displays the first ten lines of a compressed genome file without permanently decompressing it.

## Checking File Integrity

```bash
gzip -t genome.fna.gz
```

This command checks whether a compressed file is corrupted.

## Useful Tips

- Use compressed files to reduce storage requirements.
- Preserve original files when processing biological data.
- Check whether bioinformatics tools accept compressed input before decompressing large datasets.
- Use pipes to combine commands efficiently.

Working directly with compressed files can save storage space and improve the efficiency of genomic analysis workflows.
