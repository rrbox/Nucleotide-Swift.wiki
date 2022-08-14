まだ開発中です. 現在実装されている機能だけ紹介します.

## DNA 配列の定義

```swift
let dna: BaseSequence<DNA> = "ATGCATGC"
```

### GC 含有量を計算

```swift
let gc = dna.contentTotal([.g, .c]) // 4
```

### DNA 配列から RNA 配列に転写

```swift
let rna = dna.transcribed() // "RNA: AUGCAUGC"
```

### 配列の相補鎖を作成

```swift
let s = dna.complementaryStrand() // "DNA: TACGTACG"
```

## RNA 配列の定義

```swift
let rna: BaseSequence<RNA> = "AUGCAUGC"
```

### RNA の cDNA を生成

```swift
let cDNA = rna.complementaryStrand(typeOf: DNA.self) // "DNA: TACGTACG"
```