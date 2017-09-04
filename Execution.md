実行コマンドは、環境変数BED_INSDIRに設定したディレクトリに投入します。
いくつかのオプションの組み合わせパターンがあります。

    $ bsim -p dff.prj
    $ bsim -t tb/dff_top.sv
    $ bsim -p dff.prj -t tb/dff_top.sv
    $ bsim -p dff.prj -t tb/dff_top testcase/bed_testcase/tc001
    $ bsim -t tb/dff_top.sv testcase/bed_testcase/tc001
    $ bsim testcase/bed_testcase/tc001

* １行目は、論理記述のみのコンパイル処理
* ２行目は、１行目が実行された前提で、最上位階層のテストベンチのコンパイル処理
* ３行目は、１行目と２行目の同時実行処理
* ４行目は、すべての同時実行指定。コンパイル処理とエラボレート処理及びシミュレーション実行
* ５行目は、論理記述のコンパイル処理以外のコンパイル処理とエラボレート処理及びシミュレーション実行
　　　　　　テストベンチの修正やシナリオ修正後に利用する。
* ６行目は、エラボレート処理の実行完了を前提としたシミュレーション実行
　　　　　　シナリオ修正後に利用する。

オプションとしては、”-h”(コマンドヘルプ)、”-w”(波形出力指示)、"-d"(マクロ定義)があります。

    $ bsim -h
    $ bsim -w -p dff.prj -t tb/dff_top.sv testcase/bed_testcase/tc001
    $ bsim -d DEBUG -p dff.prj -t tb/dff_top.sv testcase/bed_testcase/tc001
