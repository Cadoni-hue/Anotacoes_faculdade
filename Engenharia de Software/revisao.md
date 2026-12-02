## tipos de variaveis
Variavel primitiva (as que estao guardadas na memoria local)
Variavel de referencia (ela leva ate a memoria onde esta guardada)

## POO
Heranca
	herda classes PAI, para conseguir reaproveitar codigo
	precisam ser do mesmo tipo
Polimorfismo
	modificar o metodo da classe herdada
Encapsulamento
	agrupar dados e controla o acesso 
Abstracao
	inteface
	diz ele diz o resultado nao como vc chegou ate la

## Objects calisthenics
Boas praticas para programar
hadouken: identacao
sem else
obsecao por primitivos
colecao da primeira classe (uma classe dona da lista)
Um ponto por linha (abobora.pai)
sem getters e setters (cria uma funcao para substituir os getter e setter)
entidades pequenas (classe com poucas variaveis)
## STACK e HEAP
#### pilhas( Stack)
o ultimo a entrar e o primeiro a sair
pensar como se fosse uma pilha, para tirar o de baixo vc primeiro vc tira o de cima
#### Heap
aqui eles guardam os tipos de referencia, se vc nao guarda numa memoria fora da fila ela e "perdida" dentro da funcaa
## FIla
o ultimo que entra e o primeiro que sai
guarda dentro do array e usa apenas o primeira varivel

# CHMOD
Dono - Grupo - Outros
Read - Write - eXecute
uma ordem de 3 numeros que podem ser de 0 a 7
cada um com seu valor
Read = 4 = 2²
Write = 2 = 2¹
eXecute = 1 = 2⁰
ex:
	 466
	 Dono = r - - = o dono so pode escrever no arquivo
	 grupo = r w - = o grupo pode ler e escrever
	 outros = r w - = outros podem ler e escrever