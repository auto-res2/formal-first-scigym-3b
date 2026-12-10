# formal-first-scigym-3b

[formal-first-scigym-3](https://github.com/auto-res2/formal-first-scigym-3) の宣言と、本番の検証の出力から、ターゲット主張と論文を作り直す試し。実験と本番の検証は、やり直さない。

- `formal/claims.json` は、formal-first-scigym-3 の本番の検証の最新の出力（verify_claims full、run 48380942026）のまま。
- ターゲット主張は `formal/target_claims.json`。どのターゲット主張も、宣言した主張（C）から作る。agent が書くのは、番号、頼る C の番号の一覧、その命題から作った文だけ。C ごとのターゲット主張は、検証機構が作る。
- 論文全体の条件（TP01）は、本番の検証の run を、formal-first-scigym-3 のリポジトリから読む。
- 検証機構は [formal-first-verification](https://github.com/auto-res2/formal-first-verification)。workflow が commit で指す。
