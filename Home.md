Still under development. Only the currently implemented features are introduced here.

## Usage

### Import

```swift
import Nucleotide
```

### Use DNA sequence

```swift
// declaration
let dna: BaseSequence<DNA> = "ATGCATGC"

// Calculate GC content (non-GC combinations are also possible)
let gc = dna.contentTotal([.g, .c]) // 4

// Transcription from DNA sequence to RNA sequence
let rna = dna.transcribed() // "RNA: AUGCAUGC"

// Create a complementary strand of the sequence
let s = dna.complementaryStrand() // "DNA: CGATCGAT"
// RNA sequences are also possible
dna.complementaryStrand(typeOf: RNA.self) // "DNA: GCAUGCAU"
```

### Use RNA sequence

```swift
// declaration
let rna: BaseSequence<RNA> = "AUGCAUGC"

// Calculate GC content (non-GC combinations are also possible)
let gc = rna.contentTotal([.g, .c]) // 4

// Create a complementary strand of the sequence
let s = rna.complementaryStrand() // "RNA: GCAUGCAU"

// Generate cDNA of RNA
let cDNA = rna.complementaryStrand(typeOf: DNA.self) // "DNA: GCATCGAT"
```