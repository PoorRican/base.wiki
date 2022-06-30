# Storage Allocation
* Nucleotides are stored as uint8 (which allows for 256 monomer types)
    * ATCG is the order of nucleotides

        | Number  | Data Type     |
        |---------|---------------|
        | 000-049 | DNA's         |
        | 050-099 | RNA's         |
        | 100-199 | Amino Acids   |
        | 200     | Invalid DNA   |
        | 201     | Ambiguous DNA |
        | 210     | Invalid RNA   |
        | 211     | Ambiguous RNA |
        | 220     | Invalid AA    |
        | 221     | Ambiguous AA  |
        | 256     | Null          |

# Methods

## `translate`
Translates from mRNA (or DNA) to AA sequence

Can use alternate codon tables.

## `transcribe`
Transcribes DNA to RNA sequence

The optional `reverse` argument performs reverse transcription