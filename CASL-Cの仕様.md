# CASL-C

参照: https://www.jitec.ipa.go.jp/1_13download/shiken_yougo_ver2_3.pdf (5ページ~)

基本的にはC言語と同じ

## main

mainの返り値は`void`、引数はなし

## 変数

### ローカル

* GRレジスタに格納する
    * よって型は`int`, `char`, ポインタのみ
* 変数の数はGRレジスタの数だけ

### グローバル

* `DS`命令を用いて確保
    * 配列も行ける

## 型

* 扱える型はCOMETで扱える型(`int`(16bit), `char`(8bit ascii))

## 制御構文

* if
* while
* for

## 演算子

* `+`, `-`, `|`, `&`, `^`, `<`, `>`, `<<`, `>>`
    * VM命令でサポート
* `*`, `/`, `%`
    * 内部で予め用意した関数呼び出し(低速)

## FizzBuzz

```c
void main() {
  int i;
  char buf[3];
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