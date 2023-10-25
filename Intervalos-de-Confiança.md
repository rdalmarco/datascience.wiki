## Um intervalo de confiança é um valor percentual que denota com quanta confiança podemos acreditar em um resultado gerado.

* Os intervalos de confiança geralmente variam entre 80%, 90%, 95% ou 99%. Quanto maior o nível de confiança, maior o intervalo do resultado. 
> Exemplo: Temos 99% de confiança que a média de vendas desse mês está entre 100 e 300 reais.

* Podemos também diminuir a confiança e então o intervalo diminuirá também. 
> Exemplo: Temos 95% de confiança que a média de vendas desse mês está entre 130 e 210 reais.

*  Quanto menor a amostra, maior o intervalo (ou seja, quanto menor a amostra, maior é a incerteza ao gerar o intervalo de confiança).
> Por lógica, quanto maior a amostra melhor e com mais confiança poderá ser inferido um resultado em relação a população.

## Intervalo de Confiança para Média:
* Fórmula: 

![image](https://github.com/rdalmarco/datascience/assets/111667173/d94e16a9-8bb6-40cb-bdc8-2b04d32f03d0)

* O valor 1,96 é oriundo da distribuição normal padrão, pois 95% dos dados na distribuição normal padrão estão entre -1,96 e 1,96. Portanto, se queremos que nosso intervalo tenha 95% de confiança, devemos utilizar 1,96. Se desejarmos que nosso intervalo tenha 90% de confiança, por exemplo, devemos substituir o 1,96 por 1,65, pois 90% dos dados na distribuição normal padrão estão entre -1,65 e 1,65. Esses valores são chamados de quantis.

## Intervalo de Confiança para Proporção:
![image](https://github.com/rdalmarco/datascience/assets/111667173/9b7d792c-e65d-4bed-b964-681a2e65511d)

* Como o intervalo de confiança para proporção usa a distribuição Z, também é necessário verificar se a variável estudada segue uma distribuição normal.

## Intervalo de Confiança via Método Bootstrap:
* A partir de uma amostra pode-se gerar 100, 1.000 ou 10.000 subamostras.

* Dada uma amostra aleatória,o algoritmo Bootstrap para intervalo de confiança para média fica:
1- Extrair uma subamostra aleatória de tamanho n, com reposição.
2- Calcular a média da subamostra e registrar.
3- Repetir o passo 1 e 2 R vezes.

* Essa nova variável gerada a partir das médias da amostra única inicial é chamada de distribuição amostral. O Teorema Central do Limite nos garante que essa distribuição amostral seguirá uma distribuição normal, mesmo que a população não siga.




