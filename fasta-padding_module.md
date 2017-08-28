## "fasta-padding" Module

This script allows you to add trailing gaps to your fasta file input.

[[fasta-padding.png]]
 
### Module interactions

##### Input

* Fasta file: Unalign sequences in fasta format. Any IUPAC character is allowed.

##### Output

* Padded fasta file: The same fasta file with hyphens after the sequences that have a length smaller than the longest sequence. The number of hyphen is such that every sequence have the same length in terms of character string.
