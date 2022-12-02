groupRows系とapplyLevelは対になって使うのが普通である。groupRows系は、階層構造インデックスをもつフレームを作る。例えば、

<html>
<body>
<!--StartFragment-->

index | Subclause number | Para Content
-- | -- | --
0 | 1. | Scope
1 | 1. | ISO/IEC 29500-1 and ISO/IEC 29500-4 define a set of XML vocabularies for representing word-processing documents, spreadsheets and presentations. On the one hand, the goal of ISO/IEC 29500 is to be capable of faithfully representing the pre-existing corpus of word-processing documents, spreadsheets and presentations that had been produced by the Microsoft Office applications (from Microsoft Office 97 to Microsoft Office 2008, inclusive) at the date of the creation of ISO/IEC 29500. It also specifies requirements for Office Open XML consumers and producers. On the other hand, the goal is to facilitate extensibility and interoperability by enabling implementations by multiple vendors and on multiple platforms.
2 | 1. | This document specifies concepts for documents and applications of both strict and transitional conformance.
3 | 2. | Conformance XE conformance \b
4 | 2.1 | Document Conformance XE conformance:document \b
5 | 2.1 | A document of conformance class Office Open XML Strict shall be a package of conformance class OPC, as specified in ISO/IEC 29500-2, for which all the following shall hold:

<!--EndFragment-->
</body>
</html>


に`groupRowsByString "Subclause number"`をかけると、こんなフレームが出来る。

<html>
<body>
<!--StartFragment-->

index | Subclause number | Para Content
-- | -- | --
(1., 0) | 1. | Scope
(1., 1) | 1. | ISO/IEC 29500-1 and ISO/IEC 29500-4 define a set of XML vocabularies for representing word-processing documents, spreadsheets and presentations. On the one hand, the goal of ISO/IEC 29500 is to be capable of faithfully representing the pre-existing corpus of word-processing documents, spreadsheets and presentations that had been produced by the Microsoft Office applications (from Microsoft Office 97 to Microsoft Office 2008, inclusive) at the date of the creation of ISO/IEC 29500. It also specifies requirements for Office Open XML consumers and producers. On the other hand, the goal is to facilitate extensibility and interoperability by enabling implementations by multiple vendors and on multiple platforms.
(1., 2) | 1. | This document specifies concepts for documents and applications of both strict and transitional conformance.
(2., 3) | 2. | Conformance XE conformance \b
(2.1, 4) | 2.1 | Document Conformance XE conformance:document \b
(2.1, 5) | 2.1 | A document of conformance class Office Open XML Strict shall be a package of conformance class OPC, as specified in ISO/IEC 29500-2, for which all the following shall hold:

<!--EndFragment-->
</body>
</html>

Subclause numberカラムはもう要らないので取っておこう。`sliceCols ["Para Content"]`で、こんなフレームが得られる。

<html>
<body>
<!--StartFragment-->

index | Para Content
-- | --
(1., 0) | Scope
(1., 1) | ISO/IEC 29500-1 and ISO/IEC 29500-4 define a set of XML vocabularies for representing word-processing documents, spreadsheets and presentations. On the one hand, the goal of ISO/IEC 29500 is to be capable of faithfully representing the pre-existing corpus of word-processing documents, spreadsheets and presentations that had been produced by the Microsoft Office applications (from Microsoft Office 97 to Microsoft Office 2008, inclusive) at the date of the creation of ISO/IEC 29500. It also specifies requirements for Office Open XML consumers and producers. On the other hand, the goal is to facilitate extensibility and interoperability by enabling implementations by multiple vendors and on multiple platforms.
(1., 2) | This document specifies concepts for documents and applications of both strict and transitional conformance.
(2., 3) | Conformance XE conformance \b
(2.1, 4) | Document Conformance XE conformance:document \b
(2.1, 5) | A document of conformance class Office Open XML Strict shall be a package of conformance class OPC, as specified in ISO/IEC 29500-2, for which all the following shall hold:

<!--EndFragment-->
</body>
</html>

階層構造インデックスをもつフレームを普通のフレームに直すときにapplyLevelを使う。applyLevelの第一引数は、階層構造インデックスを普通のインデックスに変換する関数で、普通はfstを指定する。

問題は第二引数だ。これまで第二引数には、Stats.countのような出来あいのものしか使ってこなかったので難渋した。

第二引数は、シリーズを受け取る関数になる。たとえば、1.に対しては、"Scope"と"ISO/IEC 29500-1 and ISO/IEC 29500-4 define ..."という二つの文字列からなるシリーズを受け取る。

こんな関数で複数の文字列を連結できる。Valuesによっていったん普通のSeqにしてから計算している。

`(fun os -> os.Values |> Seq.fold (fun x y -> x + " " + y) "")`

結果は、こうなる。

<html>
<body>
<!--StartFragment-->

index | Para Content
-- | --
**1.** | Scope ISO/IEC 29500-1 and ISO/IEC 29500-4 define a set of XML vocabularies for representing word-processing documents 省略
**2.** | Conformance XE conformance 省略
**2.1** | Document Conformance XE conformance:document \b A document of conformance class Office Open XML Strict shall be 省略

<!--EndFragment-->
</body>
</html>

待て待て。reduceLevelというものがある。これを使えば、Valuesを使う必要はない。結果は上と同じ。

`|> reduceLevel fst (fun x y -> x + " " + y)`

aggregateRowsByは、groupByとsliceColsとapplyLevelをまとめて実行するようなものなので、説明は省略する。

なお、この例ではPara Contentというカラム一つだけを扱えばよかった。複数のカラムがあり、別の計算が必要になる場合はどうすればいいんだろう？もっとも簡単なのは、カラムごとにそれ専用のフレームをいったん作ってから計算し、最後にjoinする方法。第二引数のなかで、カラム名を知る方法があればもっと簡単なのだが、どうやらなさそう。


