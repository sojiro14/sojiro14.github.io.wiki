### String クラス
* 配列感
* 文字列リテラルからの自動生成

### StringBuilder クラス
* オブジェクトに対して破壊的

### 文字列の結合
* += と StringBuilder の関係
* join メソッド

### 文字列の比較
* == 演算子じゃなくて equals メソッド
* 同じ文字列リテラルは同じ String オブジェクト
* ただし String と StringBuilder では文字列の内容が同じでも違うオブジェクト
    * そんなときは contentEquals メソッド
* StringBuilder 同士の文字列の内容比較もできないので、 toString で String に変換してから contentEquals 使うこと

