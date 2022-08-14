まだ開発中です. 現在実装されている機能だけ紹介します.

## DNA 配列

```swift
// 宣言
let dna: BaseSequence<DNA> = "ATGCATGC"

// GC 含有量を計算(GC以外の組み合わせも可能です)
let gc = dna.contentTotal([.g, .c]) // 4

// DNA 配列から RNA 配列に転写
let rna = dna.transcribed() // "RNA: AUGCAUGC"

// 配列の相補鎖を作成
let s = dna.complementaryStrand() // "DNA: TACGTACG"
// RNA も可能
dna.complementaryStrand(typeOf: RNA.self) // "DNA: UACGUACG"
```

## RNA 配列

```swift
// 宣言
let rna: BaseSequence<RNA> = "AUGCAUGC"

// GC 含有量を計算(GC以外の組み合わせも可能です)
let gc = rna.contentTotal([.g, .c]) // 4

// 配列の相補鎖を作成
let s = rna.complementaryStrand() // "RNA: UACGUACG"

// RNA の cDNA を生成
let cDNA = rna.complementaryStrand(typeOf: DNA.self) // "DNA: TACGTACG"
```