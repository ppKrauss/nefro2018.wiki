
## Correções do UTF8 recebido
O principal problema ocorrido foi quanto à **[canonização NFC](https://en.wikipedia.org/wiki/Unicode_equivalence#Example), solucionado com  `uconv -x any-nfc`**. Demais problemas:

Regex | Replace | Comentário
--------|--------|-----
 | ' |troca direta, originada em falha na apóstofre angular.
 | ® | troca direta
 (.+?)  | “$1” | aspas não-ASCII e alinhadas (abre e fecha)
 (\d)(\d)| $1−$2 | menos, *en dash* ou hifem contexto.
\s\s  | — | *em dash* com espaços
 | | travessões com diversas variações, a maioria ainda "" e incluindo espaços.

## Regras de fato

* Travessão, hífen e sinal de menos: cada um com seu símbolo UTF8 canônico. No caso de travessão, para possibilitar correções futuras, foram utilizados dois símbolos distintos, o *em dash* (—) e o  *en dash* (–), sendo que apenas o primeiro foi usado da forma usual, com espaços e separando partes do texto. Tentou-se aplicar o *en dash* nos casos de separação terminológica e alguns casos de grupos numéricos ou de códigos alfanuméricos, onde o sinal de menos não parecia ser aplicável. Os sinais de menos em meio numérico, quando apropriado foram substituídos por  *minus* (−), nos demais casos de menos e hífem, o caracter ASCII (-) foi mantido.

* Demais sugestões, poucas implementadas, em https://github.com/ppKrauss/SBPqO-2015/wiki/Regras-de-normaliza%C3%A7%C3%A3o-aplicadas