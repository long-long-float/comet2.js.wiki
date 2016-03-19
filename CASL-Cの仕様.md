# CASL-C

参照: https://www.jitec.ipa.go.jp/1_13download/shiken_yougo_ver2_3.pdf (5ページ~)

基本的にはC言語と同じ

## レジスタの役割

| 名称 | 役割 | 定数名 |
|------|------|--------|
| GR0  | 一時レジスタ(変数のロードや返り値を格納する等) | TEMPORARY_REGISTER |
| GR1  | 左辺値の計算結果を格納する | LH_TEMPORARY_REGISTER |
| GR2  | 右辺値の計算結果を格納する | RH_TEMPORARY_REGISTER |
| GR3  | リターンアドレスを格納する | RETURN_ADDRESS_REGISTER |
| GR4~GR7 | 変数 | - |

## 型

* 扱える型はCOMETで扱える型(`int`(16bit), `char`(8bit ascii))
* `unsigned int`, `unsigned char`(予定)
* ポインタ

## 変数

### ローカル

* GRレジスタに格納する
    * よって型は`int`, `char`, ポインタのみ
* 変数の数は4個
* `SP`を`GR`レジスタで代替すればスタックに格納することもできそう?

### グローバル

* `DS`命令を用いて確保
    * 配列も使える

## 関数

流れ

1. `RPUSH`(か`PUSH`を並べる)を用いてレジスタをすべてスタックに保存する
2. 引数をスタックに積む
    * 引数もレジスタと同様の制約を受ける
3. `CALL`
4. 呼びだされた側はリターンアドレスをレジスタ`RETURN_ADDRESS_REGISTER`に退避する
5. 引数をレジスタにロードする
    * ローカル変数の数は引数の数だけ減る
6. なにか処理する
7. 返り値を`TEMPORARY_REGISTER`にロードする
8. リターンアドレスをスタックに積む
9. `RET`
10. `RPOP`(か`POP`を並べる)を用いてスタックからレジスタに戻す

### main関数

mainの返り値は`void`、引数はなし

## 制御構文

* if
* while
* for

## 演算子

* `+`, `-`, `|`, `&`, `^`, `<`, `>`, `<<`, `>>`, `==`
    * VM命令でサポート
* `++`, `--`(前置、後置)
    * 上に同じ
* `*`, `/`, `%`
    * 内部で予め用意した関数呼び出し(低速)

## FizzBuzz

### now 

```c
void main() {
  int i;
  for(i = 1 ; i < 10 ; i++) {
    if(i % 15 == 0) { puts("FizzBuzz"); }
    else if(i % 3 == 0) { puts("Fizz"); }
    else if(i % 5 == 0) { puts("Buzz"); }
    else {
      puts("other");
    }
  }
}
```

### goal

```c
char buf[3];

void main() {
  int i;
  for(i = 0 ; i < 100 ; i++) {
    if(i % 15 == 0) { puts("FizzBuzz"); }
    else if(i % 3 == 0) { puts("Fizz"); }
    else if(i % 5 == 0) { puts("Buzz"); }
    else {
      itoa(i, buf, 10);
      puts(buf);
    }
  }
}
```
