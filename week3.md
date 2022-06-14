# 高階語言
## 生成規則
## 語法理論
詞彙理論:Regular Expression(RE)

語句層次:Context-Free Grammar(CFG)
## BNF
語法:

![ccc4](https://user-images.githubusercontent.com/79678032/173559687-ced5ba78-2e9c-4ea2-967b-c385c0b51fdf.png)
英文語法:

![ccc5](https://user-images.githubusercontent.com/79678032/173559821-ddcdf51f-40f1-45a7-83f8-766c4ff8aafb.png)

## BNF和EBNF的區別
```
BNF
<expr> ::= <expr> + <term>
        |  <expr> - <term>
        |  <term>
<term> ::= <term> * <factor>
        |  <term> / <factor>
        |  <factor>

EBNF
<expr> ::= <term> {(+|-)<term>}
<term> ::= <factor> {(*|/) <factor>}
```
```
BNF
<signed int> ::= + <int> | - <int>
<int> ::= <digit> | <int> <digit>

EBNF
<signed int> ::= [+|-] <digit> {<digit>}*
```