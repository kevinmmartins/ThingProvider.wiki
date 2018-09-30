# Cenário geral:

* Serão abertas 5 threads realizando requsições ao servidor do ThingProvider
* O teste tentará executar o máximo de reuqisições possível no período de 60 segundos
* O objetivo será verificar o tempo mínimo , máximo e médio de resposta as requisições.
* O número total de requisições também será observado.
* Serão realizados dois cenários de testes o primeiro com o ThingProvider realizando o controle das requisições simulando o ambiente de produção e o segundo simulando requisições sem o controle do ThingProvider.

## Cenário 1:

![alt text](https://user-images.githubusercontent.com/20428703/46261076-3e711580-c4c5-11e8-8d39-0687acf85659.png)

![alt text](https://user-images.githubusercontent.com/20428703/46261533-43d15e80-c4cb-11e8-8e97-a2c46ba73d34.png)

* Tempo mínimo(ms): 151
* Tempo máximo(ms): 3000
* Tempo médio(ms): 319,44
* Número total de requisições: 279

## Cenário 2:

![alt text](https://user-images.githubusercontent.com/20428703/46261535-43d15e80-c4cb-11e8-9957-6e124faee47b.png)

![alt text](https://user-images.githubusercontent.com/20428703/46261536-43d15e80-c4cb-11e8-9bb7-0d44042c611d.png)

* Tempo mínimo(ms): 1244
* Tempo máximo(ms): 2644
* Tempo médio(ms): 1371,15
* Número total de requisições: 139

## Resultados

A discrepância entre os cenários é enorme onde o canário 1 se mostra mais eficiênte.
O tempo médio entre as requisições do cenário 1 foram 76,71 % menores comparadas com o cenário 2 onde o número de requisições foi 50,18 % maiores.
Com esses resultados é possível demonstrar que o ThingProvider consegue prover uma forma mais eficiênte de se realizar a coleta de informação dos nós.